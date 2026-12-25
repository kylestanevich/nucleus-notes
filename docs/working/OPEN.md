# Open questions

Discuss these one at a time. Proposals are written here so they are not lost between chats.

Current discussion: **OPEN-03d2 Dashed vs solid graph lines**

---

## OPEN-01 Authentication

**Status:** Closed  
**Decision:** Username and password, remembered per device. See `D-020` through `D-025`. WireGuard is remote network access only. Local development uses the same login as deployment. Passkeys and fingerprints are out.  
**Why it matters:** Local development, remote access, and later multi-device sync all need a clear rule for who can open the notes.

WireGuard can hide the server from the public internet. It does not decide what happens when someone opens the app on a trusted device, a shared computer, or the local development PC.

### Proposal A — No app login; network access is the gate

**How it works for the user:** Open the Nucleus address and the notes appear. There is no username or password.

**How it works technically:** Anyone who can reach the server URL can use the app. Remote safety depends entirely on WireGuard, firewall rules, or staying on a trusted LAN.

**Good for:** Fastest local development. Fewest screens.

**Weak for:** A shared PC, a phone left unlocked, or any case where the server port is reachable without a second check.

### Proposal B — One shared app password

**How it works for the user:** The first time the app opens on a device, it asks for the Nucleus password chosen during server setup. After a successful login, that device stays signed in until logout or session expiry.

**How it works technically:** The server stores a password hash. The browser keeps a session cookie or token. There is still only one personal vault.

**Good for:** Simple mental model. Easy to explain. Enough for a personal notes app.

**Weak for:** One leaked password unlocks everything. There is no separate identity per device unless we add that later.

### Proposal C — Username and password for a single owner account

**How it works for the user:** Same as a normal app login: enter username and password. For now there is one owner account.

**How it works technically:** Same session model as Proposal B, with an account record instead of a single shared secret.

**Good for:** Leaves room for more users later without changing the login screen.

**Weak for:** Extra ceremony for a one-person system. Username adds little if there is only one person.

### Proposal D — Password once, then trust the device

**How it works for the user:** Enter the password the first time a phone or laptop uses Nucleus. After that, the device opens straight into the notes. A settings screen lists trusted devices so a lost phone can be revoked.

**How it works technically:** Login creates a long-lived device token stored by the PWA. The server can list and revoke those tokens.

**Good for:** Daily use stays fast after the first login. Lost-device recovery is understandable.

**Weak for:** More moving parts than a simple password. Token storage and revocation must be designed carefully.

### Proposal E — Passkey or device unlock

**How it works for the user:** Unlock Nucleus with the phone or computer fingerprint, face, or PIN, similar to signing into a modern website.

**How it works technically:** WebAuthn/passkeys. Requires HTTPS and a recovery path if a device is lost.

**Good for:** Strong daily unlock with little typing.

**Weak for:** Harder to build and recover. Awkward as the first auth system, especially during local HTTP development.

### Proposal F — No login on local development; password required otherwise

**How it works for the user:** On the development PC, open the browser and start writing. On the home server or any remote URL, enter the password.

**How it works technically:** Auth is a server setting. Development mode can disable it. Deployed mode requires Proposal B, C, or D.

**Good for:** Fast local iteration without giving up a lock on the real server.

**Weak for:** Two behaviors to remember. Easy to forget to turn auth on later if the switch is sloppy.

### Notes for downselection

A complete answer can combine proposals, for example: F for development, plus B or D for real use. WireGuard can still be used later as the remote network path even if the app also has a login.

**Decision:** pending

---

## OPEN-02 Remaining schema details

**Status:** Closed. Schema details from this round are locked in `DECISIONS.md`.  
**Why it matters:** These choices become database tables and sync rules.

Already locked: Topics have a title (`D-011`). User-facing delete removes the note (`D-026`).

### OPEN-02a Soft delete

**Status:** Closed  
**Decision:** Delete cases are locked in `D-026` through `D-038`. No archive workflow. Delete means gone from the notes, with hidden sync history, session undo, and file cleanup.

The original spec mixed `is_archived` and `deleted_at`. Those user-facing options are rejected. Remaining delete cases are below.

