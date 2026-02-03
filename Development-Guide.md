# Development Guide

This guide covers how to contribute to Open Event Orchestrator.

## Workflow

### 1. Pick an Issue

Browse [open issues](https://github.com/delfour-co/open-event-orchestrator/issues) and pick one that matches your skills:

- `type:backend` — Domain logic, PocketBase, API
- `type:frontend` — UI components, pages, forms
- `type:qa` — Tests, CI/CD, quality
- `type:docs` — Documentation

### 2. Create a Worktree

We use git worktrees to work on multiple issues in parallel:

```bash
git worktree add ../oeo-issue-{number} -b feature/issue-{number}-description main
cd ../oeo-issue-{number}
pnpm install
```

### 3. Develop

Follow the architecture guidelines:

- Write domain logic in `lib/features/{feature}/domain/`
- Implement use cases in `lib/features/{feature}/usecases/`
- Create repositories in `lib/features/{feature}/infra/`
- Build UI in `lib/features/{feature}/ui/` or `routes/`

### 4. Test

```bash
pnpm test              # Unit tests
pnpm test:coverage     # With coverage (must be >= 80%)
pnpm test:e2e          # E2E tests
```

### 5. Commit

We use [Conventional Commits](https://www.conventionalcommits.org/):

```bash
git commit -m "feat(cfp): add talk submission form"
```

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

**Scopes:** `cfp`, `planning`, `billing`, `crm`, `api`, `core`, `ui`

### 6. Push and Create PR

```bash
git push -u origin feature/issue-{number}-description
gh pr create --title "[#{number}] feat(scope): description"
```

### 7. Cleanup

After merge:

```bash
cd ..
git worktree remove oeo-issue-{number}
git branch -d feature/issue-{number}-description
```

## Code Style

### TypeScript

- Strict mode enabled
- Explicit return types on public functions
- Use `type` for data, `interface` for contracts
- Prefer `unknown` over `any`

### Naming

| Element | Convention | Example |
|---------|-----------|---------|
| Files | kebab-case | `talk-repository.ts` |
| Components | PascalCase | `TalkCard.svelte` |
| Functions | camelCase | `submitTalk()` |
| Constants | SCREAMING_SNAKE | `MAX_TITLE_LENGTH` |
| Types | PascalCase | `Talk`, `TalkStatus` |

### Exports

- Named exports only: `export const MyComponent`
- No default exports
- Barrel files (`index.ts`) for public API

## Testing

### Unit Tests

Located alongside source files: `*.test.ts`

```typescript
import { describe, expect, it } from 'vitest'
import { talkSchema } from './talk'

describe('Talk', () => {
  it('should validate a valid talk', () => {
    const result = talkSchema.safeParse({ ... })
    expect(result.success).toBe(true)
  })
})
```

### E2E Tests

Located in `tests/e2e/`:

```typescript
import { expect, test } from '@playwright/test'

test('should submit a talk', async ({ page }) => {
  await page.goto('/cfp/submit')
  await page.fill('[name="title"]', 'My Talk')
  await page.click('button[type="submit"]')
  await expect(page.getByText('Success')).toBeVisible()
})
```

## Linting

We use [Biome](https://biomejs.dev/) for linting and formatting:

```bash
pnpm lint        # Check for issues
pnpm lint:fix    # Auto-fix issues
pnpm format      # Format code
```

## Git Hooks

Pre-commit hooks are configured with Husky:

- **pre-commit** — Runs lint-staged (Biome)
- **commit-msg** — Validates commit message format

## CI/CD

GitHub Actions runs on every PR:

1. **Lint** — Biome check
2. **Type Check** — svelte-check
3. **Unit Tests** — Vitest with coverage
4. **E2E Tests** — Playwright
5. **Build** — Production build

PRs are blocked if any check fails.

## Pull Request Guidelines

### Title Format

```
[#{issue}] type(scope): description
```

Example: `[#42] feat(cfp): add speaker profile form`

### Description

Include:
- Summary of changes
- Testing performed
- Screenshots (for UI changes)

### Review

- All PRs require human review
- At least one approval required
- CI must pass
