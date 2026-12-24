# Nucleus (`nucleus-notes`) — System Concept Description

**Status:** Finalized Conceptual Baseline  
**Repository:** `nucleus-notes`  
**Ownership & Cost Model:** 100% Personal Ownership ($0/month recurring cost, zero third-party cloud accounts)

---

## 1. Core Vision & Philosophy
**Nucleus** is a private, offline-first personal thinking environment that mirrors how human ideas actually develop. Traditional note-taking apps force you to decide where a note belongs *before* you write it down, creating friction during quick capture. Nucleus solves this by separating rapid chronological capture from long-term conceptual synthesis:

* **Effortless Capture (The Daily Stream):** Every thought, task, voice memo, photo, or engineering file is captured immediately under today's date as a simple bullet point—no folders, tags, or upfront organization required.
* **Organic Synthesis (Topic Hubs):** As ideas recur or gain importance, individual bullets or connected thoughts are promoted into **Topics**—timeless concept workspaces that grow, branch, split, and merge over time while keeping a complete record of how your thinking evolved.
* **Complete Data Sovereignty:** Your entire knowledge base and media library live exclusively on your personal devices and an always-on home computer. There are no subscriptions, no vendor lock-in, and no external servers reading your private notes.

---

## 2. Everyday User Experience & Platforms

### Cross-Device Continuity
Nucleus works seamlessly across your **phone (Android)**, **laptops (Windows and Linux)**, and **web browsers**. Whether you are typing at a desk, recording a voice note on a walk, or inspecting a part in a garage without Wi-Fi, the experience remains fast and uninterrupted.

### True Offline Freedom
* **Zero Connectivity Required:** You can read, write, indent bullets, connect Topics, and attach files while completely offline.
* **Quiet Background Sync:** Whenever your phone or laptop has an internet connection, it automatically and securely exchanges updates with your home computer in the background—no manual "sync" button needed. *(For networking and sync conflict mechanics, see `SYSTEM_IMPLEMENTATION.md`, Sections 1 and 4.)*

---

## 3. How Information Is Organized

Nucleus relies on three foundational building blocks that work together seamlessly:

### 3.1 The Three Building Blocks
1. **Days (Chronological Anchors):** Each calendar date acts as an automatic journal page for that day's stream of consciousness.
2. **Bullets (Infinitely Nested Thoughts):** Every entry is a bullet point that can be indented infinitely underneath any other bullet, allowing you to break complex ideas down into structured outlines.
3. **Topics (Timeless Concept Hubs):** A Topic represents an ongoing project, concept, or area of interest. Inside a Topic, you see two complementary views side by side:
   * **Linked Stream Notes:** Live references back to the dated bullets from your Daily Stream, preserving the exact context of *when* and *why* each thought occurred.
   * **Synthesis Notes:** A dedicated, timeless outline inside the Topic itself where you distill raw daily observations into polished conclusions.

### 3.2 Whole-Tree Linking Rule
Connecting any bullet to a Topic automatically includes **all of its indented sub-bullets**. You never have to link child notes individually; expanding a bullet in your daily log automatically enriches every Topic connected to it.

---

## 4. Topic Evolution & Audit History

Topics are living structures rather than static folders. Nucleus supports six core evolution actions, automatically recording every structural change in an uneditable **History Timeline** attached to each Topic:

| Conceptual Action | User Intent | System Behavior & History Recorded |
| :--- | :--- | :--- |
| **Promote Single Bullet** | Turn a promising daily note into a standalone concept. | Spawns a new Topic seeded with that bullet (`CREATED_SINGLE`). |
| **Bridge Two Bullets** | Capture a connection between two separate thoughts. | Spawns a new Topic linking both bullets, with an optional note explaining the relationship (`CREATED_PAIR`). |
| **Attach to Existing Topic** | File a new daily thought under an established concept. | Links the bullet (and its sub-bullets) directly into the chosen Topic without duplicating text (`LINK_ADDED`). |
| **Combine Two Topics** | Group two related Topics under a broader theme. | Spawns a higher-level "Meta-Topic" connecting both Topics underneath it (`CREATED_META`). |
| **Visual Split (Lasso)** | Separate a sub-theme that has outgrown its current Topic. | Circling a subset of items on the visual map extracts them into a brand-new Topic while keeping a link between the old and new Topics (`SPLIT_OUT` / `SPLIT_IN`). |
| **Visual Merge (Drag)** | Consolidate two overlapping Topics into one. | Dragging one Topic onto another transfers all notes and links into the target Topic and archives the duplicate while preserving its history (`MERGED`). |

*(For atomic transaction rules and database structure, see `SYSTEM_IMPLEMENTATION.md`, Sections 2 and 3.)*

---

## 5. Visual Concept Map & Rich Attachments

### 5.1 Interactive Topic Map
In addition to clean text outlines, Nucleus provides a spatial **Graph Canvas** where Topics appear as interactive cards connected by labeled relationship lines:
* **Read & Edit in Place:** Expand any Topic card directly on the map to review its bullets without losing your bird's-eye view.
* **Visible Reasoning:** Relationship notes appear directly on the lines connecting Topics so you can see *why* two ideas belong together at a glance.
* **Direct Manipulation:** Reorganize clusters spatially, lasso-select items to split a Topic, or drag one Topic onto another to merge them.

### 5.2 All-in-One Media & Engineering Attachments
Any bullet can hold rich attachments alongside text, stored once on your home computer and cached on your devices for offline viewing:
* **Photos & Video:** Quick visual capture for sketches, whiteboards, or reference clips.
* **Voice Notes:** Audio recordings displayed with interactive visual waveforms so you can scrub directly to key moments.
* **PDF Documents:** Full multi-page manuals, papers, and datasheets readable inside your notes.
* **3D Models & Automotive CAD:** Interactive 3D inspection of standard meshes and engineering CAD files (`.step`, `.iges`) directly within a bullet—allowing you to rotate, zoom, and inspect parts alongside your design notes.

*(For media deduplication and on-demand rendering details, see `SYSTEM_IMPLEMENTATION.md`, Section 6.)*
