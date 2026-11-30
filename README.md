# Real-Time Collaborative Whiteboard

A web-based whiteboard where people in the same room draw together in real time.

**Live demo:** https://realtime-whiteboard-opal.vercel.app

> The backend runs on Render's free plan and sleeps when idle. The first connection may take about a minute.

## Features

- **Rooms:** join a room by name. Everyone starts in `lobby`.
- **Live sync:** drawings appear for others in the room as they are made.
- **Tools:** pencil, line, rectangle, circle, arrow and eraser.
- **Colors and sizes:** black, red, blue and green, with brush sizes from 2px to 10px.
- **Clear All:** clears the board for everyone in the room, after a confirmation.
- **Undo and redo:** affect only your own view.
- **Drawing history:** people who join later receive the room's completed strokes.
- **User count:** shows how many connections are in the room.

## Tech Stack

| Part | Technology |
|---|---|
| Frontend | React, Vite, HTML Canvas, Socket.IO Client |
| Backend | Node.js, Express, Socket.IO |
| Hosting | Vercel (frontend), Render (backend) |

## Project Structure

```
├── client/          # React frontend
│   └── src/
│       ├── App.jsx      # Whiteboard UI and drawing logic
│       └── socket.js    # Socket.IO connection
└── server/          # Backend
    └── index.js         # Rooms, drawing events and history
```

## Run Locally

You need Git, npm and a Node.js version supported by Vite 7 (20.19+ or 22.12+).

```bash
git clone https://github.com/vivekgit-20/RealTime-Collaborative-Whiteboard.git
cd RealTime-Collaborative-Whiteboard
```

Start the backend:

```bash
cd server
npm install
npm start
```

In a second terminal, from the project root, start the frontend:

```bash
cd client
npm install
npm run dev
```

Open http://localhost:5173. To try collaboration, open it in two windows and join the same room.

## Environment Variables

No variables are needed for local development with the default ports.

| Variable | Used by | Purpose | Default |
|---|---|---|---|
| `VITE_SERVER_URL` | Frontend | Backend address | `http://localhost:5000` |
| `CLIENT_URL` | Backend | Frontend address allowed by CORS | `http://localhost:5173` |
| `PORT` | Backend | Server port (Render sets this) | `5000` |

Do not add a trailing `/` to `CLIENT_URL`.

## Deployment

**Backend (Render web service)**

| Setting | Value |
|---|---|
| Root Directory | `server` |
| Build Command | `npm install` |
| Start Command | `npm start` |
| Environment variable | `CLIENT_URL` = your frontend address |

**Frontend (Vercel CLI)**

```bash
cd client
npx vercel link
npx vercel env add VITE_SERVER_URL production
npx vercel --prod
```

## Known Limitations

- Drawing history is stored in memory. It is lost when the server restarts, sleeps or redeploys.
- Undo and redo are not synced. They can also remove another user's stroke from your view.
- Drawing uses mouse events only, so finger drawing on touchscreens is not supported yet.

## Possible Improvements

- Touch and stylus support
- Synced undo and redo
- Saving boards in a database
