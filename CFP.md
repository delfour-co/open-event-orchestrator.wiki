# CFP (Call for Papers)

The CFP module handles speaker submissions, review processes, and speaker communications.

## Overview

- **Speakers** — Submit talks, manage submissions, confirm participation
- **Reviewers** — Rate and comment on submissions
- **Organizers** — Manage CFP lifecycle from opening to selection
- **Agents** — Submit talks on behalf of speakers
- **Co-Speakers** — Collaborative talk submissions

## Data Model

### Talk

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `editionId` | FK | Parent edition |
| `title` | string | 5-200 characters |
| `abstract` | string | 50-500 characters |
| `description` | string | Up to 5000 characters |
| `categoryId` | FK | Reference to Category |
| `formatId` | FK | Reference to Format |
| `language` | enum | fr, en |
| `level` | enum | beginner, intermediate, advanced |
| `speakerIds` | array | 1-5 speakers |
| `status` | enum | Talk status |
| `notes` | string | Speaker notes for organizers |

### Speaker

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `userId` | FK | Link to user account (optional) |
| `email` | string | Contact email |
| `firstName` | string | 1-50 characters |
| `lastName` | string | 1-50 characters |
| `bio` | string | Up to 2000 characters |
| `company` | string | Company name |
| `jobTitle` | string | Job title |
| `photoUrl` | string | Profile photo |
| `twitter` | string | Twitter handle |
| `linkedin` | URL | LinkedIn profile |
| `github` | string | GitHub username |

### Category

Talk topics (e.g., "Web Development", "Mobile", "AI/ML"):
- Name, description, color (hex), display order

### Format

Session types with durations:

| Name | Duration |
|------|----------|
| Lightning Talk | 15 min |
| Conference Talk | 45 min |
| Workshop | 180 min |
| Keynote | 60 min |

## Talk Status Workflow

```
draft → submitted → under_review → accepted → confirmed
                                ↘            ↘ declined
                                  rejected

Any status → withdrawn (by speaker)
```

| Status | Description |
|--------|-------------|
| `draft` | Speaker is still editing |
| `submitted` | Submitted for review |
| `under_review` | Organizers are reviewing |
| `accepted` | Talk accepted, awaiting confirmation |
| `rejected` | Talk not selected |
| `confirmed` | Speaker confirmed attendance |
| `declined` | Speaker declined after acceptance |
| `withdrawn` | Speaker withdrew submission |

## Routes

### Public Routes (Speakers)

| Route | Description |
|-------|-------------|
| `/cfp/[editionSlug]` | CFP landing page |
| `/cfp/[editionSlug]/submit` | Talk submission form |
| `/cfp/[editionSlug]/submissions?token=xxx` | View submissions (secure token) |
| `/cfp/[editionSlug]/submissions/[talkId]/edit?token=xxx` | Edit talk |

### Admin Routes

| Route | Description |
|-------|-------------|
| `/admin/cfp` | CFP editions list |
| `/admin/cfp/[editionSlug]/submissions` | All submissions with filtering |
| `/admin/cfp/[editionSlug]/submissions/[talkId]` | Talk detail with review UI |
| `/admin/cfp/[editionSlug]/settings` | CFP configuration |

## Features

### 1. Talk Submission

Two-step form:
1. **Speaker Profile** — Name, email, bio, company, social links
2. **Talk Details** — Title, abstract, description, category, format, level

### 2. CFP Timeline Enforcement

- **Before open date** — "CFP Not Yet Open" displayed
- **During CFP** — Full submission capabilities
- **After close date** — "CFP Closed" displayed

### 3. Secure Token-Based Access

Speakers access their submissions using secure tokens:

- Token generated on submission, included in confirmation email
- Valid for 30 days, tied to speaker and edition
- Speakers can request new tokens via email
- Prevents unauthorized access

### 4. Speaker Submissions Management

With valid token, speakers can:
- View all submissions with status
- Edit talks in `draft` or `submitted` status
- Withdraw talks
- Confirm/decline participation for accepted talks

### 5. Co-Speaker Management

When enabled:
- Primary speaker can invite co-speakers by email
- Invitations expire after 14 days
- All speakers receive notifications

### 6. Review System

Reviewers can:
- Filter by status, category, format
- Search by title or speaker name
- Rate talks (1-5 scale)
- Add review and internal comments
- Change talk status (bulk or individual)

### 7. Anonymous Review Mode

When enabled:
- Speaker names hidden from reviewers
- Reviews focus on content only

### 8. Agent Submissions

Speaker bureaus and agencies can submit on behalf of speakers:

| Field | Description |
|-------|-------------|
| `agentId` | Agent identifier |
| `agentEmail` | Agent contact |
| `agentName` | Agent/agency name |
| `speakerEmail` | Actual speaker email |
| `validationStatus` | pending, validated, rejected |

**Workflow:**
1. Agent submits talk with speaker information
2. Speaker receives validation email
3. Speaker confirms or rejects submission
4. Organizers can track submission origin

### 9. Conditional Field Rules

Dynamic field visibility based on category or format:

| Action | Example |
|--------|---------|
| `show` | Show "notes" field only for Workshop format |
| `hide` | Hide "level" field for Lightning Talks |
| `require` | Require "description" for Keynote category |

### 10. Email Notifications

| Event | Recipient |
|-------|-----------|
| Submission confirmed | Speaker |
| Talk accepted | Speaker |
| Talk rejected | Speaker |
| Confirmation reminder | Speaker |
| CFP closing reminder | Speaker |
| Co-speaker invitation | Invitee |

## CFP Settings

| Setting | Default |
|---------|---------|
| `cfpOpenDate` | — |
| `cfpCloseDate` | — |
| `introText` | — |
| `maxSubmissionsPerSpeaker` | 3 |
| `requireAbstract` | true |
| `requireDescription` | false |
| `allowCoSpeakers` | false |
| `anonymousReview` | false |

## Database Collections

| Collection | Description |
|------------|-------------|
| `speakers` | Speaker profiles |
| `talks` | Talk submissions |
| `categories` | Talk categories (per edition) |
| `formats` | Talk formats (per edition) |
| `reviews` | Reviewer ratings |
| `comments` | Internal discussion comments |
| `cfp_settings` | CFP configuration (per edition) |
| `cospeaker_invitations` | Pending co-speaker invitations |
| `speaker_tokens` | Secure access tokens |
| `agent_submissions` | Proxy submissions from agents |

## Status Helpers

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
getStatusLabel('under_review')  // "Under Review"
getStatusColor('accepted')      // "green"
```

## Related Pages

- [Planning](Planning)
- [Core](Core)
- [Architecture](Architecture)
