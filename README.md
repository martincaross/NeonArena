# Multiplayer Arena

**Real-time browser multiplayer game built on an authoritative Node.js WebSocket server with zero-bundler client rendering.**

---

## Overview

A lightweight, fast-paced multiplayer arena game playable directly in desktop and mobile browsers. Players connect over WebSockets into a shared real-time simulation supporting multiple game modes and smooth controls tuned for both keyboard and iPhone touch viewports.

---

## Game Modes & Features

- **Tag (Pilla-pilla):** Real-time pursuit mechanics with responsive movement and authoritative collision detection.
- **Tron Trails:** High-speed light-cycle trail elimination mode running at 1.5x arena speed.
- **Co-op Survival:** Cooperative arena mode with 2-second teammate rescue mechanics and dynamic portals.
- **Mobile-Ready Client:** Adjusted visual scaling and touch-friendly interface optimized for iPhone screens.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| Server | Node.js (ESM), Express 4, `ws` WebSocket Server |
| Client | Vanilla JavaScript, HTML5, CSS3 |
| Protocol | Real-time JSON state sync over WebSockets |

---

## Architecture & Engineering Trade-offs

- **Authoritative Server Simulation (`server/server.js`):** All physics, collision checks, portals, and game state live on the Node.js server rather than inside each browser. This prevents client-side state tampering and keeps arena physics deterministic across desktop and mobile devices with differing frame rates.
- **Raw `ws` WebSockets vs Higher-Level Frameworks:** Using the minimal `ws` package avoids abstraction overhead and keeps the server dependency footprint down to just two packages (`express` and `ws`).
- **Zero-Bundler Static Client with `no-store` Caching:** Serving `client/` directly from Express with `Cache-Control: no-store` during rapid prototyping removes build-step friction and ensures instant updates across phones connected on the same local network.

---

## Project Structure

```text
multiplayer/
├── client/
│   ├── index.html
│   ├── main.js
│   └── style.css
├── server/
│   ├── package.json
│   └── server.js
└── package.json
```

---

## Local Setup

```bash
git clone https://github.com/martincaross/multiplayer.git
cd multiplayer
npm run install
npm start
```

The server listens on `http://0.0.0.0:3000` by default (override with `PORT`). Connect multiple browser tabs or phones on the same Wi-Fi network using your machine's local IP.
