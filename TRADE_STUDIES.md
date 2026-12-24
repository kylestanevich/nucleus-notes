# Nucleus (`nucleus-notes`) — Architecture Trade Studies

**Status:** Baseline Architecture Complete (All Trade Studies Decided)  
**Repository:** `nucleus-notes`  
**License Model:** 100% Open-Source Stack ($0/month recurring cost)

---

## 1. Final Trade Study Index

| ID | Subsystem | Status | Selected Option |
| :--- | :--- | :--- | :--- |
| **TS-01** | Cross-Platform Application Delivery | `DECIDED` | **Progressive Web App (PWA)** |
| **TS-02** | Python Backend & Database Engine | `DECIDED` | **FastAPI + SQLite (WAL mode)** |
| **TS-03** | Private Device-to-Home Networking | `DECIDED` | **Raw WireGuard + deSEC.io DDNS (+ Caddy internal HTTPS)** |
| **TS-04** | Offline Client Storage & Sync Engine | `DECIDED` | **Dexie.js + Custom Outbox Queue (LWW + Conflict Copy)** |
| **TS-05** | Frontend Framework & Outliner Editor | `DECIDED` | **React + Lexical** |
| **TS-06** | Interactive Graph Visualization Canvas | `DECIDED` | **React Flow (+ d3-force / elkjs layout)** |
| **TS-07** | Media & 3D CAD Rendering Stack | `DECIDED` | **Phased Lazy-Loaded Stack (Native Media, WaveSurfer.js, PDF.js, Three.js + occt-import-js)** |
| **TS-08** | Full-Text Search & Command Lookup | `DECIDED` | **SQLite FTS5 (Server) + MiniSearch (Client)** |
| **TS-09** | Server Portability & Migration | `DECIDED` | **Self-Contained Data Directory + Safe SQLite Snapshot Export** |
| **TS-10** | Media Thumbnailing & Tiered Client Caching | `DECIDED` | **Client-Side WebP Thumbnails + Tiered Local Cache (Recent + Pinned)** |

---

## 2. Complete Component Breakdown

### Client Application (Phone, Laptop, Desktop)
* **App Shell:** **Progressive Web App (PWA)** — Single web codebase installable as a standalone app on Web, Windows, Linux, and Android. Preserves a zero-rewrite upgrade path to Tauri v2 or Capacitor later.
* **UI Framework:** **React** — Drives the user interface and pairs natively with Dexie (`useLiveQuery`) so screens update automatically when background sync finishes.
* **Outliner Text Editor:** **Lexical** — Handles infinitely nested bullet trees, mobile touch indentation, keyboard shortcuts (`Tab` / `Shift+Tab`), and inline custom cards (`DecoratorNodes`) for Topic badges and attachments.
* **Local Offline Database:** **Dexie.js** (wrapping browser IndexedDB) — Stores notes, topics, and pending changes locally on the device for instant offline access.
* **Topic Graph Canvas:** **React Flow** (paired with **d3-force** or **elkjs**) — Renders Topics as interactive cards on a visual canvas with edge labels, drag-to-merge, and selection-to-split workflows.
* **Media & CAD Viewers (Lazy-Loaded):**
  * **Images & Video:** Native HTML5 (`<img>` / `<video>`)
  * **Audio:** **WaveSurfer.js** (interactive clickable voice-note waveforms)
  * **PDFs:** **PDF.js** (in-browser document viewer)
  * **3D Models & Automotive CAD:** **Three.js** + **occt-import-js** (WebAssembly CAD parser for `.step`/`.iges` and `.glb`/`.stl`/`.obj` meshes)

### Networking & Security Layer
* **Encrypted Tunnel:** **Raw WireGuard** — Direct, encrypted peer-to-peer connection between remote devices and the home PC without public port exposure.
* **Dynamic DNS & Internal HTTPS:** **deSEC.io (`dedyn.io`) + Caddy** — Keeps the home PC reachable when its IP address changes and issues trusted internal HTTPS certificates required for PWA offline caching.

### Home Server Backend (Always-On Home PC)
* **Web API Server:** **Python 3.x + FastAPI** — Async server handling delta sync requests, conflict checks, and chunked binary file uploads/downloads.
* **Master Database:** **SQLite (WAL Mode)** — Single-file relational database storing all nodes, recursive bullet trees (`WITH RECURSIVE`), topic links, and permanent audit logs.
* **File Storage:** **Content-Addressed Local Disk (`SHA-256`)** — Deduplicated storage folder on the home PC for images, audio, PDFs, and 3D CAD files.

---

## TS-01: Cross-Platform Application Delivery
**Objective:** Deliver a single codebase across Web, Windows, Linux, and Android with offline support.

