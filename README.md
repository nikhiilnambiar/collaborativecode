# DevRoom (Phase 2) — Real-Time Collaborative Coding & Execution Platform

**DevRoom** is a full-stack, real-time collaborative coding and remote code execution platform built for technical interviews and pair programming. Multiple users can join a shared room, edit code simultaneously without conflicts, and execute Python, JavaScript, C, and C++ code in a sandboxed Docker environment.

- **Live Frontend (Vercel):** `https://collaborativecodes.vercel.app`
- **Live Backend (Render):** `https://collaborativecode-58h1.onrender.com`
- **Execution Tunnel (Ngrok Static Domain):** `https://cussed-outage-unmoved.ngrok-free.dev`

---

## 1. System Architecture

DevRoom uses a **hybrid cloud-to-local architecture** to bypass free-tier cloud container limits and public API whitelists:

```text
+-----------------------+         WebSockets (Socket.IO)         +------------------------+
|   React + Monaco UI   | <====================================> |   Node.js + Express    |
|  (Hosted on Vercel)   |          HTTP POST /execute            |   (Hosted on Render)   |
+-----------------------+                                        +-----------+------------+
                                                                             |
                                                            HTTPS + ngrok-skip-browser-warning
                                                                             |
                                                                             v
                                                                 +------------------------+
                                                                 |  Ngrok Static Tunnel   |
                                                                 |  (Public HTTPS Bridge) |
                                                                 +-----------+------------+
                                                                             |
                                                                      localhost:2000
                                                                             |
                                                                             v
                                                                 +------------------------+
                                                                 |  Docker (piston_api)   |
                                                                 |  Isolated Code Sandbox |
                                                                 +------------------------+
```

---

## 2. Terminologies & Why Each Technology Was Used

| Technology / Concept | What It Is | Why It Was Used in DevRoom |
| :--- | :--- | :--- |
| **React + Vite** | Component-based frontend library bundled with Vite. | Fast HMR (Hot Module Replacement) during development and lightweight production builds (`dist/`) for Vercel. |
| **Monaco Editor** | The browser-based code editor powering VS Code. | Provides syntax highlighting, line numbers, auto-indentation, and multi-language support out of the box. |
| **Node.js & Express** | JavaScript runtime and minimalist web server framework. | Handles HTTP REST routes (`/execute`) and hosts the WebSocket server on a single event-driven port. |
| **Socket.IO** | Bidirectional, event-driven WebSocket library. | Enables low-latency, real-time communication between clients and rooms with automatic reconnection and fallback support. |
| **CRDTs (Yjs)** | Conflict-free Replicated Data Types. | Ensures that when two users type on the exact same line at the exact same millisecond, their edits merge mathematically without overwriting each other. |
| **CORS** | Cross-Origin Resource Sharing. | Required because the frontend (`vercel.app`) and backend (`onrender.com`) live on different domains; Express and Socket.IO must explicitly allow cross-origin requests. |
| **Docker (`piston_api`)** | Containerized code execution engine (Piston). | Safely compiles and runs untrusted user code (Python, JS, C, C++) in isolated sandboxes so malicious code cannot harm the host machine. |
| **Ngrok Tunnel** | Reverse proxy that exposes a local port to the public internet. | The public Piston API (`emkc.org`) became whitelist-only in Feb 2026. Ngrok bridges the cloud Render backend directly to the local Docker container on `localhost:2000`. |
| **Static Dev Domain** | A permanent, unchanging Ngrok URL tied to an account. | Prevents having to edit `server.js` and redeploy to Render every time the laptop or Ngrok restarts. |

---

## 3. Socket.IO Architecture (Listeners & Events)

DevRoom uses **Socket.IO Rooms** to isolate sessions so edits in `Room A` never leak into `Room B`.

### Server-Side Listeners (`server.js` & `roomHandler.js`)
1. **`connection` (Built-in):** Fires every time a new browser tab opens DevRoom. Assigns a unique `socket.id` and attaches the room handlers.
2. **`join-room` (Custom):** Triggered when a user enters a room ID. Calls `socket.join(roomId)` to subscribe that user to the room's private broadcast channel and notifies other peers.
3. **`code-change` / `sync-update` (Custom):** Receives real-time editor deltas/updates from one client and broadcasts them to everyone else in the same room via `socket.to(roomId).emit(...)` (excluding the sender to prevent infinite echo loops).
4. **`language-change` (Custom, if enabled):** Syncs the selected programming language (Python 3, JavaScript, C, C++) across all connected peers in the room.
5. **`disconnect` (Built-in):** Fires automatically when a user closes the tab or loses internet, logging the departure and cleaning up room presence.

### Client-Side Listeners (`Editor.jsx`)
1. **`connect`:** Confirms the WebSocket handshake with the Render backend succeeded.
2. **`code-change` / `sync-update`:** Listens for incoming edits from peers and applies them directly to the Monaco Editor instance.
3. **`user-joined` / `user-left`:** Updates room awareness/logs when a collaborator enters or leaves.

---

## 4. Part-by-Part Code Breakdown

### A. Backend Server (`server/src/server.js`)
Sets up the Express HTTP server, attaches Socket.IO with CORS enabled, and proxies `/execute` requests to the local Docker container via the static Ngrok tunnel.

