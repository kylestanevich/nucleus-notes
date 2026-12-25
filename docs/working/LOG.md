# Development log

## 2026-12-24 — Baseline review and first clarification round

Read `README.md`, `SYSTEM_DESCRIPTION.md`, `SYSTEM_IMPLEMENTATION.md`, `TRADE_STUDIES.md`, and `LICENSE`.

Shared understanding at that point:

- Nucleus is a private, offline-first notes system.
- Capture happens as nested bullets on a Day.
- Recurring ideas are promoted into Topics.
- The original stack choices were treated as the technical baseline.
- The repo contained design documents only.

Clarification questions were asked about audience, hosting, phases, auth, Day timezone, schema gaps, bullet content, linking, platforms, capture, graph layout, conflicts, backups, and first usable slice.

### Kyle's answers

1. Personal system, shared on GitHub so others can run it. Public docs later. Focus on the product. Explain the build when asked.
2. Home server is Arch Linux ARM. Keep hosting generic across server OSes.
3. Original phases are disliked. Track progress in a dedicated document. Kyle accepted default next goals. Development should run on the current Windows PC and be tried in the browser.
4. Auth needs more thought. Login and password may be required. Proposals requested.
5. Day uses the local timezone of the server.
6. Add a Topic title. Other schema gaps need proposals and downselection.
7. Bullets should contain text, links, and checkboxes. Start simple. "Task" was only in the concept description as something you might capture. This is not a planner.
8. A bullet can belong to many Topics. Unlink is allowed. A Topic must keep at least one bullet. Sub-bullets always travel with the linked parent bullet. Reorganize notes if a sub-bullet does not belong.
9. Include iOS and other major OSes/browsers. No Apple test devices. Keep the product generic.
10. PWA capture is good enough for now.
11. Graph cards are unclear. Need explanation and proposals.
12. Conflict handling is unclear. Need proposals and downselection.
13. Redundancy is out of scope. The server operator handles it.
14. Rethink phases. Build a good working system. Prefer an implementation inventory over trial phases.

### Follow-up request

Kyle asked for a systematic working documentation set so later chats can pick up smaller chunks without losing decisions or proposals. He prefers to answer open questions one at a time.

Created:

- `docs/working/README.md`
- `docs/working/STATUS.md`
- `docs/working/DECISIONS.md`
- `docs/working/OPEN.md`
- `docs/working/WORK.md`
- `docs/working/LOG.md`

Next discussion: `OPEN-01` Authentication.

## 2026-12-24 — OPEN-01 Authentication closed

Kyle described the intended daily use:

- At home, on the same Wi-Fi, open the Nucleus webpage and take notes.
- Enter username and password once on a device. That device stays signed in.
- A new device must log in once.
- WireGuard is only for access outside the home network. After connecting, remote use behaves like being on the home network.
- No passkeys or fingerprints.
- Local development must use the same login safety as real deployment.

Locked as `D-020` through `D-025`. `OPEN-01` closed.

Next discussion: `OPEN-02a` soft delete.

## 2026-12-24 — Login lifetime and user-facing delete

Kyle added:

- Logins have no time limit. Logout is manual.
- Deleting a bullet or Topic means it is deleted. No need to record or show a deletion time.
- Delete is for notes that were wrong and are better removed than corrected.
- Adding is the common path. Delete still has to be allowed.
- Additional delete considerations should be discussed.

Locked `D-021` update and `D-026`. Opened leftover delete cases `OPEN-02a1` through `OPEN-02a6`.

Next discussion: `OPEN-02a1` deleted notes and offline sync.

## 2026-12-24 — OPEN-02a1 closed

Kyle said devices that are offline must sync once they are back online.

That requirement means delete has to travel with sync. Locked `D-027` and `D-028`: a returning device syncs, and a deleted note stays deleted, using a hidden internal marker if needed.

Next discussion: `OPEN-02a2` deleting a bullet that has sub-bullets.

## 2026-12-24 — OPEN-02a2 closed

Kyle decided:

- Block deleting one bullet until its sub-bullets are removed.
- Allow clearing a bullet so its text is empty, then rewriting it without changing the sub-bullets.
- On an empty bullet, Delete promotes the following sub-bullet. Backspace on the sub-bullet line can do the same.
- Delete can combine sequential bullets, or pull a following bullet's text onto the end of the current bullet.
- Highlight-select bullets and all of their sub-bullets, then mass-delete the selection.

