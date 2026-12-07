# How Node wraps a CommonJS module

Before V8 runs a CommonJS file, Node wraps the source in a function and calls it. Variables and function declarations stay inside that function, so two files can both declare `sum` and not collide.

The wrapper Node actually uses has five parameters:

```js
(function (exports, require, module, __filename, __dirname) {
  // your file is placed here
});
```

That is why a CommonJS file can use `require`, `module`, `exports`, `__filename`, and `__dirname` without importing them. Node passes them in. `module.exports` is how a value leaves the wrapper: the caller keeps the same `module` object and reads `.exports` after the function returns.

ES modules are not wrapped this way. They do not receive `__filename`, `__dirname`, or `require`. Use `import.meta.url` there, and `import` or `import()`.

## The module cache

Node caches CommonJS modules in `require.cache`, keyed by the absolute filename. The first `require` runs the wrapper. A later `require` of the same file returns the same `exports` object and does not run the file again.

That cache is why a module's top-level code logs once, and why mutable exports are shared by every consumer.

## Where this lives in the Node repo

| Piece | Location |
| :-- | :-- |
| `setTimeout` | `lib/timers.js` |
| Promise timers (`setTimeout` from `node:timers/promises`) | `lib/timers/promises.js` |
| V8 | `deps/v8` |
| libuv | `deps/uv` |

`lib/timers/promises.js` is only the promise-based API. The timer implementation used by a normal `setTimeout(fn, delay)` call is `lib/timers.js`, and the wait itself is scheduled by libuv.
