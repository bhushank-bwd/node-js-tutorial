# Inside the V8 engine

## From source to something that can run

V8 parses the file into an abstract syntax tree. [astexplorer.net](https://astexplorer.net/) shows the tree for a snippet. A syntax error means the parser could not build that tree, so the file never starts.

<div class="pipeline" aria-label="V8 compilation pipeline">
  <span>Source</span>
  <i>→</i>
  <span>AST</span>
  <i>→</i>
  <span>Ignition bytecode</span>
  <i>→</i>
  <span>Execute</span>
</div>

<div class="pipeline" aria-label="Optimization pipeline">
  <span>Hot function</span>
  <i>→</i>
  <span>TurboFan</span>
  <i>→</i>
  <span>Machine code</span>
  <i>→</i>
  <span>Deopt back to Ignition if a guess fails</span>
</div>

JavaScript is not shipped as a single ahead-of-time binary, and it is not turned into C++. V8 uses just-in-time compilation.

- **Ignition** compiles the AST to bytecode and interprets it. The first calls of a function go through Ignition.
- **TurboFan** watches for hot code, functions and loops that keep running with a stable shape, and compiles that bytecode to optimized machine code.
- If a later call breaks the assumption, TurboFan **deoptimizes**. Execution falls back to Ignition, and V8 can try again with a wider assumption.

`sum(10, 5)` on a cold function is interpreted. After many numeric calls, TurboFan can emit machine code that assumes numbers. `sum("a", "b")` then fails that assumption. V8 deoptimizes rather than returning a wrong answer. The next numeric calls may be fast again once a new optimized version exists.

Interpreters and compilers are both in this picture. Ignition interprets bytecode. TurboFan compiles hot bytecode to machine code. The old "JavaScript is only an interpreted language" line does not describe V8.

## References

- [Just-in-time compilation](https://en.wikipedia.org/wiki/Just-in-time_compilation)
- [Launching Ignition and TurboFan](https://v8.dev/blog/launching-ignition-and-turbofan)
- V8 compiler source: `src/compiler` in the V8 repository
