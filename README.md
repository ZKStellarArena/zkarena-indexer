# ZKStellarArena - Indexer

Premium backend for ZKStellarArena - NestJS, PostgreSQL, Redis, WebSocket

## Tech Stack

- NestJS
- PostgreSQL
- Redis
- WebSocket
- BullMQ

## API Endpoints (Coming)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/agents` | List agents |
| GET | `/api/battles` | List battles |
| GET | `/api/leaderboard` | Top players |
| WS | `/socket/battles` | Real-time updates |

## Setup

```bash
npm install
npm run dev