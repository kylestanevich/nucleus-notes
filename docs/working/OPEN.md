# Open questions

Discuss these one at a time. Proposals are written here so they are not lost between chats.

Current discussion: **OPEN-07a Timestamp ties**. `OPEN-05` is closed. Locked review decisions run through `D-127`. Remaining complete-design Proposals are written in `OPEN-07` and are not locked. After those, `OPEN-06a` offline and unsynced status, then `OPEN-06b` pinned Topic files when storage is exhausted, remain unanswered.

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

**Decision:** Username and password, remembered per device. See `D-020` through `D-025`.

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
**Decision:** Offline devices must sync when they come back online. A hidden internal marker carries the delete. See `D-027` and `D-028`. Delete versus a later edit is last write wins by change time (`D-112`).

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
**Decision:** Ctrl-Z style undo for the current session, including delete, with a reasonable cap of about 100 steps and redo. No trash view. See `D-037`. Undo still works for the current app session even if the change already reached the server (`D-121`).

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
- **OPEN-02e4** Closed. After first login on a new device, download all text notes, large files that are recent under `D-049` / `D-051` and fit the large-file size budget, and small files that fit the small-file size budget regardless of age. Small files are not bound by the large-file day window. Older large files download when the user opens them. See `D-057` and `D-125`.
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

**Status:** Closed  
**Decision:** Graph and merge rules are locked in `D-065` through `D-090`. Combined Topic history display details can be worked out later.  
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

**Status:** Closed  
**Decision:** Merge and split work from both graph and Topic pages. Split, graph lines, and merge results are locked in `D-076` through `D-090`.

### OPEN-03d1 Selected graph lines during split

**Status:** Closed  
**Decision:** Split creates a new blank Topic linked to the bullets or Topics at the other end of the selected lines. The user must at least title the new Topic. See `D-080` through `D-082`. Day-Topic graph lines later changed: each bullet link gets its own dashed line from the Topic to that Day (`D-114`).

### OPEN-03d2 Dashed vs solid graph lines

**Status:** Closed  
**Decision:** Solid lines are Topic-to-Topic. Dashed lines are Topic-to-bullet, including Day-to-Topic and Topic-to-Topic drawings of a Topic-owned bullet link. See `D-083`.

### OPEN-03d2a Mixed originating links from one Topic

**Status:** Closed  
**Decision:** When a Topic has several originating links, each graph line is styled from the far end of that line's own link. See `D-084`. This is Example 1: one Topic can have a solid line to one Topic, a dashed line to a Day, and a dashed line to another Topic.

### OPEN-03d2b Same two Topics with both a Topic link and a bullet link

**Status:** Closed  
**Decision:** If the same two Topic bubbles have both a Topic-to-Topic link and a Topic-to-bullet link, the graph shows two lines between them: one solid and one dashed. See `D-085`.

### OPEN-03d3 Merge results

**Status:** Closed  
**Decision:** The original Topic keeps its title. Merging Topics' notes are appended as title bullets with sub-bullets. The original Topic is the drop target, or the Topic page where multi-select started. Linked bullets and Topics move to the original Topic, then the merging Topic is deleted. Disappear and delete are the same thing here. Merging Topic history is copied onto the original Topic. See `D-086` through `D-090`.

### OPEN-03d3a Whether merging Topics disappear after merge

**Status:** Closed  
**Decision:** Merging Topics disappear after merge. Disappear and delete are the same thing. The original Topic is the drop target, or the Topic page where multi-select was made from. Linked bullets and Topics are added to the original Topic before the merging Topic is deleted. See `D-087` through `D-089`.

### OPEN-03d3b History of a merged Topic

**Status:** Closed  
**Decision:** Copy the merging Topic's history onto the original Topic, plus the merge. Display and ordering details can be worked out later. See `D-090`.

---

## OPEN-04 Offline edit conflicts

**Status:** Closed  
**Decision:** Last write wins. The later edit stays. The earlier edit disappears. Edits are compared in server-common time, using a clock offset measured at setup and refreshed on every sync. See `D-091` and `D-092`. Last write wins uses the time of the change, including a delete versus an edit (`D-112`).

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

**Decision:** Last write wins. See `D-091`.

### OPEN-04a How last write wins decides which edit is later

**Status:** Closed  
**Decision:** Refresh the server offset on every sync, using a round-trip time check. Offline edits use the last measured offset. See `D-092`.

The proposals below are kept for the record. Kyle chose last write wins. The remaining question was how the system decides which edit is later, because phone and laptop clocks can disagree.

Example: the phone clock is 10 minutes fast. The laptop edits a bullet at 3:00. The phone edits the same bullet at 2:55 real time, but the phone clock says 3:05. A device-clock rule would keep the phone edit even though the laptop edit happened later in real time.

#### Proposal A — Use each device's own edit timestamp

**How it works for the user:** Whichever device clock says the edit happened later wins.

**Good for:** Simple. Matches "last write" in the ordinary sense.

**Weak for:** A wrong device clock can keep the older real-world edit.

#### Proposal B — Use the time the server receives each edit

**How it works for the user:** Whichever edit reaches the home server later wins. A device that stayed offline longer can overwrite an edit that already synced.

**Good for:** One clock: the server. Device clock errors do not decide the winner.

**Weak for:** This is last-to-sync, not last-to-edit. An older offline edit can replace a newer edit that already reached the server.

#### Proposal C — Use device timestamps, with the server clock as a check

**How it works for the user:** Normal edits use device time. If a device timestamp is far ahead of the server, the server treats that timestamp as suspect.

**Good for:** Keeps last-to-edit in the usual case, and limits damage from a badly wrong clock.

**Weak for:** Needs a rule for how far ahead is too far.

#### Proposal D — Record a server offset at device setup

