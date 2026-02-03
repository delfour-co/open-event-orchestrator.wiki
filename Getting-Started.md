# Getting Started

This guide will help you set up Open Event Orchestrator for local development.

## Prerequisites

- **Node.js** 20 or higher
- **pnpm** 9 or higher
- **Docker** and **Docker Compose**

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/delfour-co/open-event-orchestrator.git
cd open-event-orchestrator
```

### 2. Start PocketBase

```bash
docker-compose up -d
```

This starts PocketBase on `http://localhost:8090`. The admin UI is available at `http://localhost:8090/_`.

### 3. Install dependencies

```bash
pnpm install
```

### 4. Start the development server

```bash
pnpm dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

## First Steps

1. **Create an admin account** — Go to `http://localhost:8090/_` and create the first admin user for PocketBase
2. **Register a user** — On the app, go to `/auth/register` to create a user account
3. **Access the dashboard** — After login, you'll be redirected to `/admin`

## Available Commands

| Command | Description |
|---------|-------------|
| `pnpm dev` | Start development server |
| `pnpm build` | Build for production |
| `pnpm preview` | Preview production build |
| `pnpm test` | Run unit tests |
| `pnpm test:e2e` | Run E2E tests |
| `pnpm test:coverage` | Run tests with coverage |
| `pnpm lint` | Lint code with Biome |
| `pnpm format` | Format code with Biome |
| `pnpm check` | TypeScript type check |

## Environment Variables

Create a `.env` file based on `.env.example`:

```env
PUBLIC_POCKETBASE_URL=http://localhost:8090
```

## Production Deployment

For production, use the Docker Compose production configuration:

```bash
docker-compose -f docker-compose.prod.yml up -d
```

This builds and runs both PocketBase and the SvelteKit frontend in containers.

## Next Steps

- [Architecture](Architecture) — Understand the project structure
- [Development Guide](Development-Guide) — Learn how to contribute
