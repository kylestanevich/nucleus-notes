# Locked decisions

Decisions here override the original baseline documents until those files are updated.

## Product intent

- **D-001** Nucleus is Kyle's personal note-taking and note-connecting system. It is shared on GitHub so other people can download and run it themselves.
- **D-002** Public-facing documentation can be written later. Current work focuses on building a good product. Explain the system as we go when Kyle asks, so he understands what has been built.
- **D-003** Nucleus is for taking and connecting notes. It is not a planner or task manager. The word "task" in `SYSTEM_DESCRIPTION.md` only meant "something you might jot down as a bullet."
- **D-004** Start with simple bullet content and add richer text features later through use.

## Platforms and hosting

- **D-005** The home server is currently Arch Linux ARM. The project must stay generic enough that almost any modern server OS can host it.
- **D-006** During development, run the server on Kyle's current Windows PC and use the notes app in a local browser.
- **D-007** Target modern browsers and major operating systems, including iOS. Kyle has no Apple devices for testing, so keep the implementation standards-based and generic.
- **D-008** PWA camera, microphone, and file capture are good enough for now.
- **D-009** Backup, redundancy, and disk layout belong to the person running the server. They are outside this project's scope.

## Time and capture

- **D-010** A Day is determined by the local timezone of the Nucleus server. A Day always follows the server's time. If the user is traveling, a Day is still the server's day, not the timezone the user is currently in. Offline past midnight uses the server timezone. Notes already written are not moved later (`D-123`). If two offline devices create the same Day and add notes, the Day is kept and the bullets are merged, with the earlier bullets higher on the page and the later bullets lower on the page (`D-126`).

## Notes model