**How it works for the user:** During device setup, Nucleus records the device clock and the server clock. The device then knows its offset from the server. Later edits are converted to a shared server time before last write wins compares them.

**Good for:** Corrects a clock that is already wrong at setup. Keeps last-to-edit instead of last-to-sync.

**Weak for:** A setup-only offset goes stale. Device clocks drift, and a user can change the device clock later. A long offline stretch after setup can reopen the same clock problem.

#### Proposal E — Refresh the server offset on every sync, using a round-trip time check

**How it works for the user:** Same shared server time as Proposal D, except the offset is measured again whenever the device can reach the server. The device notes when it sent the request and when the reply came back, so network delay is included in the offset. Offline edits use the last measured offset.

**Good for:** More mechanical than a one-time setup stamp. Clock drift is corrected the next time the device is online. Last write wins still compares when the edits were made.

**Weak for:** During a long offline stretch, the stored offset can still drift a little. This is usually seconds, not the 10-minute setup error.

#### Proposal F — Ignore wall clocks; use sync order and a fixed tie-break

**How it works for the user:** If one edit already reached the server before the other device made its edit, the later synced edit wins. If both edits were made offline without seeing each other, a fixed rule picks the winner, such as server arrival order or a device id.

**Good for:** No device-clock math. Fully mechanical.

**Weak for:** Concurrent offline edits are no longer decided by which person actually typed later.

#### Notes for downselection

Last write wins uses the time of the change. A later edit can bring a deleted note back (`D-112`).

Kyle proposed Proposal D. The more mechanical form of that same idea is Proposal E: measure the offset at setup and again on every later sync.

**Decision:** Proposal E. See `D-092`.

---

## OPEN-05 Remaining design gaps found in the 2026-12-25 audit

**Status:** Closed  
**Decision:** The audit questions listed here are closed. Lost-device revoke, password-change sign-out, last write wins by change time including delete versus edit, and offline edits around a password change are locked in `D-110` through `D-113`. Per-bullet-link Day-to-Topic dashed lines are locked in `D-114`. Topic-page Topic links, Topic notes as bullets, and create, split, merge, link, and unlink from both the page view and the graph view are locked in `D-115` through `D-119`. Title on create and split is locked in `D-120`. The Topic-action collision test is locked in `D-099`. Session undo after a change has already reached the server is locked in `D-121`. Home-LAN HTTPS is locked in `D-122`. Offline midnight Day, including travel, is locked in `D-010` and `D-123`. Split moving links only, with the original Topic keeping its own notes and the new Topic starting with empty notes, is locked in `D-124`. New-device download following the later `D-055` / `D-059` reading over the older `D-057` sentence is locked in `D-057` and `D-125`. Same-date Day reconcile, keeping one Day and merging bullets with earlier bullets higher and later bullets lower, is locked in `D-126`. The NTP four-timestamp clock offset on Nucleus sync is locked in `D-092` and `D-127`. Remaining complete-design Proposals are not locked. Merge keeping one copy of a duplicate link is an obvious item awaiting bulk review, not a locked decision. The new-device download reading was logged as obvious and locked. Timestamp ties and cycle re-anchor stay unlocked.
**Why it matters:** `OPEN-01` through `OPEN-04` are closed, but a review of `docs/working/` against the original baseline found product and schema questions that were never asked. These should be closed, or explicitly deferred, before treating design as finished.

Discuss these one at a time.

### OPEN-05a Split: do selected links leave the original Topic?

**Status:** Closed  
**Decision:** Split moves the selected links off the original Topic. At least one link must remain on the original Topic. Split does not link the old and new Topics together. See `D-093` through `D-095`.

### OPEN-05b Can a Topic exist with Topic links but no bullets?

**Status:** Closed  
**Decision:** A Topic can live with Topic links and no bullets. It remains as long as it has at least one link of either kind. See `D-014`, `D-036`, and `D-096`.

### OPEN-05c How Topics are created besides split and merge

**Status:** Closed  
**Decision:** Select the bullet or Topic first, then create a blank Topic linked to that selection. A Topic cannot be created and linked later. Multiple selected items all link to the new Topic. See `D-097`.

The earlier proposals and clarifications are kept for the record.  
The original spec creates Topics by promoting one bullet, bridging two bullets, linking to an existing Topic, or making a meta-Topic. `WORK.md` still lists promote, pair, and meta-Topic history. Working decisions lock split and merge, and they lock link/unlink, but they never locked the everyday create-Topic actions.

A Topic can now live with Topic links and no bullets (`D-096`).

#### Proposal A — Promote, pair, and link; no separate meta-Topic

**How it works for the user:** From a daily bullet, promote it into a new Topic, or pair two bullets into a new Topic. Link a bullet or Topic to an existing Topic. Merge combines overlapping Topics. There is no extra meta-Topic action.

**Good for:** Covers everyday capture and connecting. Merge already combines Topics.

**Weak for:** There is no dedicated "group these two Topics under a broader Topic" action, unless the user creates a Topic and links them.

#### Proposal B — Also keep meta-Topic

**How it works for the user:** Same as A, plus Combine Two Topics: create a higher-level Topic that links the selected Topics, without deleting them.

**Good for:** Matches the original spec. Useful if grouping should not merge notes.

**Weak for:** Overlaps with creating a Topic and linking other Topics to it. Merge already handles overlapping Topics.

#### Proposal C — Create a blank titled Topic, then link

**How it works for the user:** The user creates a Topic by giving it a title. Links are added afterward from bullets or other Topics. Promote and pair are shortcuts for that same result.

**Good for:** One create path. Split already creates a titled Topic this way.

**Weak for:** More steps for the common "this bullet should become a Topic" case, unless promote remains as a shortcut.

#### Notes for downselection

Link and unlink are already locked (`D-012`, `D-013`). Split and merge are already locked. This question is only about the other ways a Topic first appears.

