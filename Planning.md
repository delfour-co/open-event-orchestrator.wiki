# Planning Module

The planning module manages event schedules, including rooms, tracks, time slots, sessions, and drag & drop scheduling.

## Overview

- **Rooms** — Physical venues with capacity and equipment
- **Tracks** — Thematic categorization of sessions
- **Slots** — Time windows in specific rooms
- **Sessions** — Scheduled activities (talks, workshops, breaks)
- **Staff Assignments** — Team members assigned to rooms
- **Public Schedule** — Viewer with export options (iCal, JSON)
- **Drag & Drop** — Visual session rearrangement

## Entities

### Room

Physical venue or space.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `editionId` | FK | Parent edition |
| `name` | string | Room name |
| `capacity` | number | Seating capacity |
| `floor` | string | Floor/location |
| `equipment` | array | Available equipment |
| `order` | number | Display order |

**Equipment Options:**
- Projector, Screen, Microphone, Whiteboard
- Video recording, Live streaming
- Power outlets, WiFi, A/C
- Wheelchair accessible

### Track

Thematic category for sessions.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `editionId` | FK | Parent edition |
| `name` | string | Track name |
| `color` | string | Hex color for UI |
| `description` | string | Track description |
| `order` | number | Display order |

### Slot

Time window in a specific room.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `editionId` | FK | Parent edition |
| `roomId` | FK | Room |
| `date` | Date | Event date |
| `startTime` | string | HH:MM format |
| `endTime` | string | HH:MM format |

### Session

Scheduled activity.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `editionId` | FK | Parent edition |
| `slotId` | FK | Time slot |
| `talkId` | FK | Optional CFP talk |
| `trackId` | FK | Optional track |
| `title` | string | Session title |
| `description` | string | Session description |
| `type` | enum | Session type |

**Session Types:**
- `talk`, `workshop`, `keynote`, `panel`
- `break`, `lunch`, `networking`, `registration`, `other`

## Business Rules

1. **No Slot Overlap** — Slots in same room/date cannot overlap
2. **Slot Exclusivity** — One session per slot
3. **Talk Uniqueness** — Each CFP talk scheduled once
4. **Talk Requirement** — Some types (talk, workshop, keynote, panel) require linked talk

## Routes

### Admin Routes

| Route | Description |
|-------|-------------|
| `/admin/planning` | Edition selector |
| `/admin/planning/[editionSlug]` | Schedule manager |
| `/admin/planning/[editionSlug]/settings` | Statistics |

### Schedule Manager Tabs

1. **Schedule** — Visual grid (by room or track)
2. **Sessions** — Manage sessions
3. **Rooms** — Room CRUD
4. **Tracks** — Track CRUD
5. **Slots** — Time slot management
6. **Staff** — Room assignments

### Public Routes

| Route | Description |
|-------|-------------|
| `/schedule/[editionSlug]` | Public schedule |
| `/api/schedule/[editionSlug]/json` | JSON export |
| `/api/schedule/[editionSlug]/ical` | iCal export |

## Drag & Drop

The schedule grid supports drag & drop for easy session rearrangement.

### Features

- **Drag Sessions** — Sessions can be dragged from their current slot to another
- **Move to Empty Slot** — Drop a session on an empty slot to move it
- **Swap Sessions** — Drop a session on an occupied slot to swap the two
- **Visual Feedback** — Drag handles and drop indicators show valid targets
- **Keyboard Accessible** — Sessions can also be edited via click/Enter key

### Server Actions

| Action | Description |
|--------|-------------|
| `moveSession` | Move session to an empty slot |
| `swapSessions` | Swap two sessions between slots |

### Visual Indicators

- **Grip Handle** — `GripVertical` icon indicates draggable sessions
- **Drop Zone** — Empty slots highlight when a valid drop target
- **Swap Indicator** — Occupied slots show "Swap" label when hovering
- **Opacity** — Dragged session becomes semi-transparent during drag

## Export Formats

### iCal

RFC 5545 compliant:
- Each session as VEVENT
- Location, track, speakers included
- Compatible with Outlook, Google Calendar, Apple Calendar

### JSON

Complete schedule data:
- Edition and event info
- Rooms and tracks
- Sessions with speakers

## Workflow

1. Create Rooms (physical spaces)
2. Create Tracks (optional themes)
3. Create Time Slots (room × date × time)
4. Create/Import Sessions (link to CFP talks)
5. Drag & Drop to rearrange (optional)
6. Assign Staff (optional)
7. Publish Edition (make schedule public)

## Integration with CFP

The planning module integrates with CFP:

1. **Available Talks** — Lists accepted/confirmed talks not yet scheduled
2. **Session Creation** — Links a talk to a slot
3. **Speaker Display** — Shows speaker info in schedule
4. **Talk Status** — Scheduling a talk may update its status

## Attendee Mobile PWA

A Progressive Web App for attendees to view the schedule and manage their personal agenda.

### Features

- **PWA Installable** — Works on mobile devices as standalone app
- **Offline Support** — View cached schedule without internet
- **Personal Agenda** — Favorite sessions to build your own schedule
- **Track Filter** — Filter sessions by track
- **Day Selector** — Navigate between event days

### Route

| Route | Description |
|-------|-------------|
| `/app/[editionSlug]` | Attendee schedule view |

### UI Features

- Day tabs for multi-day events
- Track filter pills (colored badges)
- Session cards with title, time, room, speakers
- Heart icon to favorite sessions
- "My Agenda" view showing only favorites
- Offline banner when viewing cached data

### Schedule Cache

Sessions are cached in IndexedDB for offline viewing:
- Download schedule for offline access
- Store favorites locally
- Sync when back online

## Related Pages

- [CFP](CFP)
- [Core](Core)
- [Architecture](Architecture)