- **D-011** Topics have an explicit title. A new Topic is saved only after it has a title (`D-120`).
- **D-012** A bullet may belong to many Topics.
- **D-013** A bullet can be unlinked from a Topic.
- **D-014** A Topic remains as long as it has at least one link, to a bullet or to another Topic. A Topic may exist with Topic links and no bullets. Removing the last remaining link deletes the Topic.
- **D-015** Linking a bullet to a Topic always includes that bullet's sub-bullets. If a sub-bullet does not belong with the Topic, reorganize the notes so that sub-bullet sits under a different main bullet.
- **D-016** Bullet content starts with text, links, and checkboxes.
- **D-026** Deleting a bullet or Topic removes it from the notes. There is no archive workflow, and the user does not need to see when it was deleted. Delete exists for notes that were wrong and are better removed than corrected. Adding is the common path; delete must still be allowed.
- **D-027** A device that was offline must sync once it is back online. Adds, edits, and deletes made while offline must reach the other devices.
- **D-028** A delete is carried across devices by a hidden internal deletion marker. The user never sees that marker. Whether a delete or a later edit wins is last write wins by the time of the change (`D-112`): a later edit can bring a deleted note back. An older stale copy cannot revive a deleted note just by syncing later.
- **D-029** Deleting one bullet is blocked while that bullet still has sub-bullets. The sub-bullets must be removed first.
- **D-030** A bullet's text may be cleared to empty. Empty text does not remove the bullet or its sub-bullets. The user can rewrite the empty bullet and leave the sub-bullets unchanged.
- **D-031** Outliner keyboard editing can combine or promote bullets. On an empty bullet, Delete promotes the following sub-bullet into that bullet. Backspace on a sub-bullet line can do the same promotion. Delete can also combine sequential bullets, or pull a following bullet's text onto the end of the current bullet.
- **D-032** The user can highlight-select bullets together with all of their sub-bullets and mass-delete that whole selection at once.
- **D-033** Deleting a Topic removes the Topic itself, including its title, its own notes, its history, and its links.
- **D-034** Linked daily bullets live on their Days. Deleting a Topic does not alter those bullets. Other Topics that share the same bullets keep them.
- **D-035** To the user, delete is permanent once it can no longer be undone in the current session. Closing or reloading the app ends undo, and after that a delete is permanent (`D-121`). In the background, the system keeps a hidden delete history so the next sync can carry that delete to devices that were offline.
- **D-036** Deleting the final remaining link of a Topic is the same as deleting the Topic. That final link may be a bullet link or a Topic link. The Topic, its title, its own notes, its history, and its remaining links go away. Linked daily bullets that still exist on their Days are not altered.
- **D-037** Undo works like Ctrl-Z for mistakes, including delete. For now, keep a reasonable local undo stack for the current app session on that device, capped at about 100 steps, with redo. Undo is not a trash view, does not sync as a history browser, and does not need to survive closing or reloading the app. Undo still works for the current app session, even if the change already reached the server (`D-121`). Sync still records the notes as they stand after any undo.
- **D-038** If a bullet with a file is deleted, that file is deleted too. If another remaining bullet still uses the same file, keep the file. The same rule applies when Topic-owned notes with files are deleted.
- **D-039** Files generally live on their own bullet. Example: a text bullet says to see the following chart, and a sub-bullet holds the chart image.
- **D-040** The file itself is saved in the assets folder. The file bullet displays that asset on its line, and in the background the bullet stores a link to the asset rather than embedding the file bytes in the note text.
- **D-041** A file bullet is the file only. It does not hold caption text. Any caption goes on a neighboring text bullet.
- **D-042** Search is text-only. Images and other files are found by searching the descriptive text noted around them.
- **D-043** Good notes describe an image before or after the image. Search results should show surrounding bullets so a nearby file can be seen when the matching text is close to it.
- **D-044** For implementation, store a plain-text search extract beside each text bullet and keep it updated when the bullet changes. File bullets are not searched by image content.
- **D-045** There is no fold or collapse. Notes stay visible always.
- **D-046** The user can export a Day of notes, or a highlighted section of notes, as Markdown. The same plain representation used for search can feed this export. File bullets export as links or image references to the stored assets.
- **D-047** All text notes are available and searchable offline.
- **D-048** New offline writing, including new file bullets, stays on the device until sync.
- **D-049** Each device keeps recent large files for offline use. A large file is recent if it was added within the recent window, or if it was last viewed within the recent window. Repeated viewing keeps an older large file available offline on that device.
- **D-050** A Topic can be pinned so its files stay available offline on purpose. Pins are per device and do not transfer to other devices.
- **D-051** The recent-file window applies to large files. It is a setting the user can change. The starting default is 30 days. The setting is per device.
- **D-052** A file counts as viewed only when the user opens it to look at it closely, such as tapping a photo or opening a PDF. Scrolling past it, or opening its Topic, does not count as a view.
- **D-053** An uncached file bullet shows a thumbnail when that thumbnail is stored on the device. If the thumbnail is not stored, the bullet shows a placeholder.
- **D-054** If the user opens a thumbnail while offline and the full file is not stored on the device, show a placeholder.
- **D-055** Small files such as thumbnails are not bound by the 30-day large-file window. They can stay longer than 30 days, limited by a separate small-file storage budget. If that small-file limit is exceeded, older thumbnails are dropped and those bullets show placeholders.
- **D-056** Large files are limited by both the recent-days window and a large-file storage limit. Both size limits are adjustable and should be revisited after real usage.
- **D-058** Starting offline storage defaults are 1 GB for large files and 200 MB for small files such as thumbnails. Both are per device and adjustable.
- **D-059** A file is small if it is a generated thumbnail or if the original file is under 1 MB. Small files use the small-file budget and can stay longer than the large-file day window. Files 1 MB and larger use the large-file day window and large-file budget. The 1 MB cutoff can be revisited after real usage.
- **D-057** After first login on a new device, download all text notes, large files that are recent under `D-049` / `D-051` and fit the large-file size budget, and small files that fit the small-file size budget regardless of age. Small files are not bound by the large-file day window. Older large files download when the user opens them. This is the later `D-055` / `D-059` reading over the older `D-057` sentence (`D-125`).
- **D-060** If the device is low on storage, warn the user and ask them to raise the storage limits or adjust the day window. If space is still needed, drop the oldest unpinned files so note-taking and sync keep working. Pinned Topic files stay unless a later decision says otherwise.
- **D-061** File sync, including large files, may use cellular data whenever the server is reachable.
- **D-062** Offline Markdown export includes the text and only the files stored on this device. Missing files become placeholders.
- **D-063** Unpinning a Topic returns that Topic's files to the normal cache rules. Recent or recently opened files stay. Older large files can be dropped later. Small files stay until the small-file budget needs room.
- **D-064** A Day is named by its date only. Days do not have optional titles. Topics keep their title field.
- **D-065** Normal note taking happens on the Day page or the Topic page. The graph is a separate visual view, not the main writing surface.
- **D-066** On the graph, Topics appear as titled bubbles or rectangles. Lines connect a Topic to the other Topics or Days it links to.
- **D-067** Graph lines are visual only. They cannot be commented on. This corrects the original spec, which put relationship notes on the lines.
- **D-068** If the user zooms in enough, a Topic or Day bubble may show a few of its bullets.
- **D-069** Topics linked from more other Topics get more default zoom and visual emphasis, based on how many Topics they link through.
- **D-070** Days appear as their own graph bubbles, labeled by date. A Day bubble is the least important bubble on the graph.
- **D-071** Graph bubble positions are remembered on this device only. The user can reset the bubbles to the automatic arrangement.
- **D-072** Clicking a graph bubble expands it so the notes can be viewed. The expanded bubble has an **Open page** button that leaves the graph for the Day or Topic page, and a **Collapse bubble** button that shrinks it again.
- **D-073** Multiple graph bubbles can be expanded at once for a detailed or side-by-side view.
- **D-074** Linked bullets on a Topic page are listed newest first. When the page is stacked, that list is at the bottom. When the page is side by side, the linked bullets are the other pane. A Topic page also lists linked Topics (`D-119`).
- **D-075** Clicking a linked bullet on a Topic page opens the Day page that contains that bullet, so the notes can be edited or copied.
- **D-076** Merge from the graph is done by dragging a Topic bubble onto another Topic bubble.
- **D-077** Merge from a Topic page is done by clicking Merge, then multi-selecting Topics from a list. The page can also send the user to the graph to visually select all Topics that should be merged.
- **D-078** Split from the graph is done by selecting the lines that need to be split, then clicking Split.
- **D-079** Split from a Topic page is done by selecting the linked bullets or linked Topics, then clicking Split. Split can select linked bullets, linked Topics, or both (`D-119`).
- **D-080** Topics link to bullets inside Days. Each bullet link gets its own dashed line from the Topic bubble to that Day bubble. One Topic and one Day can have several dashed lines. This replaces the earlier rule that one Day-to-Topic line stood in for every bullet link from that Day (`D-114`).
- **D-081** A Topic can link to another Topic. A bullet inside a Topic can also link to another Topic.
- **D-082** Split creates a new blank Topic and links it to the bullets or Topics at the other end of the selected lines, selected linked bullets, or selected linked Topics. The user must at least give the new Topic a title. Split uses the same title rule as create: the new Topic is saved only after it has a title, blank means empty notes, and cancel before entering a title creates nothing (`D-120`). A split moves links only. The original Topic keeps its own notes. The new Topic starts with empty notes (`D-124`).
- **D-083** Graph lines use two styles. A solid line means Topic-to-Topic. A dashed line means Topic-to-bullet, even when the graph draws that connection as Day-to-Topic or Topic-to-Topic. Each Day-to-Topic dashed line is one bullet link (`D-114`).
- **D-084** When a Topic has several originating links, each graph line is styled from the far end of that line's own link. A far-end Topic makes a solid line. A far-end bullet makes a dashed line. This is the Example 1 case: one Topic can have a solid line to one Topic, a dashed line to a Day, and a dashed line to another Topic, each styled on its own. One Topic and one Day can have several dashed lines, one per bullet link (`D-114`).
- **D-085** If the same two Topic bubbles have both a Topic-to-Topic link and a Topic-to-bullet link, the graph shows two lines between them: one solid and one dashed.
- **D-086** When Topics are merged, the original Topic keeps its title. Notes from each merging Topic are appended to the end of the original Topic's notes. Each merging Topic's title becomes a bullet, and that Topic's notes become the sub-bullets under it. The note taker then edits the merged notes to clean them up, for example by removing the title bullet and de-indenting the former sub-bullets.
- **D-087** After merge, the merging Topics disappear. In this context, disappear and delete are the same thing. The merging Topics are no longer their own Topic pages or graph bubbles. Their titles and notes remain inside the original Topic.
- **D-088** The original Topic is the Topic that was dragged onto, or the Topic page where the multi-select was made from.
- **D-089** Before a merging Topic is deleted, its linked bullets and linked Topics are added to the original Topic. Merge then deletes the merging Topic.
- **D-090** When a Topic is merged, its history is copied onto the original Topic, along with a record of the merge. Topic history is kept in the background only (`D-101`).
- **D-091** Offline edit conflicts use last write wins. The edit with the later timestamp stays. The earlier edit disappears. Last write wins uses the time of the change, not the sync time (`D-112`).
- **D-092** Last write wins compares edits in server-common time. At device setup, and again on every successful sync, the device measures its clock offset against the server with a round-trip time check. Offline edits use the last measured offset. Use the NTP four-timestamp offset on Nucleus sync. Each sync measures the difference between the device clock and the Nucleus server clock. Store the last successful offset. Offline edits are stamped as device time plus that offset, so a later change still wins if the device clock is off. Do not use NTP, SNTP, PTP, HTTP Date, or browser/OS clocks as-is. A browser app cannot run NTP or set the device clock. Remaining limit: clock drift during a long offline stretch (`D-127`).
- **D-093** Split moves the selected links off the original Topic and onto the new Topic. The selected links do not stay on the original Topic. A split moves links only. The original Topic keeps its own notes. The new Topic starts with empty notes (`D-124`).
- **D-094** Split is not allowed if every link on the original Topic is selected. At least one link must remain on the original Topic.
- **D-095** Split does not create a link between the original Topic and the new Topic. A split is meant to break a Topic into more granular Topics.
- **D-096** A Topic can live with Topic links and no bullets. Topic links count toward the at-least-one-link rule in `D-014` and `D-094`.
- **D-097** To create a Topic, select the bullet or Topic to link first, then create a blank Topic linked to that selection. A Topic cannot be created first and linked later. If more than one item is selected, the new Topic is linked to all of those selected items. Selecting a bullet and creating a Topic linked to it is the create path formerly called promote. There is no separate meta-Topic action. A blank Topic starts with empty notes, not an empty title. The new Topic is saved only after it has a title (`D-120`).
- **D-098** Last write wins applies to the whole bullet. If two devices change the same bullet offline, the later whole bullet wins. An earlier change to that bullet is lost, even if it changed a different part such as place or checkbox.
- **D-099** Two offline Topic changes collide only when they touch the same link, when one removes a Topic the other still needs, or when both change the same Topic's title or notes. Sharing a Topic is not enough. If they collide, the later change wins and the earlier one is dropped. If they do not collide, both stay, earlier first then later. Time means when the change was made, not when the device synced. Example: merge into Engine and split of different Engine links can both stay.
- **D-100** Hidden delete markers stay until every known signed-in device has synced past the delete. A revoked device no longer holds those markers open (`D-110`).
- **D-101** Topic history is kept in the background for sync and merge. There is no Topic history screen. The user works from the current notes.
- **D-102** Expanded graph bubbles are view only. To edit notes, use Open page.
- **D-103** The graph shows Days that link to a Topic, plus recent Days even if they have no Topic links yet.
- **D-104** How many recent Days appear on the graph is a setting. The starting default is 7 days.
- **D-105** A Topic page can show the Topic's own notes and the linked bullets side by side when the window has enough space. The user can force either side by side or stacked when there is enough space. If space is limited, the page is forced to stacked: the Topic's own notes first, then the newest-first linked bullets below.