Kyle said the idea of Proposal B is that a new Topic can be created by linking to an existing Topic. That can mean:

- There is no separate meta-Topic command.
- From an existing Topic, the user creates a new titled Topic and links the two Topics.
- Because a Topic can live with Topic links and no bullets (`D-096`), that new Topic can stand even before it has daily notes.

Linking to an existing Topic does not create a Topic by itself. The create step is making the new Topic; the link is what connects it.

Kyle then clarified the create flow:

- The original spec used "meta-Topic" for a higher-level Topic created to group other Topics. That term is not needed if the create flow is select-then-create.
- A Topic cannot be created first and linked later. The item to link is selected first, then a blank Topic is created.
- "Promote" was only a name for: select a bullet, then create a Topic linked to that bullet.

**Decision:** Select first, then create a blank Topic linked to the selection. See `D-097`.

### OPEN-05d Last-write-wins scope

**Status:** Closed  
**Decision:** Last write wins applies to the whole bullet. If the laptop edit is later, the earlier phone edit is lost, even if the phone changed a different part of that bullet. See `D-098`.  
`D-091` says last write wins: the later edit stays and the earlier edit disappears. Kyle asked for examples because the scope was unclear.

The question is not whether last write wins. That is already locked. The question is what counts as "the edit" when two devices change the same bullet in different ways.

Start with this shared bullet on both phone and laptop:

- Text: `Check carb jetting`
- Place: under `Engine work`
- Checkbox: unchecked

Then both devices go offline.

#### Example 1 — Both devices change the same text

- Phone changes the text to `Check carb jetting this weekend`
- Laptop changes the text to `Carb jetting done`

Both devices changed the same thing: the text. Last write wins keeps the later text. The earlier text disappears. Whole-bullet and field-level rules do the same thing here.

#### Example 2 — One device moves the bullet; the other edits the text

- Phone indents the bullet so it sits under `Carburetor`
- Laptop leaves the place alone and changes the text to `Check carb jet size, not mixture`

This is the case that needs a scope rule.

**Whole-bullet last write wins:** the later whole bullet wins. If the laptop edit is later, the new text stays and the phone's indent is lost. If the phone edit is later, the indent stays and the laptop text is lost.

**Field-level last write wins:** place and text are separate. After sync, the bullet is indented under `Carburetor` and the text is `Check carb jet size, not mixture`.

#### Example 3 — One device checks the box; the other edits the text

- Phone checks the checkbox
- Laptop changes the text to `Carb jetting done`

**Whole-bullet:** one later whole bullet wins, so either the check or the new text can be lost.

**Field-level:** the box stays checked and the text becomes `Carb jetting done`.

Kyle confirmed that the most recent edit wins, even if that device syncs later. That is already `D-091` and `D-092`. The remaining Example 2 question is whether the later laptop text edit replaces the whole bullet, including the phone indent, or only replaces the text.

#### Example 4 — Topic actions, not bullet fields

- Phone merges `Carburetor` into `Engine`
- Laptop splits some `Engine` links into a new `Fuel` Topic

These are not text, place, or checkbox changes. They are whole Topic actions. A later question can decide those after the bullet-scope rule is chosen.

#### Proposal A — Whole-bullet last write wins

**How it works for the user:** In Examples 2 and 3, the later whole bullet wins. One of the two changes can disappear.

#### Proposal B — Field-level last write wins

**How it works for the user:** In Examples 2 and 3, both changes survive. In Example 1, the later text still wins.

#### Proposal C — Field-level for ordinary edits; whole-action last write wins for merge, split, link, and unlink

**How it works for the user:** Examples 1 through 3 use Proposal B. Example 4 uses last write wins on the Topic action as a whole.

**Decision:** Whole-bullet last write wins. See `D-098`.

### OPEN-05d1 Last write wins for Topic actions

**Status:** Closed  
**Decision:** If two offline Topic actions touch different links, both can survive. If they touch the same Topic or the same links, the later action wins. See `D-099`. Later replaced: two offline Topic changes collide only when they touch the same link, when one removes a Topic the other still needs, or when both change the same Topic's title or notes. Sharing a Topic is not enough (`D-099`).  
Bullet conflicts now use whole-bullet last write wins (`D-098`). Topic actions still need a rule.

Example: both devices are offline.

- Phone merges `Carburetor` into `Engine`
- Laptop splits some `Engine` links into a new `Fuel` Topic

#### Proposal A — Later Topic action wins as a whole

**How it works for the user:** The later Topic action stays. The earlier Topic action is lost, even if the two actions touched different links.

#### Proposal B — Keep both Topic actions when they do not collide

**How it works for the user:** If the merge and split touch different links, both can survive. If they touch the same Topic or the same links, the later action wins.

#### Proposal C — Apply the later action on top of the earlier one when possible

**How it works for the user:** Sync tries to keep both actions by applying the earlier one first, then the later one. If the later action can no longer run, it is dropped.

**Decision:** Keep both Topic actions when they do not collide. See `D-099`. The later collision test is `OPEN-05l`.

### OPEN-05e Hidden delete markers and long-offline devices

**Status:** Closed  
**Decision:** Keep hidden delete markers until every known signed-in device has synced past the delete. Lost-device removal is still `OPEN-05h`. See `D-100`.  
`D-028` and `D-035` keep a hidden delete history so an offline device cannot revive a deleted note. No retention rule was locked. If a device stays offline longer than that hidden history is kept, a deleted note could return.

Example: the laptop deletes a bullet. The phone is offline for a long time and still has that bullet. When the phone comes back, the hidden delete marker is what keeps the bullet from returning.

#### Proposal A — Keep hidden delete markers forever

**How it works for the user:** A deleted note stays deleted, no matter how long a device was offline.

