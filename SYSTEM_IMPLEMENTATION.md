# Nucleus (`nucleus-notes`) — Technical Implementation Specification

**Document Purpose:** Definitive engineering specification for implementing Nucleus across the Home PC server, private network transport, and cross-platform client application.  
**Constraint Baseline:** 100% open-source stack, $0/month recurring infrastructure cost, zero third-party cloud dependencies, offline-first operation.

---

## 1. System Topology & Network Security Architecture

### 1.1 Hub-and-Spoke Deployment Model
* **Central Hub (Home Server):** An always-on personal PC running a Python 3.x asynchronous web service (**FastAPI**), a single-file relational database (**SQLite**), and a local content-addressed binary file directory.
* **Client Spokes:** A **React** Progressive Web App (**PWA**) installed on Windows, Linux, Android, and desktop web browsers, persisting state locally in **IndexedDB** via **Dexie.js**.
* **Communication Rules:** Clients never communicate with each other directly. All synchronization flows exclusively between an individual client and the Home Server Hub.

### 1.2 Private Encrypted Transport & Internal HTTPS
Because modern browsers enforce strict Secure Context (`HTTPS`) requirements for Progressive Web App Service Workers, IndexedDB persistence, and clipboard/media APIs, the system must provide valid TLS encryption without exposing the Home Server to the public internet:
1. **Network Overlay:** **Raw WireGuard** establishes an encrypted peer-to-peer subnet between the Home Server and all authorized client devices. The Home Server's firewall must block all incoming application traffic from public network interfaces, accepting HTTP/HTTPS requests strictly on the private WireGuard interface.
2. **Dynamic DNS Resolution:** A scheduled client or router daemon updates a free **deSEC.io** (`dedyn.io`) domain record whenever the home ISP rotates the public IP address, ensuring remote WireGuard peers can always locate the home gateway.
3. **Reverse Proxy & TLS Termination:** **Caddy** runs on the Home Server listening exclusively on the WireGuard IP address. Caddy uses the **deSEC ACME DNS-01** challenge plugin to automatically obtain and renew trusted Let's Encrypt TLS certificates without requiring inbound port 80/443 access from the public internet. Caddy terminates HTTPS and reverse-proxies API and media traffic locally to the FastAPI process.

---

## 2. Canonical Data Model & Persistence Rules

Both the server (**SQLite** in Write-Ahead Logging mode) and client (**Dexie.js**) must mirror an identical logical schema using **UUIDv4** primary keys generated on the client at creation time. Generating UUIDs client-side guarantees zero ID collisions during offline creation.

### 2.1 Core Entities

#### A. `nodes` (Unified Hierarchy Table)
All textual content—calendar anchors, stream bullets, and Topic hubs—resides in this single table:
* **`id` (UUID, PK):** Immutable unique identifier.
* **`node_type` (Enum):** `DAY`, `BULLET`, or `TOPIC`.
* **`parent_id` (UUID, Nullable, FK -> `nodes.id`):**
  * For `DAY` and `TOPIC` nodes: Always `NULL` (they act as tree roots).
  * For `BULLET` nodes: Points to a `DAY` node, a `TOPIC` node, or another `BULLET` node. Circular parent references must be strictly rejected at both the client and server validation layers.
