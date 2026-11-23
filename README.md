# OIDC Authentication Server

A small OpenID Connect (OIDC)-style authentication server built with **Express**, **PostgreSQL**, **Drizzle ORM**, and **RS256 JWTs**.

It provides:

- Application (client) registration
- Email/password sign-up and sign-in
- Authorization-code and refresh-token flows
- Optional PKCE validation
- RSA public/private key signing
- OIDC discovery and JWKS endpoints
- Protected `/o/userinfo` endpoint
- Simple browser pages for admin, sign-in, and sign-up

> This project is intended for learning and local development. It is not production-ready without additional controls such as HTTPS, redirect allowlisting, password-hardening, rate limiting, secure cookie/session handling, secret rotation, and a full compliance/security review.

## How it works

```mermaid
flowchart LR
    A["Browser / Client App"] --> B["OIDC Auth Server"]
    B --> C["Public pages"]
    B --> D["Drizzle ORM"]
    D --> E[("PostgreSQL")]
    B --> F["RSA key pair"]
    F --> G["Access tokens"]
```

### Authorization-code flow

```mermaid
sequenceDiagram
    participant User
    participant App as Client Application
    participant Auth as Auth Server
    participant DB as PostgreSQL

    User->>App: Open application
    App->>Auth: GET /o/authenticate?client_id&redirect_uri&state
    Auth->>User: Show sign-in/sign-up page
    User->>Auth: Submit credentials
    Auth->>DB: Validate user and create authorization code
    Auth-->>App: Redirect to callback with code and state
    App->>Auth: POST /o/tokeninfo with code and client_secret
    Auth->>DB: Validate code and create refresh token
    Auth-->>App: access_token + refresh_token
    App->>Auth: GET /o/userinfo with Bearer access_token
    Auth-->>App: User profile claims
```

### Refresh-token flow

```mermaid
sequenceDiagram
    participant App as Client Application
    participant Auth as Auth Server
    participant DB as PostgreSQL

    App->>Auth: POST /o/tokeninfo grant_type=refresh_token
    Auth->>DB: Find refresh-token hash
    Auth->>DB: Create replacement token and mark old token consumed
    Auth-->>App: New access_token + new refresh_token

    Note over Auth,DB: Reuse of an already consumed token revokes that application session.
```

## Project structure

```text
oidc-auth/
├── cert/                  # Generated RSA private/public key files
├── drizzle/               # Database migrations and metadata
├── public/
│   ├── admin.html         # Register client applications
│   ├── authenticate.html  # Sign-in page
│   └── signup.html        # Sign-up page
├── src/
│   ├── index.ts           # Express routes and authentication logic
│   ├── db/
│   │   ├── index.ts       # Drizzle/PostgreSQL connection
│   │   └── schema.ts      # Database tables
│   └── utils/
│       ├── cert.ts        # Loads RSA key files
│       └── user-token.ts  # JWT claim shape
├── docker-compose.yml     # Local PostgreSQL 17 database
├── drizzle.config.js      # Drizzle configuration
├── key-gen.sh             # RSA key generator
└── package.json
```

## Database model

```mermaid
erDiagram
    USERS ||--o{ AUTHORIZATION_CODES : creates
    USERS ||--o{ REFRESH_TOKENS : owns
    APPLICATIONS ||--o{ AUTHORIZATION_CODES : receives
    APPLICATIONS ||--o{ REFRESH_TOKENS : issues

    USERS {
        uuid id PK
        varchar first_name
        varchar last_name
        text profile_image_url
        varchar email
        boolean email_verified
        varchar password
        text salt
        timestamp created_at
        timestamp updated_at
    }

    APPLICATIONS {
        uuid id PK
        varchar name
        varchar url
        varchar redirect_uri
        varchar secret
        timestamp created_at
    }

    AUTHORIZATION_CODES {
        uuid id PK
        varchar code
        text code_challenge
        varchar code_challenge_method
        uuid user_id FK
        uuid application_id FK
        timestamp expires_at
    }

    REFRESH_TOKENS {
        uuid id PK
        text token_hash
        uuid user_id FK
        uuid application_id FK
        timestamp expires_at
        timestamp consumed_at
        uuid replaced_by_token_id
        timestamp revoked_at
    }
```