**Good for:** Delete stays deleted with no time limit. Matches `D-028`.

**Weak for:** The hidden history grows over years. For a personal notes app this is usually small.

#### Proposal B — Keep hidden delete markers for a long fixed time, then drop them

**How it works for the user:** A device that returns within that time still sees the delete. A device offline longer than that could revive the deleted note.

**Good for:** Hidden history does not grow forever.

**Weak for:** Needs a time limit. A long-offline phone can bring deleted notes back.

#### Proposal C — Keep hidden delete markers until every known device has synced past the delete

**How it works for the user:** The marker stays until each signed-in device has come back and received the delete.

**Good for:** Covers long-offline devices that the server still knows about.

**Weak for:** A forgotten or lost device can keep markers forever unless that device is removed.

**Decision:** Keep markers until every known device has synced past the delete. See `D-100`.

### OPEN-05f Topic history view

**Status:** Closed  
**Decision:** Keep Topic history in the background only. There is no history screen. See `D-101`.  
`D-090` already says combined history display details can wait. It is still unsaid whether the user sees a Topic history timeline at all. The original spec had an uneditable History Timeline on each Topic. `WORK.md` still lists Topic history.

#### Proposal A — Show a Topic history view

**How it works for the user:** Each Topic has a history the user can open. It lists structural changes such as create, link, unlink, split, and merge. Combined merge history display details can still wait.

#### Proposal B — Keep history in the background only

**How it works for the user:** The system records Topic history for sync and merge, but there is no history screen. The user works from the current notes.

#### Proposal C — Decide later, after Topic pages exist

**How it works for the user:** History is stored. Whether it is shown can wait until Topic pages are in use.

**Decision:** Keep history in the background only. See `D-101`.

### OPEN-05g Graph and Topic page leftovers

**Status:** Closed  
**Decision:** Expanded graph bubbles are view only (`D-102`). The graph shows Days that link to a Topic, plus recent Days, with a recent-Day setting defaulting to 7 days (`D-103`, `D-104`). A Topic page can be side by side when there is enough space, with the option to force either layout; limited space forces stacked notes first, then linked bullets below (`D-105`).

### OPEN-05g1 Can an expanded graph bubble edit notes?

**Status:** Closed  
**Decision:** Expanded graph bubbles are view only. To edit, use Open page. See `D-102`.  
`D-065` says normal note taking happens on the Day page or Topic page. The graph is a separate visual view. `D-072` says clicking a bubble expands it so the notes can be viewed, with Open page and Collapse bubble.

#### Proposal A — Expanded bubbles are view only

**How it works for the user:** Expand a bubble to read the notes. To edit, use Open page.

#### Proposal B — Expanded bubbles can edit notes in place

**How it works for the user:** Expand a bubble and edit the notes there, without leaving the graph.

#### Proposal C — View by default; Open page to edit

**How it works for the user:** Same as A. The expanded bubble is for reading and comparing. Editing happens on the Day or Topic page.

**Decision:** Expanded bubbles are view only. See `D-102`.

### OPEN-05g2 Which Day bubbles appear on the graph?

**Status:** Closed  
**Decision:** Show Days that link to a Topic, plus recent Days even if they have no Topic links yet. See `D-103`.  
`D-070` says Days appear as their own graph bubbles, labeled by date. A Day bubble is the least important bubble. It does not say whether every Day appears, or only Days that link to a Topic.

#### Proposal A — Show only Days that link to a Topic

**How it works for the user:** A Day with no Topic links stays off the graph. Days that have Topic links appear as date bubbles.

#### Proposal B — Show every Day

**How it works for the user:** Every Day appears as its own bubble, even if none of its bullets are linked to a Topic.

#### Proposal C — Show linked Days, plus recent Days

**How it works for the user:** Days with Topic links appear. Recent Days also appear even if they have no Topic links yet.

**Decision:** Show linked Days, plus recent Days. See `D-103`.

### OPEN-05g2a How long a Day counts as recent on the graph

**Status:** Closed  
**Decision:** A setting, starting default 7 days. See `D-104`.  
`D-103` shows recent Days on the graph even if they have no Topic links. The recent window is still open. A Day is determined by the server timezone (`D-010`).

#### Proposal A — Last 7 days

**How it works for the user:** Today and the previous 6 Days appear even with no Topic links.

#### Proposal B — Last 30 days

**How it works for the user:** The last 30 Days appear even with no Topic links. This matches the starting recent-file window.

#### Proposal C — A setting, default 7 or 30 days

**How it works for the user:** The user can change how many recent Days appear on the graph.

**Decision:** A setting, default 7 days. See `D-104`.

### OPEN-05g3 Topic page layout of synthesis notes and linked bullets

**Status:** Closed  
**Decision:** Side by side when there is enough space, with the option to force either layout. Limited space forces stacked notes first, then newest-first linked bullets below. See `D-105`.  
A Topic has its own notes, and `D-074` says the bottom of a Topic page lists linked bullets newest first. The original spec put synthesis notes and linked stream notes side by side. That layout was never locked.

#### Proposal A — Synthesis notes first, linked bullets below

**How it works for the user:** The Topic page starts with the Topic's own notes. The newest-first linked bullets are at the bottom, as `D-074` already says.

#### Proposal B — Side by side on a wide screen

**How it works for the user:** On a laptop, synthesis notes and linked bullets sit side by side. On a phone, they stack.

#### Proposal C — Linked bullets first, synthesis notes below

**How it works for the user:** The Topic page starts with the newest linked bullets. The Topic's own notes come after.

**Decision:** Side by side when space allows, with a forced stacked layout when space is limited. See `D-105`.

### OPEN-05h Account setup and lost devices

