# Let's write code

## REPL

REPL means Read, Evaluate, Print, Loop. Run `node` with no file and the terminal reads a line, evaluates it, prints the result, and waits for the next line.

A file runs the same runtime without the loop:

```bash
node app.js
```

Node is a JavaScript runtime, in the same family of tools as a browser, but it is not the browser console. There is no DOM, no `document`, and no `window`.

## The global object

| Place | Global object | Check |
| :-- | :-- | :-- |
| Browser page | `window` | `globalThis === window` |
| Node.js | `global` | `globalThis === global` |
| Either | `globalThis` | The standard name everywhere |

`globalThis` is the name that works in browsers, Node, and other hosts.

## What `this` is

`this` is not always the global object.

- In a **CommonJS** file, top-level `this` is `module.exports`. A new module starts as `{}`.
- In the **Node REPL**, top-level `this` is `global`, so `this === global`.
- In an **ES module**, top-level `this` is `undefined`.
- Inside a function, `this` depends on how the function is called. That rule is separate from the module rule.

So "in Node, `this` is an empty object" is true only at the top of a CommonJS module, and only until something is assigned to `module.exports`.
