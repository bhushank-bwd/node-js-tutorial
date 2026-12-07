# Mongoose connection, schema, and models

## Connect, then listen

```bash
npm install mongoose
```

`dev-tinders/src/config/database.js` connects with:

```js
await mongoose.connect("mongodb://localhost:27017/devTinders");
```

The path segment `devTinders` is the database name. MongoDB creates it when the first document is written.

`mongodb://localhost:27017` with no database name connects to the same local server and selects the default database, which is `test`. It is not a special "cluster mode." The host is the server, whether that server is a laptop or a replica set. The path is the database.

Call `connectDB()` and wait for it before `app.listen`. A server that accepts requests before the connection is up can only fail those requests.

## Schema and model

A schema describes the fields, their types, and the rules. A model is the constructor compiled from that schema, bound to a collection. `dev-tinders/src/model/user.js` compiles the `User` model. Mongoose pluralizes the name, so the collection is `users`.

```js
const mongoose = require("mongoose");

const userSchema = new mongoose.Schema(
  {
    firstName: { type: String, required: true },
    emailId: { type: String, required: true, unique: true }
  },
  { timestamps: true }
);

module.exports = mongoose.model("User", userSchema);
```

`timestamps: true` adds `createdAt` and `updatedAt`. Mongoose sets `createdAt` on insert and refreshes `updatedAt` on `save()` and on query updates such as `findByIdAndUpdate`. You do not pass the option again on each call. Pass `{ timestamps: false }` only when one particular write should leave the clock alone.