## Prerequisites

- [Node.js](https://nodejs.org/) 20 or later
- pnpm
- Docker and Docker Compose
- OpenSSL
- Git Bash or another shell that can run `key-gen.sh`

Install pnpm if it is not already available:

```bash
npm install -g pnpm
```

## Quick start

### 1. Install dependencies

```bash
pnpm install
```

### 2. Start PostgreSQL

```bash
docker compose up -d
```

Docker creates a database with these credentials:

| Setting  | Value |
|---|---|
| Host | `localhost` |
| Port | `5432` |
| Database | `oidc_auth` |
| Username | `admin` |
| Password | `admin` |

### 3. Configure the environment

Create `.env` in the project root:

```env
DATABASE_URL=postgresql://admin:admin@localhost:5432/oidc_auth
PORT=8000
```

`PORT` is optional and defaults to `8000`.

### 4. Generate signing keys

```bash
sh key-gen.sh
```

This creates:

```text
cert/private-key.pem
cert/public-key.pub
```

Keep `private-key.pem` secret and never commit it to source control.

### 5. Run migrations

```bash
pnpm db:migrate
```

### 6. Start the server

```bash
pnpm dev
```

Open:

- Health: `http://localhost:8000/health`
- Admin: `http://localhost:8000/admin`
- Sign-in: `http://localhost:8000/o/authenticate`
- Sign-up: `http://localhost:8000/signup.html`
- Discovery: `http://localhost:8000/.well-known/openid-configuration`

## Register a client application

Open `http://localhost:8000/admin` and enter:

| Field | Example |
|---|---|
| Application Display Name | `My App` |
| Application URL | `http://localhost:3000` |
| Redirect URI | `http://localhost:3000/callback` |

The response contains:

```json
{
  "client_id": "a-generated-uuid",
  "client_secret": "a-generated-secret"
}
```

You can also register an application with the API:

```bash
curl -X POST http://localhost:8000/admin/application \
  -H "Content-Type: application/json" \
  -d '{
    "name": "My App",
    "url": "http://localhost:3000",
    "redirectUri": "http://localhost:3000/callback"
  }'
```

The generated client secret is a 32-byte random value encoded as 64 hexadecimal characters.

## API reference

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/` | Basic server response |
| `GET` | `/health` | Health check |
| `GET` | `/admin` | Application registration page |
| `POST` | `/admin/application` | Create a client application |
| `GET` | `/o/application-info?client_id=...` | Get an application's public name and URL |
| `GET` | `/.well-known/openid-configuration` | OIDC discovery document |
| `GET` | `/.well-known/jwks.json` | Public RS256 signing key |
| `GET` | `/o/authenticate` | Sign-in page |
| `POST` | `/o/authenticate/sign-in` | Authenticate a user |
| `GET` | `/o/signup` | Sign-up page route |
| `POST` | `/o/authenticate/sign-up` | Create a user |
| `POST` | `/o/tokeninfo` | Exchange a code or refresh a token |
| `GET` | `/o/userinfo` | Return user claims using a Bearer token |

## Example: authorization code exchange

First, open the authorization endpoint:

```text
http://localhost:8000/o/authenticate?client_id=YOUR_CLIENT_ID&redirect_uri=http%3A%2F%2Flocalhost%3A3000%2Fcallback&state=example-state
```

After sign-in, the server redirects to the application's redirect URI:

```text
http://localhost:3000/callback?code=AUTHORIZATION_CODE&state=example-state
```

Exchange the code:

```bash
curl -X POST http://localhost:8000/o/tokeninfo \
  -H "Content-Type: application/json" \
  -d '{
    "code": "AUTHORIZATION_CODE",
    "client_secret": "YOUR_CLIENT_SECRET",
    "grant_type": "authorization_code"
  }'
