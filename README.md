<!-- GitAds-Verify: 33SL8RADPXWNQVQVHBDE72UO8Z1NN8GD -->

# System Design Interview Prep

[![Sponsored by GitAds](https://gitads.dev/v1/ad-serve?source=atryx/system-design-interview-prep@github)](https://gitads.dev/v1/ad-track?source=atryx/system-design-interview-prep@github)

> System design interview preparation — real questions, step-by-step frameworks, architecture patterns, and scaling strategies. From URL shorteners to distributed databases.

**This is how senior engineers think through system design problems.**

---

## Table of Contents

- [The Framework](#the-framework)
- [Key Concepts Cheat Sheet](#key-concepts-cheat-sheet)
- [Design: URL Shortener](#design-url-shortener)
- [Design: Rate Limiter](#design-rate-limiter)
- [Design: Chat System](#design-chat-system)
- [Design: News Feed](#design-news-feed)
- [Design: Notification System](#design-notification-system)
- [Design: Distributed Cache](#design-distributed-cache)
- [Design: Search Autocomplete](#design-search-autocomplete)
- [Design: Video Streaming Platform](#design-video-streaming-platform)
- [Back-of-Envelope Calculations](#back-of-envelope-calculations)
- [Related Repos](#related-repos)
- [Contributing](#contributing)

---

## The Framework

Use this 4-step framework for every system design question:

### Step 1: Clarify Requirements (3-5 min)

- **Functional:** What does the system do? What are the core features?
- **Non-functional:** Latency, throughput, availability, consistency?
- **Scale:** How many users? How much data? Read-heavy or write-heavy?
- **Constraints:** Budget, team size, existing tech stack?

> **Tip:** Ask at least 3 clarifying questions. Interviewers want to see you scope the problem.

### Step 2: High-Level Design (10-15 min)

- Draw the major components (clients, load balancers, services, databases, caches)
- Define the API (key endpoints)
- Define the data model (key entities and relationships)
- Show the data flow for core operations

### Step 3: Deep Dive (10-15 min)

- Interviewer will pick 1-2 areas to dive deeper
- Discuss trade-offs for each decision
- Address bottlenecks and how to solve them
- Cover failure scenarios and recovery

### Step 4: Wrap Up (3-5 min)

- Summarize key design decisions
- Discuss what you'd add with more time (monitoring, analytics, ML)
- Mention operational concerns (deployment, testing, cost)

---

## Key Concepts Cheat Sheet

| Concept | When to Use | Trade-off |
|---------|-------------|-----------|
| **Load Balancer** | Distribute traffic across servers | Adds latency, single point of failure if not HA |
| **CDN** | Serve static content close to users | Cache invalidation complexity, cost |
| **Database Sharding** | Scale writes beyond single DB | Cross-shard queries are expensive, rebalancing is hard |
| **Read Replicas** | Scale reads | Replication lag, eventual consistency |
| **Caching (Redis)** | Reduce database load, speed up reads | Cache invalidation, memory cost, stale data |
| **Message Queue** | Decouple producers/consumers, handle spikes | Adds complexity, eventual consistency |
| **Consistent Hashing** | Distribute data across nodes evenly | Rebalancing on node add/remove |
| **Rate Limiting** | Prevent abuse, protect services | May block legitimate traffic |
| **Circuit Breaker** | Prevent cascade failures | Requires tuning, adds complexity |
| **CQRS** | Optimize read and write paths separately | Data synchronization complexity |
| **Event Sourcing** | Full audit trail, temporal queries | Storage cost, complex queries |
| **Bloom Filter** | Quick membership check (is X in set?) | False positives possible, no deletion |

### CAP Theorem Quick Reference

You can only guarantee 2 of 3:
- **CP (Consistency + Partition tolerance):** Strong consistency, may be unavailable during partitions. Examples: ZooKeeper, etcd, HBase.
- **AP (Availability + Partition tolerance):** Always available, eventually consistent. Examples: Cassandra, DynamoDB, CouchDB.
- Most real systems are AP with tunable consistency.

---

## Design: URL Shortener

**"Design a URL shortening service like bit.ly"**

### Requirements
- Shorten long URLs to short codes (e.g., `bit.ly/abc123`)
- Redirect short URL to original URL (low latency)
- Custom aliases (optional)
- Analytics: click count, geographic data
- Scale: 100M URLs created/month, 10B redirects/month (100:1 read:write)

### API Design
```
POST /api/shorten  { "url": "https://example.com/...", "alias": "custom" }
  → { "short_url": "https://sho.rt/abc123" }

GET /:code  → 301 Redirect to original URL
```

### Data Model
```
urls:
  id: BIGINT (PK)
  short_code: VARCHAR(7) UNIQUE INDEX
  original_url: TEXT
  user_id: BIGINT (nullable)
  created_at: TIMESTAMP
  click_count: BIGINT DEFAULT 0
```

### High-Level Architecture
```
Client → LB → API Service → Cache (Redis) → Database (PostgreSQL)
                                ↑
                           Cache hit? Return URL
                           Cache miss? Query DB, populate cache
```

### Key Decisions

**Short code generation:**
- Option A: Base62 encoding of auto-increment ID (simple, sequential → predictable)
- Option B: MD5/SHA256 hash → take first 7 chars (collision risk)
- Option C: Pre-generate random codes in a pool (best for distributed systems)
- **Best:** Option C — pre-generated, distributed ID generator (Snowflake-like)

**Database choice:** PostgreSQL with read replicas. At massive scale, shard by short_code hash.

**Caching:** Redis with LRU eviction. Cache popular URLs (80/20 rule — 20% of URLs get 80% of traffic).

### Trade-offs Discussed
- 301 (permanent) vs 302 (temporary) redirect: 301 is cached by browsers (fewer server hits, less analytics)
- Expiration policy: TTL on URLs or keep forever?
- Rate limiting on creation to prevent abuse

---

## Design: Rate Limiter

**"Design a rate limiter for an API"**

### Requirements
- Limit requests per user/IP per time window
- Low latency (< 1ms overhead per request)
- Distributed (works across multiple API servers)
- Configurable rules per endpoint

### Algorithms

| Algorithm | How It Works | Pros | Cons |
|-----------|-------------|------|------|
| **Token Bucket** | Tokens added at fixed rate, consumed per request | Allows bursts, smooth | Memory per user |
| **Sliding Window Log** | Log timestamps, count in window | Accurate | Memory-intensive |
| **Sliding Window Counter** | Weighted count of current + previous window | Memory-efficient | Approximate |
| **Fixed Window** | Count requests in fixed time windows | Simple | Boundary burst problem |

**Best for most cases:** Token bucket (Redis-based) or sliding window counter.

### Architecture
```
Client → LB → Rate Limiter (Redis) → API Service
                    ↑
              Check: user_id + endpoint → count in window
              If over limit → 429 Too Many Requests
              If under → increment counter, forward request
```

### Redis Implementation
```
Key: rate_limit:{user_id}:{endpoint}:{window}
Value: request count
TTL: window duration

MULTI
  INCR key
  EXPIRE key window_seconds
EXEC
```

### Trade-offs
- Where to place: API Gateway level (centralized) vs per-service (flexible)
- Hard vs soft limits: reject immediately vs queue excess requests
- Response: `429 Too Many Requests` with `Retry-After` header
- Per-user vs per-IP vs per-API-key

---

## Design: Chat System

**"Design a real-time chat application like WhatsApp/Slack"**

### Requirements
- 1:1 messaging and group chats (up to 500 members)
- Online/offline status indicators
- Message delivery guarantees (at-least-once)
- Message history and search
- Scale: 50M DAU, 500M messages/day

### Architecture
```
Client ←→ WebSocket Gateway ←→ Chat Service → Message Queue → DB
                                    ↓
                              Presence Service (Redis)
                              Push Notification Service
```

### Key Decisions

**Connection protocol:** WebSocket for real-time bidirectional communication. Long polling as fallback for restricted networks.

**Message flow (1:1):**
1. User A sends message via WebSocket
2. Chat Service persists to message queue (Kafka)
3. Consumer writes to database (Cassandra — write-optimized)
4. If User B is online → push via WebSocket
5. If User B is offline → store and push notification

**Message flow (group):**
- Fan-out on write: when message sent, write to each recipient's inbox
- Fan-out on read: store once, each user queries the group (better for large groups)
- **Hybrid:** Fan-out on write for small groups (< 50), fan-out on read for large groups

**Database choice:** Cassandra or ScyllaDB — excellent write throughput, partition by (chat_id, message_timestamp) for efficient range queries.

**Presence:** Redis with TTL. User pings every 30 seconds. No ping = offline.

### Trade-offs
- Message ordering: per-chat ordering (feasible) vs global ordering (extremely hard)
- End-to-end encryption: client-side encryption, server can't read messages (WhatsApp model)
- Read receipts: additional write per recipient per message (expensive at scale)

---

## Design: News Feed

**"Design a social media news feed like Twitter/Facebook"**

### Requirements
- Users create posts, follow other users
- Home feed shows posts from followed users, sorted by relevance/time
- Scale: 500M users, 10M posts/day, average user follows 200 people

### Architecture
```
Post Service → Fan-out Service → Feed Cache (Redis)
                                      ↑
                                User opens app → Feed Service → Read from cache
```

### Key Decision: Fan-out Strategy

| Strategy | How It Works | Pros | Cons |
|----------|-------------|------|------|
| **Fan-out on write (push)** | When user posts, write to all followers' feeds | Fast reads | Slow writes for celebrities (1M+ followers) |
| **Fan-out on read (pull)** | When user opens app, query all followed users' posts | Fast writes | Slow reads (merge N timelines) |
| **Hybrid** | Push for normal users, pull for celebrities | Best of both | Complex |

**Best approach:** Hybrid — pre-compute feeds for users who follow < 10K accounts. Fetch celebrity posts at read time.

### Data Model
```
posts: { id, user_id, content, media_urls, created_at }
follows: { follower_id, followee_id }
feed_cache: Redis sorted set per user, scored by timestamp
  Key: feed:{user_id}
  Members: post_ids with timestamp scores
```

### Trade-offs
- Chronological vs algorithmic ranking (engagement vs user control)
- How far back to pre-compute (last 7 days? 200 posts?)
- Handling deletes: remove from all followers' caches (expensive)

---

## Design: Notification System

**"Design a notification system that handles push, email, and SMS"**

### Requirements
- Multi-channel: push notifications, email, SMS, in-app
- Template-based with personalization
- Rate limiting per user per channel
- Preference management (opt-in/out per channel)
- Scale: 1B notifications/day

### Architecture
```
Trigger Events → Notification Service → Priority Queue → Channel Workers
                       ↓                                    ↓
                 User Preferences DB              Push / Email / SMS providers
                 Template Engine                  Delivery tracking
                 Rate Limiter
```

### Key Decisions

**Queue design:** Separate queues per channel (push, email, SMS) + priority levels (critical, normal, low). Critical = password reset, Normal = social update, Low = marketing.

**Deduplication:** Hash(user_id + event_type + content) → check before sending.

**Retry strategy:** Exponential backoff with max retries. Dead letter queue for permanent failures.

### Trade-offs
- Real-time vs batched (digest emails reduce notification fatigue)
- Vendor diversity: multiple SMS/email providers for failover
- Analytics: track delivery rate, open rate, click-through per template

---

## Design: Distributed Cache

**"Design a distributed caching system like Redis/Memcached"**

### Requirements
- Key-value store with sub-millisecond reads
- Support TTL (time-to-live) for automatic expiration
- Distributed across multiple nodes
- Handle node failures gracefully
- Scale: 1M requests/second, 100GB data

### Architecture
```
Client → Hashing Layer (Consistent Hashing) → Cache Node
                                                  ↓
                                          Memory (primary)
                                          Disk (optional persistence)
```

### Key Decisions

**Data distribution:** Consistent hashing with virtual nodes. Each physical node gets 100-200 virtual nodes on the hash ring for even distribution.

**Eviction policies:**
| Policy | When to Use |
|--------|-------------|
| **LRU** (Least Recently Used) | General purpose, most common |
| **LFU** (Least Frequently Used) | When popular items should stay cached |
| **TTL** | When data has known freshness requirements |
| **Random** | When access patterns are uniform |

**Replication:** Primary-replica model. Write to primary, async replicate to 1-2 replicas. On primary failure, promote replica.

**Cache invalidation strategies:**
- **Cache-aside:** Application manages cache (read: check cache → miss → query DB → populate cache)
- **Write-through:** Write to cache and DB simultaneously (consistent but slower writes)
- **Write-behind:** Write to cache, async write to DB (fast but risk of data loss)

### Trade-offs
- Memory vs disk: pure in-memory (fast, volatile) vs disk-backed (slower, durable)
- Strong vs eventual consistency for replicas
- Client-side vs server-side sharding

---

## Design: Search Autocomplete

**"Design a typeahead/autocomplete system for a search box"**

### Requirements
- Return top 10 suggestions as user types
- Latency < 100ms per keystroke
- Suggestions based on popularity/frequency
- Update suggestions as new queries come in
- Scale: 10B searches/day

### Architecture
```
User types → API Gateway → Autocomplete Service → Trie (in-memory)
                                                      ↑
                               Offline Pipeline: Query Logs → MapReduce → Trie Builder
```

### Data Structure: Trie with Top-K

```
Each trie node stores:
  - character
  - children map
  - top_k_suggestions: [("query", frequency), ...] (pre-computed top 10)

Search "sys":
  s → sy → sys → return top_k_suggestions for "sys" node
```

### Key Decisions

**Pre-computed vs real-time:** Pre-compute top suggestions per prefix offline (hourly/daily). Real-time updates are expensive and unnecessary — search trends don't change by the second.

**Storage:** Trie fits in memory for most use cases. 1M unique queries × 50 bytes avg = ~50MB. Replicate across multiple servers.

**Filtering:** Remove offensive/harmful suggestions. Blocklist checked during trie building.

### Trade-offs
- How deep to build the trie (prefix length cap — usually 10-15 characters)
- Personalized vs global suggestions
- Browser caching: cache suggestions for previously typed prefixes (reduces server load 50%+)

---

## Design: Video Streaming Platform

**"Design a video streaming service like YouTube/Netflix"**

### Requirements
- Upload, process, and stream video
- Adaptive bitrate streaming
- Global availability (CDN)
- Scale: 1B videos, 100M DAU, 500 hours uploaded/minute

### Architecture
```
Upload Flow:
  Client → Upload Service → Object Storage (S3)
                                ↓
                    Transcoding Service (distributed workers)
                                ↓
                    Multiple resolutions → CDN

Streaming Flow:
  Client → CDN (edge) → Origin (if cache miss) → Object Storage
```

### Key Decisions

**Video processing pipeline:**
1. Upload raw video to object storage
2. Transcoding workers pull from queue
3. Encode to multiple resolutions (240p, 360p, 480p, 720p, 1080p, 4K)
4. Generate HLS/DASH manifests (segmented streaming)
5. Push to CDN edge locations

**Adaptive bitrate streaming (ABR):** Client measures bandwidth, requests appropriate quality segment. Seamless quality switching mid-playback.

**Storage optimization:**
- Hot storage: recent/popular videos on CDN + SSD
- Warm storage: older videos on HDD
- Cold storage: rarely accessed on Glacier/Archive

**Database:**
```
videos: { id, title, user_id, status, upload_url, thumbnail_url, duration, created_at }
video_segments: { video_id, resolution, segment_number, cdn_url }
```

### Trade-offs
- Pre-encode all resolutions vs encode-on-demand (cost vs latency)
- CDN cost vs user experience
- Copyright detection: Content ID system (compute-intensive)

---

## Back-of-Envelope Calculations

Every system design interview involves quick math. Memorize these:

### Key Numbers

| Metric | Value |
|--------|-------|
| 1 day | 86,400 seconds (~100K) |
| 1 month | ~2.5M seconds |
| QPS from DAU | DAU × avg_requests / 86400 |
| Peak QPS | ~2-3× average QPS |
| 1 KB | 1,000 bytes |
| 1 MB | 1,000 KB |
| 1 GB | 1,000 MB |
| 1 TB | 1,000 GB |

### Latency Numbers (2026)

| Operation | Time |
|-----------|------|
| L1 cache reference | 1 ns |
| L2 cache reference | 4 ns |
| RAM reference | 100 ns |
| SSD random read | 16 μs |
| HDD random read | 2 ms |
| Same datacenter round trip | 0.5 ms |
| Cross-continent round trip | 150 ms |

### Quick Estimation Template

**Example: "How much storage for Twitter?"**
- 500M users, 10% DAU = 50M active
- Average 2 tweets/day = 100M tweets/day
- Each tweet ~300 bytes (140 chars + metadata)
- Daily: 100M × 300B = 30GB/day
- Yearly: 30GB × 365 = ~11TB/year (text only)
- With media: ~10× = 110TB/year

---

## Related Repos

| Repo | Description |
|------|-------------|
| [devops-interview-questions](https://github.com/atryx/devops-interview-questions) | 100+ DevOps interview questions with answers |
| [kubernetes-interview-questions](https://github.com/atryx/kubernetes-interview-questions) | Deep Kubernetes interview prep |
| [ai-engineer-interview-questions](https://github.com/atryx/ai-engineer-interview-questions) | AI/ML engineer interview questions |
| [cloud-architect-interview-questions](https://github.com/atryx/cloud-architect-interview-questions) | Cloud architect interview prep |
| [what-they-dont-tell-you-about-kubernetes](https://github.com/atryx/what-they-dont-tell-you-about-kubernetes) | K8s gotchas from production |
| [backend-developer-roadmap-2026](https://github.com/atryx/backend-developer-roadmap-2026) | Backend engineering learning path |

---

## Contributing

Found a design question that's missing? Want to improve an existing one? PRs welcome!

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## License

[MIT](LICENSE)

---

**If this helped you prepare, give it a ⭐ — it helps others find it too.**

[![Sponsored by GitAds](https://gitads.dev/v1/ad-serve?source=atryx/system-design-interview-prep@github)](https://gitads.dev/v1/ad-track?source=atryx/system-design-interview-prep@github)
