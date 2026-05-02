# Indexes — Sets

Secondary data structures for tracking unread state and grouping emails by status. These never hold email data directly — only email IDs.

---

## `emails:unread` — Set

All email IDs that have not yet been actioned. The primary set for fetching what needs attention.

```bash
# Add on email arrival
SADD emails:unread "a3f1c2d4"

# Remove when actioned (replied or archived)
SREM emails:unread "a3f1c2d4"

# Get all unread
SMEMBERS emails:unread

# Count unread
SCARD emails:unread
```

---

## `emails:status:{status}` — Set

Groups email IDs by their current status. One set per status value.

**Valid values:** `replied` · `archived`

```bash
# Mark as replied
SADD emails:status:replied "a3f1c2d4"
SREM emails:unread "a3f1c2d4"

# Mark as archived
SADD emails:status:archived "a3f1c2d4"
SREM emails:unread "a3f1c2d4"

# All replied emails
SMEMBERS emails:status:replied

# Count per status
SCARD emails:status:replied
SCARD emails:status:archived
```

**Note:** The source of truth for an email's current status is always `HGET email:{id} status`. These sets are indexes for efficient listing, not the canonical state.

---

## Index Relationship Diagram

```
New email arrives
      │
      ▼
HSET email:{id} status "unread"
SADD emails:unread {id}
      │
      ▼
Telegram message sent
      │
      ├─── tap Reply ────────────────────────────┐
      │                                          ▼
      │                               HSET email:{id} status "replied"
      │                               SADD emails:status:replied {id}
      │                               SREM emails:unread {id}
      │                               Gmail reply sent
      │
      └─── tap Archive ──────────────────────────┐
                                                 ▼
                                    HSET email:{id} status "archived"
                                    SADD emails:status:archived {id}
                                    SREM emails:unread {id}
```
