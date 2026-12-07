# Routing and request handlers

Express tests routes in the order they were registered. The first match runs. If that handler sends a response and does not call `next()`, later routes never see the request.

## Why `app.use("/")` swallows everything

`app.use` matches by path prefix, for every HTTP method.

- `app.use("/")` matches every path, because every path starts with `/`.
- `app.use("/hello")` matches `/hello` and `/hello/anything`.
- `app.use("/test")` matches `/test` and `/test/anything`.

Put the catch-all last.

```js
app.use("/hello", (req, res) => {
  res.send("hello");
});
app.use("/test", (req, res) => {
  res.send("test");
});
app.use("/", (req, res) => {
  res.send("everything else");
});
```

Registered in the other order, a `/` handler that sends a response handles `/hello` too, and the later routes are dead code.

`app.use` does not beat `app.get` because of the method. It beats `app.get` only when it was registered earlier and did not call `next()`. A `GET` handler registered first still runs first for a GET request.

## Path patterns in Express 4

Express 4 compiles these strings with path-to-regexp. Express 5 uses a different wildcard syntax. Stay with the Express 4 reading here.

| Pattern | Matches |
| :-- | :-- |
| `/ab?c` | `/ac` and `/abc`. `?` makes the previous character optional |
| `/ab+c` | `/abc`, `/abbc`, `/abbbc`. `+` means one or more of the previous character |
| `/ab*cd` | `/abcd`, `/abRANDOMcd`. `*` matches any characters in between |
| `/a(bc)?d` | `/ad` and `/abcd`. The group `bc` is optional |
| `/a(bc)+d` | `/abcd`, `/abcbcd`. One or more repeats of the group |

`+` and `*` are not both "the `?` character." Each symbol has its own meaning.

A real regular expression works as the path:

```js
app.get(/user/, (req, res) => {
  res.send("matched user");
});
```

## Query string and route parameters

These are different objects.

```js
// GET /search?name=abc&age=5
app.get("/search", (req, res) => {
  res.json(req.query); // { name: "abc", age: "5" }
});
```

`req.query` comes from the `?` string. Values arrive as strings.

```js
// GET /list/42/ada
app.get("/list/:id/:name", (req, res) => {
  res.json(req.params); // { id: "42", name: "ada" }
});
```

`req.params` comes from the `:` segments in the path. Calling both of these "query params" hides the split. Query is `req.query`. Route parameters are `req.params`.