Locked as `D-029` through `D-032`. `OPEN-02a2` closed.

Next discussion: `OPEN-02a3` deleting a Topic.

## 2026-12-24 — OPEN-02a3 partly closed

Kyle said that deleting a Topic removes the Topic along with its notes, history, title, and links.

Locked as `D-033`. Left open as `OPEN-02a3a`: whether the original daily stream bullets stay on their Days, since those bullets can also belong to other Topics.

Next discussion: `OPEN-02a3a` daily stream bullets after Topic delete.

## 2026-12-24 — OPEN-02a3 and OPEN-02a3a closed

Kyle said:

- Linked bullets live on the Days.
- Deleting a Topic should not alter the bullets that were linked to it.
- To the user, delete is permanent.
- In the background there is a history of the delete for the next sync.

Locked as `D-034` and `D-035`. `OPEN-02a3` and `OPEN-02a3a` closed.

Next discussion: `OPEN-02a4` deleting the last bullet tied to a Topic.

## 2026-12-24 — OPEN-02a4 closed

Kyle said deleting the final link of a Topic is the same as deleting the Topic.

Locked as `D-036`, and `D-014` was updated so a Topic never remains with zero linked bullets. `OPEN-02a4` closed.

Next discussion: `OPEN-02a5` undo after delete.

## 2026-12-24 — OPEN-02a5 closed

Kyle said:

- Brief undo would be nice, like Ctrl-Z after a mistake.
- A long undo series could be possible because changes are recorded for sync, or at least within a single note session.
- Do not let a long undo chain hinder building the app. Use something reasonable for now.

Locked as `D-037`: local session undo/redo, about 100 steps, no trash, no cross-device undo history. `D-035` was updated so delete is permanent once the session undo is gone. `OPEN-02a5` closed.

Next discussion: `OPEN-02a6` attachments on a deleted bullet.

## 2026-12-24 — OPEN-02a6 closed

Kyle said delete the file if the bullet with the file was deleted.

Locked as `D-038`. If another remaining bullet still uses the same file, keep the file. `OPEN-02a` delete cases are closed.

Next discussion: `OPEN-02b` how files attach to bullets.

## 2026-12-24 — OPEN-02b partly closed

Kyle said:

- Files should generally live on their own bullet.
- Example: a note says to see the following chart, then a sub-bullet holds the pasted chart image.
- The chart is displayed on the sub-bullet line.
- In the background, the picture is saved in the assets folder, and the sub-bullet stores a link to that asset.

Locked as `D-039` and `D-040`. Left open as `OPEN-02b1`: whether a file bullet can also hold caption text.

Next discussion: `OPEN-02b1` caption text on a file bullet.

## 2026-12-24 — OPEN-02b and OPEN-02b1 closed

Kyle said a file bullet is the file only. Any caption goes on a neighboring text bullet.

Locked as `D-041`. `OPEN-02b` and `OPEN-02b1` closed.

Next discussion: `OPEN-02c` search text.

## 2026-12-24 — OPEN-02c closed

Kyle said:

- Search is only for text.
- To find an image, search for the text noted around the image.
- Good notes describe the image before or after it.
- Search results should show surrounding bullets in case the image is close to the search term.

Locked as `D-042` through `D-044`. The stored plain-text extract is the implementation default. `OPEN-02c` closed.

Next discussion: `OPEN-02d` collapse / fold state.

## 2026-12-24 — OPEN-02d closed, Markdown export added

Kyle said:

- A Markdown export of a Day of notes, or a highlighted section of notes, would be nice.
- That export may use the same plain representation that helps search.
- There is no need to fold bullets. Notes should be visible always.

Locked as `D-045` and `D-046`. `OPEN-02d` closed.

Next discussion: `OPEN-02e` pin offline and cache preferences.

## 2026-12-24 — OPEN-02e scenario review started

Kyle asked to think through offline cache behavior with realistic usage scenarios before choosing a rule.

Wrote scenarios `S1` through `S10` into `OPEN.md` under `OPEN-02e`, plus the offline requirements those scenarios imply. No cache decision yet.

