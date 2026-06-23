# System Design Guide: Real-Time Collaborative Document Editor

This design is similar in principle to editors like Google Docs, but optimized for your requirements:

- Text-only documents
- Up to 20 concurrent editors per document
- Near real-time updates
- Cursor/presence visibility
- Persistent storage
- Version history

---

# 1. Requirements Analysis

## Functional Requirements

### FR1: Concurrent Editing

Multiple users can edit the same document simultaneously.

### FR2: Live Presence

Users can see:

- Other users currently online
- Cursor positions
- Selected text regions
- User names/colors

### FR3: Persistence

Document changes are saved automatically.

### FR4: Text-Only Documents

No images, tables, embedded objects.

### FR5: Version History

Track document revisions.

---

## Non-Functional Requirements

### NFR1: Concurrent Users

- 20 users per document

### NFR2: Low Latency

Target:

- Cursor updates: <100ms
- Text updates: <200ms

### NFR3: High Availability

Document state should survive:

- Browser refresh
- User disconnect
- Server restart

---

# 2. Capacity Estimation

Assume:

Document Size = 100 KB

Concurrent Users = 20

Typing Rate = 5 keystrokes/sec/user

Total Events:

```
20 × 5
= 100 edit operations/sec
```

This is small scale.

A single server can easily support:

```
1000+ active documents
```

with proper WebSocket handling.

---

# 3. High Level Architecture

```text
                ┌─────────────┐
                │ Web Client  │
                └──────┬──────┘
                       │
                 WebSocket
                       │
                ┌──────▼──────┐
                │ API Gateway │
                └──────┬──────┘
                       │
      ┌────────────────┼────────────────┐
      │                │                │
      ▼                ▼                ▼

┌──────────┐   ┌─────────────┐   ┌───────────┐
│ Doc API  │   │ RealtimeSvc │   │ Auth API  │
└────┬─────┘   └──────┬──────┘   └───────────┘
     │                │
     │                │
     ▼                ▼

┌─────────────┐  ┌──────────────┐
│ PostgreSQL  │  │ Redis PubSub │
└─────────────┘  └──────────────┘
```

---

# 4. Core Components

## A. Frontend

### Responsibilities

- Rich text editing area
- Cursor tracking
- Rendering remote updates
- Conflict handling
- Auto save

### Recommended Stack

```text
React
TypeScript
Lexical Editor
Socket.IO Client
```

Lexical is lightweight and highly customizable.

---

## B. API Service

Handles:

```http
POST /documents
GET /documents/:id
GET /documents/:id/versions
```

Responsibilities:

- Document CRUD
- Version retrieval
- Authentication

---

## C. Realtime Service

Most important service.

Maintains:

```text
Document Room
Connected Users
Pending Operations
Cursor State
```

Example:

```javascript
room - 123;
{
  users: [user1, user2, user3];
}
```

Uses WebSockets.

---

# 5. Communication Flow

## User Types Character

User A inserts:

```text
Hello|
```

adds:

```text
W
```

Client sends:

```json
{
  "docId": "123",
  "userId": "A",
  "operation": "insert",
  "position": 5,
  "char": "W"
}
```

to WebSocket server.

---

Realtime Service:

1. Validates operation
2. Updates document state
3. Broadcasts operation

```json
{
  "type": "insert",
  "position": 5,
  "char": "W",
  "user": "A"
}
```

All clients update instantly.

---

# 6. Concurrent Editing Problem

## Scenario

User A:

```text
Hello|
```

User B:

```text
Hello|
```

Both type simultaneously.

A inserts:

```text
X
```

B inserts:

```text
Y
```

Without coordination:

```text
HelloXY
```

or

```text
HelloYX
```

inconsistencies occur.

---

# 7. Operational Transformation (OT)

Recommended for your scale.

Used historically by collaborative editors.

### Idea

Transform incoming operations based on operations already applied.

Example:

Operation A

```text
Insert X at 5
```

Operation B

```text
Insert Y at 5
```

Server transforms:

```text
A -> position 5
B -> position 6
```

Final:

```text
HelloXY
```

All users see same result.

---

Alternative:

### CRDT

Used by modern collaborative editors.

Advantages:

- Peer-to-peer capable
- Better offline support