### OPEN-02a1 Deleted notes and offline sync

**Status:** Closed  
**Decision:** Offline devices must sync when they come back online. Delete stays deleted across devices, using a hidden internal marker if needed. See `D-027` and `D-028`.

### OPEN-02a2 Deleting a bullet that has sub-bullets

**Status:** Closed  
**Decision:** Block single-bullet delete while sub-bullets remain (`D-029`). Allow empty bullet text (`D-030`). Support keyboard promote/merge (`D-031`). Allow mass delete of a highlighted branch (`D-032`).

### OPEN-02a3 Deleting a Topic

**Status:** Closed  
**Decision:** Deleting a Topic removes the Topic, its title, its own notes, its history, and its links. Linked daily bullets stay on their Days and are not altered. See `D-033` and `D-034`. Delete looks permanent to the user; a hidden delete history exists for sync. See `D-035`.

### OPEN-02a3a Daily stream bullets after Topic delete

**Status:** Closed  
**Decision:** Daily stream bullets stay on their Days. Deleting a Topic does not alter them. See `D-034`.

### OPEN-02a4 Deleting the last bullet tied to a Topic

**Status:** Closed  
**Decision:** Deleting the final link of a Topic is the same as deleting the Topic. See `D-014` and `D-036`.

### OPEN-02a5 Undo after delete

**Status:** Closed  
**Decision:** Ctrl-Z style undo for the current session, including delete, with a reasonable cap of about 100 steps and redo. No trash view. See `D-037`.

### OPEN-02a6 Attachments on a deleted bullet

**Status:** Closed  
**Decision:** If the bullet with the file is deleted, delete the file too, unless another remaining bullet still uses it. See `D-038`.

### OPEN-02b Media attached to bullets

**Status:** Closed  
**Decision:** Files generally live on their own bullet. The asset is saved in the assets folder, displayed on that bullet line, and the bullet stores a link to the asset. A file bullet is the file only. See `D-039` through `D-041`.

### OPEN-02b1 Caption text on a file bullet

**Status:** Closed  
**Decision:** A file bullet is the file only. Any caption goes on a neighboring text bullet. See `D-041`.

### OPEN-02c Search text

**Status:** Closed  
**Decision:** Search is text-only. Find files by searching nearby descriptive text. Results show surrounding bullets. Store a plain-text extract for implementation. See `D-042` through `D-044`.

### OPEN-02d Collapse / fold state

**Status:** Closed  
**Decision:** There is no fold or collapse. Notes stay visible always. See `D-045`.

### OPEN-02e Pin offline, cache window, and similar preferences

**Status:** Closed. Cache rules are locked in `D-047` through `D-063`.

Already implied by earlier decisions:

- Text notes must be readable and writable offline.
- A returning online device must sync.
- Files live on their own bullets and are stored in the assets folder.
- At home, the app talks to the server on the local network. Away from home, WireGuard makes remote use behave like the home network. If neither path is available, the device is offline.

#### Usage scenarios

**S1. Desk writing at home.** Laptop on home Wi-Fi, server reachable. User writes today's bullets, links a Topic, searches old notes. Offline cache barely matters because files can be opened from the server.

**S2. Phone capture at home.** Phone on home Wi-Fi. User adds a text bullet, then a photo bullet of a whiteboard or part. The photo should appear immediately. Upload to the server can happen right away.

**S3. Walk or errand with no reliable connection.** Phone leaves home Wi-Fi and is not on WireGuard. User writes bullets and takes photos. Those new notes and new photos must stay on the phone and sync later. Old files that were never opened on this phone are less important unless the user expected to review them.

**S4. Garage or shop with weak or no Wi-Fi.** User inspects a part, writes notes, photographs the part, and may want a manual PDF or earlier photos from the same Topic. New capture must work offline. Reviewing older files only works offline if those files were already stored on this device.

**S5. Plane, basement, or dead zone.** Device is offline for hours. User reads recent Days, continues a Topic, and adds notes. Full text history on the device matters. Full file history on the device matters only if the user expects to open old attachments while offline.

**S6. Coffee shop or travel with internet, but WireGuard not connected.** The public internet is available, but the home server is not reachable. This behaves like offline for Nucleus. Local notes still work. Sync waits until home Wi-Fi or WireGuard is available.