**Status:** Closed  
**Decision:** First username and password, owner-created users, separate notes per user, and remote password change are locked in `D-106` through `D-109`. Settings can revoke a signed-in device. Changing the password signs out every other device. See `D-110` and `D-111`.  
Login is locked, including remembered devices. Sign-out happens by manual logout, by revoke, or by a password change on another device (`D-021`, `D-110`, `D-111`).

### OPEN-05h1 First username and password

**Status:** Closed  
**Decision:** The owner creates their own username and password on the server when the server is commissioned. The owner can create other users. Everyone gets their own notes. This is not a shared team notebook. Users can change their password remotely from a settings page on a phone or laptop. See `D-106` through `D-109`. This replaces the earlier single-owner reading.  
`D-020` requires a username and password. It does not say how that first account is created on a new server.

#### Proposal A — Set the username and password during server setup

**How it works for the user:** When the server is first started, setup asks for the username and password. After that, devices log in with those credentials.

#### Proposal B — First browser visit creates the account

**How it works for the user:** The first time anyone opens Nucleus, that person chooses the username and password. Later visits log in.

#### Proposal C — A setup file on the server

**How it works for the user:** The person running the server puts the username and password in a server setup file before starting Nucleus.

**Decision:** The owner creates their own username and password on the server when the server is commissioned. The owner can create other users. Everyone gets their own notes. This is not a shared team notebook. Users can change their password remotely from a settings page on a phone or laptop. See `D-106` through `D-109`.

### OPEN-05h2 Lost-device revoke

**Status:** Closed  
**Decision:** Settings lists signed-in devices and can revoke one. After revoke, that device must log in again and no longer holds delete markers open. Changing the password signs out every other device. Those devices must log in again. Last write wins by the time of the change, not the sync time. A later change replaces an earlier change to the same item, including a delete versus an edit: the later of the two wins, and a later edit can bring a deleted note back. If a password change happens while a device is offline, edits that device made before the password change still sync under last write wins. Edits that device made after the password change are discarded permanently. The server keeps no record of those post-password-change edits. The device can make changes again only after it logs in and completes a full sync. See `D-110` through `D-113`.  
`D-021` keeps a device signed in until sign-out. `D-100` keeps hidden delete markers until every known signed-in device has synced past the delete. A lost or forgotten device that is never removed can keep those markers forever. This question is whether a signed-in device can be revoked without that device.

#### Proposal A — No remote revoke; logout only on the device itself

**How it works for the user:** A lost phone stays signed in unless someone still has the phone and logs it out. Hidden delete markers stay until that phone syncs.

#### Proposal B — Settings can list signed-in devices and revoke one

**How it works for the user:** From a remaining signed-in device, open settings, see the known devices, and revoke the lost one. After revoke, that device must log in again, and it no longer holds delete markers open.

#### Proposal C — Change the password to sign every other device out

**How it works for the user:** If a device is lost, change the username or password. Every other signed-in device is logged out and must log in again.

**Decision:** Settings lists signed-in devices and can revoke one. After revoke, that device must log in again and no longer holds delete markers open. Changing the password signs out every other device. Last write wins by the time of the change, including a delete versus an edit. Offline edits around a password change follow `D-113`. See `D-110` through `D-113`.

### OPEN-05i Day-Topic graph lines and split

**Status:** Closed  
**Decision:** Each bullet link gets its own dashed line from the Topic to that Day. One Topic and one Day can have several dashed lines. Selecting one of those lines selects only that bullet link, and split moves only that link. This replaces `D-080`'s one Day-to-Topic line that stood in for every bullet link from that Day. See `D-114`.  
**Why it matters:** `D-080` drew one Day-to-Topic line for every bullet link from that Day. `D-082` says split attaches the bullets or Topics at the other end of the selected lines. The far end of that one line was a Day, so the docs never said which bullet links moved.

Kyle approved this complete-design item with a change. The earlier Proposal that selecting one Day-Topic line moves every bullet link from that Day is not locked. Remaining complete-design Proposals stay unlocked.

### OPEN-05j Topic-to-Topic links on a Topic page

**Status:** Closed  
**Decision:** A Topic's notes are bullets, the same way a Day's notes are bullets. A Topic needs at least one link. Removing the last link removes the Topic. A Topic can link to another Topic or to a bullet. A split makes a new Topic by moving at least one link off the old Topic, but not every link. The moved links leave the old Topic and belong to the new one. Creating a Topic, splitting, merging, adding a link, and removing a link all work from the page view and from the graph view. A Topic page lists and operates on Topic links the same way the graph does. See `D-115` through `D-119`.  
**Why it matters:** `D-074` listed linked bullets on a Topic page. `D-079` split by selecting those bullets. `D-081` also allows Topic-to-Topic links. Graph split could already move Topic links. Topic pages could not.

Kyle approved this complete-design item as operating rules. Remaining complete-design Proposals stay unlocked, including title on create.

### OPEN-05k Title on create

**Status:** Closed  
**Decision:** A new Topic is saved only after it has a title. A blank Topic means it starts with empty notes, not an empty title. Cancel before entering a title creates nothing. Split uses the same title rule. See `D-120`.  
**Why it matters:** `D-011` says Topics have an explicit title. `D-082` requires a title on split. `D-097` creates a blank Topic and did not say whether it could be saved untitled.

Kyle approved this complete-design item. Remaining complete-design Proposals stay unlocked, including the `D-099` collision test.

### OPEN-05l Topic-action collision test

**Status:** Closed  
**Decision:** Two offline Topic changes collide only when they touch the same link, when one removes a Topic the other still needs, or when both change the same Topic's title or notes. Sharing a Topic is not enough. If they collide, the later change wins and the earlier one is dropped. If they do not collide, both stay, earlier first then later. Time means when the change was made, not when the device synced. Example: merge into Engine and split of different Engine links can both stay. See `D-099`.  
**Why it matters:** `D-099` said both actions can survive if they touch different links, and the later action wins if they touch the same Topic or the same links. The recorded merge-into-Engine / split-Engine example touches the same Topic even when the links differ.