## Authentication and access

- **D-020** Opening Nucleus requires a username and password. Passkeys, fingerprints, and other device-unlock methods are out of scope.
- **D-021** After a successful login, that device stays signed in with no time limit. The user does not re-enter credentials every time they open the app on the same device. Sign-out happens by manual logout, by revoke (`D-110`), or by a password change on another device (`D-111`).
- **D-022** Each new device must log in once. Being on the home Wi-Fi does not skip login.
- **D-023** At home, on the same network as the server, the user opens the Nucleus webpage and takes notes. If the device is already signed in, notes open immediately. If it is a new device, the user logs in once.
- **D-024** WireGuard is only for access from outside the home network. After connecting to WireGuard, remote use behaves like being on the home network: an already signed-in device opens notes, and a new device logs in once.
- **D-025** Local development uses the same username, password, and remembered-device login as real deployment.
- **D-106** The owner creates their own username and password on the server when the server is commissioned.
- **D-107** The owner can create other users.
- **D-108** Everyone gets their own notes. This is not a shared team notebook. This replaces the earlier single-owner reading.
- **D-109** Users can change their password remotely from a settings page on a phone or laptop.
- **D-110** Settings lists signed-in devices and can revoke one. After revoke, that device must log in again and no longer holds delete markers open.
- **D-111** Changing the password signs out every other device. Those devices must log in again.
- **D-112** Last write wins by the time of the change, not the sync time. A later change replaces an earlier change to the same item, including a delete versus an edit: the later of the two wins, and a later edit can bring a deleted note back.
- **D-113** If a password change happens while a device is offline, edits that device made before the password change still sync under last write wins. Edits that device made after the password change are discarded permanently. The server keeps no record of those post-password-change edits. The device can make changes again only after it logs in and completes a full sync.
- **D-114** Each bullet link gets its own dashed line from the Topic to that Day. One Topic and one Day can have several dashed lines. Selecting one of those lines selects only that bullet link, and split moves only that link. This replaces `D-080`'s one Day-to-Topic line that stood in for every bullet link from that Day.
- **D-115** A Topic's notes are bullets, the same way a Day's notes are bullets.
- **D-116** A Topic needs at least one link. Removing the last link removes the Topic. This restates `D-014` and `D-036`.
- **D-117** A Topic can link to another Topic or to a bullet. This restates `D-012` and `D-081`.
- **D-118** A split makes a new Topic by moving at least one link off the old Topic, but not every link. The moved links leave the old Topic and belong to the new one. This restates `D-093` and `D-094`.
- **D-119** Creating a Topic, splitting, merging, adding a link, and removing a link all work from the page view and from the graph view. A Topic page lists and operates on Topic links the same way the graph does.
- **D-120** A new Topic is saved only after it has a title. A blank Topic means it starts with empty notes, not an empty title. Cancel before entering a title creates nothing. Split uses the same title rule.
- **D-121** Undo still works for the current app session, even if the change already reached the server. Undo writes a new change with a new time: restore deleted notes or revert the edit. Other devices receive that restore. Closing or reloading the app ends undo, and after that a delete is permanent.
- **D-122** The installed app needs a secure connection to keep notes offline. On the Windows development PC, localhost is enough for same-machine use, and HTTPS is preferred. A phone on the home network needs HTTPS. The server serves HTTPS on the home network and on WireGuard, using the same hostname. At home that name points at the local server. Away from home, WireGuard comes first, then the same address. Public ports stay closed. WireGuard is not required at home or for local development.
- **D-123** A Day always follows the server's time. If the user is traveling, a Day is still the server's day, not the timezone the user is currently in. Offline past midnight uses the server timezone. Notes already written are not moved later. This restates and extends `D-010`.
- **D-124** A split moves links only. The original Topic keeps its own notes. The new Topic starts with empty notes.
- **D-125** After first login on a new device, download all text notes, large files that are recent under `D-049` / `D-051` and fit the large-file size budget, and small files that fit the small-file size budget regardless of age. Small files are not bound by the large-file day window. Older large files download when the user opens them. This is the later `D-055` / `D-059` reading over the older `D-057` sentence.
- **D-126** If two offline devices create the same Day and add notes, the Day is kept and the bullets are merged, with the earlier bullets being higher on the page and the later bullets being lower on the page. Order is by when the bullets were written: earlier higher, later lower. Keep one Day for that date.
- **D-127** Use the NTP four-timestamp offset on Nucleus sync. Each sync measures the difference between the device clock and the Nucleus server clock. Store the last successful offset. Offline edits are stamped as device time plus that offset, so a later change still wins if the device clock is off. Do not use NTP, SNTP, PTP, HTTP Date, or browser/OS clocks as-is. A browser app cannot run NTP or set the device clock. Remaining limit: clock drift during a long offline stretch.

