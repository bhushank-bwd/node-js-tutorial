# Creating the Express server

The API lives in `dev-tinders/`.

## Setup

```bash
npm init -y
npm install express
```

`package.json` points the start of the app at `src/app.js` in the scripts below. The `"main"` field is only the module entry for people who `require` this package. Running the server uses the script.

```json
{
  "scripts": {
    "dev": "nodemon src/app.js",
    "start": "node src/app.js"
  }
}
```

`npm start` runs `node`. `npm run dev` runs nodemon, which restarts the process when files change. nodemon is not part of Express. Install it, or the dev script fails:

```bash
npm install --save-dev nodemon
```

## Version numbers

This project depends on Express `^4.21.1`. Versions are `major.minor.patch`, not `major.minor.path`.

| Range | Meaning for 4.21.1 |
| :-- | :-- |
| `4.21.1` | That exact version |
| `~4.21.1` | Patch updates: `>=4.21.1` and `<4.22.0` |
| `^4.21.1` | Minor and patch updates: `>=4.21.1` and `<5.0.0` |

The caret is npm's default. A future Express 5 is outside `^4.21.1`, which matters because Express 5 changes route syntax, async error handling, and a few APIs. The patterns in the next chapters are Express 4.

## A minimal server

```js
const express = require("express");
const app = express();

app.get("/health", (req, res) => {
  res.send("ok");
});

app.listen(3000, () => {
  console.log("listening on 3000");
});
```

Connect the database before calling `listen`, so the process does not accept traffic it cannot serve. The connection helper is in `dev-tinders/src/config/database.js`.
