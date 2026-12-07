# The libuv thread pool

## A tick is one pass, not `nextTick`

One iteration of the event loop walks the phases once: timers, pending callbacks, idle and prepare, poll, check, and close. People call that iteration a tick of the loop.

`process.nextTick` is a different mechanism. It is a queue Node drains before the loop continues. The name is unfortunate. A `nextTick` callback is not "the next iteration."

libuv's `uv_run` is the loop. The Unix implementation lives in `src/unix/core.c`. The Windows implementation lives in `src/win/core.c`. On this machine, the Windows file is the one actually running.

## Four threads, and only for some work

libuv keeps a thread pool. The default size is **4**, from `UV_THREADPOOL_SIZE`. A fifth task that needs the pool waits until one of those workers is free.

The pool is not how Node does all async work.

| Work | Where it runs |
| :-- | :-- |
| `fs` operations | Thread pool |
| `dns.lookup` | Thread pool |
| `crypto.pbkdf2`, `crypto.scrypt`, `crypto.randomBytes` (the async forms) | Thread pool |
| zlib compression | Thread pool |
| TCP, HTTP, and other sockets | OS poller: IOCP, epoll, or kqueue. Not the pool |
| `setTimeout`, `setImmediate` | Event-loop timers and the check phase. Not the pool |

So "async means the thread pool" is too broad. A hundred open HTTP connections do not require a hundred threads, and they do not queue behind the four pool workers. Five simultaneous `pbkdf2` calls do queue behind those four, unless the pool is larger.

The sample in `js/01-10-Thread-pool-in-Libuv/thread-pool.js` fires five `crypto.pbkdf2` calls. With the default of 4, the fifth waits. The file sets the size to 8 before those calls, so all five can run together.

## JavaScript stays on one thread

Synchronous JavaScript and every callback, timer, and promise reaction run on the main thread. The pool threads run C and C++ work inside libuv. They do not execute your JavaScript.

When a pool task finishes, libuv queues the JavaScript callback, and the main thread runs it in the poll phase.

Node can run JavaScript off the main thread only if you start a `worker_threads` Worker. That is a separate API from the libuv pool. "Node is single-threaded" describes your JavaScript. "Node uses extra threads" describes some of the I/O and crypto underneath it. Both sentences are about different layers.

## Changing the pool size

The size is read when the pool is created, which happens lazily on the first task that needs it. Set it before that, or the change is ignored.

The reliable place is the environment, before the process starts:

```powershell
$env:UV_THREADPOOL_SIZE = "8"
node thread-pool.js
```

```bash
# macOS and Linux
UV_THREADPOOL_SIZE=8 node thread-pool.js
```

Assigning `process.env.UV_THREADPOOL_SIZE = 8` as the first line can work, because the pool has not been created yet. It is already too late if any earlier import has done file, DNS, or crypto work. The environment variable is the setting to trust.

The value is a number of threads. Making it huge does not make JavaScript parallel, and it will compete with the rest of the machine.