| Candidate | License | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Progressive Web App (PWA)** | Web Standard | Single build runs in browsers and installs natively on Windows, Linux, and Android; zero app store packaging overhead. | Requires `navigator.storage.persist()` to prevent browser cache eviction; sandboxed OS filesystem access. |
| **Tauri v2** | MIT / Apache-2.0 | Compiles web frontend into lightweight native binaries for desktop and Android; full OS filesystem access. | Requires maintaining Rust toolchains and Android SDK/NDK build pipelines across 4 targets. |
| **Capacitor + Electron** | MIT | Mature native mobile plugins (camera/mic) and desktop packaging. | High desktop RAM footprint (Electron); requires maintaining two separate wrapper configurations. |

* **Decision:** `Progressive Web App (PWA)`
* **Rationale:** Maximizes development velocity with a single build target across Web, Windows, Linux, and Android without maintaining Rust/Android SDK build pipelines early on. Standard web storage (IndexedDB/OPFS) and HTTP `fetch` APIs work identically in installed PWAs and native WebView wrappers, preserving a clean, zero-rewrite upgrade path to Tauri v2 (`.exe` / `.AppImage`) or Capacitor/Bubblewrap (`.apk`) once the core app stabilizes.


---

## TS-02: Python Backend & Database Engine
**Objective:** Provide a lightweight, reliable Python API and relational/recursive storage engine on the always-on home PC.

| Candidate | License | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **FastAPI + SQLite (WAL mode)** | MIT / Public Domain | High-performance async Python; native recursive CTE queries (`WITH RECURSIVE`) for deep bullet trees; single-file backups. | Requires writing custom delta-sync endpoints and conflict resolution logic. |
| **Litestar + SQLite** | MIT | Strictly typed Python framework with built-in DTOs and dependency injection. | Smaller community ecosystem and fewer third-party examples than FastAPI. |
| **Django + Django Ninja** | BSD-3 | Includes built-in admin panel for inspecting raw nodes, links, and history logs. | Heavier project boilerplate for a single-user local sync server. |

* **Decision:** `FastAPI + SQLite (WAL mode)`
* **Rationale:** FastAPI provides high-performance async endpoints for delta sync, chunked media streaming, and automatic OpenAPI docs (`/docs`). SQLite eliminates database server maintenance, allows single-file backups, supports native `WITH RECURSIVE` CTE queries for arbitrarily deep bullet trees, and handles simultaneous reads/writes cleanly when Write-Ahead Logging (`PRAGMA journal_mode=WAL`) is enabled.

---

## TS-03: Private Device-to-Home Networking
**Objective:** Connect remote Android/laptop clients to the home PC securely without exposing ports to the public internet.

| Candidate | License | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Tailscale (OSS Client)** | BSD-3 | Zero-config WireGuard mesh across all target OSes; free personal tier; automatic NAT traversal. | Relies on Tailscale's coordination plane (though all payload traffic is end-to-end encrypted). |
| **Headscale** | BSD-3 | 100% self-hosted open-source replacement for Tailscale's coordination server. | Requires a small VPS or static IP/dynamic DNS to coordinate peers outside the home LAN. |
| **Raw WireGuard + DuckDNS** | GPL-2.0 | Zero third-party coordination dependencies; maximum throughput. | Requires manual router port forwarding and manual key distribution per device. |

* **Decision:** `Raw WireGuard + deSEC.io DDNS (+ Caddy internal HTTPS)`
* **Rationale:** Eliminates third-party coordination servers while remaining 100% open-source and $0/month. deSEC provides free, DNSSEC-enabled Dynamic DNS (`dedyn.io`) and ACME DNS-01 API support, allowing Caddy to issue trusted Let's Encrypt HTTPS certificates (required for PWA offline APIs) strictly over the private WireGuard subnet without exposing HTTP/HTTPS ports to the public internet.

---

## TS-04: Offline Client Storage & Sync Engine
**Objective:** Enable instant offline reads/writes on mobile/desktop and resolve conflicts cleanly when reconnecting to the home PC.

| Candidate | License | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Dexie.js + Custom Delta Queue** | Apache-2.0 | Simple IndexedDB wrapper; full transparency over FastAPI sync payloads; easy to debug. | Requires defining conflict rules (e.g., per-field Last-Write-Wins + conflict copy preservation). |
| **Yjs + pycrdt (CRDT)** | MIT | True character-level Conflict-free Replicated Data Type; merges simultaneous offline edits on the same bullet automatically. | Binary CRDT state blobs are harder to inspect and query directly via standard SQL on the backend. |
| **SQLite WASM (OPFS)** | Public Domain | Runs the exact same SQLite engine in the browser as on the Python server. | Requires specific Cross-Origin HTTP headers (`COOP`/`COEP`) to unlock high-speed OPFS storage. |

