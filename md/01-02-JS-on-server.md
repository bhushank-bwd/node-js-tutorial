# JavaScript on the server

## V8

V8 is the JavaScript engine used by Chrome, modern Microsoft Edge, Node.js, and Deno. The source is C++ ([github.com/v8/v8](https://github.com/v8/v8), [v8.dev](https://v8.dev/)). It is designed to be embedded, which is why Node can host it.

V8 executes JavaScript. It does not translate JavaScript into C++.

<div class="pipeline" aria-label="How V8 runs JavaScript">
  <span>JavaScript source</span>
  <i>→</i>
  <span>Parser</span>
  <i>→</i>
  <span>AST</span>
  <i>→</i>
  <span>Ignition bytecode</span>
  <i>→</i>
  <span>TurboFan machine code</span>
</div>

Ignition interprets bytecode first. TurboFan later compiles hot functions straight to machine code. If a guess about types turns out to be wrong, V8 deoptimizes and goes back to the interpreter. Chapter 8 covers this path in detail.

## ECMAScript

ECMAScript is the standard that defines the JavaScript language. Engines implement that standard. They also ship a few agreed extensions, but the language itself is the spec.

| Engine | Where it runs |
| :-- | :-- |
| V8 | Chrome, current Edge, Node.js, Deno |
| SpiderMonkey | Firefox |
| JavaScriptCore | Safari |
| Chakra | The old EdgeHTML browser, now retired |

Current Edge is Chromium, so it uses V8. Chakra is not the engine in Edge today.

V8 implements the language. It does not provide files, sockets, or timers. Those are host APIs. In the browser the host is the browser. In Node the host is Node, and the I/O side of that host is libuv. `fs`, `http`, and `setTimeout` are outside ECMAScript and outside V8.

## What the CPU actually runs

A CPU runs machine code: binary instructions. Assembly is a human-readable spelling of those same instructions, not a later stage after machine code.

A useful picture is:

1. You write JavaScript.
2. V8 parses it and executes it, interpreting bytecode and compiling hot code to machine code.
3. When JavaScript calls a Node API, control crosses into Node's C++ bindings.
4. libuv talks to the operating system for I/O.
5. The operating system and the CPU do the work.

The step "JavaScript becomes C++, then machine code, then assembly, then binary" is not how this runtime works.
