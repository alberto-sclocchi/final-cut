# Final Cut 🎬

A multiplayer movie-picking game. Create a room, invite friends with a code, and narrow a shared pool of movies down to one through a series of rounds: **Hype**, **Ban**, **Final Cut**, and a **Head-to-Head** showdown.

## Tech stack
- **Frontend:** Svelte 5, Vite, Tailwind CSS (deployed on Vercel)
- **Backend:** Node.js, Express 5, TypeScript, MongoDB/Mongoose, JWT auth (deployed on Fly.io)
- **Movie data:** TMDB API

## Running locally

### Backend
Create `backend/.env`:
```
MONGODB_URI=your_mongodb_connection_string
TOKEN_SECRET=any_long_random_string
TMDB_TOKEN=your_tmdb_api_read_token # only needed for npm run seed
ORIGIN=http://localhost:5173
PORT=5005
```
Then:
```bash
cd backend
npm install
npm run seed
npm run dev
```

### Frontend
```bash
cd frontend
npm install
npm run dev
```

## Tests
```bash
cd backend
npx vitest
```