## Planning and delivery

- **D-017** The original four implementation phases are retired. Progress is tracked in `WORK.md` as things that need to be implemented for a complete working system.
- **D-018** The goal is a good, working system. Planning should be clear enough that work can start from `WORK.md` at any time.
- **D-019** Development documentation lives in `docs/working/` until it is migrated or removed.

## Still decided from the original baseline unless later reopened

These remain the current technical baseline:

- Private, offline-first, self-hosted notes
- Daily stream of nested bullets, plus Topic hubs
- React PWA, Lexical, Dexie.js, MiniSearch
- FastAPI, SQLite, content-addressed media
- React Flow for the Topic graph
- Raw WireGuard, deSEC, and Caddy for remote private access
- Client-generated UUIDs and hub-and-spoke sync

Topic page layout is locked in `D-105`. First username and password, owner-created users, separate notes per user, and remote password change are locked in `D-106` through `D-109`. Lost-device revoke, password-change sign-out of other devices, last write wins by change time including delete versus edit, and offline edits around a password change are locked in `D-110` through `D-113`. Per-bullet-link Day-to-Topic dashed lines, and split of only the selected bullet link, are locked in `D-114`. Topic notes as bullets, last-link Topic removal, Topic links to a Topic or a bullet, split that moves some but not all links, and create, split, merge, link, and unlink from both the page view and the graph view are locked in `D-115` through `D-119`. Title on create and split is locked in `D-120`. The Topic-action collision test is locked in `D-099`. Session undo after a change has already reached the server is locked in `D-121`. Home-LAN HTTPS, the same hostname at home and over WireGuard, closed public ports, and WireGuard not required at home or for local development are locked in `D-122`. A Day always following the server's time, including travel, offline past midnight, and notes already written not being moved later, is locked in `D-010` and `D-123`. A split that moves links only, with the original Topic keeping its own notes and the new Topic starting with empty notes, is locked in `D-124`. New-device download following the later `D-055` / `D-059` reading over the older `D-057` sentence is locked in `D-057` and `D-125`. Same-date Day reconcile, keeping one Day and merging bullets with earlier bullets higher and later bullets lower, is locked in `D-126`. The NTP four-timestamp clock offset on Nucleus sync is locked in `D-092` and `D-127`. `OPEN-05h2`, `OPEN-05i`, `OPEN-05j`, `OPEN-05k`, `OPEN-05l`, `OPEN-05m`, `OPEN-05n`, `OPEN-05o`, `OPEN-05p`, `OPEN-05q`, `OPEN-05r`, and `OPEN-05s` are closed. Remaining complete-design Proposals are not locked. Merge keeping one copy of a duplicate link is an obvious item awaiting bulk review, not a locked decision. The new-device download reading was logged as obvious and locked. The remaining complete-design Proposals are written in `OPEN-07` and stay unlocked, starting with timestamp ties. `OPEN-06a` offline and unsynced status, then `OPEN-06b` pinned Topic files when storage is exhausted, remain unanswered. See `OPEN.md`.
