# Assignment 4 - Secure Blog API

Production-style Node.js API for authentication and blog post management.

## What is implemented

- JWT auth: register, login, logout with token blacklist.
- Role-based authorization (`user`, `admin`).
- Blog CRUD with ownership checks.
- Input validation and sanitization.
- Security middleware (`helmet`, rate limiting).
- Centralized error handling.
- MongoDB indexes (including TTL for blacklisted tokens).
- Dockerfile + docker-compose for local run.
- Unit tests for core utility logic.

## Project structure

```text
assignment4/
  src/
    config/
      db.js
      env.js
    controllers/
      auth.controller.js
      blog.controller.js
    middleware/
      auth.middleware.js
      error.middleware.js
      rateLimit.middleware.js
    routes/
      auth.routes.js
      blog.routes.js
    utils/
      httpError.js
      sanitize.js
      validate.js
    server.js
  test/
    *.test.js
  Dockerfile
  docker-compose.yml
  .env.example
  DEFENSE.md
```

## API endpoints

### Auth

- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/logout` (Bearer token)
- `GET /api/auth/me` (Bearer token)

### Blogs

- `GET /api/blogs`
- `GET /api/blogs/:id`
- `GET /api/blogs/my` (Bearer token)
- `POST /api/blogs` (Bearer token)
- `PATCH /api/blogs/:id` (Bearer token, owner or admin)
- `DELETE /api/blogs/:id` (Bearer token, owner or admin)

## Run locally

1. Install dependencies:

```bash
npm install
```

2. Create `.env` from `.env.example` and fill values.

3. Start app:

```bash
npm run dev
```

4. Run checks:

```bash
npm run check
npm test
```

## Run with Docker

```bash
docker compose up --build
```

`docker-compose.yml` overrides `MONGO_URI` for the API container, so it connects to the `mongo` service automatically.

## Quick curl examples

Register:

```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"pass1234"}'
```

Login:

```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"pass1234"}'
```

Create post:

```bash
curl -X POST http://localhost:3000/api/blogs \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"title":"My Post","content":"This is my first secure post","tags":["node","security"]}'
```

## Quality checklist (for defense)

- Layered architecture: routes -> controllers -> utils/config.
- Explicit validation with clear error messages.
- Consistent HTTP status codes.
- Protected write endpoints with auth + permission checks.
- Rate limiting and security headers enabled.
- No password or secret leakage in responses.
- Environment-driven config and containerized setup.
- Core logic is covered by unit tests.

Detailed speaking points for defense: see `DEFENSE.md`.
