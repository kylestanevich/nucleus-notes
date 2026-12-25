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

## 2026-12-25 — OPEN-03d2 proposals written

A fresh chat picked up from `STATUS.md`. `OPEN-03d2` is still the current item.

Wrote proposals for dashed vs solid graph lines:

- A: all lines look the same
- B: solid Topic-to-Topic, dashed Topic-to-bullet, including Day-to-Topic and Topic-to-Topic lines that stand in for a Topic-owned bullet link
- C: dashed only for Day-to-Topic
- D: one resting style; show the link kind when a line is selected

Next discussion: confirm `OPEN-03d2`.

## 2026-12-25 — OPEN-03d2 closed

Kyle chose Proposal B, and added a mixed-link rule:

- Solid line: Topic to Topic
- Dashed line: Topic to a bullet, even if the graph draws that as Topic-to-Topic or Day-to-Topic
- When two Topics have multiple originating link types, each line uses the style for the far end of that link: bullet or Topic

Locked as `D-083` and `D-084`. If both link types exist between the same two Topic bubbles, both line styles are shown. `OPEN-03d2` closed.

Next discussion: `OPEN-03d3` what happens to the original Topics after merge.

## 2026-12-25 — OPEN-03d2a reopened mixed graph lines

Kyle asked to review the mixed-link sentence before merge, because he was not sure it matched his intent:

> If two Topics have more than one originating link type, each line uses the style for the far end of that link: dashed for a bullet, solid for a Topic. If both kinds exist between the same two Topic bubbles, both line styles are shown.

`D-083` stays locked. `D-084` is under review. Merge is queued again.

The review split two cases:

- One Topic with several outgoing links to different far ends
- The same two Topics with both a Topic-Topic link and a Topic-bullet link

Next discussion: `OPEN-03d2a` mixed graph lines between the same two Topics.

## 2026-12-25 — OPEN-03d2a closed as Example 1

Kyle said Example 1 is exactly what he had in mind: one Topic with several originating links, each line styled from its own far end.

He did not understand Example 2, the case where the same two Topics have both a Topic-Topic link and a Topic-bullet link.

Locked as `D-084`. `OPEN-03d2a` closed. Left open as `OPEN-03d2b`: explain Example 2, then decide or set aside the same-pair drawing.

Next discussion: `OPEN-03d2b` same two Topics with both a Topic link and a bullet link.

## 2026-12-25 — OPEN-03d2b closed

Kyle understood Example 2 and chose two lines if possible: one solid and one dashed, when the same two Topic bubbles have both a Topic-to-Topic link and a Topic-to-bullet link.

Locked as `D-085`. `OPEN-03d2b` and `OPEN-03d2` closed.

Next discussion: `OPEN-03d3` what happens to the original Topics after merge.

## 2026-12-25 — OPEN-03d3 partly closed

Kyle described merge results:

- The original Topic title is kept.
- Notes from the merging Topics are appended to the end of the original Topic's notes.
- Each merging Topic title becomes a bullet, and that Topic's notes become the sub-bullets.
- The note taker then edits the notes to clean up the merge, for example by removing the newly created title bullet and de-indenting the former sub-bullets.

Locked as `D-086`. Left open as `OPEN-03d3a`: whether the merging Topics disappear after their notes are copied into the original Topic.

Next discussion: `OPEN-03d3a` whether merging Topics disappear after merge.

## 2026-12-25 — OPEN-03d3a closed

Kyle chose Proposal A and added:

- The original Topic is the one that was dragged onto, or the page where the multi-select was made from.
- Linked bullets or Topics get added to the original Topic before the merged Topic is removed.
- Once a Topic is merged, it can be deleted.

Locked as `D-087` through `D-089`. `OPEN-03d3a` closed. Left open as `OPEN-03d3b`: history of a merged Topic.

Next discussion: `OPEN-03d3b` history of a merged Topic.

## 2026-12-25 — OPEN-03d3b and OPEN-03 closed

Kyle clarified that disappear and delete are the same thing in merge.

He chose Proposal B for history: copy the merging Topic's history onto the original Topic. He does not yet know how the display details will work out.