* **Decision:** `Dexie.js + Custom Outbox Queue (Last-Write-Wins + Conflict Copy)`
* **Rationale:** At ~50 bullets/day (~12.5k/year), IndexedDB via Dexie.js easily handles local storage with millisecond query speeds and a tiny ~30 KB footprint. Unlike Yjs, it keeps data as inspectable JSON rows that map 1-to-1 to the backend SQLite schema. Unlike SQLite WASM, it works reliably out of the box across Firefox, Chromium, Safari, and future native WebView wrappers without requiring strict `COOP`/`COEP` headers or browser-specific OPFS locking workarounds.

---

## TS-05: Frontend Framework & Outliner Editor
**Objective:** Support infinite nested bullets, smooth mobile touch indentation, and embedded custom media blocks.

| Candidate | License | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **React + Lexical** | MIT | Extensible node architecture; handles nested trees, custom block decorators, and mobile keyboard quirks reliably. | Steeper initial learning curve for Lexical's custom node and plugin system. |
| **Svelte + TipTap (ProseMirror)** | MIT | Clean, concise reactive UI code in Svelte; rich ecosystem of ProseMirror extensions. | Enforcing strict outliner behavior (every line is a collapsible bullet) requires overriding default document schemas. |
| **SolidJS + Custom Tree Store** | MIT | Extremely fast fine-grained reactivity for large daily note streams. | Building cross-bullet cursor navigation on `contenteditable` from scratch is error-prone on Android keyboards. |

* **Decision:** `React + Lexical`
* **Rationale:** React pairs natively with Dexie.js (`useLiveQuery`) to automatically re-render views upon background sync and keeps all options open for TS-06 (including React Flow). Lexical models content as a structured node tree that aligns naturally with Nucleus's recursive bullet hierarchy, handles cross-browser typing and keyboard quirks reliably across Firefox, Chromium, and Android, and supports custom `DecoratorNodes` for embedding Topic pills and media/3D blocks directly inside bullets.

---

## TS-06: Interactive Graph Visualization Canvas
**Objective:** Render Topic hubs, display link comments on edges, and support visual Split (lasso) and Merge (drag-and-drop) workflows.

| Candidate | License | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Cytoscape.js** | MIT | Purpose-built for graph theory: native edge labels, compound grouping nodes, and built-in lasso selection. | Rendering rich HTML inside nodes (like interactive bullet trees) requires extra HTML-overlay plugins. |
| **React Flow** | MIT | Renders every Topic and Bullet as a live interactive React card (enabling inline editing directly inside the graph). | Lacks built-in force-directed physics layout out of the box (must pair with `d3-force` or `elkjs`). |
| **D3-force + HTML5 Canvas** | ISC | Maximum rendering performance for 10,000+ nodes; complete control over physics and visual clustering. | Requires manually coding hit-testing, zooming, edge labels, and lasso selection geometry. |

* **Decision:** `React Flow (+ d3-force / elkjs layout)`
* **Rationale:** Leveraging React allows every Topic hub on the graph to render as a live, interactive React card where member bullets can be expanded and edited inline without leaving the canvas. React Flow natively supports edge labels for relationship comments, multi-node selection boxes (extendable with a lightweight SVG overlay for freehand lasso splitting), and node drag-and-drop for Topic merging, while `d3-force`/`elkjs` handles automatic spatial layout.

---

## TS-07: Media & 3D CAD Rendering Stack
**Objective:** Support standard attachments now and 3D automotive/engineering models later via a pluggable renderer registry.

| Media Category | Candidate Libraries | License | Trade-Off Notes |
| :--- | :--- | :--- | :--- |
| **Audio** | Native `<audio>` vs. **WaveSurfer.js** | BSD-3 | Native tags require zero bundle size; WaveSurfer adds interactive waveforms for voice notes. |
| **PDFs** | **PDF.js** | Apache-2.0 | Industry-standard open-source in-browser PDF viewer; adds moderate bundle weight (lazy-loaded). |
| **3D Meshes (`.glb`, `.stl`, `.obj`)** | **Three.js** vs. **`<model-viewer>`** | MIT / Apache-2.0 | `<model-viewer>` is faster to drop in with built-in touch orbit controls; raw Three.js gives deeper shader/measurement control. |
| **Parametric CAD (`.step`, `.iges`)** | **occt-import-js** + Three.js | MIT | WebAssembly OpenCascade port that parses `.step` files in-browser; large WASM binary (should be lazy-loaded only when viewing CAD files). |

