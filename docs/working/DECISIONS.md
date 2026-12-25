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

- **D-010** A Day is determined by the local timezone of the Nucleus server.

## Notes model

- **D-011** Topics have an explicit title.
- **D-012** A bullet may belong to many Topics.
- **D-013** A bullet can be unlinked from a Topic.
- **D-014** A Topic never remains with zero linked bullets. Removing the last link deletes the Topic.
- **D-015** Linking a bullet to a Topic always includes that bullet's sub-bullets. If a sub-bullet does not belong with the Topic, reorganize the notes so that sub-bullet sits under a different main bullet.
- **D-016** Bullet content starts with text, links, and checkboxes.
- **D-026** Deleting a bullet or Topic removes it from the notes. There is no archive workflow, and the user does not need to see when it was deleted. Delete exists for notes that were wrong and are better removed than corrected. Adding is the common path; delete must still be allowed.
- **D-027** A device that was offline must sync once it is back online. Adds, edits, and deletes made while offline must reach the other devices.
- **D-028** Delete must stay deleted across devices. The app may keep a hidden internal deletion marker so an offline device cannot revive a deleted note on the next sync. The user never sees that marker.
- **D-029** Deleting one bullet is blocked while that bullet still has sub-bullets. The sub-bullets must be removed first.
- **D-030** A bullet's text may be cleared to empty. Empty text does not remove the bullet or its sub-bullets. The user can rewrite the empty bullet and leave the sub-bullets unchanged.
- **D-031** Outliner keyboard editing can combine or promote bullets. On an empty bullet, Delete promotes the following sub-bullet into that bullet. Backspace on a sub-bullet line can do the same promotion. Delete can also combine sequential bullets, or pull a following bullet's text onto the end of the current bullet.
- **D-032** The user can highlight-select bullets together with all of their sub-bullets and mass-delete that whole selection at once.
- **D-033** Deleting a Topic removes the Topic itself, including its title, its own notes, its history, and its links.
- **D-034** Linked daily bullets live on their Days. Deleting a Topic does not alter those bullets. Other Topics that share the same bullets keep them.
- **D-035** To the user, delete is permanent once it can no longer be undone in the current session. In the background, the system keeps a hidden delete history so the next sync can carry that delete to devices that were offline.
- **D-036** Deleting the final link of a Topic is the same as deleting the Topic. The Topic, its title, its own notes, its history, and its remaining links go away. Linked daily bullets that still exist on their Days are not altered.
- **D-037** Undo works like Ctrl-Z for mistakes, including delete. For now, keep a reasonable local undo stack for the current app session on that device, capped at about 100 steps, with redo. Undo is not a trash view, does not sync as a history browser, and does not need to survive closing or reloading the app. Sync still records the notes as they stand after any undo.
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
- **D-057** After first login on a new device, download all text notes, plus recent large files and small files that fit the large-file window, large-file size limit, and small-file size limit. Older large files download when opened.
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
- **D-074** The bottom of a Topic page lists the notes from bullets linked to that Topic. The most recent bullet or sub-bullet is shown first.
- **D-075** Clicking a linked bullet on a Topic page opens the Day page that contains that bullet, so the notes can be edited or copied.
- **D-076** Merge from the graph is done by dragging a Topic bubble onto another Topic bubble.
- **D-077** Merge from a Topic page is done by clicking Merge, then multi-selecting Topics from a list. The page can also send the user to the graph to visually select all Topics that should be merged.
- **D-078** Split from the graph is done by selecting the lines that need to be split, then clicking Split.
- **D-079** Split from a Topic page is done by selecting the linked bullets, then clicking Split.
- **D-080** Topics link to bullets inside Days. To keep the graph from getting cluttered, Day-to-Topic lines are drawn between the Day bubble and the Topic bubble, not between each bullet and the Topic.
- **D-081** A Topic can link to another Topic. A bullet inside a Topic can also link to another Topic.
- **D-082** Split creates a new blank Topic and links it to the bullets or Topics at the other end of the selected lines or selected linked bullets. The user must at least give the new Topic a title.

## Authentication and access

- **D-020** Opening Nucleus requires a username and password. Passkeys, fingerprints, and other device-unlock methods are out of scope.
- **D-021** After a successful login, that device stays signed in with no time limit. The user does not re-enter credentials every time they open the app on the same device. Sign-out happens only by manual logout.
- **D-022** Each new device must log in once. Being on the home Wi-Fi does not skip login.
- **D-023** At home, on the same network as the server, the user opens the Nucleus webpage and takes notes. If the device is already signed in, notes open immediately. If it is a new device, the user logs in once.
- **D-024** WireGuard is only for access from outside the home network. After connecting to WireGuard, remote use behaves like being on the home network: an already signed-in device opens notes, and a new device logs in once.
- **D-025** Local development uses the same username, password, and remembered-device login as real deployment.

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

Dashed vs solid graph lines, remaining merge results, and conflict handling are not locked. See `OPEN.md`.
