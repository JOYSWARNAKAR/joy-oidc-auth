# OIDC Auth Server

A small OIDC authentication server built with Express, PostgreSQL, and Drizzle.

## Setup

Requirements: Node.js, pnpm, Docker, and Git Bash (for the key-generation script).

1. Install dependencies:

   ```sh
   pnpm install
   ```

2. Start PostgreSQL:

   ```sh
   docker compose up -d
   ```

3. Create a `.env` file:

   ```env
   DATABASE_URL=postgresql://admin:admin@localhost:5432/oidc_auth
   ```

4. Generate the RSA keys used to sign tokens:

   ```sh
   sh key-gen.sh
   ```

5. Apply database migrations and start the server:

   ```sh
   pnpm db:migrate
   pnpm dev
   ```

The server listens on port `8000` by default; set `PORT` in `.env` to change it.

## Endpoints

- `/.well-known/openid-configuration` — OIDC discovery document
- `/.well-known/jwks.json` — public signing key
- `/o/authenticate` — sign-in page
- `/o/userinfo` — authenticated user information