```

Response:

```json
{
  "access_token": "eyJ...",
  "refresh_token": "random-refresh-token",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

Access the user profile:

```bash
curl http://localhost:8000/o/userinfo \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

## PKCE example

Create a verifier and derive the S256 challenge:

```bash
node -e "const c=require('crypto').randomBytes(32).toString('base64url'); console.log('verifier:',c); console.log('challenge:',require('crypto').createHash('sha256').update(c).digest('base64url'))"
```

When starting authorization, send both values:

```text
code_challenge=CHALLENGE
code_challenge_method=S256
```

When exchanging the code, send the original verifier:

```bash
curl -X POST http://localhost:8000/o/tokeninfo \
  -H "Content-Type: application/json" \
  -d '{
    "code": "AUTHORIZATION_CODE",
    "client_secret": "YOUR_CLIENT_SECRET",
    "code_verifier": "ORIGINAL_VERIFIER",
    "grant_type": "authorization_code"
  }'
```

The server supports `S256` and `plain` challenge methods. `S256` is preferred.

## Refresh an access token

```bash
curl -X POST http://localhost:8000/o/tokeninfo \
  -H "Content-Type: application/json" \
  -d '{
    "grant_type": "refresh_token",
    "refresh_token": "YOUR_REFRESH_TOKEN",
    "client_secret": "YOUR_CLIENT_SECRET"
  }'
```

Refresh tokens expire after 30 days and are stored as SHA-256 hashes. The server rotates refresh tokens: using a refresh token creates a replacement and marks the original as consumed.

If an already-consumed token is reused, the server revokes refresh tokens for that user/application pair.

## Important implementation details

### Password storage

```ts
const salt = crypto.randomBytes(16).toString("hex");
const hash = crypto
  .createHash("sha256")
  .update(password + salt)
  .digest("hex");
```

Passwords are salted and hashed, but this example uses SHA-256 instead of a password-specific function such as Argon2 or bcrypt. Use a dedicated password KDF for real systems.

### Access tokens

Access tokens are signed with the RSA private key using `RS256`:

```ts
const accessToken = JWT.sign(claims, PRIVATE_KEY, {
  algorithm: "RS256",
});
```

Typical claims include:

- `iss`: issuer URL
- `sub`: user ID
- `email`
- `email_verified`
- `given_name`
- `family_name`
- `name`
- `picture`
- `exp`: expiration time

Access tokens expire after one hour. Verification uses the public key:

```ts
const claims = JWT.verify(token, PUBLIC_KEY, {
  algorithms: ["RS256"],
});
```

### JWKS

The public key is exposed at:

```text
http://localhost:8000/.well-known/jwks.json
```

Third-party clients can use this endpoint to verify access-token signatures.

## Available database commands

| Command | Purpose |
|---|---|
| `pnpm db:migrate` | Apply migrations |
| `pnpm db:generate` | Generate migrations from schema changes |
| `pnpm db:studio` | Open Drizzle Studio |
| `pnpm dev` | Compile and run the development server |

Stop the database container:

```bash
docker compose down
```

Remove the database volume as well:

```bash
docker compose down -v
```

## Troubleshooting

### Database connection fails

Check that Docker is running and PostgreSQL is healthy:

```bash
docker compose ps
```

Restart the database:

```bash
docker compose down
docker compose up -d
```

Confirm `.env` contains a valid `DATABASE_URL`.

### Key files are missing

Generate the RSA pair again:

```bash
sh key-gen.sh
```

The server must be restarted after replacing key files.

### Migrations fail

Make sure PostgreSQL is running and that `DATABASE_URL` points to `oidc_auth`, then run:

```bash
pnpm db:migrate
```

### Port 8000 is already in use

Set another port in `.env`:

```env
PORT=8080
```

Restart the server.

## Current implementation limitations

Before using this project outside a classroom or local demo, address:

- Add HTTPS and environment-specific issuer URLs
- Validate `redirect_uri` against the registered redirect URI
- Strengthen password hashing
- Add rate limits and login abuse protection
- Add CSRF protection where needed
- Require shorter, purpose-specific token lifetimes
- Add session/user consent and scopes
- Prevent refresh-token and authorization-code replay
- Store and manage secrets securely
- Add an authentication mechanism for `/admin`
- Add tests for all token and database flows
