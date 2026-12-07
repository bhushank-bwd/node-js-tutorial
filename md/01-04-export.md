# Modules in Node.js

Node can load CommonJS and ES modules. A file is CommonJS by default. It is an ES module when the nearest `package.json` says `"type": "module"`, or when the file ends in `.mjs`. A `.cjs` file is always CommonJS.

Loading a module **runs** it. `require` is not a print statement. Top-level code in the loaded file executes, including `console.log`.

Each module has its own scope. A `sum` function in `b.js` is invisible in `a.js` until `b.js` exports it and `a.js` loads it. Using it without that link throws `ReferenceError: sum is not defined`.

The samples live in `js/export/`.

## CommonJS

```js
const { sum } = require("./math/sum");
sum(5, 10);
```

These are three **alternative** ways to export. They are not three lines to run in order. A later `module.exports = ...` replaces whatever you attached before it.

```js
module.exports = sum;

module.exports = { sum };
module.exports = { sum: sum };

module.exports.sum = sum;
```

`module.exports = { sum }` and `module.exports = { sum: sum }` mean the same thing. `module.exports.sum = sum` adds a property onto the existing exports object.

`exports` starts as a reference to `module.exports`. Adding `exports.sum = sum` works. Assigning `exports = sum` only rebinds the local parameter and exports nothing. When you want to replace the whole export, assign `module.exports`.

`"type": "commonjs"` is optional. It is already the default, so CommonJS works with no `package.json`.

## ES modules

```json
{
  "type": "module"
}
```

After that, `require` is not defined in that package. Node reports: `ReferenceError: require is not defined in ES module scope, you can use import instead`.

```js
export function multiply(a, b) {
  console.log(a * b);
}
```

```js
import { multiply } from "./math/multiply.js";
multiply(6, 8);
```

Relative imports in Node's ES modules need the file extension.

A file can have one default export and any number of named exports.

```js
function multiply(a, b) {
  console.log(a * b);
}
export function square(a) {
  console.log(a * a);
}
export default multiply;
```

```js
import multiply, { square } from "./math/multiply.js";
multiply(6, 8);
square(6);
```

`import()` is the dynamic form, and that one returns a promise. A static `import` line is not a function call. Node loads and links static imports before the module body runs.

## CommonJS and ES modules

| | CommonJS | ES modules |
| :-- | :-- | :-- |
| Also called | CJS | ESM |
| Export | `module.exports` | `export`, `export default` |
| Load | `require()` | static `import`, or dynamic `import()` |
| Node default | Yes, unless `"type": "module"` or `.mjs` | Opt in |
| Mode | Sloppy, unless `"use strict"` | Always strict |
| Undeclared assignment | `c = 545` creates a global | `c = 545` throws `ReferenceError: c is not defined` |
| Loading | `require` is synchronous and runs the file immediately | The module graph is loaded, then evaluated in dependency order |
| Typical use | Older Node code and many npm packages | Current standard for new JavaScript |

One CommonJS file can `require` several others and re-export them, so the rest of the app talks to that one file. ES modules can do the same with `export { ... } from "..."`.

React and Vue projects are usually authored as ES modules and bundled. That is a project choice. It is not what makes Node itself choose a module system. Node chooses from `"type"`, the file extension, and the nearest `package.json`.
