# JWT Basics

A small full-stack demo built while following a Node.js/Express course, focused on one thing: **how JSON Web Token authentication actually works end to end**. A vanilla-JS frontend logs in, stores the returned token, and uses it to reach a route that is closed to everyone else.

There is deliberately no database here — the login handler fakes the user lookup so nothing distracts from the token flow itself.

## What it does

- Log in with any username and password from the form on the home page
- The server signs a JWT (30-day expiry) and returns it; the browser stores it in `localStorage`
- A token indicator on the page shows whether a token is currently held
- Press **get data** to call the protected `/dashboard` route with an `Authorization: Bearer <token>` header
- Valid token → personalised greeting plus a "secret" lucky number. Missing, malformed, or expired token → `401` and the stored token is cleared
- Inline alerts surface every success and failure

## Endpoints

| Method | Endpoint | Auth | Action |
| --- | --- | --- | --- |
| POST | `/api/v1/login` | — | Validate credentials are present, sign and return a JWT |
| GET | `/api/v1/dashboard` | Bearer token | Return protected data for the token's user |

## How it works

**Signing.** `controllers/main.js` checks that both `username` and `password` were sent — if either is missing it throws a `CustomAPIError` with status `400`. Otherwise it signs a token with `jwt.sign({ id, username }, JWT_SECRET, { expiresIn: '30d' })` and sends it back in the JSON response. The `id` is generated on the spot; in a real app it would come from the database.

**Verifying.** `middleware/auth.js` guards the dashboard route. It reads the `Authorization` header, rejects anything that doesn't start with `Bearer `, splits out the token, and runs `jwt.verify()` against the same secret. On success it attaches `req.user = { username, id }` so the controller can use it; on failure it throws a `401`.

**Error handling.** `errors/custom-error.js` defines a `CustomAPIError` class carrying its own `statusCode`. `middleware/error-handler.js` checks `err instanceof CustomAPIError` and replies with that status and message, falling back to a generic `500` for anything unexpected. `express-async-errors` is loaded in `app.js` so thrown errors inside `async` handlers reach that middleware without manual `try/catch` plumbing.

**Frontend.** `public/browser-app.js` uses Axios. The submit handler posts to `/api/v1/login` and writes `data.token` to `localStorage`; the button handler reads it back and attaches it as a Bearer header. Any `401` clears the stored token, so the UI never claims to be logged in when it isn't.

## Project structure

```
.
├── app.js                    # Express entry point, static files + route mounting
├── controllers/
│   └── main.js               # login (sign JWT) + dashboard (protected data)
├── routes/
│   └── main.js               # /api/v1 router, applies auth to /dashboard
├── middleware/
│   ├── auth.js               # verifies Bearer token, sets req.user
│   ├── error-handler.js      # maps CustomAPIError to its status code
│   └── not-found.js          # 404 handler
├── errors/
│   └── custom-error.js       # Error subclass carrying a statusCode
├── db/
│   └── connect.js            # mongoose wrapper (unused — no DB in this demo)
└── public/                   # static frontend
    ├── index.html            # login form + dashboard panel
    ├── browser-app.js        # Axios login + authorised request
    └── styles.css
```

## Getting started

```bash
npm install
```

Create a `.env` file in the project root:

```
JWT_SECRET=any_long_random_string
PORT=3001
```

Then run the dev server:

```bash
npm start
```

Open `http://localhost:3001`, log in with anything, and press **get data**.

## Stack

Node.js, Express, jsonwebtoken, dotenv, express-async-errors, http-status-codes, nodemon · vanilla JS + Axios on the frontend.

## Concepts practiced

JWT signing and verification, the `Authorization: Bearer` header convention, route-level auth middleware, attaching the decoded payload to `req.user`, custom error classes with status codes, centralised error handling, async error propagation with `express-async-errors`, token storage on the client, and serving a static frontend from Express.

## Not production-ready

This is a learning project. Before anything real: authenticate against actual stored users, hash passwords with bcrypt, shorten the token lifetime and add refresh tokens, and store the token somewhere safer than `localStorage` (an `httpOnly` cookie), since anything reachable by injected scripts can read it there.
