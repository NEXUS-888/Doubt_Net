# DoubtNet

**Real-time classroom doubt resolution where students ask anonymously and teachers resolve duplicates once.**

![Python](https://img.shields.io/badge/python-3.10%2B-3776ab)
![WebSockets](https://img.shields.io/badge/realtime-asyncio%20%2B%20WebSockets-0f766e)
![Clustering](https://img.shields.io/badge/NLP-TF--IDF%20%2B%20Cosine%20Similarity-b45309)
![CI](https://github.com/NEXUS-888/Doubt_Net/actions/workflows/ci.yml/badge.svg)

DoubtNet runs as a single Python daemon serving a static browser client over HTTP and live classroom updates over WebSockets. Teachers create isolated 6-character room codes, schedule weekly doubt windows, moderate submissions, and auto-cluster similar questions with TF-IDF and cosine similarity so repeated doubts are answered once.

![DoubtNet chalkboard landing screen](docs/images/landing-desktop.png)

## Screenshots

| Student view (anonymous submission + countdown window) | Teacher view (schedule, live stats & PDF report export) |
|---|---|
| ![Student doubt submission board](docs/images/student-dashboard.png) | ![Teacher schedule and session controls](docs/images/teacher-schedule.png) |

## What it does

- **Anonymous student participation** with draft autosave, urgency tags, and weekly doubt windows.
- **Multi-tenant room isolation** via unique 6-character room codes (`data/rooms/<ROOM_CODE>/`), keeping doubts, schedules, and leaderboards scoped to each class.
- **Duplicate question clustering** using `scikit-learn` TF-IDF vectorization and cosine similarity, plus manual merge/split controls backed by a capped 10-level undo stack.
- **Moderation & overrides** with built-in profanity filtering, teacher approval queue, and a one-click "Allow All Doubts" toggle.
- **Gamified points** rewarding active participation and resolved doubts.
- **Safe concurrent persistence** using atomic temp-file writes (`os.replace`), reentrant locks (`threading.RLock`), and `asyncio.to_thread` offloading so disk I/O does not block the WebSocket loop.
- **Authentication & RBAC** using BCrypt password hashing and role-scoped room access.

## Architecture

```mermaid
flowchart LR
    S[Student Browser<br/>HTTP + WS] <--> WS[Async WebSocket Server<br/>server/chat_server.py · :8765]
    T[Teacher Browser<br/>HTTP + WS] <--> WS
    S & T --> HTTP[Static HTTP Server<br/>server/server.py · :8080]
    WS --> CM[ConnectionManager<br/>per-room broadcast]
    WS --> MOD[Moderation & Protocol<br/>protocol.py · moderation.py]
    WS --> CL[TF-IDF Clustering<br/>cluster.py]
    WS --> IO[Atomic JSON Store<br/>data/rooms/&lt;CODE&gt;/]
```

See [architecture.md](architecture.md) for the full design and WebSocket message reference.

## Quick start

```bash
git clone https://github.com/NEXUS-888/Doubt_Net.git
cd Doubt_Net/server
pip install -r requirements.txt
python server.py
```

`server.py` launches both servers in one process:

- **Web client:** `http://localhost:8080` (or `http://<SERVER_IP>:8080` on the classroom LAN)
- **WebSocket gateway:** `ws://localhost:8765`

## Key WebSocket messages

| Direction | `type` | Purpose |
|---|---|---|
| Client → Server | `register` / `login` | Authenticate user and attach to a 6-character `room_code` |
| Client → Server | `submit_doubt` / `autosave_draft` | Post an anonymous doubt or save work in progress |
| Client → Server | `update_doubt_status` | Moderate or resolve a doubt |
| Client → Server | `toggle_allow_all_doubts` | Override the scheduled window during live Q&A |
| Client → Server | `resolve_cluster` | Mark an entire clustered group answered at once |
| Server → Client | `auth_ok` / `state` / `presence` | Sync auth state, room feed, and live online count |

## Tests

Seven test modules under `server/` cover authentication, connectivity, profanity filtering, RBAC, room isolation, schedule validation, and input validation:

```bash
cd server
python -m pytest test_*.py
```

## Project structure

```text
client/            Static SPA (HTML, CSS, vanilla JS modules)
server/            Unified HTTP + asyncio WebSocket backend, clustering, RBAC, tests
docs/images/       UI screenshots used in this README
architecture.md    Detailed module breakdown and protocol specification
.github/workflows/ CI workflow
```

## Limits

- Built for classroom/LAN deployments using per-room JSON persistence (`data/rooms/<CODE>/`) rather than a distributed SQL database.
- `scikit-learn` auto-clustering is optional at runtime; if unavailable, manual merge/split grouping still works.