Locked as updates to `D-087` and `D-089`, and new `D-090`. Combined history display details can be worked out later. `OPEN-03d3b`, `OPEN-03d3`, and `OPEN-03` closed.

Next discussion: `OPEN-04` offline edit conflicts.

## 2026-12-25 — OPEN-04 partly closed

Kyle chose Proposal A: last write wins. The later edit stays. The earlier edit disappears.

Locked as `D-091`. Delete still stays deleted (`D-028`). Left open as `OPEN-04a`: how the system decides which edit is later when device clocks can disagree.

Next discussion: `OPEN-04a` how last write wins decides which edit is later.

## 2026-12-25 — OPEN-04a clock-offset proposal

Kyle proposed recording timestamps at device setup so each device knows its offset from the server. Edits could then be compared in a shared server time.

That setup offset is recorded as Proposal D. The more mechanical form is Proposal E: measure the offset at setup and again on every sync, using a round-trip time check. Proposal F ignores wall clocks and uses sync order plus a fixed tie-break.

Next discussion: `OPEN-04a` how last write wins decides which edit is later.

## 2026-12-25 — OPEN-04a and OPEN-04 closed

Kyle chose the refreshed server-offset method.

Locked as `D-092`: at device setup, and again on every successful sync, the device measures its clock offset against the server with a round-trip time check. Offline edits use the last measured offset. Last write wins compares edits in that server-common time.

`OPEN-04a` and `OPEN-04` closed. The listed open design items are closed.

Next discussion: whether the current design footing is enough to start implementation.

## 2026-12-25 — Working-docs audit found remaining design gaps

Kyle asked for a double-check of `docs/working/` to confirm there were truly no more design decisions.

`OPEN-01` through `OPEN-04` are closed. The audit found questions that were never asked:

- `OPEN-05a` whether split moves or copies the selected links
- `OPEN-05b` whether a Topic can exist with Topic links but no bullets
- `OPEN-05c` how Topics are created besides split and merge
- `OPEN-05d` last-write-wins scope
- `OPEN-05e` hidden delete-marker retention for long-offline devices
- `OPEN-05f` whether the user sees a Topic history view
- `OPEN-05g` graph and Topic page leftovers
- `OPEN-05h` first account setup and lost-device revoke

Also fixed a leftover `OPEN-01` line that still said `Decision: pending`.

Next discussion: `OPEN-05a` whether split moves or copies the selected links.

## 2026-12-25 — OPEN-05a closed

Kyle agreed that split should move the selected links off the original Topic. He added:

- Split is not allowed if every link is selected. At least one link must remain on the original Topic.
- Split does not create a link between the split Topics. A split is meant to break a Topic up for more granularity.

Locked as `D-093` through `D-095`. `OPEN-05a` closed.

Next discussion: `OPEN-05b` whether a Topic can exist with Topic links but no bullets.

## 2026-12-25 — OPEN-05b closed

Kyle chose Proposal B: a Topic can live with Topic links and no bullets. It remains as long as it has at least one link of either kind.

Locked as `D-096`. `D-014` and `D-036` were updated so the last remaining link may be a bullet link or a Topic link. `OPEN-05b` closed.

Next discussion: `OPEN-05c` how Topics are created besides split and merge.

## 2026-12-25 — OPEN-05c clarification

Kyle said the idea of Proposal B is that a new Topic can be created by linking to an existing Topic.

No create-Topic decision yet. Linking alone does not create a Topic. The open point is whether creating a new Topic and linking it to an existing Topic replaces a separate meta-Topic action.

Next discussion: confirm `OPEN-05c` create-Topic actions.

## 2026-12-25 — OPEN-05c create-flow clarification

Kyle did not understand the term meta-Topic. He said a Topic cannot be created and linked later. The item to link is selected first, then a blank Topic is created.

He asked whether "promote" means selecting a bullet and then creating a Topic with a link to that bullet.

No create-Topic decision yet.

Next discussion: confirm `OPEN-05c` select-then-create Topic flow.

## 2026-12-25 — OPEN-05c closed