* **Decision:** `Phased Lazy-Loaded Stack (Native Media + WaveSurfer.js + PDF.js + Three.js + occt-import-js)`
* **Rationale:** Separating renderers behind a modular `<MediaRenderer />` registry keeps the core daily outliner lightweight on mobile devices. Native HTML5 handles images and video with zero overhead, WaveSurfer.js adds scrubbable waveforms for voice notes, PDF.js handles documents, and Three.js paired with `occt-import-js` enables full in-browser inspection of both standard 3D meshes and engineering `.step` CAD models—loaded on demand only when a user opens an attachment.

---

### TS-08: Full-Text Search & Command Lookup
**Objective:** Allow instant keyword search across years of daily bullets and Topic titles both offline on mobile and on the home PC.

| Candidate | License | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **SQLite FTS5 (Server) + MiniSearch (Client)** | Public Domain / MIT | Built directly into SQLite on the server; `MiniSearch` (~7 KB) runs completely offline in browser memory with typo tolerance and prefix matching. | Requires maintaining a lightweight search index alongside Dexie.js on the client. |
| **Pure Dexie.js Substring Scan** | Apache-2.0 | Zero extra libraries; scans plain-text bullet extracts directly in IndexedDB. | Slower once notes exceed ~25,000+ bullets; lacks typo tolerance or relevance ranking. |
| **Meilisearch / Typesense (Sidecar)** | MIT / GPL-3.0 | Typo-tolerant search engine with instant filtering. | Adds a separate background server daemon on the home PC and does not work offline on mobile. |

* **Decision:** `SQLite FTS5 (Server) + MiniSearch (Client)`
* **Rationale:** `MiniSearch` (~7 KB) runs entirely in browser memory on client devices to deliver instant, typo-tolerant search across local notes and Topic titles while offline, while SQLite's built-in `FTS5` engine indexes the complete historical archive on the home server with zero external dependencies.

---

### TS-09: Automated Home Server Backup Strategy
**Objective:** Protect the single-file SQLite database and SHA-256 media folder on the home PC against hardware failure at $0/month.

| Candidate | License | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Restic + Local USB Drive / Secondary PC** | BSD-2 | Encrypted, deduplicated incremental snapshots; uses SQLite's safe online backup API (`sqlite3 .backup`) so live writes never corrupt backups. | Requires plugging in an external USB drive or having a second home machine/NAS on the local network. |
| **Syncthing (Peer-to-Peer Folder Mirror)** | MPL-2.0 | Automatically mirrors the media folder and nightly SQLite backup snapshots to your laptop or another PC over your local network. | Real-time syncing of an active WAL database file without snapshotting first can corrupt the copy; must sync scheduled snapshot files only. |
| **Manual File Copy** | N/A | Zero configuration. | Easy to forget; high risk of losing months of notes if a drive fails. |

* **Decision:** `Self-Contained Data Directory + Safe SQLite Snapshot Export`
* **Rationale:** Hardware redundancy and disk-level snapshots are handled externally by the host server's ZFS storage pool. To keep server migration effortless, Nucleus encapsulates all persistent state inside one portable root directory (`nucleus.db` + `media/`) and exposes a safe online snapshot endpoint (`sqlite3 .backup`) so the entire instance can be migrated cleanly to another machine without stopping active writes.

---

### TS-10: Media Thumbnailing & Storage Optimization
**Objective:** Prevent high-resolution smartphone photos (5–12 MB each) from slowing down mobile scrolling or filling up phone storage while preserving original files on the home PC.

| Candidate | License | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Client-Side WebP Thumbnail + Original Archival** | Web Standard | Phone generates a tiny ~40 KB WebP preview thumbnail for fast scrolling while uploading the full-resolution original to the home PC. | Adds a brief image-resizing step in the browser upon photo attachment. |
| **Raw Original Storage Only** | N/A | Zero processing; what you attach is stored verbatim. | Loading a daily log with 10 raw phone photos consumes 80+ MB of mobile RAM and cellular bandwidth. |
| **Server-Side Pillow / FFmpeg Transcoding** | HPND / LGPL | Home PC generates thumbnails and video previews automatically upon upload. | Thumbnails aren't available on secondary devices until after the home PC processes the upload. |

* **Decision:** `Client-Side WebP Thumbnails + Tiered Local Cache (Recent + Pinned)`
* **Rationale:** Clients generate lightweight (~40 KB) WebP thumbnails locally upon image attachment so visual timelines remain fast and sync across devices with minimal bandwidth, while full-resolution originals upload to the home server. Client devices store all text nodes, thumbnails, recent rolling activity, and user-pinned offline Topics locally, fetching heavy original media, PDFs, and 3D CAD files on demand from the home server.
