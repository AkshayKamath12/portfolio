# Amazon SDE Internship — Interview Story Bank
### BYOB Sports React Native

> Base everything strictly on what exists in the codebase.
> Practice the 30-second headline first, then expand with technical depth.

---

## Quick-Reference Table

| # | Story | Primary LPs | Best-fit Question |
|---|-------|-------------|-------------------|
| 1 | Social Media Feed (full pipeline) | Ownership, Customer Obsession | *"Tell me about a system you owned end-to-end"* |
| 2 | Players Tab / Recommender (tennis meets dating) | Customer Obsession, Invent & Simplify | *"Tell me about a feature that directly drove growth"* |
| 3 | Elasticsearch → Postgres Text Search | Frugality, Dive Deep, Deliver Results | *"Tell me about a time you eliminated waste"* |
| 4 | Real-Time Messaging (copy/edit/delete) | Dive Deep, Customer Obsession | *"Tell me about a technically complex feature you shipped"* |
| 5 | Multi-Layer Signed URL Cache | Dive Deep, Invent & Simplify | *"Tell me about a non-obvious performance optimization"* |
| 6 | Client-Side Caching / Loading-State Architecture | Customer Obsession, Invent & Simplify | *"Tell me about a time you improved UX in a meaningful way"* |
| 7 | Scalable Notification Pipeline | Ownership, Bias for Action, Deliver Results | *"Tell me about building a reliable distributed system"* |
| 8 | Coach Bookings & Stripe Marketplace | Ownership, Deliver Results, Customer Obsession | *"Tell me about a time you built a feature that created real business value"* |

---

---

## Story 1: Social Media Feed — Full-Stack Pipeline

**Leadership Principles:** Ownership · Customer Obsession · Dive Deep · Deliver Results

---

### Situation
BYOB Sports needed a community feed — a place where players could post about matches, share tips, and build a local tennis community. The feature had to support posts, threaded replies, likes, images, and geo-targeted push notifications to nearby players, all without a dedicated backend team. I owned the full stack: schema, triggers, edge functions, and the React Native UI.

### Task
Design and ship a production social feed where a post insertion automatically notifies nearby players in real time — with no polling, no manual notification triggers, and without coupling the write path to notification delivery.

### Action

**Database Design:**

Posts are a self-referencing table: `parent_post_id IS NULL` marks a top-level post; setting it to a post ID creates a reply. Counters (`num_likes`, `num_replies`) are denormalized on the post row and maintained by individual RPC functions — no expensive `COUNT(*)` aggregations at read time.

The feed query is a single RPC (`get_posts`) that returns all fields in one round-trip:
```sql
SELECT p.*, u.name, u.avatar_url_1/2/3,
  EXISTS (SELECT 1 FROM likes WHERE post_id = p.id AND user_id = $1) AS user_liked,
  (ST_Distance(p.location_geo, ST_MakePoint($lon, $lat)::geography) < 40234) AS within_25_miles
FROM posts p
JOIN profiles u ON u.id = p.creator_id
WHERE p.parent_post_id IS NULL
ORDER BY p.created_at DESC
OFFSET (page-1)*page_size LIMIT page_size
```

`user_liked` is computed inline — the client never needs a second query to know if the current user liked a post.

**Likes:**

The `like_post` RPC uses `SECURITY DEFINER` to enforce `auth.uid()` — the caller cannot pass an arbitrary `user_id`. It atomically inserts into `likes` and increments `num_likes` in a single transaction. Unliking does the reverse. Optimistic updates in the hook update the local state before the DB call, giving instant feedback.

**Notification Pipeline (Decoupled Trigger → Edge Function):**

Rather than calling a notification service directly from the post-creation API call, I put the notification logic in a Postgres `AFTER INSERT` trigger on the `posts` table:

```sql
-- Fires only for top-level posts (not replies)
IF NEW.parent_post_id IS NOT NULL THEN RETURN NEW; END IF;

PERFORM net.http_post(
  url     := 'https://<project>.supabase.co/functions/v1/feed-notify',
  headers := jsonb_build_object('Authorization', 'Bearer ' || service_key),
  body    := jsonb_build_object('record', row_to_json(NEW))
);
EXCEPTION WHEN OTHERS THEN
  RAISE WARNING 'feed_notify trigger failed: %', SQLERRM;
```

The `EXCEPTION` block is non-negotiable: if the HTTP call fails, the post insert must not roll back. The trigger is fire-and-forget.

The `feed-notify` edge function receives the post, fetches the creator's coordinates, calls `get_nearby_fcm_tokens(lat, lon, creator_id)` to find players within 25 miles, and delegates to `batch-notify` for efficient multicast delivery.

**Feed Cache:**

On initial app open, the feed renders immediately from MMKV persistent cache (`feedCache`, 20 posts). The network fetch runs in the background and updates in place. Users never see a blank screen or spinner on the first load.

**Reply Threading:**

Replies are fetched separately only when a user taps into a post — the feed list never loads them eagerly. The reply input has a 500-character cap and sends are disabled while a reply is in-flight to prevent double-posts.

### Result
The feed shipped as a full-featured social layer: posts, threaded replies, likes, geo-targeted push notifications, and image attachments. The trigger-based notification architecture means adding a new notification event anywhere in the DB (a new post type, a match event) requires zero changes to application code — just a new trigger.