Disadvantages:

- More complexity
- More memory

For 20 users:

```text
Choose OT
```

Simpler and sufficient.

---

# 8. Presence Tracking

Requirement:

> Show who is editing where.

Client sends every 100ms–200ms:

```json
{
  "cursor": 145
}
```

Server broadcasts:

```json
{
  "user": "John",
  "cursor": 145
}
```

Clients render:

```text
John |
```

with color indicator.

---

## Selection Tracking

```json
{
  "start": 145,
  "end": 160
}
```

Used to show highlighted region.

---

# 9. Data Model

## Documents

```sql
Documents
---------
id UUID
title TEXT
content TEXT
created_at
updated_at
version
```

---

## Versions

```sql
DocumentVersions
----------------
id UUID
document_id
version_number
content
created_by
created_at
```

---

## Active Sessions

Stored in Redis

```json
{
  "docId": "123",
  "users": ["u1", "u2", "u3"]
}
```

---

# 10. Persistence Strategy

Do NOT save every keystroke to database.

Bad:

```text
100 writes/sec
```

Instead:

### In-memory state

Held in Realtime Service.

### Autosave

Every:

```text
2-5 seconds
```

or

```text
100 operations
```

flush to database.

---

Flow:

```text
Typing
   ↓
Realtime Memory
   ↓
Redis
   ↓
Periodic Save
   ↓
PostgreSQL
```

---

# 11. Versioning Design

Every save creates:

```text
Version 1
Version 2
Version 3
```

Store full snapshots initially.

Example:

```sql
Version 1
Hello World

Version 2
Hello World Again

Version 3
Hello World Again !!!
```

For small documents this is simplest.

---

For larger scale:

Store diffs.

```text
Version 2
+ Again

Version 3
+ !!!
```

---

# 12. Document Open Flow

```text
User Opens Doc
      │
      ▼
API Fetches Latest Snapshot
      │
      ▼
Client Renders Document
      │
      ▼
WebSocket Connect
      │
      ▼
Join Room
      │
      ▼
Receive Live Updates
```

---

# 13. Failure Recovery

## User Disconnects

Server:

```text
Remove Cursor
Remove Presence
Keep Document
```

---

## Server Crash

Document already persisted every few seconds.

Recovery:

```text
Load latest version
Replay pending operations
```

---

# 14. Scaling Architecture

Current requirement:

```text
20 users/document
Few hundred users total
```

A single server is sufficient.

Future-ready architecture:

```text
                    Load Balancer
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │

   Realtime-1        Realtime-2        Realtime-3
        │                  │                  │
        └──────────Redis Pub/Sub──────────────┘
                           │
                      PostgreSQL
```

### Why Redis?

When User A connects to Server 1 and User B to Server 2:

Redis propagates updates.

---

# 15. API Design

## Create Document

```http
POST /documents
```

Response

```json
{
  "id": "123"
}
```

---

## Get Document

```http
GET /documents/123
```

---

## Get Versions

```http
GET /documents/123/versions
```

---

## Restore Version

```http
POST /documents/123/restore/5
```

---

# 16. WebSocket Events

## Join

```json
{
  "type": "join",
  "docId": "123"
}
```

---

## Edit

```json
{
  "type": "edit",
  "operation": "insert",
  "position": 25,
  "text": "A"
}
```

---

## Cursor

```json
{
  "type": "cursor",
  "position": 25
}
```

---

## User Presence

```json
{
  "type": "presence"
}
```

---

# Final Architecture Recommendation

For your scale (20 concurrent editors per document, few hundred users total), use:

### Frontend

- React
- TypeScript
- Lexical Editor
- Socket.IO Client

### Backend

- Node.js
- Express
- Socket.IO

### Realtime Layer

- Operational Transformation (OT)
- Redis Pub/Sub

### Storage

- PostgreSQL
- Document snapshots for versions

### Deployment

```text
Nginx
   ↓
Node API
   ↓
Socket.IO Server
   ↓
Redis
   ↓
PostgreSQL
```

This architecture is simple to build, inexpensive to operate, and can evolve toward a Google Docs–style collaborative editing platform while comfortably meeting the requirement of 20 simultaneous editors and near real-time synchronization.