Kyle confirmed the create rule: select the item to link first, then create a blank Topic linked to the selection. If more than one item is selected, the new Topic is linked to all of them.

Locked as `D-097`. `OPEN-05c` closed.

Next discussion: `OPEN-05d` last-write-wins scope.

## 2026-12-25 — OPEN-05d examples requested

Kyle was lost without an example of last-write-wins scope.

Wrote four examples into `OPEN.md`: same-text edits, move versus text, checkbox versus text, and Topic actions such as merge versus split.

No scope decision yet.

Next discussion: `OPEN-05d` last-write-wins scope, using those examples.

## 2026-12-25 — OPEN-05d edit time versus sync time

Kyle said the most recent edit wins. If the laptop edited after the phone, the laptop edit gets priority even if the laptop syncs after the phone.

That matches `D-091` and `D-092`: last write wins uses edit time in server-common time, not sync arrival order.

`OPEN-05d` is still open. The remaining question is whether a later laptop text edit replaces the whole bullet, including a phone indent the laptop did not change, or only replaces the text.

Next discussion: `OPEN-05d` whether a later edit replaces the whole bullet or only the changed field.

## 2026-12-25 — OPEN-05d closed

Kyle said that because the phone edit was made before the laptop edit, the phone edit is lost.

Locked as `D-098`: last write wins applies to the whole bullet. `OPEN-05d` closed. Left open as `OPEN-05d1`: last write wins for Topic actions such as merge and split.

Next discussion: `OPEN-05d1` last write wins for Topic actions.

## 2026-12-25 — OPEN-05d1 closed

Kyle chose Proposal B: if two offline Topic actions touch different links, both can survive. If they touch the same Topic or the same links, the later action wins.

Locked as `D-099`. `OPEN-05d1` closed.

Next discussion: `OPEN-05e` how long hidden delete markers are kept.

## 2026-12-25 — OPEN-05e closed

Kyle chose Proposal C: keep hidden delete markers until every known signed-in device has synced past the delete.

Locked as `D-100`. Lost-device removal remains `OPEN-05h`. `OPEN-05e` closed.

Next discussion: `OPEN-05f` whether the user sees a Topic history view.

## 2026-12-25 — OPEN-05f closed

Kyle chose Proposal B: keep Topic history in the background only. There is no history screen.

Locked as `D-101`. `D-090` was updated to match. `OPEN-05f` closed.

Next discussion: `OPEN-05g1` whether an expanded graph bubble can edit notes.

## 2026-12-25 — OPEN-05g1 closed

Kyle chose Proposal A: expanded graph bubbles are view only. To edit notes, use Open page.

Locked as `D-102`. `OPEN-05g1` closed.

Next discussion: `OPEN-05g2` which Day bubbles appear on the graph.

## 2026-12-25 — OPEN-05g2 closed

Kyle chose Proposal C: show Days that link to a Topic, plus recent Days even if they have no Topic links yet.

Locked as `D-103`. Left open as `OPEN-05g2a`: how long a Day counts as recent on the graph.

Next discussion: `OPEN-05g2a` how long a Day counts as recent on the graph.

## 2026-12-25 — OPEN-05g2a closed

Kyle chose Proposal C with a default of 7: how many recent Days appear on the graph is a setting, starting default 7 days.

Locked as `D-104`. `D-103` was updated to drop the open window note. `OPEN-05g2a` closed.

Next discussion: `OPEN-05g3` Topic page layout of synthesis notes and linked bullets.

## 2026-12-25 — OPEN-05g3 closed

Kyle chose side by side, with the option to force either layout when the window has enough space. If space is limited, the page is forced to stacked: the Topic's own notes first, then the newest-first linked bullets below.

Locked as `D-105`. `D-074` was updated so newest-first linked bullets are at the bottom when stacked, and in the other pane when side by side. `OPEN-05g3` closed.

Next discussion: `OPEN-05h1` how the first username and password are created.

## 2026-12-25 — Discussion paused before OPEN-05h1

Kyle asked to table the remaining design questions for a later chat. `OPEN-05h1` was asked and not answered. No new decision was locked.