* **`rank` (IEEE 754 Double-Precision Float):** Determines sibling ordering under the same `parent_id`.
  * Inserting between two siblings assigns the midpoint average of their ranks.
  * Prepending or appending adds/subtracts a fixed step (e.g., `1024.0`).
  * If float precision saturation ever reduces the gap between adjacent ranks below `0.00001`, the client triggers a localized sibling rebalance (reassigning clean `1024.0` intervals to that parent's immediate children) and queues those updated ranks in the sync outbox.
* **`day_key` (String, Nullable, Indexed):** Populated strictly for `DAY` nodes in `YYYY-MM-DD` format (unique constraint) to prevent duplicate daily roots across offline devices. If two offline devices create today's `DAY` node independently, they reconcile by mapping to the canonical `DAY` record for that `day_key` during sync.
* **`content` (Text / Serialized Lexical JSON):** Stores both the rich-text state and a plain-text search extract for fast indexing.
* **`is_collapsed` (Boolean):** UI state flag indicating whether descendant bullets are folded.
* **`is_archived` (Boolean):** Soft-deletion/archival flag. Hard deletion is avoided for synced nodes to preserve referential integrity and history logs; instead, deleted nodes are marked archived (`deleted_at` timestamp) and hidden from active views.
* **`created_at` / `updated_at` (UTC ISO-8601 Timestamps):** Used for audit trails and field-level conflict resolution.

#### B. `topic_links` (Conceptual Graph Edges)
Represents directed relationships from a source node to a target Topic:
* **`id` (UUID, PK):** Unique link identifier.
* **`source_node_id` (UUID, FK -> `nodes.id`):** Must be a `BULLET` or `TOPIC` node. Linking any node implicitly includes its entire descendant subtree dynamically via tree traversal; child bullets are **not** duplicated into `topic_links`.
* **`target_topic_id` (UUID, FK -> `nodes.id`):** Must be a `TOPIC` node. Self-links (`source_node_id == target_topic_id`) and duplicate active links between the same pair are prohibited.
* **`comment` (Text, Nullable):** Optional user annotation describing why the connection exists, rendered directly on graph edges.
* **`created_at` / `updated_at` / `deleted_at` (UTC Timestamps):** Tracks edge lifecycle.

#### C. `topic_history` (Append-Only Audit Ledger)
An immutable log recording the structural evolution of every Topic:
* **`id` (UUID, PK):** Unique event identifier.
* **`topic_id` (UUID, FK -> `nodes.id`):** The primary Topic affected by the event.
* **`event_type` (Enum):** `CREATED_SINGLE`, `CREATED_PAIR`, `CREATED_META`, `LINK_ADDED`, `LINK_REMOVED`, `SPLIT_OUT`, `SPLIT_IN`, `MERGED`.
* **`related_node_ids` (JSON Array of UUIDs):** Captures the exact bullets, source Topics, or split/merged counterpart Topics involved in the action.
* **`snapshot_summary` (Text):** Human-readable summary generated at the time of the event so the history timeline remains legible even if linked bullets are edited later.
* **`created_at` (UTC Timestamp):** Chronological order of events.

#### D. `media_assets` (Binary Metadata Registry)
Tracks binary attachments and lightweight preview thumbnails separately from textual nodes:
* **`sha256` (String, PK):** Hexadecimal SHA-256 content hash of the original full-resolution binary file.
* **`thumbnail_sha256` (String, Nullable):** Hexadecimal SHA-256 hash of the generated lightweight WebP preview thumbnail (applicable to raster images).
* **`filename` (String):** Original uploaded file name.
* **`mime_type` (String):** Standardized MIME type (e.g., `image/webp`, `audio/webm`, `application/pdf`, `model/step`).
* **`byte_size` (Integer):** Exact file size in bytes of the original file for transfer verification and cache quota management.
* **`created_at` (UTC Timestamp):** Initial registration timestamp used to evaluate the rolling local retention window.

#### E. Search Indexing & Server Portability (`TS-08` & `TS-09`)
* **Full-Text Search:** The server maintains an automated SQLite `FTS5` virtual table synchronized via database triggers on `nodes.content` for historical queries. On the client, **MiniSearch** maintains an in-memory, typo-tolerant prefix index hydrated from Dexie.js on startup for instant offline search and `[[` Topic lookups.
* **Self-Contained Portable Data Directory:** All persistent server state resides inside a single configurable root directory (`DATA_DIR/nucleus.db` and `DATA_DIR/media/<sha256>`). Hardware redundancy is delegated to the host filesystem (e.g., ZFS). To support zero-downtime migration to a new server, FastAPI exposes an administrative snapshot endpoint (`POST /admin/snapshot`) that executes SQLite's online backup API (`sqlite3 .backup`) to produce a consistent database copy alongside the `media/` folder.

### 2.2 Recursive Query Strategy
* **Server-Side:** FastAPI uses SQLite Common Table Expressions (`WITH RECURSIVE`) to fetch complete `DAY` trees, `TOPIC` synthesis trees, and all descendant subtrees of linked bullets in single database round-trips.
* **Client-Side:** Dexie.js indexes `parent_id` and `target_topic_id` to assemble active views in memory in sub-millisecond time without blocking the UI thread.

---

## 3. Deterministic Topic Evolution & Transaction Rules

Every Topic manipulation must execute as an **atomic database transaction** (both locally in Dexie.js and remotely in SQLite) to ensure `nodes`, `topic_links`, and `topic_history` never fall out of sync:

1. **Promote Single Bullet (`CREATED_SINGLE`):**
   * Creates a new `TOPIC` node (titled from the bullet's leading text or user prompt).
   * Creates a `topic_link` from the `BULLET` to the new `TOPIC`. The original bullet remains anchored in its `DAY` stream.
   * Logs `CREATED_SINGLE` on the new Topic.
2. **Connect Two Bullets (`CREATED_PAIR`):**
   * Creates a new `TOPIC` node.
   * Creates two `topic_links` pointing both `BULLET` nodes (and any optional edge `comment`) to the new `TOPIC`.
   * Logs `CREATED_PAIR` on the new Topic.
3. **Link to Existing Topic (`LINK_ADDED`):**
   * Creates a `topic_link` from the `BULLET` to the chosen existing `TOPIC` (with optional `comment`).
   * Logs `LINK_ADDED` on that Topic.
4. **Combine Two Topics (`CREATED_META`):**
   * Creates a new higher-order `TOPIC` node.
   * Creates two `topic_links` where `Topic A` and `Topic B` act as `source_node_id` pointing to the new Meta-Topic as `target_topic_id`.
   * Logs `CREATED_META` on the new Meta-Topic.
5. **Graphical Split (`SPLIT_OUT` / `SPLIT_IN`):**
   * Triggered when a user lasso-selects a subset of linked items or synthesis sub-bullets inside `Topic A`.
   * Spawns `Topic B`.
   * Re-parents selected synthesis bullets from `Topic A` to `Topic B`, and re-targets selected `topic_links` from `Topic A` to `Topic B`.
   * Creates a `topic_link` connecting `Topic A` and `Topic B` to preserve lineage.
   * Logs `SPLIT_OUT` on `Topic A` and `SPLIT_IN` on `Topic B` within the same transaction.
6. **Graphical Merge (`MERGED`):**
   * Triggered when a user drags `Topic B` onto `Topic A`.
   * Re-parents all direct synthesis bullets of `Topic B` to the bottom of `Topic A`'s tree (preserving their relative order).
   * Re-targets all incoming `topic_links` pointing to `Topic B` so they point to `Topic A` (automatically deduplicating if `Topic A` already links to the same source node).
   * Marks `Topic B` as `is_archived = true`.
   * Logs `MERGED` (referencing `Topic B`'s ID and title) in `Topic A`'s history ledger.

---

## 4. Offline-First Storage & Delta Synchronization Protocol

### 4.1 Client Storage & Persistence Protection
* **Quota Persistence:** On initial launch, the PWA requests persistent browser storage (`navigator.storage.persist()`) so the OS does not evict IndexedDB data or cached media under low-disk conditions.
* **Reactive UI Binding:** All React views subscribe to Dexie.js via `useLiveQuery`. User edits write directly to Dexie first, guaranteeing instant local responsiveness regardless of network state.
* **Configurable Retention Window (The "Cache Dial"):** Client settings expose an adjustable **Full-Resolution Retention Window** (defaulting to `30 days`, user-configurable across presets such as `7`, `14`, `30`, `90` days, or `All`) alongside a manual **Pin Offline** flag per Topic or bullet.
* **Automatic Thumbnail Cooling:** All text nodes, `media_assets` metadata, and lightweight WebP thumbnails sync and remain cached locally across devices. A periodic local cache maintenance worker checks cached full-resolution binary blobs: any unpinned original attachment whose parent node's `created_at` / `updated_at` timestamp falls outside the user's configured retention window is evicted from local device storage, leaving its lightweight WebP thumbnail intact while the full-resolution original remains permanently accessible on the Home Server for on-demand fetching.

### 4.2 Outbox Mutation Queue & Sync Cycle
Every local write operation appends a structured delta mutation record (`mutation_id`, `entity_type`, `entity_id`, `operation`, `changed_fields`, `client_timestamp`) to a local `outbox` table inside the same Dexie transaction as the data change.

When the client detects connectivity to the Home Server over WireGuard, the background sync worker executes a two-step cycle:
1. **Push Phase:** Sends pending `outbox` mutations in chronological batches to FastAPI. The server validates each mutation, applies it inside a SQLite transaction, assigns a monotonically increasing server `sync_cursor` integer, and returns acknowledgments so the client can purge confirmed entries from its `outbox`.
2. **Pull Phase:** Requests all server mutations with a `sync_cursor` greater than the client's last stored cursor, applying them into Dexie.js.

### 4.3 Deterministic Conflict Resolution
To prevent silent data loss when two offline devices modify data before syncing:
* **Structural & Metadata Fields (`parent_id`, `rank`, `is_collapsed`, `comment`):** Resolved via **Field-Level Last-Write-Wins (LWW)** comparing `updated_at` UTC timestamps. Because fields are evaluated independently, moving a bullet on Phone A while editing its text on Laptop B merges both changes cleanly without conflict.
* **Text Content Collisions (`content`):** If an incoming mutation modifies a bullet's `content` whose local `updated_at` is newer than the mutation's base version (indicating concurrent offline edits to the exact same bullet), the server retains the edit with the latest `updated_at` on the primary bullet and automatically inserts a sibling `BULLET` node immediately beneath it prefixed with `[Conflict Copy]` containing the losing text.
* **Cycle Prevention:** If offline moves across two devices would create a circular parent chain (`Node A` moved under `Node B` on Device 1, while `Node B` is moved under `Node A` on Device 2), the server detects the cycle during transaction validation and re-anchors the later-timestamped node to its last valid root (`DAY` or `TOPIC`).

---

## 5. Outliner Editor & Visual Graph Canvas Specification

### 5.1 Outliner Workspace (`React + Lexical`)
* **Strict Bullet Tree Enforcement:** The Lexical editor state is constrained so every editable line corresponds to a `BULLET` node. Pressing `Enter` splits or creates a sibling bullet; `Tab` indents the bullet (making it the last child of its preceding sibling and recalculating `rank`); `Shift+Tab` outdents it one level up.
* **Mobile Touch Ergonomics:** On touch viewports, a persistent floating toolbar provides one-tap Indent, Outdent, Collapse/Expand, Attach Media, and Link-to-Topic controls so users never rely on software keyboard workarounds.
* **Inline Command Palette:** Typing a configurable trigger sequence (e.g., `[[` or `/link`) opens a real-time local Dexie search overlay allowing the user to immediately promote the active bullet or bind it to an existing Topic.
* **Custom `DecoratorNodes`:** Linked Topics render inline at the end of a bullet as interactive status pills (clicking opens the Topic Inspector), while attached media renders as embedded interactive cards directly beneath the bullet text.

### 5.2 Topic Inspector & Interactive Graph Canvas (`React Flow`)
* **Dual View Mode:** Users can inspect Topics either in a focused **Two-Pane Topic Inspector** (Linked Stream Bullets on one side, Timeless Synthesis Outliner + History Timeline on the other) or on the **Global Graph Canvas**.
* **Graph Node & Edge Representation:**
  * Each active `TOPIC` renders as a custom **React Flow** card node displaying its title, link count, and an inline-expandable preview of its bullets.
  * `topic_links` between Topics render as directed edges with `comment` strings displayed in centered edge badges.
* **Spatial Layout Engine:** `d3-force` (or `elkjs`) calculates initial non-overlapping node coordinates. Once a user manually drags a Topic card to a preferred position, its custom coordinates are persisted locally so spatial memory is preserved.
* **Interactive Split & Merge Gestures:**
  * **Merge:** Dragging one Topic card and dropping it onto another highlights the target card and triggers a confirmation prompt executing the `MERGED` transaction.
  * **Split:** Toggling "Lasso Mode" activates an SVG freehand selection overlay over the canvas or inside an expanded Topic card; enclosing a subset of items triggers the `SPLIT_OUT` / `SPLIT_IN` transaction.

---

## 6. Extensible Media & 3D CAD Pipeline

### 6.1 Content-Addressed Binary Synchronization
1. **Local Ingestion, Thumbnailing & Hashing:** When a user attaches an image file, the client uses an offscreen HTML5 `<canvas>` to generate a compressed **WebP preview thumbnail** (~40 KB, max `480px` dimension) alongside the full-resolution original. The client computes SHA-256 digests for both blobs via the Web Crypto API, stores both locally in Cache Storage/IndexedDB, and registers the `media_assets` metadata record.
2. **Chunked Resumable Transfer:** Because cellular or remote WireGuard connections may drop mid-upload, both thumbnails and full-resolution files are uploaded to FastAPI in fixed-size chunks (e.g., `1 MB` per chunk) keyed by `sha256` and chunk index. If a hash already exists on the Home Server disk, the server immediately confirms completion without re-transferring bytes.
3. **Tiered Sync & On-Demand Retrieval:** Text nodes, `media_assets` metadata, and lightweight WebP thumbnails sync automatically to all client devices. Full-resolution originals sync automatically only when they fall within the client's configured **Full-Resolution Retention Window** or belong to an explicitly **Pinned** Topic/bullet; older unpinned originals are fetched on demand from FastAPI whenever a user taps a thumbnail to inspect it.

### 6.2 Modular Lazy-Loaded `<MediaRenderer />` Architecture
To keep initial app load times fast on mobile devices, heavy parsing and 3D rendering libraries are excluded from the main JavaScript bundle and dynamically imported only when a matching attachment is rendered:

| Attachment Type | MIME / Extension | Rendering Engine | Behavioral Specification |
| :--- | :--- | :--- | :--- |
| **Raster Images** | `image/*` | Native `<img />` | Supports click-to-zoom lightbox inspection. |
| **Video Clips** | `video/*` | Native `<video />` | Streams via HTTP byte-range requests (`206 Partial Content`) from FastAPI or local Cache Storage. |
| **Voice & Audio** | `audio/*` | **WaveSurfer.js** | Lazy-loaded; decodes audio locally to render an interactive scrubbable waveform with playback speed controls. |
| **Documents** | `application/pdf` | **PDF.js** | Lazy-loaded; renders multi-page PDF documents inline with page navigation and text selection. |
| **3D Meshes** | `.glb`, `.stl`, `.obj` | **Three.js** | Lazy-loaded WebGL viewport with touch/mouse orbit, pan, zoom, and bounding-box camera framing. |
| **Parametric CAD** | `.step`, `.iges` | **occt-import-js** + **Three.js** | Lazy-loaded OpenCascade WebAssembly module parses B-Rep CAD solids in a background Web Worker so the UI never freezes, passing triangulated meshes to Three.js for inspection. |

---

## 7. Phased Implementation Sequence & Acceptance Criteria
* **Phase 1 — Server Core & Data Integrity:** Deploy WireGuard + deSEC + Caddy + FastAPI + SQLite (`WAL` mode). Verify recursive tree queries, all six atomic Topic evolution transactions, and automated `topic_history` logging via API tests.
* **Phase 2 — Offline Outliner & Sync Engine:** Build the React + Lexical + Dexie.js PWA shell. Verify offline bullet creation/indentation on Android and desktop, outbox delta queue recovery after airplane mode, and conflict-copy creation on simultaneous edits.
* **Phase 3 — Topic Hubs & Graph Workspace:** Implement the Topic Inspector, inline `[[` command palette, React Flow canvas, edge comment rendering, lasso Split, and drag-and-drop Merge workflows.
* **Phase 4 — Media, Caching & 3D CAD Pipeline:** Implement SHA-256 chunked binary sync, client-side WebP thumbnail generation, the configurable retention-window cache eviction worker with Topic pinning, and lazy-loaded `<MediaRenderer />` plugins for WaveSurfer.js, PDF.js, Three.js, and `occt-import-js`.
