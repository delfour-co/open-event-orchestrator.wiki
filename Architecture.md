# Architecture

Open Event Orchestrator follows **Clean Architecture** principles with a feature-based module structure.

## Overview

```
┌─────────────────────────────────────────┐
│           SvelteKit (Frontend)          │
│  - Routes, Components, Stores           │
│  - Server-side rendering                │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│           PocketBase (Backend)          │
│  - SQLite database                      │
│  - REST API                             │
│  - Authentication                       │
│  - Admin UI                             │
└─────────────────────────────────────────┘
```

## Project Structure

```
src/
├── app.css                 # Global styles (Tailwind)
├── app.html                # HTML template
├── hooks.server.ts         # Server hooks (auth middleware)
├── lib/
│   ├── components/         # Shared UI components
│   │   ├── layout/         # Layout components (Sidebar, Header)
│   │   └── ui/             # Base UI components (Button, Card)
│   ├── features/           # Feature modules
│   │   ├── auth/           # Authentication
│   │   ├── cfp/            # Call for Papers
│   │   ├── planning/       # Schedule management
│   │   ├── billing/        # Ticketing
│   │   ├── crm/            # Contact management
│   │   └── core/           # Core entities (Org, Event, Edition)
│   ├── server/             # Server-only utilities
│   ├── stores/             # Svelte stores
│   └── utils.ts            # Utility functions
├── routes/                 # SvelteKit routes
│   ├── admin/              # Admin pages (protected)
│   ├── auth/               # Auth pages (login, register)
│   └── (public)/           # Public pages
└── tests/
    ├── unit/
    └── e2e/
```

## Feature Module Structure

Each feature follows Clean Architecture layers:

```
feature/
├── domain/         # Core business logic
│   ├── entity.ts   # Entity types and schemas
│   └── index.ts    # Public exports
├── usecases/       # Application logic
│   └── action.ts   # Use case implementations
├── infra/          # Infrastructure
│   └── repository.ts  # PocketBase data access
└── ui/             # Presentation
    └── Component.svelte
```

### Layers

| Layer | Purpose | Dependencies |
|-------|---------|--------------|
| **Domain** | Entities, types, validation | None (pure) |
| **Use Cases** | Business logic, orchestration | Domain |
| **Infrastructure** | Data access, external services | Domain, PocketBase |
| **UI** | Components, pages | All layers |

## Data Flow

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│   Route  │───▶│ Use Case │───▶│   Repo   │───▶│PocketBase│
└──────────┘    └──────────┘    └──────────┘    └──────────┘
     │               │
     │               ▼
     │         ┌──────────┐
     └────────▶│  Domain  │
               └──────────┘
```

1. **Route** receives user action
2. **Use Case** orchestrates business logic
3. **Repository** handles data persistence
4. **Domain** provides entities and validation

## Authentication

Authentication is handled via PocketBase and SvelteKit hooks:

```typescript
// hooks.server.ts
export const handle: Handle = async ({ event, resolve }) => {
  const pb = new PocketBase(...)
  pb.authStore.loadFromCookie(cookie)

  event.locals.pb = pb
  event.locals.user = pb.authStore.model

  // Set cookie on response
}
```

Protected routes check `locals.user` in `+layout.server.ts`:

```typescript
// routes/admin/+layout.server.ts
export const load = async ({ locals }) => {
  if (!locals.user) {
    throw redirect(303, '/auth/login')
  }
  return { user: locals.user }
}
```

## Database Schema

### Core Entities

```
Organization
├── id, name, slug
├── description, logo, website
└── createdAt, updatedAt

Event
├── id, organizationId
├── name, slug, description
└── createdAt, updatedAt

Edition
├── id, eventId
├── name, slug, year
├── startDate, endDate
├── venue, city, country
├── status (draft, published, archived)
└── createdAt, updatedAt
```

## UI Components

UI components are based on [shadcn-svelte](https://www.shadcn-svelte.com/) patterns:

- **Composable** — Small, focused components
- **Accessible** — ARIA compliant
- **Themeable** — CSS custom properties for theming
- **Unstyled core** — Tailwind for styling

Example:

```svelte
<script lang="ts">
  import { Button } from '$lib/components/ui/button'
</script>

<Button variant="primary" size="lg">
  Click me
</Button>
```
