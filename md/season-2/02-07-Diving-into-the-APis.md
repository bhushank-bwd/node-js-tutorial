# The API and Mongoose writes

## Reading a JSON body

```js
app.use(express.json());
```

`express.json()` parses a JSON request body onto `req.body`. Without it, `req.body` is `undefined` for a JSON post.

`app.use` registers it for requests that reach this point in the stack. Put it **before** the routes that read `req.body`. A route registered above it does not see the parser.

The middleware does not run application code for you, and it does not validate the shape of the JSON. It only parses.

## Writing and reading documents

| Method | What it does |
| :-- | :-- |
| `new User(fields).save()` | Validates, then inserts a new document. On a document that was already loaded, `save()` updates it |
| `User.create(fields)` | Same idea as a shortcut: validate and insert |
| `User.find(filter)` | An array of matches. An empty array when nothing matches |
| `User.findOne(filter)` | The first match, or `null`. Not an array |
| `User.findById(id)` | `findOne({ _id: id })` |
| `User.findByIdAndUpdate(id, update, options)` | Updates one document by id |
| `User.findByIdAndDelete(id)` | Deletes one document by id and returns it |

`find` and `findOne` do not return the documents directly. They return a thenable Query. `await` runs it. Forgetting `await` means you send the Query object, not the rows.

`findByIdAndUpdate` has two defaults that surprise people:

- It returns the document from **before** the update. Pass `{ new: true }` to get the updated document.
- It does **not** run schema validators. Pass `{ runValidators: true }` when the update should obey the schema.

```js
const user = await User.findByIdAndUpdate(
  id,
  { about: "updated" },
  { new: true, runValidators: true }
);
```

Signup in this project builds the user from named fields and then `save()`s. Feed uses `User.find({})`. Login uses `User.findOne({ emailId })`.
