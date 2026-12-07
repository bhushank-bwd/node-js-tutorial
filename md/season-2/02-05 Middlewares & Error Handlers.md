# Middleware and error handlers

A route can take more than one handler. Each handler is a function `(req, res, next)`. Calling `next()` moves to the next one. `next()` is an ordinary synchronous function call. It does not schedule the rest of the chain for later.

If a handler neither sends a response nor calls `next()`, the request stays open until the client gives up. That is a hung request, not an infinite loop.

## One route, several handlers

```js
app.use("/", (req, res) => {
  res.send("Response from first route handler");
}, (req, res) => {
  res.send("Response from second route handler");
});
```

The client receives `Response from first route handler`. The second function never runs, because the first did not call `next()`.

```js
app.use("/", (req, res, next) => {
  console.log("Hello from rh1");
  next();
}, (req, res) => {
  res.send("Response from second route handler");
});
```

The client receives `Response from second route handler`. The first handler only logged and continued.

```js
app.use("/", (req, res, next) => {
  console.log("Hello from rh1");
  next();
  res.send("Response from first route handler");
}, (req, res) => {
  res.send("Response from second route handler");
});
```

`next()` runs the second handler immediately, and that handler sends the body. Control then returns to the first handler, which calls `res.send` again. Express throws `Cannot set headers after they are sent to the client`. The line after `next()` is not waiting in a queue. It runs as soon as `next()` returns.

Handlers may also be nested in arrays. Express walks them in order, and the same `next()` rule applies. Every function except the one that sends the response is acting as middleware.

## The same path, registered twice

```js
app.get("/user", (req, res, next) => {
  console.log("first");
  next();
});
app.get("/user", (req, res) => {
  res.send("second");
});
```

Output is the log `first`, then the body `second`.

If the first handler sends the body and does not call `next()`, the second handler does not run. Reverse the registration and the same rule applies to whichever function is first.

If every matching handler calls `next()` and nobody writes a response, Express falls through to its default handler and responds `404 Cannot GET /user`.

## Middleware that guards a prefix

```js
app.use("/admin", (req, res, next) => {
  const isAdmin = true;
  if (!isAdmin) {
    return res.status(403).send("no admin");
  }
  next();
});

app.post("/admin/add", (req, res) => {
  res.send("add done");
});

app.get("/admin/id", (req, res) => {
  res.send("get done");
});
```

`app.use("/admin", ...)` runs for `/admin`, `/admin/add`, and `/admin/id`, and for every method. `next()` lets the real route run. A response stops the chain. Register this middleware before the routes it should protect.

## The number of parameters is the API

Express decides what a handler is by **how many parameters it declares**, not by the names.

| Declared parameters | Express treats it as |
| :-- | :-- |
| `(req, res)` | Normal handler |
| `(req, res, next)` | Normal handler |
| `(err, req, res, next)` | Error handler, exactly four |

```js
function guard(err, req, res) {
  // Three parameters. This is (req, res, next), not an error handler.
}
```

Here `err` is the request, `req` is the response, and `res` is `next`. The names do not save you.

An error-handling middleware runs only when someone calls `next(err)`, or when a **synchronous** handler throws. It does not run for an ordinary request. A four-parameter function mounted at `/admin` is not an admin login check. It is an error handler that never sees a healthy request.

## Where the error handler goes

Register it after the routes, with four parameters.

```js
app.get("/admin/id", (req, res) => {
  throw new Error("error in admin get id");
});

app.use((err, req, res, next) => {
  res.status(500).send(err.message);
});
```

A sync `throw` in Express 4 is caught and forwarded to that middleware. A `try/catch` that already sends a 500 has handled the error itself. It does not also jump to the error middleware unless you call `next(err)`.

Express 4 does **not** catch a rejected `async` handler. An `async` route needs `try/catch` and `next(err)`, or a small wrapper that does that. Express 5 catches rejected promises on its own. This project is Express 4, so the wrapper still matters.

```js
app.get("/admin/id", async (req, res, next) => {
  try {
    throw new Error("error in admin get id");
  } catch (err) {
    next(err);
  }
});
```

Putting the four-parameter function above the route does not catch that route. Express walks the stack downward and only considers error handlers that were registered later.