Kyle approved this complete-design item. Remaining complete-design Proposals stay unlocked.

### OPEN-05m Undo after sync

**Status:** Closed  
**Decision:** Undo still works for the current app session, even if the change already reached the server. Undo writes a new change with a new time: restore deleted notes or revert the edit. Other devices receive that restore. Closing or reloading the app ends undo, and after that a delete is permanent. See `D-121`.  
**Why it matters:** `D-037` keeps session undo, including delete, and says undo does not need to survive close or reload. It did not say whether undo still works after the change has already synced.

Kyle approved this complete-design item. Remaining complete-design Proposals stay unlocked.

### OPEN-05n Home-LAN HTTPS

**Status:** Closed  
**Decision:** The installed app needs a secure connection to keep notes offline. On the Windows development PC, localhost is enough for same-machine use, and HTTPS is preferred. A phone on the home network needs HTTPS. The server serves HTTPS on the home network and on WireGuard, using the same hostname. At home that name points at the local server. Away from home, WireGuard comes first, then the same address. Public ports stay closed. WireGuard is not required at home or for local development. See `D-122`.  
**Why it matters:** `D-006` uses a local browser on the Windows PC. `D-023` opens the Nucleus webpage on the home network. The installed app needs a secure connection to keep notes offline. Working docs had not locked how HTTPS works on the home network, on the development PC, or over WireGuard.

Kyle approved this complete-design item. Remaining complete-design Proposals stay unlocked.

### OPEN-05o Offline midnight Day

**Status:** Closed  
**Decision:** A Day always follows the server's time. If the user is traveling, a Day is still the server's day, not the timezone the user is currently in. Offline past midnight uses the server timezone. Notes already written are not moved later. See `D-010` and `D-123`.  
**Why it matters:** `D-010` said a Day is determined by the local timezone of the Nucleus server. Working docs had not locked what happens if the user is traveling, if a device is offline past midnight, or whether notes already written later move to another Day.

Kyle approved this complete-design item with this travel rule. Remaining complete-design Proposals stay unlocked.

### OPEN-05p Split of Topic-owned notes

**Status:** Closed  
**Decision:** A split moves links only. The original Topic keeps its own notes. The new Topic starts with empty notes. See `D-124`.  
**Why it matters:** `D-093` says split moves the selected links off the original Topic. Working docs had not locked whether split also moves or copies the original Topic's own notes.

Kyle approved this complete-design item. Remaining complete-design Proposals stay unlocked.

### OPEN-05q New-device download reading

**Status:** Closed  
**Decision:** After first login on a new device, download all text notes, large files that are recent under `D-049` / `D-051` and fit the large-file size budget, and small files that fit the small-file size budget regardless of age. Small files are not bound by the large-file day window. Older large files download when the user opens them. This is the later `D-055` / `D-059` reading over the older `D-057` sentence. See `D-057` and `D-125`.  
**Why it matters:** The older `D-057` sentence put small files under the large-file window and the large-file size limit. `D-055` and `D-059` say small files are not bound by that window.

Kyle approved this complete-design item as obvious and already discussed. It is logged as an obvious item and locked so the `D-057` contradiction is closed. Remaining complete-design Proposals stay unlocked.

### OPEN-05r Same-date Day reconcile

**Status:** Closed  
**Decision:** If two offline devices create the same Day and add notes, the Day is kept and the bullets are merged, with the earlier bullets being higher on the page and the later bullets being lower on the page. Order is by when the bullets were written: earlier higher, later lower. Keep one Day for that date. See `D-126`.  
**Why it matters:** Two offline devices can create the same date and add notes. The earlier complete-design Proposal appended the discarded Day's bullets after the kept Day's bullets. Kyle's rule orders the merged bullets by when they were written.

Kyle answered this complete-design item. This replaces the Proposal that appended the discarded Day's bullets after the kept Day's bullets. Remaining complete-design Proposals stay unlocked, including clock-offset formula, timestamp ties, and cycle re-anchor.

### OPEN-05s Clock-offset formula

**Status:** Closed  
**Decision:** Use the NTP four-timestamp offset on Nucleus sync. Each sync measures the difference between the device clock and the Nucleus server clock. Store the last successful offset. Offline edits are stamped as device time plus that offset, so a later change still wins if the device clock is off. Do not use NTP, SNTP, PTP, HTTP Date, or browser/OS clocks as-is. A browser app cannot run NTP or set the device clock. Remaining limit: clock drift during a long offline stretch. See `D-092` and `D-127`.  
**Why it matters:** `D-092` already measures a clock offset on every sync with a round-trip time check. The complete-design Proposal filled the four-timestamp formula. Working docs had not locked that formula, or that Nucleus must not use NTP, SNTP, PTP, HTTP Date, or browser/OS clocks as-is.

Kyle approved this complete-design item. Remaining complete-design Proposals stay unlocked, including timestamp ties and cycle re-anchor.

### Obvious items

Kyle asked that obvious items be logged.

- Merge keeps one copy of a duplicate link. Not locked. Awaiting bulk review.
- New-device download follows the later `D-055` / `D-059` reading over the older `D-057` sentence. Logged as obvious and already discussed. Locked as `D-125`.

### Already deferred on purpose

These are not forgotten. They were parked:

- Combined Topic history display details, now moot because history is background only (`D-101`)
- Richer text later (`D-004`)
- Cache size defaults revisited after usage (`D-056`, `D-059`)
- 3D mesh and CAD viewing later (`WORK.md`)
- Public user documentation later (`D-002`)
- Backup and disk strategy out of scope (`D-009`)

---

## OPEN-06 Remaining offline planning

