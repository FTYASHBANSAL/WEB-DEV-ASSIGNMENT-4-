# Secure Connect and Communication Platform

Assignment 4 project built with Node.js, Express, MongoDB/Mongoose, JWT, bcrypt and Socket.IO.

## Features
- User registration and login with bcrypt password hashing and JWT authentication
- HTTP-only authentication cookie and bearer-token support
- User profile endpoint
- Private notes CRUD (users can access only their own notes)
- Admin-only endpoints with role-based access control
- Authenticated real-time room chat using Socket.IO
- Room/message validation and per-socket rate limits
- EventEmitter activity events and centralized JSON error handling
- Automated chat validation tests and API integration tests

## Setup
Requirements: Node.js 18.13+, npm, and MongoDB.

1. Install dependencies: `npm install`
2. Copy `.env.example` to `.env`
3. Set `MONGO_URI` and a strong `JWT_SECRET` in `.env`
4. Start the app: `npm run dev`
5. Open `http://localhost:5000` for the chat demo.

For admin setup, configure `ADMIN_EMAIL`, `ADMIN_USERNAME`, and a strong `ADMIN_PASSWORD` (at least 12 characters) in your private `.env`, then run `npm run create-admin`. Never commit `.env`.

## API routes

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/signup` | Register a normal user |
| POST | `/api/auth/login` | Login and receive a JWT |
| POST | `/api/auth/logout` | Clear the auth cookie |
| GET | `/api/profile` | Current authenticated profile |
| POST / GET | `/api/notes` | Create/list own notes |
| GET / PUT / DELETE | `/api/notes/:id` | Read/update/delete an owned note |
| GET | `/api/admin/users` | Admin: list users |
| GET | `/api/admin/notes` | Admin: list notes |

Protected REST endpoints accept `Authorization: Bearer <token>` or the login cookie. Socket.IO clients authenticate with `auth: { token }`. Chat events: `joinRoom`, `chatMessage`, and `typing`.

## Tests
Run `npm test`. API integration tests require a dedicated MongoDB test database configured with `MONGO_URI_TEST`; the test suite clears its collections.

## Project contents
See `config/`, `events/`, `middleware/`, `models/`, `routes/`, `scripts/`, `socket/`, `public/`, and `tests/` for the implementation. The supplied archive's nine Postman PNG screenshots and its package-lock file have not been uploaded in this pass; the screenshots folder contains a note documenting that omission.
