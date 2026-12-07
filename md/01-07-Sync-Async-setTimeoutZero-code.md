# Sync, async, and `setTimeout(0)`

The samples are in `js/01-07-Sync-Async-setTimeuutZero-code/`.

## Blocking calls

`fs.readFileSync` and `crypto.pbkdf2Sync` run on the main thread. The name `Sync` means the function does not return until the work is finished. Timers, other I/O callbacks, and incoming requests wait behind it.

```js
const fs = require("node:fs");
const text = fs.readFileSync("./file.txt", "utf8");
```

That is acceptable in a short startup script. It is the wrong tool inside a server request. Use the callback, promise, or `fs.promises` form so the event loop can keep serving other work.

`crypto.pbkdf2Sync` is the same kind of stall, and it is worse when the iteration count is high, because it burns CPU on the main thread. The async form is `crypto.pbkdf2`. The name means Password-Based Key Derivation Function 2.

`https.get` and `fs.readFile` return immediately. Their callbacks run later. In `async.js` the synchronous read prints before "Multiplication result", and the async read prints after the main script has finished.

## `setTimeout(fn, 0)` is not "right now"

```js
setTimeout(() => {
  console.log("call me right now");
}, 0);
```

The delay is a minimum, not a promise. Node clamps a timer below 1 ms up to 1 ms. The callback is not pushed onto the V8 call stack when you call `setTimeout`. It is queued for the **timers** phase of the event loop.

It runs only after:

1. The current synchronous script finishes and the call stack is empty.
2. The `process.nextTick` queue is drained.
3. Promise reactions (microtasks) are drained.
4. The event loop reaches the timers phase, and this timer is due.

Anything still running on the main thread, including a long `pbkdf2Sync`, pushes the callback even further out. Nested timers can be delayed again. That is the trust issue: `0` means "soon, on a later turn of the loop," not "immediately after this line."

`setTimeout` does not use the libuv thread pool. It is a timer in the event loop. The thread pool is for operations such as `fs.readFile` and `crypto.pbkdf2`.
