# CFP (Call for Papers)

The CFP module handles speaker submissions for conference editions.

## Data Model

### Talk

A talk is a submission to the CFP.

```typescript
interface Talk {
  id: string
  editionId: string
  title: string           // 5-200 characters
  abstract: string        // 50-500 characters
  description?: string    // Up to 5000 characters
  categoryId?: string     // Reference to Category
  formatId?: string       // Reference to Format
  language: 'fr' | 'en'
  level?: 'beginner' | 'intermediate' | 'advanced'
  speakerIds: string[]    // 1-5 speakers
  status: TalkStatus
  submittedAt?: Date
  notes?: string          // Speaker notes for organizers
  createdAt: Date
  updatedAt: Date
}
```

### Talk Status Workflow

```
┌─────────┐    ┌───────────┐    ┌──────────────┐    ┌──────────┐    ┌───────────┐
│  draft  │───▶│ submitted │───▶│ under_review │───▶│ accepted │───▶│ confirmed │
└─────────┘    └───────────┘    └──────────────┘    └──────────┘    └───────────┘
                    │                   │                │
                    │                   │                ▼
                    │                   │          ┌──────────┐
                    │                   │          │ declined │
                    │                   │          └──────────┘
                    │                   ▼
                    │            ┌──────────┐
                    └───────────▶│ rejected │
                                 └──────────┘
     Any status ───────────────▶ withdrawn
```

| Status | Description |
|--------|-------------|
| `draft` | Speaker is still editing |
| `submitted` | Speaker submitted for review |
| `under_review` | Organizers are reviewing |
| `accepted` | Talk accepted, awaiting speaker confirmation |
| `rejected` | Talk not selected |
| `confirmed` | Speaker confirmed attendance |
| `declined` | Speaker declined after acceptance |
| `withdrawn` | Speaker withdrew submission |

### Speaker

A speaker profile attached to talk submissions.

```typescript
interface Speaker {
  id: string
  userId?: string         // Link to user account (optional)
  email: string
  firstName: string       // 1-50 characters
  lastName: string        // 1-50 characters
  bio?: string           // Up to 2000 characters
  company?: string
  jobTitle?: string
  photoUrl?: string
  twitter?: string
  linkedin?: string       // Full URL
  github?: string
  city?: string
  country?: string
  createdAt: Date
  updatedAt: Date
}
```

### Category

Categories group talks by topic.

```typescript
interface Category {
  id: string
  editionId: string
  name: string            // 2-50 characters
  description?: string    // Up to 500 characters
  color?: string          // Hex color (#RRGGBB)
  order: number           // Display order
  createdAt: Date
  updatedAt: Date
}
```

**Example categories:**
- Web Development
- Mobile
- DevOps & Cloud
- AI & Machine Learning
- Security
- Soft Skills

### Format

Formats define talk types with their duration.

```typescript
interface Format {
  id: string
  editionId: string
  name: string            // 2-50 characters
  description?: string    // Up to 500 characters
  duration: number        // 5-480 minutes
  order: number           // Display order
  createdAt: Date
  updatedAt: Date
}
```

**Example formats:**
| Name | Duration |
|------|----------|
| Lightning Talk | 15 min |
| Conference Talk | 45 min |
| Workshop | 180 min |
| Keynote | 60 min |

## Repositories

All entities have PocketBase repositories with standard CRUD operations:

```typescript
// Category Repository
createCategoryRepository(pb).findByEdition(editionId)
createCategoryRepository(pb).create(data)

// Format Repository
createFormatRepository(pb).findByEdition(editionId)

// Speaker Repository
createSpeakerRepository(pb).findByEmail(email)
createSpeakerRepository(pb).findByUserId(userId)

// Talk Repository
createTalkRepository(pb).findByEdition(editionId, { page, perPage, sort })
createTalkRepository(pb).findByFilters({ status, categoryId, formatId })
createTalkRepository(pb).countByEdition(editionId)  // Returns counts by status
createTalkRepository(pb).updateStatus(id, status)
```

## File Structure

```
src/lib/features/cfp/
├── domain/
│   ├── category.ts      # Category schema and types
│   ├── format.ts        # Format schema and types
│   ├── speaker.ts       # Speaker schema and types
│   ├── talk.ts          # Talk schema, types, and status helpers
│   └── index.ts         # Public exports
├── infra/
│   ├── category-repository.ts
│   ├── format-repository.ts
│   ├── speaker-repository.ts
│   ├── talk-repository.ts
│   └── index.ts
├── usecases/            # (To be implemented)
└── ui/                  # (To be implemented)
```

## Validation

All entities use [Zod](https://zod.dev/) for runtime validation:

```typescript
import { talkSchema, createTalkSchema } from '$lib/features/cfp/domain'

// Validate existing talk
const result = talkSchema.safeParse(data)
if (!result.success) {
  console.error(result.error.issues)
}

// Validate talk creation
const createResult = createTalkSchema.safeParse(formData)
```

## Status Helpers

Utility functions for talk status management:

```typescript
import {
  canEditTalk,
  canWithdrawTalk,
  canConfirmTalk,
  getStatusLabel,
  getStatusColor
} from '$lib/features/cfp/domain'

canEditTalk('draft')       // true
canEditTalk('accepted')    // false

canWithdrawTalk('submitted')  // true
canWithdrawTalk('rejected')   // false

getStatusLabel('under_review')  // "Under Review"
getStatusColor('accepted')      // "green"
```