`OPEN-05g` was marked closed because `OPEN-05g1` through `OPEN-05g3` are closed. `OPEN-05h2` was written for the still-open lost-device revoke question.

Next discussion: `OPEN-05h1` how the first username and password are created. After that, `OPEN-05h2` lost-device revoke.

## 2026-12-25 — Planning chat focused on offline work

Kyle said the project is still in planning, and that this chat should help with planning, focused on offline work. No application setup or implementation was started.

Offline cache, return-to-sync, delete-stays-deleted, and last-write-wins conflict rules remain locked. `OPEN-05h1` and `OPEN-05h2` stay open and parked.

Opened `OPEN-06` for remaining offline planning. The first unanswered question is `OPEN-06a`: what Nucleus shows while a device is offline or has notes waiting to sync. After that, `OPEN-06b` asks what happens to pinned Topic files when the device is out of storage.

Next discussion: `OPEN-06a` offline and unsynced status.

## 2026-12-25 — OPEN-05h1 closed

Kyle accepted decision 1 of the complete-design review, with changes:

- The owner creates their own username and password on the server when the server is commissioned.
- The owner can create other users.
- Everyone gets their own notes. This is not a shared team notebook.
- Users can change their password remotely from a settings page on a phone or laptop.

Locked as `D-106` through `D-109`. Multi-user separate notes replaces the earlier single-owner reading. `OPEN-05h1` closed. `OPEN-05h2` stays open. No application code.

Next discussion: `OPEN-05h2` lost-device revoke.

## 2026-12-25 — OPEN-05h2 closed

Kyle approved decision 2 of the complete-design review, with these locked rules:

- Settings lists signed-in devices and can revoke one. After revoke, that device must log in again and no longer holds delete markers open.
- Changing the password signs out every other device. Those devices must log in again.
- Last write wins by the time of the change, not the sync time. A later change replaces an earlier change to the same item, including a delete versus an edit: the later of the two wins, and a later edit can bring a deleted note back.
- If a password change happens while a device is offline, edits that device made before the password change still sync under last write wins. Edits that device made after the password change are discarded permanently. The server keeps no record of those post-password-change edits. The device can make changes again only after it logs in and completes a full sync.

Locked as `D-110` through `D-113`. `D-021`, `D-028`, `D-091`, and `D-100` were updated to match. `OPEN-05h2`, `OPEN-05h`, and `OPEN-05` closed. Remaining complete-design Proposals stay unlocked. No application code.

Next discussion: review remaining complete-design Proposals. Application code still waits until Kyle says the current design footing is enough.

## 2026-12-25 — OPEN-05i closed

Kyle approved decision 3 of the complete-design review, with a change:

- Each bullet link gets its own dashed line from the Topic to that Day.
- One Topic and one Day can have several dashed lines.
- Selecting one of those lines selects only that bullet link, and split moves only that link.
- This replaces `D-080`'s one Day-to-Topic line that stood in for every bullet link from that Day.

Locked as `D-114`. `D-080`, `D-083`, and `D-084` were updated to match. `OPEN-05i` closed. Remaining complete-design Proposals stay unlocked. No application code.

Next discussion: Topic-to-Topic links on a Topic page. Application code still waits until Kyle says the current design footing is enough.

## 2026-12-25 — OPEN-05j closed

Kyle approved decision 4 of the complete-design review as operating rules:

- A Topic's notes are bullets, the same way a Day's notes are bullets.
- A Topic needs at least one link. Removing the last link removes the Topic.
- A Topic can link to another Topic or to a bullet.
- A split makes a new Topic by moving at least one link off the old Topic, but not every link. The moved links leave the old Topic and belong to the new one.
- Creating a Topic, splitting, merging, adding a link, and removing a link all work from the page view and from the graph view.

Locked as `D-115` through `D-119`. `D-074`, `D-079`, and `D-082` were updated so a Topic page lists linked Topics and can split by selecting linked bullets, linked Topics, or both. `OPEN-05j` closed. Remaining complete-design Proposals stay unlocked, including title on create. No application code.

Next discussion: title on create. Application code still waits until Kyle says the current design footing is enough.

## 2026-12-25 — OPEN-05k closed

