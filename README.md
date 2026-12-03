# News Explorer API

Express and MongoDB backend for the TripleTen News Explorer final project. Provides JWT authentication and saved-article storage with ownership protection.

## Project status

TripleTen accepted the Stage 2 backend and the completed News Explorer final project. The backend implementation and Stage 3 CORS integration were merged into `main`. [Stage 2 backend PR](https://github.com/MykeRam/news-explorer-backend/pull/1), [CORS integration PR](https://github.com/MykeRam/news-explorer-backend/pull/2), [final project review](https://github.com/MykeRam/news-explorer-frontend/pull/2#issuecomment-7017954086)

The backend includes user registration and sign-in, JWT authorization, protected profile and saved-article routes, ownership checks, request validation, and JSON request/error logging. The API is deployed over HTTPS.

Instructor-feedback fixes and hardening include detailed Celebrate validation responses, custom error classes, separate error logging, Helmet, and rate limiting.

## Deployed API

**Base URL:** https://api.news-explorer-mykeram.mooo.com

[Live frontend](https://news-explorer-mykeram.mooo.com/) · [Frontend source repository](https://github.com/MykeRam/news-explorer-frontend)

`GET /` returns `200` and:

```json
{ "message": "News Explorer API is running" }
```

HTTP requests redirect to HTTPS. Nginx proxies requests to the Node.js application on `127.0.0.1:3000`. Let's Encrypt certificates are managed by Certbot with scheduled renewal.

## Run locally

Install Node.js, npm, and MongoDB, then clone this repository and install dependencies:

```bash
npm ci
```

For local development, `.env` is optional: the application defaults to port `3000`, the local `news-explorer` MongoDB database, and a development-only JWT secret. To override these defaults, create a `.env` file in the repository root:

```dotenv
NODE_ENV=development
PORT=3000
MONGODB_URI=mongodb://127.0.0.1:27017/news-explorer
JWT_SECRET=replace-with-a-random-secret
```

Start MongoDB before starting the API. Generate your own JWT secret, for example with `node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"`. Keep `.env` private; environment files and logs are ignored by Git.

```bash
npm run dev  # Development with automatic restart
npm start    # Run without automatic restart
npm run lint
```

Production uses `NODE_ENV=production` and requires a `JWT_SECRET`. The MongoDB connection is configured with `MONGODB_URI`; `PORT` defaults to `3000`.

## Frontend access (CORS)

By default, browser access is allowed from the Vite development origins `http://localhost:5173` and `http://127.0.0.1:5173`.

Set `CORS_ALLOWED_ORIGINS` in the backend environment to replace that list. This example allows the production frontend and local Vite development.

```dotenv
CORS_ALLOWED_ORIGINS=https://news-explorer-mykeram.mooo.com,http://localhost:5173,http://127.0.0.1:5173
```

Use the protocol, hostname, and optional port for each origin. Restart the API after editing the allowlist.

The middleware permits `GET`, `HEAD`, `POST`, `DELETE`, and `OPTIONS`, with `Authorization` and `Content-Type` request headers. It handles allowed preflight requests before authentication and rate limiting. Allowed origins receive CORS headers on API errors as well, including `401`, validation errors, and `429`; rate-limit response headers are exposed to the frontend.

Origins outside the list receive no `Access-Control-Allow-Origin` header, so browsers cannot read cross-origin responses. CORS is a browser policy, not a replacement for JWT authorization; requests from non-browser tools still work. Authentication uses Bearer tokens, so cookie credentials are not enabled.

## Endpoints

Request bodies use JSON. Protected endpoints require `Authorization: Bearer <token>`, using the token returned by sign-in.

| Method | Path | Authentication | Description |
| --- | --- | --- | --- |
| GET | `/` | Public | API health message |
| POST | `/signup` | Public | Register with `email`, `password`, and `name` |
| POST | `/signin` | Public | Sign in with `email` and `password`; returns a JWT |
| GET | `/users/me` | Required | Return the current user's email and name |
| GET | `/articles` | Required | List the current user's saved articles |
| POST | `/articles` | Required | Save an article for the current user |
| DELETE | `/articles/:articleId` | Required | Delete an article owned by the current user |

An article requires `keyword`, `title`, `text`, `date`, `source`, `link`, and `image`. Both URL fields must use HTTP or HTTPS. Passwords must contain at least eight characters; names must contain 2–30 characters. Passwords are hashed before storage and excluded from API responses.

Responses use `200` or `201` for success, `400` for invalid input, `401` for missing or invalid authentication, `403` for another user's article deletion, `404` for missing resources, `409` for duplicate registration, and `429` when the rate limit is reached. Unexpected errors return a generic `500` response.

Celebrate validation errors include a `validation` object identifying the affected request segment, field names, and validation message. Other errors return `{ "message": "..." }`. Controllers and authentication middleware forward errors to the centralized handler using custom error classes. Database and JSON parsing errors are normalized before handling, and error logging runs separately before Celebrate's `errors()` middleware and the final response handler.

## Security middleware

Helmet sets security-related HTTP headers and removes `X-Powered-By`. The rate limiter is configured separately in `middlewares/rateLimiter.js` and allows 100 requests per client IP per 15 minutes. Blocked requests return JSON with status `429`, rate-limit headers, and a `Retry-After` header.

The application trusts only loopback proxies, matching Nginx forwarding locally to `127.0.0.1:3000`. Client addresses are derived from that trusted proxy chain, so users do not all share Nginx's rate-limit counter. The default in-memory rate-limit store is intended for this single-process deployment; counters reset on restart. A shared store would be needed for multiple application processes.

## Production operation

The API is deployed on a Google Cloud Debian VM. MongoDB listens locally on port `27017`. The `news-explorer` systemd service runs the API and starts after reboots. Nginx handles public HTTP/HTTPS traffic.

On the VM, use:

```bash
sudo systemctl status news-explorer --no-pager
sudo journalctl -u news-explorer -n 50 --no-pager
sudo nginx -t
sudo certbot renew --dry-run
```

After deploying dependency or application changes, install production dependencies with `npm ci --omit=dev`, restart with `sudo systemctl restart news-explorer`, and check the health endpoint.

Requests and errors are recorded as JSON in `request.log` and `error.log`. Logging excludes request bodies and authorization headers.

## Deployment verification

Verified on October 17, 2026:

- Public HTTPS health response and HTTP-to-HTTPS redirect.
- Successful Certbot renewal dry run.
- Twenty live API checks covering registration, duplicate registration, sign-in, invalid credentials/JWTs, protected routes, profile responses, article validation, article creation/listing/deletion, ownership protection, and missing articles.
- Test articles and both temporary test accounts were removed after verification.

Verified locally on October 21, 2026, after applying instructor feedback:

- Production and development startup, including automatic restart in development.
- Field-specific validation responses, authentication errors, article ownership checks, and centralized error responses.
- Separate error logging without passwords or request bodies, and generic responses for unexpected server errors.
- Helmet headers and per-client rate limiting, including proxy handling and IPv6 clients.
- Lint, whitespace checks, and a production dependency audit reporting zero vulnerabilities.

Verified on December 3, 2026:

- The public HTTPS health route returned `200`.
- Both `GET /users/me` and `GET /articles` returned `401` without credentials.
- The `/articles` preflight returned `204` with the deployed frontend as the allowed origin.