Next discussion: which `OPEN-02e` scenarios match real use, then downselect the cache rule.

## 2026-12-24 — OPEN-02e core rules locked

Kyle said these must be included:

- All text notes available and searchable even when offline.
- New offline writing, including new file bullets, kept until sync.
- Keeping recent files on the device. Recent means when the file was added, or when it was last viewed. Repeated viewing keeps an older photo available offline.
- Pinning a Topic so its files are available offline on purpose. Pins do not transfer between devices.

Locked as `D-047` through `D-050`. Remaining edge cases queued as `OPEN-02e1` through `OPEN-02e8`.

Next discussion: `OPEN-02e1` how long the recent-file window lasts.

## 2026-12-24 — OPEN-02e1 closed

Kyle said the recent-file window should be a setting the user can change.

Locked as `D-051`: per-device setting, starting default 30 days. `OPEN-02e1` closed.

Next discussion: `OPEN-02e2` what counts as viewing a file.

## 2026-12-24 — OPEN-02e2 closed

Kyle chose option 1: a file counts as viewed only when opened to look at it closely.

Locked as `D-052`. `OPEN-02e2` closed.

Next discussion: `OPEN-02e3` what an uncached file bullet shows offline.

## 2026-12-24 — OPEN-02e3 closed

Kyle chose a combination of placeholder and thumbnail:

- There is already an adjustable recent-days window for offline access.
- There can also be a file limit for sync, including thumbnails.
- If that limit is exceeded, old thumbnails are excluded and a placeholder is shown.
- If the user clicks a thumbnail while offline and the full photo is not stored, show a placeholder.

Locked as `D-053` through `D-055`. Left open as `OPEN-02e3a`: the default size of that file-storage limit.

Next discussion: `OPEN-02e3a` default offline file-storage limit.

## 2026-12-24 — OPEN-02e3a closed

Kyle chose adjustable, default 1 GB for now, to be evaluated later based on usage.

Locked as `D-056`. `OPEN-02e3a` closed.

Next discussion: `OPEN-02e4` what a new device downloads after first login.

## 2026-12-24 — OPEN-02e4 closed, cache model split

Kyle chose option 1 for a new device: text, plus recent files and thumbnails that fit the limits. Older files download when opened.

Kyle then refined the cache model:

- The 30-day window should apply to large files.
- Small files such as thumbnails count toward a file limit and can stick around longer than 30 days.
- Large files may be limited by both days and a file-size limit.
- Small files may have a separate size limit.

Locked as updates to `D-049`, `D-051`, `D-055`, `D-056`, and new `D-057`. Left open as `OPEN-02e4a`: how to split the size limits and what counts as large vs small.

Next discussion: `OPEN-02e4a` large-file and small-file size-limit split.

## 2026-12-24 — OPEN-02e4a closed

Kyle chose option 1: 1 GB for large files, plus a smaller separate thumbnail budget such as 200 MB.

Locked as `D-058`. `D-056` was updated so the 1 GB default is the large-file budget. Left open as `OPEN-02e4b`: what size counts as large vs small.

Next discussion: `OPEN-02e4b` large vs small file threshold.

## 2026-12-24 — OPEN-02e4b closed

Kyle chose option 2: any file under a size cutoff is small. The example cutoff was 1 MB.

Locked as `D-059`: thumbnails and originals under 1 MB are small. `OPEN-02e4b` closed.

Next discussion: `OPEN-02e5` whether low storage may evict unpinned recent files early.

## 2026-12-24 — OPEN-02e5 closed

Kyle chose a combination of warn and evict:

- Warn and ask the user to raise usage limits or adjust the days.
- Functionality should not be compromised, so drop the oldest things if needed.

Locked as `D-060`. Pinned Topic files stay unless a later decision says otherwise. `OPEN-02e5` closed.

Next discussion: `OPEN-02e6` whether large file downloads wait for Wi-Fi.

## 2026-12-24 — OPEN-02e6 closed

Kyle chose option 2: cellular is allowed for everything. Files sync whenever the server is reachable.

Locked as `D-061`. `OPEN-02e6` closed.

Next discussion: `OPEN-02e7` offline Markdown export when some files are missing.

## 2026-12-24 — OPEN-02e7 closed

