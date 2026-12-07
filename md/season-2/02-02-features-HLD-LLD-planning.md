# DevTinder: features and design

DevTinder is the course project: a small dating-style app where people create a profile, browse a feed, and send or review connection requests.

## Features

1. Create an account and log in.
2. View and edit a profile.
3. Browse a feed of other people.
4. Send a connection request, as interested or ignored.
5. Review a request that someone sent you, and accept or reject it.
6. See requests you sent, requests you received, and connections you accepted.

## The system in this course

Two parts:

1. A React frontend.
2. One Node.js and Express API, with MongoDB behind it.

That split is a client and a server. Keep calling it that. It becomes microservices only if the API itself is later broken into independently deployed services.

## Data

**user**

- `firstName`, `lastName`
- `emailId`
- `password` (store a hash, never the plain password)
- `age`, `gender`
- `photoUrl`, `about`, `skills`

**connectionRequest**

- `fromUserId`
- `toUserId` (one recipient, not a list)
- `status`: `interested`, `ignored`, `accepted`, or `rejected`

The send API writes `interested` or `ignored`. The review API moves a request to `accepted` or `rejected`. Using a second vocabulary such as `pending` and `accept` in the same design would make the code and the database disagree.

## API sketch

| Action | Method and path idea |
| :-- | :-- |
| Sign up, log in | `POST /signup`, `POST /login` |
| Profile | `GET`, `PATCH`, `DELETE` on the user |
| Send a request | `POST` with `interested` or `ignored` |
| Review a request | `POST` with `accepted` or `rejected` |
| List requests and connections | `GET` |

The implemented routes in `dev-tinders/src/app.js` start smaller than this sketch: signup, login, get user, feed, and patch user. The sketch is the target, not a claim that every route already exists.