**S7. Phone wrote notes offline; later the laptop is at home.** Phone reconnects and syncs. Laptop should then see the new bullets and newly captured files. This is sync, not cache policy.

**S8. Reviewing a large old attachment on a phone.** User opens a months-old PDF, video, or later a CAD file. If the phone did not keep that file, it must fetch it from the server. If the server is unreachable, the file cannot open unless it was cached or pinned.

**S9. Search while offline.** User searches for a phrase written near a chart. Text search can work entirely from local notes. The chart itself can appear in surrounding results only if that file is already on the device, or if the server is reachable.

**S10. Limited phone storage.** Years of photos and PDFs should not silently fill the phone. Text can stay. Full-resolution files are the storage problem.

#### What the scenarios actually require

Must have:

- All text notes available offline on each device that has synced them.
- New offline writing, including new file bullets, kept locally until sync.
- Search of local text while offline.

Useful, depending on how often S4, S5, and S8 happen:

- Recent files kept on the device.
- A way to keep a chosen Topic's files offline on purpose.

Probably unnecessary at first:

- Syncing cache or pin settings across devices. Phone storage and laptop storage are different problems.
- Keeping every historical file on every device.

#### Locked from the scenario review

- All text notes available and searchable offline (`D-047`).
- New offline writing, including new file bullets, kept until sync (`D-048`).
- Recent files stay on the device if added recently or last viewed recently (`D-049`).
- Topic pins keep that Topic's files offline on purpose, per device only (`D-050`).

#### Remaining edge cases

These are not answered by `D-047` through `D-050`:

- **OPEN-02e1** Closed. The recent window is a per-device setting, default 30 days. See `D-051`.
- **OPEN-02e2** Closed. A file counts as viewed only when opened closely. See `D-052`.
- **OPEN-02e3** Closed. Show a thumbnail when stored; otherwise a placeholder. Opening a thumbnail offline without the full file also shows a placeholder. A per-device file-storage limit can drop old thumbnails. See `D-053` through `D-055`.
- **OPEN-02e3a** Closed. Adjustable limit, starting default 1 GB, revisit after usage. See `D-056`.
- **OPEN-02e4** Closed. New device downloads text, recent large files, and thumbnails that fit the limits. See `D-057`.
- **OPEN-02e4a** Closed. 1 GB large-file budget plus 200 MB small-file/thumbnail budget. See `D-058`.
- **OPEN-02e4b** Closed. Thumbnails and originals under 1 MB are small. See `D-059`.
- **OPEN-02e5** Closed. Warn and ask to raise limits or adjust days; if still needed, drop oldest unpinned files so the app keeps working. See `D-060`.
- **OPEN-02e6** Closed. Cellular is allowed for all file sync when the server is reachable. See `D-061`.
- **OPEN-02e7** Closed. Export text and only the files stored on this device; missing files become placeholders. See `D-062`.
- **OPEN-02e8** Closed. Unpinning returns files to the normal cache rules. See `D-063`.

**Status:** Closed. Cache rules are locked in `D-047` through `D-063`.

### OPEN-02f Day and Topic display names

**Status:** Closed  
**Decision:** A Day is named by its date only. Topics keep titles. See `D-064`.

---

## OPEN-03 Topic graph cards and layout memory

**Status:** Open. Current sub-item: `OPEN-03d2`  
**Why it matters:** The graph is a secondary visual view. Layout and node types still need decisions.

Locked so far: note taking stays on Day and Topic pages (`D-065`). Graph nodes are titled bubbles or rectangles (`D-066`). Lines are unlabeled (`D-067`). Zoom can reveal a few bullets (`D-068`). More-connected Topics get more emphasis (`D-069`).

### OPEN-03a Days on the graph

**Status:** Closed  
**Decision:** Days appear as their own bubbles, labeled by date. A Day bubble is the least important bubble. See `D-070`.

### OPEN-03b Layout memory

**Status:** Closed  
**Decision:** Remember positions on this device only, with a reset to the automatic arrangement. See `D-071`.

### Proposal A — No saved positions; auto-arrange every time

