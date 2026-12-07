# Introduction to Node.js

Node.js is a JavaScript runtime that runs outside the browser. It is built on the V8 engine, it is open source, and it runs on Windows, macOS, and Linux. The OpenJS Foundation hosts the project.

The runtime is event-driven and built for non-blocking I/O. One JavaScript thread can start many I/O operations and keep running while the operating system finishes them.

## History

**2009.** Ryan Dahl released Node.js. JavaScript needs an engine wherever it runs. His first experiment used SpiderMonkey, the engine in Firefox. Within a couple of days he switched to V8, the engine in Chrome, because it was fast and straightforward to embed.

The earliest sketch was called **web.js**, a small tool for building a web server. Once it was useful beyond HTTP, it was renamed Node.js.

The goal was a server that does not occupy a worker for every connection while it waits. Older process-per-connection servers, such as Apache in its prefork model, hold a worker during disk and network waits. Node keeps that waiting work off the JavaScript call stack. The evented design was influenced by servers such as nginx, not by a claim that every Apache setup is blocking.

**Joyent** hired Ryan Dahl, funded the work, and was the steward of Node.js through its early years. Joyent did maintain the project. The later problem was slow releases and closed governance, which led to the io.js fork. Joyent is not the steward today.

**2010.** Isaac Schlueter created npm, the package manager.

**2011.** Official Windows support arrived in Node 0.6. The 2009 releases targeted Linux and macOS. Joyent and Microsoft collaborated on the Windows port.

**2012.** Ryan Dahl stepped down, and Isaac Schlueter became the project lead.

**2014–2015.** Core contributors forked the project as **io.js** in December 2014 so they could track V8 faster than Joyent was releasing Node. Fedor Indutny was one of those contributors, not the sole author of the fork. In 2015 the projects merged and the Node.js Foundation was formed. The merged release line continued as Node.js 4.

**2019.** The Node.js Foundation and the JS Foundation merged into the **OpenJS Foundation**, which still hosts Node.js.

## What Node is made of

- **JavaScript**, for your program and for a large part of Node's own standard library in `lib/`
- **V8**, written in C++, which executes that JavaScript
- **C++ bindings**, which connect JavaScript to the layers below
- **libuv**, written in C, which provides the event loop, the thread pool, and cross-platform async I/O

Node.js is not "a C++ program that is JavaScript." JavaScript, C++, and C each own a part of the runtime.