Kyle approved decision 5 of the complete-design review:

- A new Topic is saved only after it has a title.
- A blank Topic means it starts with empty notes, not an empty title.
- Cancel before entering a title creates nothing.
- Split uses the same title rule.

Locked as `D-120`. `D-011`, `D-082`, and `D-097` were updated to match. `OPEN-05k` closed. Remaining complete-design Proposals stay unlocked, including the `D-099` collision test. No application code.

Next discussion: `D-099` collision test. Application code still waits until Kyle says the current design footing is enough.

## 2026-12-25 — OPEN-05l closed

Kyle approved decision 6 of the complete-design review:

- Two offline Topic changes collide only when they touch the same link, when one removes a Topic the other still needs, or when both change the same Topic's title or notes.
- Sharing a Topic is not enough.
- If they collide, the later change wins and the earlier one is dropped.
- If they do not collide, both stay, earlier first then later.
- Time means when the change was made, not when the device synced.
- Example: merge into Engine and split of different Engine links can both stay.

Locked as an update to `D-099`. `OPEN-05l` closed. Remaining complete-design Proposals stay unlocked. No application code.

Next discussion: remaining complete-design Proposals, starting with undo after sync. Application code still waits until Kyle says the current design footing is enough.

## 2026-12-25 — OPEN-05m closed

Kyle approved decision 7 of the complete-design review:

- Undo still works for the current app session, even if the change already reached the server.
- Undo writes a new change with a new time: restore deleted notes or revert the edit.
- Other devices receive that restore.
- Closing or reloading the app ends undo, and after that a delete is permanent.

Locked as `D-121`. `D-035` and `D-037` were updated to match. `OPEN-05m` closed. Remaining complete-design Proposals stay unlocked. No application code.

Next discussion: remaining complete-design Proposals, starting with home-LAN HTTPS. Application code still waits until Kyle says the current design footing is enough.

## 2026-12-25 — OPEN-05n closed

Kyle approved decision 8 of the complete-design review:

- The installed app needs a secure connection to keep notes offline.
- On the Windows development PC, localhost is enough for same-machine use, and HTTPS is preferred.
- A phone on the home network needs HTTPS.
- The server serves HTTPS on the home network and on WireGuard, using the same hostname.
- At home that name points at the local server.
- Away from home, WireGuard comes first, then the same address.
- Public ports stay closed.
- WireGuard is not required at home or for local development.

Locked as `D-122`. `OPEN-05n` closed. Remaining complete-design Proposals stay unlocked. No application code.

Next discussion: remaining complete-design Proposals, starting with offline midnight Day. Application code still waits until Kyle says the current design footing is enough.

## 2026-12-25 — OPEN-05o closed

Kyle approved decision 9 of the complete-design review:

- A Day always follows the server's time.
- If the user is traveling, a Day is still the server's day, not the timezone the user is currently in.
- Offline past midnight uses the server timezone.
- Notes already written are not moved later.

Locked as `D-123`. `D-010` was updated to match. `OPEN-05o` closed. Remaining complete-design Proposals stay unlocked. No application code.

Next discussion: remaining complete-design Proposals, starting with merge duplicate links. Application code still waits until Kyle says the current design footing is enough.

## 2026-12-25 — OPEN-05p closed

Kyle approved decision 10 of the complete-design review:

- A split moves links only.
- The original Topic keeps its own notes.
- The new Topic starts with empty notes.

Locked as `D-124`. `D-082` and `D-093` were updated to match. `OPEN-05p` closed. Remaining complete-design Proposals stay unlocked. No application code.

Kyle also noted that merge keeps one copy of a duplicate link, and asked that obvious items be logged for bulk review. That merge-duplicate-link item is recorded as an obvious item awaiting bulk review. It is not a locked decision.

Next discussion: remaining complete-design Proposals. Merge keeping one copy of a duplicate link awaits bulk review. Application code still waits until Kyle says the current design footing is enough.

## 2026-12-25 — OPEN-05q closed

Kyle approved decision 11 of the complete-design review and said it was already discussed, so it is treated as obvious:

- After first login on a new device, download all text notes, large files that are recent under `D-049` / `D-051` and fit the large-file size budget, and small files that fit the small-file size budget regardless of age.
- Small files are not bound by the large-file day window.
- Older large files download when the user opens them.
- This is the later `D-055` / `D-059` reading over the older `D-057` sentence.

Logged as an obvious item. Locked as `D-125`. `D-057` was updated to match. `OPEN-05q` closed. The `D-057` contradiction is closed. Remaining complete-design Proposals stay unlocked. Merge keeping one copy of a duplicate link stays an obvious item awaiting bulk review, not a locked decision. No application code.

Next discussion: remaining complete-design Proposals, starting with Day reconcile, clock-offset formula, timestamp ties, and cycle re-anchor. Merge keeping one copy of a duplicate link awaits bulk review. Application code still waits until Kyle says the current design footing is enough.

## 2026-12-25 — OPEN-05r closed

Kyle answered the same-date Day question:

- If two offline devices create the same Day and add notes, the Day is kept and the bullets are merged.
- Earlier bullets are higher on the page. Later bullets are lower on the page.
- Order is by when the bullets were written: earlier higher, later lower.
- Keep one Day for that date.

This replaces the Proposal that appended the discarded Day's bullets after the kept Day's bullets. Locked as `D-126`. `D-010` was updated to match. `OPEN-05r` closed. Remaining complete-design Proposals stay unlocked, including clock-offset formula, timestamp ties, and cycle re-anchor. Merge keeping one copy of a duplicate link stays an obvious item awaiting bulk review, not a locked decision. No application code.

Next discussion: remaining complete-design Proposals, starting with clock-offset formula, timestamp ties, and cycle re-anchor. Merge keeping one copy of a duplicate link awaits bulk review. Application code still waits until Kyle says the current design footing is enough.

## 2026-12-25 — OPEN-05s closed

Kyle approved the clock math:

- Use the NTP four-timestamp offset on Nucleus sync.
- Each sync measures the difference between the device clock and the Nucleus server clock.
- Store the last successful offset.
- Offline edits are stamped as device time plus that offset, so a later change still wins if the device clock is off.
- Do not use NTP, SNTP, PTP, HTTP Date, or browser/OS clocks as-is.
- A browser app cannot run NTP or set the device clock.
- Remaining limit: clock drift during a long offline stretch.

Locked as `D-127`. `D-092` was updated to match. `OPEN-05s` closed. Remaining complete-design Proposals stay unlocked, including timestamp ties and cycle re-anchor. Merge keeping one copy of a duplicate link stays an obvious item awaiting bulk review, not a locked decision. No application code.

Next discussion: remaining complete-design Proposals, starting with timestamp ties and cycle re-anchor. Merge keeping one copy of a duplicate link awaits bulk review. Application code still waits until Kyle says the current design footing is enough.

## 2026-12-25 — Combined review notes onto one line for main

Kyle asked to clean up the branches and put the design notes on `main`. Early in this project the working notes should live on `main`.

The complete-design review decisions through `D-127` are the current locked set. `OPEN-05` stays closed. The earlier offline-planning notes remain as history: `OPEN-06a` and `OPEN-06b` were opened and never answered. Stale pickup that still parked `OPEN-05h1` and `OPEN-05h2` is replaced.

Next discussion: remaining complete-design Proposals, starting with timestamp ties and cycle re-anchor. After that, `OPEN-06a` and `OPEN-06b` are still unanswered. Merge keeping one copy of a duplicate link awaits bulk review. Application code still waits until Kyle says the current design footing is enough.

## 2026-12-25 — Remaining proposals written into OPEN.md

Kyle asked to resolve the branch conflicts and keep answered and open questions in one place. `cursor/design-review-clock-offset-e2ad` is already merged into `main`. Locked review decisions through `D-127` stay locked.

The remaining complete-design Proposals were named in the working docs, but their question text lived only in the nn complete-design notes. Those unanswered items are now written in `OPEN-07`. None of them are locked. `OPEN-06a` and `OPEN-06b` stay unanswered.

Next discussion: `OPEN-07a` timestamp ties. Application code still waits until Kyle says the current design footing is enough.
