# The libuv event loop

libuv runs one loop that decides when callbacks may enter the V8 call stack. There is not a single callback queue. Each phase has its own queue. The loop never interrupts running JavaScript. It only takes the next callback when the stack is empty.

## Phases

Node documents the loop in this order. `uv_run` walks it on every iteration.

1. **Timers.** `setTimeout` and `setInterval` callbacks whose delay has elapsed.
2. **Pending callbacks.** A few system operations deferred from the previous iteration, such as some TCP errors.
3. **Idle and prepare.** Internal libuv work. Application code does not schedule these.
4. **Poll.** Wait for new I/O, and run completed I/O callbacks such as `fs.readFile`.
5. **Check.** `setImmediate` callbacks.
6. **Close callbacks.** For example, a socket `'close'` event.

If the loop has nothing else to do, it waits in the poll phase until I/O arrives or the next timer is due. That wait is why an idle Node process does not spin the CPU. If a `setImmediate` is queued, poll does not block, because the check phase still has work.

<div class="phases">
  <div><b>1</b> Timers</div>
  <div><b>2</b> Pending</div>
  <div><b>3</b> Idle, prepare</div>
  <div><b>4</b> Poll</div>
  <div><b>5</b> Check · setImmediate</div>
  <div><b>6</b> Close</div>
</div>

A four-step list of "timers, poll, setImmediate, close" drops pending callbacks and the internal idle/prepare phase. Those two are easy to ignore in app code, and wrong to delete from the model.

## `nextTick` and Promises

`process.nextTick` and promise reactions are not phases of the libuv loop.

After the current JavaScript finishes, and again after each phase's callbacks, Node drains queues in this order:

1. The whole **`process.nextTick` queue**, including `nextTick` callbacks that were scheduled by `nextTick` callbacks.
2. The **microtask queue**, which is where resolved and rejected Promises run.

Then the loop continues. `nextTick` always runs before Promises scheduled in the same turn. A promise does not jump ahead of an already queued `nextTick`.

## What the samples print

The files are in `js/01-09 Libuv-event-loop/`. Synchronous lines always print first.

`event-loop-2.js` shows the queue order before any phase runs:

```text
a= 100
Last line of the file.
process.nextTick
Promise
Timer expired
File Reading CB
setImmediate
```

`event-loop-4.js` shows that a `nextTick` scheduled from inside `nextTick` still runs before the promise:

```text
Last line of the file.
nextTick
 inner nextTick
Promise
Timer expired
File Reading CB
setImmediate
```

`event-loop-3.js` schedules more work from inside the file callback. That callback runs in the poll phase. From there, `nextTick` runs before the loop moves on, `setImmediate` runs in the check phase of this same iteration, and `setTimeout(0)` waits for the timers phase of the **next** iteration.

```text
Last line of the file.
nextTick
Promise
Timer expired
File Reading CB
2nd nextTick
setImmediate
 2nd setImmediate
2nd timer
```

Top-level `setTimeout(0)` and top-level `setImmediate` do not have a guaranteed order relative to each other. Node's own documentation says that race depends on how long the process has been alive. Inside an I/O callback the order is stable: `setImmediate` runs before a `setTimeout(0)` scheduled in that same callback.

## Browser loops are a different design

Browsers also have a call stack, microtasks, and a queue of tasks. They add rendering, and they have no libuv phases, no `setImmediate`, and no `process.nextTick`. `setTimeout`, Promises, and I/O do not line up the same way in a page and in Node. Learning one loop does not teach the other diagram for free.
