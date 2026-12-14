# client-airifica

<p align="center">
  <img src="docs/media/client-airifica-banner.svg" alt="client-airifica — Airifica web runtime bridge" width="960"/>
</p>

<p align="center">
  <strong>Authenticated runtime bridge for the Airifica web product.</strong><br/>
  Wallet-auth sessions · Pacifica execution · Jupiter spot handoff · Telegram linking · Admin telemetry
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-23.x-43853D?logo=node.js" alt="Node.js"/>
  <img src="https://img.shields.io/badge/TypeScript-5.6-3178C6?logo=typescript" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Runtime-ElizaOS-111827" alt="ElizaOS"/>
  <img src="https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite" alt="SQLite"/>
  <img src="https://img.shields.io/badge/Pacifica-Perps-0F172A" alt="Pacifica"/>
  <img src="https://img.shields.io/badge/Jupiter-Spot-16A34A" alt="Jupiter"/>
  <img src="https://img.shields.io/badge/Telegram-Linked-229ED9?logo=telegram" alt="Telegram"/>
</p>

## Overview

`client-airifica` runs inside ElizaOS and manages wallet sessions, conversations, market data and trade proposals for [Airifica Web](https://github.com/0xfunboy/airifica-web). The web app renders the 3D avatar and handles voice interaction. The [Telegram client](https://github.com/0xfunboy/client-telegram-airifica) presents linked accounts, positions and alerts in chat.

## From wallet to conversation

1. The browser requests a challenge and sends the signed response to `POST /api/auth/verify`.
2. The [server](src/server.ts) verifies the signature and lets the browser create or resume a conversation through `POST /api/airi3/session`.
3. The client sends the wallet address and `conversationId` with each message. It uses the same pair to load the corresponding history.

The backend also handles the following operations.

- live market context and venue resolution
- Pacifica onboarding, overview, order execution, and close flows
- Jupiter-linked spot tracking and lifecycle notifications
- Telegram linking, internal bot APIs, alert delivery, and runtime analytics
- admin overview and runtime telemetry endpoints

## Compatibility

The existing `airi3` namespace keeps deployed clients compatible.

- product routes use `/api/airi3/*` and wallet authentication uses `/api/auth/*`
- env compatibility still accepts `AIRI3_*`
- the Eliza client id remains `airi3`

## Features

| Area | What it does |
|---|---|
| Wallet auth | Challenge / verify flow for Solana wallets, signed session tokens, wallet-scoped access |
| Conversation runtime | Routes web and Telegram messages into the active Eliza runtime with per-wallet state injection |
| Market context | Pacifica universe lookup plus fallback market discovery for non-Pacifica assets |
| Pacifica execution | Builder approval, agent wallet binding, overview, open positions, market open/close |
| Spot lifecycle | Tracks onchain spot holdings and Jupiter-originated execution state per wallet |
| Telegram product flow | Link codes, deep links, alerts, action menus, positions, history, and proposal handoff |
| Admin telemetry | Runtime health, env/config visibility, request analytics, user counts, and control-panel data |
| Persistence | Uses the same SQLite runtime database as ElizaOS with Airifica-specific tables |

## Architecture

```text
Browser / Telegram
       │
       ▼
client-airifica
  ├── Auth boundary
  │    ├── /api/auth/challenge
  │    └── /api/auth/verify
  ├── Conversation API
  │    ├── /api/airi3/session
  │    ├── /api/airi3/message
  │    └── /api/airi3/history
  ├── Market / execution API
  │    ├── /api/airi3/market-context
  │    ├── /api/airi3/market-universe
  │    ├── /api/airi3/proposals/*
  │    └── /api/airi3/pacifica/*
  ├── Telegram internal surface
  │    ├── link / notify / status
  │    ├── positions / history / analytics
  │    └── runtime heartbeat
  ├── Admin surface
  │    └── /api/airi3/admin/*
  └── SQLite state store
       ├── wallet bindings
       ├── trade ledger
       ├── onchain spot snapshots
       ├── telegram links
       └── runtime analytics
```

## Project Structure

```text
client-airifica/
├── src/
│   ├── airificaClient.ts
│   ├── auth.ts
│   ├── index.ts
│   ├── market-context.ts
│   ├── messageManager.ts
│   ├── pacifica.ts
│   ├── server.ts
│   ├── state.ts
│   └── types.ts
├── docs/
│   ├── architecture.md
│   ├── configuration.md
│   ├── elizaos-integration.md
│   ├── operations.md
│   ├── pacifica.md
│   └── media/
├── .env.example
├── package.json
├── tsconfig.json
└── tsup.config.ts
```

## Requirements

- Node.js `23.x`
- `pnpm`
- an ElizaOS runtime using `@elizaos/core`
- SQLite available through the host runtime
- Pacifica builder access for perp execution
- a Solana RPC endpoint for onchain portfolio sync

## Quick Start

```bash
git clone git@github.com:0xfunboy/client-airifica.git
cd client-airifica
pnpm install
cp .env.example .env
pnpm build
```

This repository is the package only. It is typically consumed from an ElizaOS runtime, not launched as a standalone app shell.

## Core Runtime Surface

These routes are registered in [src/server.ts](src/server.ts).

- `GET /api/airi3/health`
- `POST /api/auth/challenge`
- `POST /api/auth/verify`
- `POST /api/airi3/session`
- `POST /api/airi3/message`
- `GET /api/airi3/history`
- `GET /api/airi3/market-context`
- `GET /api/airi3/market-universe`
- `POST /api/airi3/proposals/:id/approve`
- `GET /api/airi3/pacifica/overview`
- `POST /api/airi3/pacifica/positions/close`
- `GET /api/airi3/admin/overview`
- `POST /api/airi3/telegram/link/request`
- `GET /api/airi3/telegram/link/status`

## Security Model

- wallet context is injected per wallet instance, never globally
- Telegram context is injected only for the linked wallet of that chat
- agent wallet keys remain encrypted at rest
- admin access is gated by wallet allowlist and signed session auth
- production startup refuses permissive CORS unless explicitly configured

## Documentation

| Document | Description |
|---|---|
| [Configuration](docs/configuration.md) | Full env reference, compatibility notes, production baselines |
| [Architecture](docs/architecture.md) | Runtime layout, data boundaries, request flows, persistence model |
| [Pacifica & Spot Execution](docs/pacifica.md) | Pacifica onboarding, Jupiter-linked spot tracking, ledger behavior |
| [ElizaOS Integration](docs/elizaos-integration.md) | How to wire the package into an ElizaOS workspace |
| [Operations](docs/operations.md) | Build, restart, troubleshooting, and deployment notes |

## License

Existing MIT permissions are preserved. See [LICENSING.md](LICENSING.md) for the terms applying to eligible original material.