Kyle chose option 2: export the text and include only the files that are on this device. Missing files become placeholders.

Locked as `D-062`. `OPEN-02e7` closed.

Next discussion: `OPEN-02e8` what happens to files after a Topic is unpinned.

## 2026-12-24 — OPEN-02e8 and OPEN-02e closed

Kyle chose option 1: unpinning a Topic returns its files to the normal cache rules.

Locked as `D-063`. `OPEN-02e` closed.

Next discussion: `OPEN-02f` Day and Topic display names.

## 2026-12-24 — OPEN-02f and OPEN-02 closed

Kyle chose option 1: a Day is named by its date only.

Locked as `D-064`. `OPEN-02f` and `OPEN-02` closed.

Next discussion: `OPEN-03` Topic graph cards and layout memory.

## 2026-12-24 — OPEN-03 graph model partly locked

Kyle described the visuals:

- Normal note taking happens on the Day page or Topic page.
- The graph uses bubbles or rectangles with Topic titles.
- Lines connect to other Topics or Days it links to.
- Zooming in enough may show a few bullets inside the Topic or Day.
- Topics linked from more other Topics get more default zoom and emphasis.
- Lines cannot be commented on. They are only visual. Earlier comments-on-lines ideas should be corrected.

Locked as `D-065` through `D-069`. Left open as `OPEN-03a`: whether Days appear as their own graph bubbles.

Next discussion: `OPEN-03a` Days on the graph.

## 2026-12-24 — OPEN-03a closed

Kyle clarified the earlier phrase should have been "the other topics or days that it links to." Days should be their own bubble, and a Day is the least important bubble.

Locked as `D-070`. `OPEN-03a` closed.

Next discussion: `OPEN-03b` graph layout memory.

## 2026-12-24 — OPEN-03b closed

Kyle chose option 2: remember bubble positions on this device only, with the option to reset the bubbles.

Locked as `D-071`. `OPEN-03b` closed.

Next discussion: `OPEN-03c` what happens when a graph bubble is clicked.

## 2026-12-24 — OPEN-03c closed

Kyle said:

- Click expands the bubble for viewing the notes.
- The expanded bubble shows Open page, which leaves the graph for the page view.
- Collapse bubble shrinks it again for a better graph view.
- Multiple bubbles can be open at once for a detailed or side-by-side view.
- The bottom of Topic pages shows notes from bullets linked to that Topic, most recent bullet or sub-bullet first.
- Clicking a linked bullet opens the Day page that contains it, so the notes can be edited or copied.

Locked as `D-072` through `D-075`. `OPEN-03c` closed.

Next discussion: `OPEN-03d` Topic split and merge.

## 2026-12-25 — OPEN-03d partly closed

Kyle described split and merge:

- Graph merge: drag a Topic bubble onto another Topic bubble.
- Page merge: click Merge, then multi-select from a list of Topics, or go to the graph and visually select all Topics to merge.
- Graph split: select the lines that need to be split, then click Split.
- Topic page split: select the linked bullets, then click Split.

Locked as `D-076` through `D-079`. Left open as `OPEN-03d1`: what a selected graph line means during split.

Next discussion: `OPEN-03d1` selected graph lines during split.

## 2026-12-25 — Graph clutter, split result, chat pause

Kyle clarified:

- Topics link to bullets within Days.
- The graph would get cluttered if every bullet-Topic link were drawn, so lines are drawn between a Day and a Topic instead of between a bullet and a Topic.
- Topics can link to other Topics. Bullets within a Topic can also link to another Topic.
- From the graph, a Topic-bullet link may look like Topic-to-Topic because of limited space. A dashed line for Topic-to-bullet and a solid line for Topic-to-Topic was suggested as a possible distinction.
- Split creates a new blank Topic linked to the bullets or Topics at the other end of the selected lines. The new Topic needs at least a title.
- This explanation exercise is helpful. The chat was running out of room, so work should resume in a fresh chat.

Locked as `D-080` through `D-082`. `OPEN-03d1` closed. Left open: `OPEN-03d2` dashed vs solid lines, `OPEN-03d3` merge results, and `OPEN-04` conflicts.

Next chat pickup: read `STATUS.md`, then continue `OPEN-03d2`.