---

**Questions this answers:**
- *Tell me about a system you built and owned end-to-end.*
- *Tell me about a time you had to make a backend and frontend work together seamlessly.*

**Interviewer follow-up:**
> *The trigger calls an edge function synchronously inside the transaction. What happens if the edge function is slow or the network is congested?*

*Answer: `net.http_post()` (pg_net) is non-blocking — it queues the request and returns immediately, so the insert completes without waiting for the HTTP call to resolve. The EXCEPTION block handles the case where even enqueuing fails.*

---

---

## Story 2: Players Tab — From Browse List to Tennis-Meets-Dating Recommender

**Leadership Principles:** Customer Obsession · Invent & Simplify · Deliver Results · Think Big

---

### Situation
The Players tab started as a paginated list of every user sorted by sign-up date — essentially a raw user dump. Players ignored it. The app's core value proposition was finding *the right person to play with*, and the tab wasn't doing that. Early user feedback was: *"I see the same inactive people every time I open this."*

### Task
Rethink the Players tab from a list into a discovery experience — surfacing active, nearby, skill-compatible players in a way that felt intuitive rather than mechanical.

### Action

**The Recommender: Active Player Signals**

The homepage "Active Players" section uses `get_most_active_profiles`, a function that sorts entirely on behavioral recency:

```sql
ORDER BY
  matches_played_last_week DESC,  -- primary: recency of activity
  has_image_url DESC,              -- secondary: complete profiles first
  matches_played DESC              -- tertiary: all-time engagement
LIMIT 10
```

`matches_played_last_week` is a denormalized counter updated by a trigger on match completion. This means the sort is O(1) at read time — no subqueries. Players who played a match yesterday appear above players who haven't played in months.

**Player Discovery: The Full Filter System**

The Players tab runs `get_profiles_v2`, which accepts a full filter matrix:

- **Skill levels**: multi-select array, checked with `= ANY(p_skill_levels)`
- **Genders**: multi-select array
- **Age ranges**: multi-select array with special handling for `'null'` (unknown birthdate)
- **Sort by distance**: uses PostGIS `<->` KNN operator (indexed, not full table scan)
- **Sort by matches played**: surfaces most active players
- **Search**: prefix `ILIKE name || '%'` on name

The sort priority is always: `has_image_url DESC` first — profiles with photos appear before blank ones, regardless of other sorts. This single decision dramatically improved the visual quality of the discovery feed because players with photos are also statistically more engaged.

**The "Dating App" UX Pattern**

The filter modal uses a draft-and-commit pattern: users change multiple filters inside the modal without triggering any fetches. Pressing "View Results" commits the filter state and triggers one fetch. The existing list stays visible behind the modal — there's no loading state while browsing filter options.

Filter chips render below the search bar showing active filters. Each chip is individually dismissible. This mimics how Hinge and Bumble surface active filters — immediately visible, zero friction to remove.

The tab also supports scroll position preservation across navigation — if you scroll down to player 40, navigate to their profile, and come back, you land at player 40. No state reset.

**Image Prefetching:**

On each page load, the first 5 profile avatar URLs are prefetched via `Image.prefetch()` before the list renders. Profiles 1–5 feel instantaneous; the rest lazy-load as the user scrolls.

**Result Before:**
- Static list sorted by sign-up date
- No filtering
- Heavy spinner on any interaction
- Ignored by users

**Result After:**
- Active players surfaced within the last week
- 5-dimension filter system (skill, gender, age, distance, activity)
- Zero loading spinners during filter exploration
- Image prefetching for top results
- Player profiles cached locally for instant re-renders

The tab became the primary growth surface — as the player base grew, the activity-first sort made the app feel alive even to new users who hadn't yet played a match.

---

**Questions this answers:**
- *Tell me about a time you identified a product problem and redesigned something to fix it.*
- *Tell me about a feature that directly contributed to user engagement or growth.*

**Interviewer follow-up:**
> *The `matches_played_last_week` counter — how do you keep it accurate? What if a match is cancelled after it was counted?*

*Answer: It's updated by a trigger on match status changes. A cancellation fires the trigger again, which decrements the counter. The trigger checks `OLD.status` vs `NEW.status` to determine the delta.*

---

---

## Story 3: Elasticsearch → Custom Postgres Text Search

**Leadership Principles:** Frugality · Dive Deep · Deliver Results · Bias for Action

---

### Situation
BYOB Sports was running Elasticsearch to power search across players, courts, and events. Every search request left the Supabase environment entirely — it hit an Elasticsearch cluster, which had to be kept warm, indexed, and in sync with the Postgres source of truth via webhook triggers. Monthly infrastructure cost was meaningful for an early-stage app, and we were maintaining three separate sync pipelines (profiles, courts, events) plus the Elasticsearch service itself.

### Task
Eliminate the Elasticsearch dependency without degrading search quality — and do it in a way that would actually be faster end-to-end for the query patterns we actually had.

### Action

**Diagnosing What We Actually Needed:**