**How it works for the user:** Open the map and the Topics are arranged automatically. Dragging is temporary. Next visit, the map rearranges itself.

**Good for:** Simple. No extra saved state.

**Weak for:** Spatial memory is lost. The map will not stay in the shape you left it.

### Proposal B — Remember positions on this device only

**How it works for the user:** Drag Topics into a useful arrangement. This phone or laptop remembers that layout. Another device may show a different arrangement of the same Topics.

**Good for:** Matches "I put the engine notes on the left of this screen." Avoids syncing cosmetic layout.

**Weak for:** The map is not identical across devices.

### Proposal C — Sync positions to every device

**How it works for the user:** Arrange the map on the laptop, open the phone, and the same layout appears.

**Good for:** One mental map everywhere.

**Weak for:** Screen sizes differ. A laptop layout may be cramped or odd on a phone. Layout changes become sync data.

### Proposal D — List and outline first; treat the map as optional later

**How it works for the user:** Daily notes and Topic pages work as text. The visual map can come after those views feel solid.

**Good for:** Less to design now.

**Weak for:** The original concept treats the map as part of how Topics split, merge, and show relationships.

### Notes for downselection

This question is about what the map is for and whether positions should be remembered. It does not require choosing drawing libraries yet.

### OPEN-03c Clicking a graph bubble

**Status:** Closed  
**Decision:** Click expands the bubble for viewing. Expanded bubbles have Open page and Collapse bubble. Multiple bubbles can be expanded. Topic pages list linked bullets newest first; clicking one opens its Day page. See `D-072` through `D-075`.

### OPEN-03d Topic split and merge

**Status:** Partially closed  
**Decision:** Merge and split work from both graph and Topic pages. See `D-076` through `D-079`.

### OPEN-03d1 Selected graph lines during split

**Status:** Closed  
**Decision:** Split creates a new blank Topic linked to the bullets or Topics at the other end of the selected lines. The user must at least title the new Topic. Day-Topic graph lines stand in for bullet-Topic links to avoid clutter. See `D-080` through `D-082`.

### OPEN-03d2 Dashed vs solid graph lines

**Status:** Open  
Kyle suggested this as a possible way to keep the graph readable:

- Solid line: Topic to Topic
- Dashed line: Topic to a bullet, even if the graph only has room to show that as Topic-to-Topic or Day-to-Topic

Confirm whether this visual distinction should be locked.

### OPEN-03d3 Merge results

**Status:** Queued  
After two or more Topics are merged, it is still open which Topic survives, what happens to the other titles, and how synthesis notes combine.

---

## OPEN-04 Offline edit conflicts

**Status:** Open, queued  
**Why it matters:** Two devices can edit the same bullet while offline. The system needs a rule that does not silently lose writing.

Example: the phone and the laptop both change the same bullet before either syncs.

### Proposal A — Last write wins

**How it works for the user:** The edit with the later timestamp stays. The earlier edit disappears.

**Good for:** Simple. No extra bullets appear.

**Weak for:** Silent data loss. Bad for notes.

### Proposal B — Keep the newer text, save the older text as a conflict copy

**How it works for the user:** The bullet shows the newer edit. A sibling bullet appears under it with the other version, marked as a conflict copy, so both texts still exist.

**Good for:** No silent loss. Matches the original spec.

**Weak for:** The daily stream can get cluttered until the copies are cleaned up.

### Proposal C — Keep both versions and ask the user to resolve

**How it works for the user:** After sync, the bullet is marked conflicted. Opening it shows both versions and asks which text to keep, or lets the user combine them.

**Good for:** Clearest control. No surprise extra bullets unless the user wants them.

**Weak for:** Requires a resolution screen and a "needs attention" state.

### Proposal D — Field-level merge where possible, then a text rule

**How it works for the user:** If one device moved a bullet and the other edited its text, both changes survive. If both devices edited the same text, use Proposal A, B, or C for that text only.

**Good for:** Avoids treating every simultaneous change as a full collision.

**Weak for:** Still needs a text-conflict rule.

### Notes for downselection

A likely combination is D plus either B or C. Clock differences between devices also matter if timestamps decide the winner; that can be designed after the user-facing rule is chosen.

**Decision:** pending