**Status:** Open  
**Why it matters:** Offline cache, return-to-sync, delete-stays-deleted, and conflict rules are already locked. A few user-facing offline questions were never asked. Discuss these one at a time. Do not reopen `D-047` through `D-063`, `D-091`, `D-092`, `D-098` through `D-100`, `D-112`, `D-113`, `D-122`, `D-123`, `D-125`, `D-126`, or `D-127` unless Kyle asks.

Already locked for offline use:

- A device is offline for Nucleus when the home server is unreachable. Public internet without home Wi-Fi or WireGuard counts as offline.
- All text notes stay available and searchable offline (`D-047`).
- New offline writing, including new file bullets, stays on the device until sync (`D-048`).
- A returning device must sync (`D-027`). Delete stays deleted (`D-028`).
- Recent large files, Topic pins, thumbnails, storage limits, and offline Markdown export are locked in `D-049` through `D-063`.
- Offline conflicts use last write wins in server-common time (`D-091`, `D-092`, `D-098`, `D-099`). Last write wins uses the time of the change, including a delete versus an edit (`D-112`).
- Hidden delete markers stay until every known signed-in device has synced past the delete (`D-100`). A revoked device no longer holds those markers open (`D-110`).
- The installed app needs a secure connection to keep notes offline (`D-122`).
- A Day always follows the server's time, including travel and offline past midnight (`D-010`, `D-123`).
- After first login on a new device, download all text notes, recent large files that fit the large-file budget, and small files that fit the small-file budget regardless of age (`D-057`, `D-125`).
- If two offline devices create the same Day, keep one Day and merge the bullets, earlier higher and later lower (`D-126`).
- Clock offset uses the NTP four-timestamp measurement on Nucleus sync (`D-092`, `D-127`).

### OPEN-06a What Nucleus shows while offline or waiting to sync

**Status:** Open  
The original concept says sync happens quietly in the background, with no manual sync button needed. It does not say whether the user sees that the device is offline, or that some notes and files are still waiting to reach the server. The complete-design Proposal shows a simple sync state: offline, syncing, synced, or error, with no required manual sync button. That Proposal is not locked. See also `OPEN-07`.

#### Proposal A — No offline or sync indicator

**How it works for the user:** The notes look the same online and offline. Sync happens in the background when the server is reachable. There is no Offline label and no waiting-to-sync label.

**Good for:** Quiet daily use. Matches "no manual sync button needed."

**Weak for:** After a walk or a long offline stretch, the user cannot tell whether the phone still holds notes the laptop has not received.

#### Proposal B — A small status only

**How it works for the user:** A small status shows Offline when the server is unreachable, and Waiting to sync when local notes or files have not reached the server yet. There is still no manual sync button. Sync stays automatic.

**Good for:** The user can see whether this device is caught up, without adding a sync chore.

**Weak for:** One more piece of chrome on a notes app that otherwise stays out of the way.

#### Proposal C — Status plus Sync now

**How it works for the user:** Same status as Proposal B, plus a Sync now action the user can tap when they want to force a sync.

**Good for:** Useful if automatic sync ever feels stuck.

**Weak for:** Adds a manual step the original concept tried to avoid.

**Decision:** pending

### OPEN-06b Pinned Topic files when the device is out of storage

**Status:** Open  
`D-060` says that if the device is low on storage, warn first, then drop the oldest unpinned files so note-taking and sync keep working. Pinned Topic files stay unless a later decision says otherwise. This question is that later decision.

#### Proposal A — Pinned files always stay

**How it works for the user:** A pinned Topic's files remain even if the device is out of space. New capture can fail until the user unpins a Topic, raises a limit, or frees space outside Nucleus.

**Good for:** A pin means those files stay, with no surprise eviction.

**Weak for:** A large pinned Topic can fill the phone and block new notes or photos.

#### Proposal B — Warn, then keep pins; block only new large files

**How it works for the user:** Nucleus warns that pinned files are using the space. Text notes and small files still work. New large files wait until space is freed.

**Good for:** Writing stays possible. Pins still mean those files stay.

**Weak for:** Photo capture can fail while a pin is holding old large files.

#### Proposal C — If still out of space after the warning, drop oldest pinned files too

**How it works for the user:** After the `D-060` warning, if space is still needed, Nucleus drops oldest unpinned files first, then oldest pinned files, so the app keeps working. The Topic stays pinned; only the local copies of those files go away.

**Good for:** Note-taking and sync keep working even with large pins.

**Weak for:** A pin is no longer a hard promise that those files stay on this device.

**Decision:** pending

---

## OPEN-07 Remaining complete-design Proposals

**Status:** Open  
**Why it matters:** The complete-design review locked `D-106` through `D-127`. The remaining filled rules were never copied into this file, so a later chat could not see the unanswered questions in one place. These Proposals are not locked. Discuss them one at a time. Do not treat a Proposal as a decision unless Kyle accepts it.

Already locked from that review: first account and other users (`D-106` through `D-109`), lost-device revoke and password-change sign-out (`D-110`, `D-111`), last write wins by change time (`D-112`, `D-113`), per-bullet-link graph lines (`D-114`), Topic notes and Topic-page links (`D-115` through `D-119`), title on create (`D-120`), undo after sync (`D-121`), home-LAN HTTPS (`D-122`), server Day including travel (`D-123`), split moves links only (`D-124`), new-device download (`D-125`), same-date Day merge (`D-126`), and the NTP four-timestamp clock offset (`D-127`).

### OPEN-07a Timestamp ties

**Status:** Open  
Last write wins compares server-common timestamps (`D-092`, `D-127`). The remaining question is what happens when two changes have the same server-common time.

#### Proposal A — Higher device id, then higher mutation id