```javascript
import express from 'express';
import http from 'http';
import { Server } from 'socket.io';
import cors from 'cors';
import registerRoomHandlers from './sockets/roomHandler.js';

const app = express();
app.use(cors());
app.use(express.json());

const server = http.createServer(app);

// Attach Socket.IO with open CORS for Vercel frontend
const io = new Server(server, {
  cors: {
    origin: "*",
    methods: ["GET", "POST"]
  }
});

// Handle real-time WebSocket connections
io.on('connection', (socket) => {
  console.log(`User connected: ${socket.id}`);
  registerRoomHandlers(io, socket);

  socket.on('disconnect', () => {
    console.log(`User disconnected: ${socket.id}`);
  });
});

// Remote Code Execution Route (Render -> Ngrok -> Local Docker Piston)
app.post('/execute', async (req, res) => {
  const { source_code, language, version } = req.body;

  try {
    const response = await fetch('[https://cussed-outage-unmoved.ngrok-free.dev/api/v2/execute](https://cussed-outage-unmoved.ngrok-free.dev/api/v2/execute)', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'ngrok-skip-browser-warning': 'true' // Prevents Ngrok HTML interstitial page
      },
      body: JSON.stringify({
        language: language,
        version: version || "*",
        files: [{ content: source_code }]
      })
    });

    const data = await response.json();

    if (data.message) {
      return res.json({ stderr: `Sandbox Error: ${data.message}` });
    }

    res.json({
      stdout: data.run?.output,
      stderr: data.run?.stderr,
      compile_output: data.compile?.stderr,
      status: data.run?.code === 0 ? "Accepted" : "Error"
    });
  } catch (error) {
    console.error("Execution error:", error);
    res.status(500).json({ error: "Failed to connect to the execution engine" });
  }
});

const PORT = process.env.PORT || 5000;
server.listen(PORT, () => {
  console.log(`Server is running on port ${PORT}`);
});
```

### B. Frontend Code Execution Trigger (`client/src/components/Editor.jsx`)
Sends the current Monaco Editor code and selected language to the Render backend and displays the formatted output.

```javascript
const runCode = async () => {
  const response = await fetch('[https://collaborativecode-58h1.onrender.com/execute](https://collaborativecode-58h1.onrender.com/execute)', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      source_code: currentCode,
      language: selectedLanguage,
      version: "*"
    })
  });

  const result = await response.json();
  // Displays result.stdout, result.stderr, or result.compile_output in the terminal panel
};
```

---

## 5. End-to-End Execution Order

### Real-Time Collaboration Flow
1. User opens `https://collaborativecodes.vercel.app` and enters a Room ID.
2. React initializes the Monaco Editor and establishes a WebSocket connection to Render (`https://collaborativecode-58h1.onrender.com`).
3. Client emits `join-room`; the server adds the `socket.id` to that isolated Socket.IO room.
4. When User A types, the change is emitted to the server and broadcast to User B in the same room via `socket.to(roomId).emit(...)`, syncing instantly without conflicts.

### Code Execution Flow
1. User clicks **▶ Run Code** in the browser.
2. Frontend sends an HTTP `POST` request with `{ source_code, language, version }` to Render (`/execute`).
3. Render forwards the payload over HTTPS to the static Ngrok URL (`https://cussed-outage-unmoved.ngrok-free.dev/api/v2/execute`) with the `ngrok-skip-browser-warning: true` header.
4. Ngrok tunnels the request securely down to `http://localhost:2000` on the host machine.
5. The local `piston_api` Docker container compiles/executes the code in an isolated sandbox and returns `stdout`/`stderr`.
6. The JSON response travels back through Ngrok ➔ Render ➔ React UI, rendering the output in the console panel.

---

## 6. Cloud Deployment Settings

Both Vercel and Render have **Auto-Deploy** enabled on the `main` branch. Any `git push origin main` automatically rebuilds and updates the live site.

| Platform | Service | Key Configuration |
| :--- | :--- | :--- |
| **Vercel** | Frontend (`client`) | **Root Directory:** `client`<br>**Framework Preset:** `Vite`<br>**Build Command:** `npm run build`<br>**Output Directory:** `dist` |
| **Render** | Backend (`server`) | **Root Directory:** `server`<br>**Build Command:** `npm install`<br>**Start Command:** `node src/server.js`<br>**Note:** Free tier sleeps after 15 mins of inactivity (~30–50s cold start). |

---

## 7. Daily Startup & Restart Guide (Docker + Ngrok)

The frontend and real-time editor stay online 24/7. Whenever you restart your laptop and want the **Run Code** engine active, run these two steps (no code changes or Git pushes needed):

### Step 1: Start the Local Piston Sandbox
Open **Docker Desktop** and start the `piston_api` container (or run in PowerShell):
```powershell
docker start piston_api
```

### Step 2: Start the Static Ngrok Tunnel
Open PowerShell and run this exact command to bind your permanent domain to port `2000`:
```powershell
ngrok http --url=cussed-outage-unmoved.ngrok-free.dev 2000
```

> **Verification:** Confirm the terminal displays `Session Status: online` and `https://cussed-outage-unmoved.ngrok-free.dev -> http://localhost:2000`. Keep this window open while demoing; press `Ctrl + C` and stop Docker when finished to save RAM.
