# libuv and async I/O

Node is event-driven and can overlap I/O. The JavaScript you write still runs on **one call stack**. Only one JavaScript function is executing at a time. Async code does not mean the main thread runs two pieces of JavaScript at once.

The host makes the overlap possible. V8 has no file system and no clock. `fs`, `http`, and `setTimeout` come from Node, and the cross-platform I/O library under those APIs is libuv.

## The café

Coke takes 0 minutes, noodles take 5, pizza takes 10. Five orders arrive: coke, noodles, pizza, coke, noodles.

A synchronous kitchen finishes each order before starting the next.

| Order | Ready at |
| :-- | --: |
| Coke | 0 min |
| Noodles | 5 min |
| Pizza | 15 min |
| Coke | 15 min |
| Noodles | 20 min |

The last plate leaves at 20 minutes.

An asynchronous kitchen starts every order that can cook at the same time, and the person at the counter is free to take the next order.

| Order | Ready at |
| :-- | --: |
| Both cokes | 0 min |
| Both noodles | 5 min |
| Pizza | 10 min |

The last plate leaves at 10 minutes. The counter was never blocked waiting for the oven. That is the shape of non-blocking I/O: the main thread starts the work, goes on to the next line, and runs a callback when the result is ready.

## What V8 contributes

V8 gives JavaScript three things that matter here.

1. A **call stack**. The running function is on top. When it returns, it is popped.
2. A **heap**, where objects live.
3. A **garbage collector**, which frees memory that is no longer reachable.

V8 will happily add numbers all day. It will not wait on a socket by itself, and it does not implement `setTimeout`. If the main thread calls a synchronous API such as `fs.readFileSync`, V8 stays on that call until the operating system returns, and nothing else in the program runs.

## What libuv contributes

libuv is a C library. Node embeds it (`deps/uv` in the Node repository). It is the portable layer between Node and the operating system.

- It runs the **event loop**.
- It owns a small **thread pool** for work the operating system cannot signal asynchronously.
- It exposes timers, files, TCP, UDP, pipes, and child processes in one API on Windows, macOS, and Linux.

Network sockets do not each get a thread. libuv asks the kernel to watch them (IOCP on Windows, epoll on Linux, kqueue on macOS). The thread pool is a separate, smaller tool. Chapter 10 draws that line.

When an async Node API finishes, libuv queues the callback. The callback runs on the main thread only after the call stack is clear and its event-loop phase is due. Async I/O does not block that main thread. Synchronous I/O does.
