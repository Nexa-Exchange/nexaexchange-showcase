# NexaExchange Showcase

NexaExchange is a simulated exchange engineering project exploring exchange architecture, trading workflows, ledger design, matching, operational controls, and security.

> **Static documentation showcase only.** This repository contains documentation and diagrams. It does not host an interactive testnet, provide accounts or API access, or accept assets. The concepts below are not a claim that a public simulator service is running.

## Safety boundary

NexaExchange does not accept real cryptocurrency or fiat deposits or withdrawals, provide customer custody, or offer real-money trading. Any move beyond simulation requires a separate legal, compliance, custody, security, and operational program.

## Concepts explored by the private simulator project

- Account and session management
- Simulated BTC and USDT balances
- Double-entry ledger concepts
- Limit and market orders
- Price-time-priority matching, partial fills, and cancellations
- Trading fees and order/trade history
- Administrative controls and audit concepts

These describe project work; they are not features available from this documentation repository.

## High-level architecture

The simulator architecture is conceptually a browser UI connected to an application API, with PostgreSQL and Redis supporting simulated ledger, order, trade, session, and audit data. This overview is not a deployment diagram or public service endpoint.

See [ARCHITECTURE.md](ARCHITECTURE.md) and [VISUALS.md](VISUALS.md) for sanitized diagrams.

## Technology

The project uses React, TypeScript, Vite, Node.js, Express, PostgreSQL, Redis, Docker, and GitHub. Private infrastructure details are intentionally omitted.

## Project status

The private simulator source and its staging, backup, recovery, and operational-readiness work are maintained separately. This repository does not contain that application source, attest a deployment, or represent that readiness gates have passed.

## Security

Never publish environment files, credentials, keys, tokens, database connection strings, private infrastructure identifiers, internal incident material, customer data, or private backend source here. See [SECURITY.md](SECURITY.md) for current reporting guidance.

## Public scope

This repository is limited to static simulator documentation and diagrams. Screenshots, sponsorship promotion, profile promotion, and an interactive testnet are outside the current scope.

## Repository guides

- [Architecture](ARCHITECTURE.md)
- [Public roadmap](ROADMAP.md)
- [Security policy](SECURITY.md)
- [Contributing](CONTRIBUTING.md)
- [Simulator disclaimer](DISCLAIMER.md)
- [Public release checklist](PUBLIC_RELEASE_CHECKLIST.md)
- [Public media register](MEDIA.md)
- [Sanitized public visuals](VISUALS.md)

The private operational/source code remains separate and is not published here.

---

NexaExchange · simulated exchange engineering project