**How it works for the user:** If two changes have the same time, Nucleus still picks one winner so every device ends with the same notes. The higher device id wins. If those also match, the higher mutation id wins.

**Decision:** pending

### OPEN-07b Cycle re-anchor

**Status:** Open  
Whole-bullet last write wins can leave a bullet whose winning parent would nest it inside itself. The original implementation spec re-anchors the later-timestamped node to its last valid Day or Topic root. That rule is not locked.

#### Proposal A — Keep the winning bullet and re-anchor it

**How it works for the user:** If the winning move would create a loop, the bullet keeps its other winning fields and returns to its last valid Day or Topic. The notes stay reachable.

**Decision:** pending

### OPEN-07c Duplicate links and self-links

**Status:** Open  
Kyle noted that merge keeps one copy of a duplicate link, and asked that obvious items be logged for bulk review. This is not locked.

#### Proposal A — Keep one link and drop self-links

**How it works for the user:** A Topic cannot link to itself. The same source and target keep only one active link. A second identical link is ignored. If the original Topic already has the same source-and-target link, keep one link and do not create a duplicate. Drop any link that would become a self-link after the merge. Links from or to the merging Topic are retargeted to the original Topic, then the merging Topic is deleted.

**Decision:** pending

### OPEN-07d Dropped Topic action after sync

**Status:** Open  
`D-099` drops the earlier Topic action when two offline Topic changes collide. The remaining question is what the losing device does after it pulls the server result.

#### Proposal A — Replace the local Topic graph for the touched items

**How it works for the user:** After sync, the losing device shows the server result for those Topics and links. Session undo on that device cannot restore the dropped action after the pull.

**Decision:** pending

### OPEN-07e Topic page width, newest-first sort, and Topic-owned bullets

**Status:** Open  
`D-105` locks side by side when there is enough space, and stacked when space is limited. `D-075` opens the Day page for a linked Day bullet. Remaining filled rules:

- Side by side is allowed when the Topic page content width is at least 900 CSS pixels. Below that, force stacked.
- Each linked bullet tree is ordered by the newest created time among the linked root and its included sub-bullets. Ties break by UUID.
- If a linked bullet lives in another Topic's own notes, open that Topic page and scroll to the bullet.

**Decision:** pending

### OPEN-07f Search surroundings and Markdown export shape

**Status:** Open  
`D-043` says search results show surrounding bullets. `D-046` says a Day or highlighted section can export as Markdown. Remaining filled rules:

- Index text-bullet extracts, Topic titles, and Topic own-note extracts. Do not index file bytes.
- Search surroundings of two bullets. `D-043` already says results show surrounding bullets; the remaining filled count is two.
- Online export can download a zip of the Markdown plus the referenced asset files. Offline export includes only files present on the device (`D-062`).

**Decision:** pending

### OPEN-07g Pin coverage, eviction order, and assets folder

**Status:** Open  
Topic pins, cache limits, and the assets folder are locked in `D-040` and `D-049` through `D-063`. Remaining filled rules:

- The assets folder is `DATA_DIR/media/<sha256>`. Thumbnails live beside originals, also by hash.
- Pinning a Topic keeps files on that Topic's own file bullets, and files on linked bullets and the sub-bullets included by `D-015`.
- Last-view time is stored per device and is not synced.
- Oldest unpinned files drop first, by last add-or-view time. Text is never dropped. Pinned Topic files stay under `D-060` unless `OPEN-06b` later changes that.
- File metadata syncs with text, so a bullet can show a placeholder or fetch on open.

**Decision:** pending

### OPEN-07h Session, password hash, device names, and settings

**Status:** Open  
Login, remembered devices, revoke, and remote password change are locked. Remaining filled rules:

- Store a password hash with Argon2id or bcrypt. Never store the plaintext password.
- Successful login creates a device record and a long-lived session token. Prefer an HttpOnly Secure cookie. No expiry. Manual logout revokes that device's token and removes it from the known signed-in set.
- Device display name defaults from the browser user agent. The user can rename it in settings.
- Changing the password requires the current password.
- Settings shows device display name, last seen, and last sync, and can revoke another device (`D-110`).

**Decision:** pending

### OPEN-07i Confirm merge, Topic delete, and last-link unlink

**Status:** Open  
Merge, Topic delete, and last-link unlink are locked as actions. The remaining question is whether Nucleus asks before those destructive steps.

#### Proposal A — Confirm those three actions

**How it works for the user:** Confirm merge, because merging deletes the dragged or selected Topics (`D-087`). Confirm explicit Topic delete and last-link unlink.

**Decision:** pending

### OPEN-07j Remaining filled mechanics

**Status:** Open  
These complete-design Proposals are also unlocked:

- Server timezone delivery: the server sends its IANA timezone name and current server time at setup and on every successful sync.
- Certificate and hostname-resolution mechanics for home-LAN HTTPS: run Caddy on the LAN interface and the WireGuard interface; use the deSEC DNS-01 certificate for the Nucleus hostname; at home, resolve that hostname to the LAN address by split DNS or a hosts entry; remotely, use WireGuard, then the same HTTPS hostname; local HTTPS on the development PC may use Caddy `tls internal` or mkcert, and trust the local CA once on each test device. The client treats the server as reachable only if the Nucleus HTTPS origin answers. These mechanics stay unlocked after `D-122`.
- Opening a date, or writing the first bullet for that date, creates the Day if it does not exist.
- After login, open today's Day in the server timezone. Day pages have previous day, next day, and a date jump.
- A Topic page title is editable. An empty title is rejected; the previous title stays.
- A Topic-to-Topic link is directed. Each Topic page shows the other Topic and whether this Topic is the source or the target.
- `[[` or `/link` opens local Topic search so the user can link the current selection, or start select-then-create.
- Media sync sends text and metadata first, then small files, then recent large files.

**Decision:** pending
