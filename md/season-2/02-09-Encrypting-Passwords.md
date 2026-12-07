# Hashing passwords

Passwords are **hashed**, not encrypted. Encryption is reversible: anyone with the key can read the password back. A hash is one-way. bcrypt stores a salted, slow hash so a stolen database does not reveal the passwords and a guessing attack is expensive.

```bash
npm install bcrypt
```

bcrypt is a native addon. The cost argument is a power of two. `10` means `2^10` rounds of work. Higher is slower for attackers and slower for every login.

## Sign up

Validate the plain password first. Then hash. Then store the hash in `password`. Never write `req.body.password` into the database as-is.

```js
const { firstName, lastName, emailId, password } = req.body;
const passwordHash = await bcrypt.hash(password, 10);

const user = new User({
  firstName,
  lastName,
  emailId,
  password: passwordHash
});
await user.save();
```

Take the fields you intend to store. `new User(req.body)` is mass assignment: a client can send `createdAt`, a role, or any other path your schema allows and have it persisted. Destructuring the allow-list is the fix.

## Log in

```js
const user = await User.findOne({ emailId });
if (!user) {
  throw new Error("Invalid credentials");
}

const isMatch = await bcrypt.compare(password, user.password);
if (!isMatch) {
  throw new Error("Invalid credentials");
}
```

Use the same response for an unknown email and a wrong password. `User not found` and `Wrong password` tell an attacker which emails are registered. `Invalid credentials` does not.

`bcrypt.compare` checks the plain password against the stored hash. It does not decrypt anything.

When a route returns a user, omit the hash. `res.send(user)` from `GET /user` currently sends `password` along with the profile. Select it out, or delete it from the object, before the response.

```js
const safeUser = user.toObject();
delete safeUser.password;
res.send(safeUser);
```
