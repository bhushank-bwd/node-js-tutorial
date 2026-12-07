# Validation and sanitization

Validation rejects bad values. Sanitization cleans values you are willing to store, such as trimming whitespace or lowercasing an email. Mongoose can do both in the schema. Some rules still belong in the route, because they depend on the request rather than on one field.

## What the schema actually runs

On `User` in `dev-tinders/src/model/user.js`:

- `required`, `min`, `max`, `minLength`, `maxLength`, and `enum` are validators.
- `lowercase: true` and `trim: true` are setters. They change the value when it is assigned.
- `unique: true` is **not** a validator. It asks MongoDB for a unique index. A duplicate insert fails later with a MongoDB duplicate-key error (`E11000`), not with a Mongoose validation message.
- A custom `validate(value)` function runs during document validation.

Document validation runs on `save()`, `create()`, and `validate()`. It does **not** run only on insert. Loading a document, changing it, and calling `save()` validates it again.

Query helpers skip it. `findByIdAndUpdate` and `updateOne` do not run validators unless the call passes `{ runValidators: true }`.

`unique` also does nothing until the index exists. If the collection was created before `unique: true` was added, build the index: restart against an empty collection, call `User.syncIndexes()`, or create the index in MongoDB Compass. Duplicates that are already stored will stop the index from building until you remove them.

## Check the plain password, then hash it

The password `validate` hook uses `validator.isStrongPassword`. That check has to see the password the human typed.

`isStrongPassword` defaults to at least 8 characters, one lowercase letter, one uppercase letter, one number, and one symbol. A bcrypt hash is 60 characters and usually contains `$`, digits, and both cases, so the **hash** often passes the check even when the original password was `password`. Hashing first and then saving through this schema does not enforce password strength.

Validate the plain string in the route, or hash in a pre-save hook after Mongoose has validated the plain value. Do not point `isStrongPassword` at a hash.

## A rule that needs the whole request

```js
if ((req.body?.skills?.length ?? 0) > 10) {
  throw new Error("Skills cannot be more than 10");
}
```

`req.body?.skills.length` still throws when `skills` is missing, because `?.` stops at `skills` and the next `.length` reads `undefined`. Optional-chain the property you are about to read: `req.body?.skills?.length`.

## The validator package

```bash
npm install validator
```

```js
const validator = require("validator");

emailId: {
  type: String,
  required: true,
  unique: true,
  trim: true,
  lowercase: true,
  validate(value) {
    if (!validator.isEmail(value)) {
      throw new Error("Invalid email address: " + value);
    }
  }
}
```

Keep a custom check in its own function when the same rule is used by more than one schema. The schema stays readable, and the rule can be unit tested without MongoDB.
