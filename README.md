# CricketPulse Backend

Optional Express/MongoDB API for the CricketPulse dashboard.

## Local setup

1. Install Node.js and MongoDB Server, or use a hosted MongoDB database.
2. Install dependencies with `npm install`.
3. Copy `.env.example` to `.env` and set `MONGODB_URI`, `CLIENT_ORIGIN`, and a long random `ADMIN_API_KEY`.
4. Start the API with `npm run dev`. By default it listens on `http://localhost:4000`.
5. Check `GET /api/health` to verify API and database connectivity.

## Routes

- `GET /api/matches` — list fixtures and scorecards.
- `POST /api/matches` — add a fixture; requires the `x-admin-key` header.
- `PATCH /api/matches/:id` — update a fixture; requires the `x-admin-key` header.
- `GET /api/teams` — list team rankings.
- `GET /api/players` — list player statistics.
- `GET /api/health` — report API and database status.

The Mongoose models define `Users`, `Matches`, `Teams`, and `Players` collections. Match reads are public; write routes require the server-side admin key. Use HTTPS and a proper authenticated admin flow before exposing a production service. Never commit `.env` or include an admin secret in frontend build variables.
