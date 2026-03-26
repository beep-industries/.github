# Beep

![banner](../images/banner.png)

**Open-source communication platform** — real-time messaging, voice channels, role-based permissions, and server communities. Built as a distributed microservices architecture.

## Tech Stack

**Backend:** Rust (Axum, Tokio) &bull; Elixir (Phoenix) &bull; PostgreSQL &bull; MongoDB &bull; RabbitMQ &bull; Redis &bull; SpiceDB &bull; Keycloak

**Frontend:** React 19 &bull; TypeScript &bull; Tailwind CSS &bull; TanStack Router/Query &bull; WebRTC

## Services

| Service | Stack | What it does |
|---------|-------|--------------|
| [**communities**](https://github.com/beep-industries/communities) | Rust / Axum | Servers, channels, roles, invitations |
| [**message**](https://github.com/beep-industries/message) | Rust / Axum | Message persistence (MongoDB) |
| [**real-time**](https://github.com/beep-industries/real-time) | Elixir / Phoenix | WebSocket signaling, presence, event fan-out |
| [**user**](https://github.com/beep-industries/user) | Rust / Axum | Authentication, profiles (Keycloak) |
| [**authz**](https://github.com/beep-industries/authz) | Rust | Permission engine (SpiceDB) |
| [**content**](https://github.com/beep-industries/content) | Rust / Axum | File storage via signed URLs (S3) |
| [**media-server**](https://github.com/beep-industries/media-server) | Rust | WebRTC SFU for voice/video |
| [**notification**](https://github.com/beep-industries/notification) | Rust / Axum | Mentions and notifications |
| [**client**](https://github.com/beep-industries/client) | React / Vite | Frontend SPA |
| [**admin**](https://github.com/beep-industries/admin) | React / Vite | Admin dashboard |
| [**website**](https://github.com/beep-industries/website) | Next.js | Landing page |

## Quick Start

The [`central`](https://github.com/beep-industries/central) repo contains a full-stack `docker-compose.yaml` to spin up every service and its infrastructure locally:

```bash
git clone --recurse-submodules git@github.com:beep-industries/central.git
cd central
cp .env.example .env
docker compose --profile all up -d --build
```

## Contributing

See [CONTRIBUTING.md](https://github.com/beep-industries/.github/blob/main/CONTRIBUTING.md) for commit conventions, branch naming, and PR guidelines.

## License

Apache 2.0