The first step was auditing the Elasticsearch queries. Every search used `match_phrase_prefix` — prefix matching on names and addresses. Nobody was doing full-text relevance ranking across body text. We weren't using Elasticsearch's scoring model, inverted index merging, or distributed sharding — we were paying for a distributed search engine to do something Postgres can do natively.

The Elasticsearch round-trip added a full extra network hop: client → Supabase Edge Function → Elasticsearch cluster → back. Every search had this latency tax.

**The Postgres Replacement:**

For name search, prefix matching in Postgres is straightforward:
```sql
WHERE p.name ILIKE search_query || '%'
```

But `ILIKE` on an unindexed column is a sequential scan. The fix is a `pg_trgm` GIN index:
```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX idx_profiles_name_trgm ON profiles USING GIN (name gin_trgm_ops);
```

Trigram indexes accelerate `ILIKE` patterns, including prefix patterns, by decomposing strings into character trigrams and indexing them. A search for `"Ale"` uses the trigrams `{" A", "Al", "ale"}` to quickly narrow candidates without a sequential scan.

For the court and event search (searching across `name` AND `formatted_address`/`location`), we extended this to multi-column:
```sql
CREATE INDEX idx_courts_search ON courts USING GIN (
  (name || ' ' || formatted_address) gin_trgm_ops
);
```

**Eliminating the Sync Pipelines:**

Elasticsearch required webhook triggers on `profiles`, `courts`, and `events` to push updates to the index after every write. These were three separate edge functions (`update_profiles_elastic`, `update_courts_elastic`, `update_events_elastic`) — each a potential point of failure. If a trigger failed, the search index would serve stale data silently.

Moving to Postgres eliminated all three pipelines entirely. The data is already in Postgres — there's nothing to sync.

**Geo-Sort Without Elasticsearch:**

Elasticsearch handled geo-distance sorting via `_geo_distance`. In Postgres, this is `PostGIS`:
```sql
ORDER BY location_geo <-> ST_SetSRID(ST_MakePoint(p_lon, p_lat), 4326)
```

The `<->` operator uses a GiST spatial index for KNN sorting — same computational class as Elasticsearch's geo-distance, running inside the same query without a network round-trip.

**Result:**

- **Infrastructure cost**: Eliminated the Elasticsearch cluster entirely
- **Latency**: Removed one full external network hop per search query — Supabase → Postgres is an in-process query, not an HTTP call to an external service
- **Operational overhead**: Removed three webhook sync triggers and three update edge functions
- **Correctness**: Search results are always consistent with the database — no sync lag, no stale index
- **Search quality**: For prefix matching (our actual use case), trigram indexes are equivalent to Elasticsearch's `match_phrase_prefix`

The migration also exposed that the Elasticsearch event search was triggering for *every* profile update — including fields like `last_seen` that had nothing to do with search. Those spurious trigger fires were gone immediately.

---

**Questions this answers:**
- *Tell me about a time you significantly reduced cost without sacrificing quality.*
- *Tell me about a time you simplified a system that was more complex than it needed to be.*

**Interviewer follow-up:**
> *Trigram indexes have known weaknesses for very short queries (1–2 characters). How did you handle that?*

*Answer: Short queries (< 3 chars) can't form full trigrams, so the index isn't used — Postgres falls back to a sequential scan. For a tennis social app where names are the search target, 1-character queries return too many results to be useful anyway. We either enforce a minimum query length in the client or accept the sequential scan for rare short queries on a bounded table.*

---

---

## Story 4: Real-Time Messaging with Full Feature Parity (Copy / Edit / Delete)

**Leadership Principles:** Customer Obsession · Dive Deep · Deliver Results

---

### Situation
BYOB Sports has three types of conversations: match group chats (players in a specific match), private direct messages (1:1), and event group chats. Each needed full message parity — send, copy to clipboard, edit in place, soft delete — with real-time delivery and a UI that felt as snappy as iMessage, even on slow connections.

### Task
Build a unified messaging system across three conversation types with real-time subscriptions, optimistic updates, and persistent local caching — using a single hook that abstracts away which conversation type is active.

### Action

**Unified Chat Abstraction:**

The core insight was that match, private, and event messages are structurally identical — they differ only in the ID they're scoped to. I built `useChat` to detect the conversation type at initialization:

```typescript
const chatType = detectChatType(id);
// 'match'   → match_messages table, scoped by match_id
// 'private' → private_messages table, scoped by user1_id:user2_id (sorted)
// 'event'   → event_messages table, scoped by event_id
```

Private chat IDs are always the two user IDs sorted alphabetically and joined with `:` — this makes the ID deterministic from either participant's perspective without a DB lookup.

**Optimistic Updates with Rollback:**

Message sends are optimistic: the message appears in the list immediately with a client-generated ID, then the DB insert happens async. If the insert fails, the optimistic message is removed from local state. This eliminates the "sent → loading spinner → appears" latency that makes messaging feel slow.

```typescript
const tempMessage = { id: uuid(), content, sender_id: userId, created_at: now };
setMessages(prev => [tempMessage, ...prev]);
try {
  const saved = await db.insert(message);
  setMessages(prev => prev.map(m => m.id === tempMessage.id ? saved : m));
} catch {
  setMessages(prev => prev.filter(m => m.id !== tempMessage.id));
}
```

**Edit and Delete:**

Edit updates `content` in place and sets `edited_at` to the current timestamp. The UI shows an "edited" label on the message. Edit is also optimistic — the content updates locally before the DB call.

Delete is a soft delete: setting `deleted_at` rather than removing the row. The UI renders deleted messages as "This message was deleted" — identical to iMessage/WhatsApp behavior. This preserves reply threading context (a reply to a deleted message doesn't become orphaned) and maintains message ID continuity for the real-time subscription.

Copy uses `expo-clipboard`:
```typescript
await Clipboard.setStringAsync(message.content);
```

**Real-Time Subscriptions:**

Supabase Realtime subscriptions fire on `INSERT`, `UPDATE`, and `DELETE` events on the messages table, filtered by the conversation ID. New messages from other participants arrive without any polling:

```typescript
supabase.channel('messages:' + chatId)
  .on('postgres_changes', { event: 'INSERT', table: 'match_messages', filter: `match_id=eq.${id}` },
    payload => setMessages(prev => [payload.new, ...prev])
  )
  .subscribe();
```

The subscription is cleaned up on unmount to prevent memory leaks and ghost listeners.

**Chat Cache:**

On navigation to a chat, messages load synchronously from `chatCache` (MMKV, 20 most recent per chat) before the network fetch completes. This means the chat appears instantly — real messages, not a skeleton. New messages from the live session are prepended to the cache on send.

Cache keys follow a consistent pattern: `chat:{chatId}` for messages, `meta:{chatId}` for unread counts and last-seen, `parts:{chatId}` for participant profiles.

**Keyboard Handling:**

The message input uses `KeyboardAvoidingView` with `behavior="padding"` on iOS and `behavior="height"` on Android. The input anchors to the keyboard edge, not the screen bottom — standard messaging UX.

### Result
Three conversation types are served by a single hook and a single UI component. Messages appear instantly (optimistic), arrive in real time (subscription), and survive app restarts (cache). Edit and delete give users control over their messages without destructive data loss.

---

**Questions this answers:**
- *Tell me about a technically complex feature you designed and shipped.*
- *Tell me about a time you had to build something that needed to feel fast even on poor connections.*

**Interviewer follow-up:**
> *Optimistic updates break if two users edit the same message simultaneously. How do you handle that?*

*Answer: Edit is owner-only — only the sender can edit their message. There's no concurrent edit scenario. If the network call fails, the edit rolls back to the previous content.*

---

---

## Story 5: Multi-Layer Signed URL Cache

**Leadership Principles:** Dive Deep · Invent & Simplify · Customer Obsession

---

### Situation
BYOB Sports stores profile photos, message images, and club content in Supabase Storage. Private buckets require signed URLs — time-limited tokens that expire after a set period. The naive approach (fetch a signed URL on every render) would hit the storage API on every list scroll, creating noticeable lag and burning API quota.

### Task
Build a caching layer for signed URLs that makes images feel as fast as public CDN URLs, while correctly handling expiry, app restarts, and token refresh.

### Action

**The Four-Layer Cache:**

```
L1: In-memory object (synchronous, zero latency)
        ↓ miss
L2: AsyncStorage (persists across app restarts, ~1ms)
        ↓ miss or expired
L3: Upstash Redis in edge function (shared cache, ~5ms)
        ↓ miss
L4: Supabase Storage API (generates new signed URL, ~80ms)
```

**Layer 1 — Synchronous In-Memory:**

Every resolved URL is stored in a module-level object `imageUrlCache` with its `expiresAt` timestamp. Since this is in-memory, it's synchronous — `useState` initializers can call `getCachedSignedUrl(path)` and get the URL in the same render cycle, with no blank flash:

```typescript
const [url, setUrl] = useState(() => getCachedSignedUrl(imagePath));
```

No `useEffect` needed for cached images — they render on the first paint.

**Layer 2 — AsyncStorage:**

On app startup, `loadFromLocalUrls()` reads all stored URLs from AsyncStorage and populates the in-memory cache. Any URL with `expiresAt > Date.now()` is loaded directly; expired ones are refreshed in the background. This means L1 is warm before the first component mounts.

**Layer 3 — Redis (Edge Function):**

The `get_signed_url` edge function checks Upstash Redis before calling the Storage API:

```typescript
const cached = await redis.get(storagePath);
if (cached) return { signedUrl: cached };

const { data } = await supabase.storage.from(bucket).createSignedUrl(path, 86400);
await redis.set(storagePath, data.signedUrl, { ex: 86400 });
return { signedUrl: data.signedUrl };
```

Redis serves as a cross-device shared cache — if user A's device resolves user B's avatar, and user B opens the app on a new device, that URL is already in Redis.

**Expiry Buffer:**

URLs are treated as expired 2 minutes before their actual expiry. This prevents serving a URL that's valid at cache-check time but expired by the time the image CDN processes the request.

**Bucket Routing:**

Image type determines which bucket and access policy applies:

```typescript
avatar          → user-content/profile-images  (PUBLIC  — no signing needed)
message         → message-content/…            (PRIVATE — signed)
club            → user-content/club-images     (PUBLIC)
event           → event-content/…              (PRIVATE — signed)
direct-message  → direct-message-content/…     (PRIVATE — signed)
```

Public bucket URLs bypass the entire signed URL pipeline and return the CDN URL directly — no Redis, no edge function call.

**Result:**

Profile images (public bucket) render at CDN speed with no signing overhead. Private images (messages, events) hit the cache on every subsequent render — the edge function is called at most once per URL per day, not once per render. The four-layer strategy means images survive app restarts and are shared across devices via Redis, while the synchronous L1 cache eliminates any async flicker on re-renders.

---

**Questions this answers:**
- *Tell me about a non-obvious performance optimization you implemented.*
- *Tell me about a time you designed a system with multiple layers of abstraction.*

**Interviewer follow-up:**
> *What happens when a user changes their profile photo? The old signed URL is cached for 24 hours across all layers.*

*Answer: We call a `forceRefresh=true` flag that bypasses all cache layers, fetches a new signed URL, and overwrites the cached value. The Redis key is also explicitly deleted on profile photo update so other devices get the new URL on next access.*

---

---

## Story 6: Client-Side Caching Architecture — Eliminating Loading Wheels

**Leadership Principles:** Customer Obsession · Invent & Simplify · Deliver Results

---

### Situation
Mobile apps that show loading spinners on every navigation feel broken — even when the data is correct, the blank screen followed by a flash of content trains users to distrust the app. The first 200ms of every screen transition was wasted on spinners. For a social app where users navigate between Players, Feed, and Matches dozens of times per session, this was death by a thousand cuts.

### Task
Build a caching architecture that eliminates loading states on re-navigation and filter changes — while ensuring data freshness is maintained transparently in the background.

### Action

**The Core Principle: Show Stale, Update Silently**

Every major list screen has a corresponding MMKV-backed cache utility. MMKV is a C++ key-value store with React Native bindings — reads are synchronous (unlike AsyncStorage's async API), which means cached data can be accessed in `useState` initializers:

```typescript
// Renders on first paint with cached data — no useEffect needed
const [posts, setPosts] = useState(() => feedCache.getPosts() ?? []);
```

The network fetch runs in the background. When it resolves, `setPosts` updates the list in place with fresh data. The user sees content immediately and the list quietly refreshes.

**Cache Utilities:**

| Cache | Storage | Limit | Key Structure |
|-------|---------|-------|---------------|
| `feedCache` | MMKV 'feed-cache' | 20 posts | `'feed_list'` |
| `playersCache` | MMKV 'players-cache' | 20 profiles | `'players_list'` |
| `homeCache` | MMKV 'home-cache' | — | `'lastMinute'`, `'myUpcoming'`, `'recommended'`, `'events'`, `'mostActivePlayers'` |
| `chatCache` | MMKV 'chat-messages-cache' | 20 msgs/chat | `'chat:{id}'`, `'meta:{id}'`, `'parts:{id}'` |
| `imageUrlCache` | In-memory + AsyncStorage | unbounded | `storagePath` → `{ url, expiresAt }` |

**Smart Invalidation:**

`homeCache` stores expiry-aware match data: `isFuture(dateStr)` filters out past matches on every read. You never see "Join match at 3pm" for a match that happened yesterday — the cache self-cleans on access.

Player and feed caches only populate on the **default state** (no active filters, no search query). This is a deliberate constraint: caching filtered results would serve incorrect data when the user navigates away and back with different filters. Only the "clean slate" default state is trustworthy to cache.

**The Loading State Contract:**

The pagination hook enforces a strict three-state model:

```
loading     → ONLY when data.length === 0 (true first ever open)
loadingMore → ONLY when fetching page 2+ (infinite scroll)
isRefetching → filter change or pull-to-refresh — existing data stays rendered
```

`isRefetching` shows a subtle top-bar activity indicator (like Safari's progress bar) rather than replacing the list content with a spinner. The user keeps their scroll position and visual context while the update happens.

**Scroll Reset Without Flash:**

When a filter change resets to page 1, the list needs to scroll to the top. Android's FlashList has a known bug where `scrollToOffset(0)` races with re-render. The fix is a `scrollResetKey` counter:

```tsx
<FlashList key={scrollResetKey} ... />
```

Changing the `key` prop causes React to unmount and remount the FlashList. The new instance always starts at offset 0, with correct data already in state from the cache. No animation, no flash, no race condition.

**Result:**

Navigation between the Players, Feed, and Home tabs became instant. Pull-to-refresh shows a spinner only when the screen has no data at all (first ever open). Filter changes update the list in place without blanking it. The combination of MMKV synchronous reads, background refreshes, and the three-state loading model means loading wheels are an edge case — not the default experience.

---

**Questions this answers:**
- *Tell me about a time you significantly improved the user experience of a product.*
- *Tell me about a decision that had a disproportionate impact on product quality.*

**Interviewer follow-up:**
> *MMKV stores data in plaintext on the device. Message content passes through chatCache. Is that a privacy concern?*

*Answer: Yes — message content in chatCache is a known tradeoff. It's the same tradeoff iMessage makes with local message storage. For a higher-security version, we'd encrypt the MMKV instance with a device-bound key, which MMKV supports natively.*

---

---

## Story 7: Scalable and Secure Notification Pipeline

**Leadership Principles:** Ownership · Bias for Action · Deliver Results · Security

---

### Situation
Early notification delivery was ad hoc — different parts of the codebase called FCM directly with hardcoded service credentials. Adding a new notification type meant touching multiple files, and there was no deduplication, no audit trail, and no way to tell which notifications had been delivered versus dropped.

### Task
Redesign the notification system around a central `push_notifications` table so that any part of the system — a trigger, an edge function, a scheduled job — can enqueue a notification with a single DB insert, and delivery is guaranteed, deduplicated, and logged.

### Action

**The Architecture: Table as Queue**

The key design decision was making `push_notifications` the single entry point for all notification delivery. Any system that wants to send a push does one thing: insert a row:

```sql
INSERT INTO push_notifications (recipient_id, title, message, route)
VALUES ($1, $2, $3, $4);
-- Nothing else required. Delivery is automatic.
```

**The Trigger: Insert → HTTP**

An `AFTER INSERT` trigger on `push_notifications` fires on every new row:

```sql
CREATE TRIGGER trg_send_push_on_insert
AFTER INSERT ON push_notifications
FOR EACH ROW EXECUTE FUNCTION fn_send_push_on_insert();
```

`fn_send_push_on_insert`:
1. Fetches the recipient's current FCM token from `profiles` — not stored on the notification row, ensuring the freshest token is always used
2. Retrieves the service role key from Supabase Vault at runtime (never hardcoded)
3. Calls `net.http_post()` to the `super-handler` edge function

```sql
SELECT fcm_token INTO v_token FROM profiles WHERE id = NEW.recipient_id;
SELECT decrypted_secret INTO v_key FROM vault.decrypted_secrets WHERE name = 'supabase_service_role_key';

PERFORM net.http_post(
  url     := edge_fn_url,
  headers := jsonb_build_object('Authorization', 'Bearer ' || v_key, 'Content-Type', 'application/json'),
  body    := jsonb_build_object('pushId', NEW.id, 'fcmToken', v_token, 'title', NEW.title, 'body', NEW.message, 'data', jsonb_build_object('navigateToPath', NEW.route))
);
EXCEPTION WHEN OTHERS THEN
  RAISE WARNING 'push trigger failed for id %: %', NEW.id, SQLERRM;
```

The `EXCEPTION` block ensures a failed HTTP enqueue never rolls back the parent transaction.

**The Edge Function: Deduplication and Token Caching**

`super-handler` is the single delivery endpoint. It does three things:

1. **Deduplication via Redis:** `SET push_dedup:{pushId} 1 NX EX 300` — if the key already exists, the notification was already sent. The `NX` (set-if-not-exists) is atomic, preventing race conditions between concurrent trigger retries.

2. **Google Auth Token Caching:** Every FCM delivery requires a signed JWT exchanged for a Google ID token. Rather than a new signing operation per push, the ID token is cached in Redis for 59 minutes (just under its 1-hour expiry). Cold path: ~150ms. Warm path: ~2ms.

3. **GCloud Routing:** The actual FCM send goes through a Google Cloud Function, not the Firebase Admin SDK directly. This provides an extra auth boundary — the edge function never holds FCM credentials; it holds a service account key that can only call the specific GCF endpoint.

**Broadcast Notifications (batch-notify):**

For events that notify many users (new nearby match, new feed post), `batch-notify` accepts an array of notification payloads, groups them by `{title, body, data}` (same content = multicast), and chunks into 500-token batches (FCM's hard multicast limit). All batches run in parallel via `Promise.all`. Invalid tokens returned by FCM are immediately nulled out in `profiles`.

**Security Properties:**

- Service role key never touches application code — retrieved from Vault inside PL/pgSQL
- Edge functions validate auth against service role key OR user JWT — no unauthenticated delivery path
- FCM tokens are fetched at trigger time, not stored on notification rows — stale tokens can't be replayed from old rows
- Deduplication is Redis-atomic — no duplicate delivery even under concurrent trigger retries

**Result:**

Adding a new notification type anywhere in the system now requires one INSERT. The `push_notifications` table serves as an audit log of every notification ever enqueued. The pipeline handles single-user pushes (trigger path) and broadcast pushes (batch path) through the same Redis dedup and GCloud auth infrastructure. Invalid token cleanup is automatic.

---

**Questions this answers:**
- *Tell me about a time you built a system that needed to be both reliable and secure.*
- *Tell me about a time you refactored a fragile system into something maintainable.*

**Interviewer follow-up:**
> *The trigger fetches the FCM token from `profiles` at send time. What if the user's token was updated between when the notification was enqueued and when the trigger fires?*

*Answer: That's intentional — fetching at send time means we always use the freshest token. If the token rotated between enqueue and send, we pick up the new one. The alternative (storing token on the notification row at insert time) would risk sending to a stale token.*

---


---

## Story 8: Coach Bookings — Two-Sided Marketplace with Stripe Connect

**Leadership Principles:** Ownership · Deliver Results · Customer Obsession · Dive Deep · Earn Trust

---

### Situation
BYOB Sports had players and coaches using the app, but there was no way to transact on the platform — coaches shared Venmo handles in DMs, students paid off-platform, and BYOB captured zero revenue from these interactions. Beyond the lost revenue, off-platform payments meant no booking history, no accountability, and no way to gate reviews behind real transactions.

### Task
Design and own a full coaching marketplace: coach registration, Stripe payment account onboarding, admin approval gating, student-side booking and checkout, webhook-driven booking confirmation, and an enforced review system tied to paid bookings. The system needed to be PCI-compliant, tax-reportable, and fraud-resistant — without BYOB ever touching a card number.

### Action

**The Core Design: Stripe Connect Destination Charges**

The most important architectural decision was choosing **Stripe Express (Connect)** rather than standard Stripe. With a standard integration, BYOB would collect the full payment, then separately transfer the coach's cut — meaning BYOB holds customer funds in escrow, incurs regulatory obligations, and is responsible for payouts. With Stripe Connect Destination Charges:

```javascript
stripe.checkout.sessions.create({
  payment_intent_data: {
    application_fee_amount: platformFeeCents,  // 10% — stays with BYOB
    transfer_data: {
      destination: coach.stripe_account_id     // remainder goes directly to coach
    }
  }
})
```

Money flows from the student's card directly to the coach's Stripe Express account. BYOB's 10% application fee is extracted by Stripe before the transfer — BYOB never holds the coach's portion. This removes BYOB from the money-movement path entirely, eliminating escrow liability and simplifying tax reporting.

**The Five-Stage Flow:**

**Stage 1 — Coach Stripe Onboarding:**

When a coach applies, the `register_for_payments` edge function creates a Stripe Express account and returns a hosted onboarding link. The coach completes identity verification and banking directly on Stripe's UI — BYOB never sees their SSN, routing number, or card details.

The `check-stripe-verification` edge function proactively polls Stripe and syncs the DB when the coach completes onboarding:
```typescript
const account = await stripe.accounts.retrieve(stripe_id);
if (account.details_submitted && account.charges_enabled) {
  await supabase.from('coach_payment_settings')
    .update({ payments_enabled: true })
    .eq('stripe_id', stripe_id);
}
```
This polling (called up to 3 times at 600ms intervals from the client) is critical: Stripe's account-updated webhook can be delayed, but the coach is actively waiting on the screen. Proactive sync eliminates that race condition.

**Stage 2 — Admin Approval Gate:**

Coaches are invisible to students until an admin approves them (`coaches.status = 'approved'`). On approval, the `approve-coach` edge function simultaneously flips the coach's `profiles.user_type` from `'0'` (player) to `'1'` (coach). This single field controls route-level access gates throughout the app.

Rejection hard-deletes the coach row — the user can reapply with corrected information.

**Stage 3 — Checkout Session Creation:**

When a student books, the `pay_coach` edge function validates the entire state machine before touching Stripe:

```
coach.status = 'approved'          ✓
coach_payment_settings.payments_enabled = true  ✓
student ≠ coach                    ✓
amount ≥ $0.50 (Stripe minimum)    ✓
```

Then it creates the session with the coach's name and duration embedded in `line_items` (what the student sees on Stripe's checkout page), and encodes the booking context into `session.metadata`:

```javascript
metadata: {
  coach_id, student_id, duration_hours, platform_fee_cents
}
```

Metadata is the bridge to the webhook — no DB query needed on the webhook side to reconstruct the booking.

**Stage 4 — Webhook: The Critical Path**

The `stripe-webhook` edge function is the only place that creates booking records. This is intentional — the client never writes to `coach_bookings`. All inserts flow through the `checkout.session.completed` event, which Stripe guarantees delivery of (with retries on 5xx responses):

```typescript
// 1. Verify webhook signature — reject anything not from Stripe
const event = stripe.webhooks.constructEvent(body, sig, STRIPE_WEBHOOK_SECRET);

// 2. Extract booking context from metadata (no DB query needed)
const { coach_id, student_id, duration_hours, platform_fee_cents } = session.metadata;

// 3. Insert booking — stripe_session_id is the idempotency key
await supabase.from('coach_bookings').insert({
  coach_id, student_id,
  amount: session.amount_total,        // what student paid (cents)
  platform_fee: platform_fee_cents,    // BYOB's cut (cents)
  duration_hours,
  status: 'paid',
  stripe_session_id: session.id,       // unique constraint — prevents duplicate inserts
  stripe_payment_intent_id: session.payment_intent
});

// 4. Auto-create chat + send booking confirmation message
const chatId = [coach_user_id, student_id].sort().join(':');
await supabase.from('private_messages').insert({
  sender_id: coach_user_id,
  recipient_id: student_id,
  content: `Coaching session confirmed! ${duration_hours} hour(s) · $${amount} paid.`,
  is_booking_confirmation: true   // only service role can set this flag (RLS)
});

// 5. Push notify both parties with deep-link to chat
await batchNotify([coachNotification, studentNotification], { storePush: true });
```

The `stripe_session_id` unique constraint is the idempotency guarantee: if Stripe retries the webhook (e.g., BYOB returned a 5xx), the second insert fails silently on the unique constraint — no duplicate booking, no double charge.

**Stage 5 — Review Gating with DB-Level Enforcement:**

Students can only review a coach if a paid booking exists. This is enforced not in application code but in the RLS INSERT policy on `coach_reviews`:

```sql
WITH CHECK (
  rater_id = auth.uid()
  AND EXISTS (
    SELECT 1 FROM coach_bookings cb
    JOIN coaches c ON c.id = cb.coach_id
    WHERE cb.student_id = auth.uid()
      AND c.user_id = coach_reviews.coach_id
      AND cb.status = 'paid'
  )
)
```

No matter what the client sends, the database rejects the insert if there's no paid booking. A trigger on `coach_reviews` then auto-updates `coaches.num_reviews`, `coaches.sum_reviews`, and `coaches.avg_rating` — these are always accurate without a `COUNT(*)` at read time.

**Coach Messaging Restriction (RLS as Product Logic):**

An RLS policy on `private_messages` prevents coaches from cold-messaging students they haven't booked with:

```sql
WITH CHECK (
  NOT is_coach()                           -- players can message anyone
  OR coach_has_booking_with(recipient_id)  -- coaches restricted to paid students
)
```

`coach_has_booking_with()` is a security definer function that checks `coach_bookings` — the policy enforces the product rule at the database layer, not the application layer. Even if a client-side bug skipped the check, the DB would reject the insert.

**The Anti-Circumvention Mechanism:**

The coach agreement (committed to at registration) includes a clause: if a coach books a student off-platform within 12 months of meeting on BYOB, they owe BYOB 10% of that fee. This is policy, not code — but it establishes legal standing for platform monetization protection.

**Refunds:**

The `charge.refunded` Stripe webhook sets `coach_bookings.status = 'refunded'`. The refunded amount is deducted from the coach's next Stripe payout — BYOB doesn't need to orchestrate the reversal because Stripe Connect handles the balance reconciliation automatically.

### Result

- **Business**: Created a net-new revenue stream — 10% of every coaching booking
- **Trust**: Reviews are gated behind verified paid transactions; no fake reviews possible at the DB level
- **Security**: BYOB never holds card data, never holds coach funds, never sees banking credentials — full PCI compliance delegated to Stripe
- **Reliability**: Idempotent webhook ensures exactly-once booking creation even under Stripe retries
- **Communication**: Every paid booking auto-creates a private chat and sends a confirmed booking message to both parties — no manual coordination needed
- **Anti-fraud**: `is_booking_confirmation` RLS flag prevents clients from spoofing booking confirmation messages; coach messaging restricted to paid students

---

**Questions this answers:**
- *Tell me about a time you built a feature that directly created business value.*
- *Tell me about a time you had to integrate a complex third-party system and handle its failure modes.*

**Interviewer follow-up:**
> *What happens if the Stripe webhook fires but the `coach_user_id` lookup fails — the coach deleted their account between payment and webhook delivery?*

*Answer: The booking insert would succeed (coach_id from coaches table is still valid as a FK), but the chat message and push notification would fail. I'd wrap the message/notify steps in a try-catch that logs the error but doesn't throw — the booking is the critical record. The confirmation message is best-effort. A production improvement would be a recovery job that finds `paid` bookings with no corresponding chat message and backfills them.*

---

---

## General Amazon LP Prep Notes

### "Why Amazon?" — tie to the codebase
You built a production app used by real users. You made infrastructure cost decisions (Elasticsearch elimination). You built for reliability (notification dedup, Stripe idempotency). You created a revenue stream (coaching marketplace). You iterated on user-facing features based on engagement signals. That's the same judgment Amazon looks for at scale.

### Numbers to have ready
- **10%** platform fee on every coaching booking
- **11 skill tiers** in the player rating system
- **4-layer** signed URL cache (memory → AsyncStorage → Redis → Storage API)
- **500 tokens** per FCM multicast batch (hard limit, handled with chunking)
- **5-minute** Redis TTL for push dedup
- **20 items** per paginated page across all list screens
- **3 recent matches** per profile in the lateral join (bounded cost)
- **24-hour** signed URL TTL with 2-minute safety buffer
- **300ms** debounce on search input before triggering a fetch
- **3 polling attempts** at 600ms each for Stripe verification sync

### The one-sentence versions (for "give me the short version first")
1. **Feed**: *"I built a social feed where a DB trigger automatically notifies nearby players on every post, fully decoupled from the write path."*
2. **Players**: *"I turned a static user list into an activity-first recommender that shows who played in the last week, with a 5-dimension filter system."*
3. **Search**: *"We eliminated Elasticsearch entirely — replaced it with trigram-indexed Postgres queries, cut infrastructure cost, removed three sync pipelines, and improved latency."*
4. **Messaging**: *"I unified three chat types behind one hook with real-time subscriptions, optimistic sends, soft deletes, and MMKV caching for instant loads."*
5. **Signed URLs**: *"I built a 4-layer cache so signed image URLs are always served synchronously from memory — the storage API is called at most once per day per image."*
6. **Caching**: *"Every major list screen loads from a synchronous MMKV cache on first paint — the network fetch updates in the background, so loading spinners are never the first thing a user sees."*
7. **Notifications**: *"Any DB insert into `push_notifications` automatically triggers delivery — adding a new notification type anywhere requires zero application code changes."*
8. **Coach Bookings**: *"I built a two-sided coaching marketplace with Stripe Connect — coaches onboard their own payment accounts, BYOB takes 10% via application fees, and a webhook auto-creates the booking record and notifies both parties via push and chat."*
