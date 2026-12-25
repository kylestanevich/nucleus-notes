# Implementation inventory

This is the list of things that need to exist for a complete working Nucleus system. It replaces the original four phases.

Items can be built in a practical order, but the goal is the finished system, not a half-working trial product. Check an item only when it works as part of that system.

Development default: run the server on the current Windows PC and use the app in a local browser. Keep the server portable to Arch Linux ARM and other modern server OSes.

Open design items in `OPEN.md` should be closed before the related implementation work starts.

## 1. Project footing

- [ ] Working documentation in `docs/working/` is the pickup source for later chats
- [x] Close `OPEN-01` authentication
- [x] Close `OPEN-02` remaining schema details
- [x] Close `OPEN-03` and `OPEN-04`
- [x] Close `OPEN-05` remaining design gaps from the 2026-12-25 audit. `OPEN-05h1` is closed (`D-106` through `D-109`). `OPEN-05h2` is closed (`D-110` through `D-113`): settings lists signed-in devices and can revoke one; after revoke that device must log in again and no longer holds delete markers open; changing the password signs out every other device; last write wins by the time of the change, including a delete versus an edit; offline edits around a password change follow `D-113`. `OPEN-05i` is closed (`D-114`): each bullet link gets its own dashed line from the Topic to that Day; selecting one of those lines selects only that bullet link, and split moves only that link. `OPEN-05j` is closed (`D-115` through `D-119`): a Topic's notes are bullets, the same way a Day's notes are bullets; a Topic needs at least one link, and removing the last link removes the Topic; a Topic can link to another Topic or to a bullet; a split moves at least one link off the old Topic, but not every link; creating a Topic, splitting, merging, adding a link, and removing a link all work from the page view and from the graph view. `OPEN-05k` is closed (`D-120`): a new Topic is saved only after it has a title; a blank Topic starts with empty notes, not an empty title; cancel before entering a title creates nothing; split uses the same title rule. `OPEN-05l` is closed (`D-099`): two offline Topic changes collide only when they touch the same link, when one removes a Topic the other still needs, or when both change the same Topic's title or notes; sharing a Topic is not enough; if they collide, the later change wins and the earlier one is dropped; if they do not collide, both stay, earlier first then later; time means when the change was made, not when the device synced. `OPEN-05m` is closed (`D-121`): undo still works for the current app session, even if the change already reached the server; undo writes a new change with a new time to restore deleted notes or revert the edit; other devices receive that restore; closing or reloading the app ends undo, and after that a delete is permanent. `OPEN-05n` is closed (`D-122`): the installed app needs a secure connection to keep notes offline; on the Windows development PC, localhost is enough for same-machine use, and HTTPS is preferred; a phone on the home network needs HTTPS; the server serves HTTPS on the home network and on WireGuard, using the same hostname; at home that name points at the local server; away from home, WireGuard comes first, then the same address; public ports stay closed; WireGuard is not required at home or for local development. `OPEN-05o` is closed (`D-010`, `D-123`): a Day always follows the server's time; if the user is traveling, a Day is still the server's day, not the timezone the user is currently in; offline past midnight uses the server timezone; notes already written are not moved later. `OPEN-05p` is closed (`D-124`): a split moves links only; the original Topic keeps its own notes; the new Topic starts with empty notes. `OPEN-05q` is closed (`D-057`, `D-125`): after first login on a new device, download all text notes, large files that are recent under `D-049` / `D-051` and fit the large-file size budget, and small files that fit the small-file size budget regardless of age; small files are not bound by the large-file day window; older large files download when the user opens them. `OPEN-05r` is closed (`D-126`): if two offline devices create the same Day and add notes, the Day is kept and the bullets are merged, with the earlier bullets higher on the page and the later bullets lower on the page; keep one Day for that date. `OPEN-05s` is closed (`D-092`, `D-127`): use the NTP four-timestamp offset on Nucleus sync; each sync measures the difference between the device clock and the Nucleus server clock; store the last successful offset; offline edits are stamped as device time plus that offset; do not use NTP, SNTP, PTP, HTTP Date, or browser/OS clocks as-is; a browser app cannot run NTP or set the device clock; remaining limit is clock drift during a long offline stretch. Remaining complete-design Proposals are not locked. Merge keeping one copy of a duplicate link is an obvious item awaiting bulk review, not a locked decision. The new-device download reading was logged as obvious and locked. The remaining complete-design Proposals are written in `OPEN-07` and stay unlocked, starting with timestamp ties.
- [ ] Close `OPEN-07` remaining complete-design Proposals. Still open, starting with `OPEN-07a` timestamp ties
- [ ] Close `OPEN-06` remaining offline planning. Still open: `OPEN-06a` offline and unsynced status, then `OPEN-06b` pinned Topic files when storage is exhausted
- [ ] Local development can start the server and open the app in a browser

## 2. Data model and server core

- [ ] Portable server project that runs on Windows for development and Linux for the home server
- [ ] SQLite schema for Days, Bullets, Topics, Topic titles, links, history, and media
- [ ] Client-generated UUIDs
- [ ] Nested bullet trees with stable ordering
- [ ] Day creation using the server timezone. A Day always follows the server's time. If the user is traveling, a Day is still the server's day, not the timezone the user is currently in. Offline past midnight uses the server timezone. Notes already written are not moved later (`D-010`, `D-123`)
- [ ] If two offline devices create the same Day and add notes, keep one Day for that date and merge the bullets, with earlier bullets higher on the page and later bullets lower on the page (`D-126`)
- [ ] Topic title support; a new Topic is saved only after it has a title (`D-120`)
- [ ] Many-to-many bullet/Topic links, including whole-subtree membership
- [ ] Unlink support; removing a Topic's final remaining link, bullet or Topic, deletes the Topic
- [ ] A Topic can live with Topic links and no bullets
- [ ] Background Topic history for create, link, unlink, split, and merge, with no history screen
- [ ] Delete behavior as locked in `D-026` through `D-038`, including session undo after a change has already reached the server (`D-121`)
- [ ] Local API that the browser app can use during development

## 3. Notes app in the browser

- [ ] Daily stream for the current Day
- [ ] Nested bullets with indent, outdent, and reorder; notes stay visible with no fold
- [ ] Markdown export of a Day or a highlighted section of notes
- [ ] Empty bullets, keyboard promote/merge, and blocked single-bullet delete while sub-bullets remain
- [ ] Highlight-select a branch and mass-delete it
- [ ] Session undo/redo, including Ctrl-Z, with a reasonable step cap. Undo still works after the change has reached the server, by writing a new restore or revert with a new time. Closing or reloading the app ends undo (`D-037`, `D-121`)
- [ ] Bullet content with text, links, and checkboxes
- [ ] Topic pages with title, linked stream notes, and synthesis notes
- [ ] A Topic's notes are bullets, the same way a Day's notes are bullets (`D-115`)
- [ ] Topic page can be side by side when space allows, with the option to force either layout; limited space forces stacked notes first, then linked bullets below
- [ ] Merge keeps the original Topic title and appends each merging Topic as a title bullet with its notes as sub-bullets
- [ ] Topic page bottom lists linked bullets newest first; clicking one opens its Day page
- [ ] Topic pages list linked Topics as well as linked bullets, and operate on Topic links the same way the graph does (`D-119`)
- [ ] Create a Topic by selecting a bullet or Topic first, then creating a blank Topic linked to that selection; save it only after it has a title; blank means empty notes; cancel before a title creates nothing (`D-120`)
- [ ] Creating a Topic, splitting, merging, adding a link, and removing a link all work from the page view and from the graph view (`D-119`)
- [ ] Link and unlink Topic actions from the outliner
- [ ] Text-only search across bullets and Topic titles
- [ ] Search results show surrounding bullets so nearby files can be found through neighboring notes
- [ ] Usable layout on desktop and phone-sized screens
- [ ] Works in current major browsers

## 4. Offline use and sync

- [ ] Local device storage so notes can be read and edited offline
- [ ] All text notes available and searchable offline
- [ ] New offline writing, including new file bullets, kept until sync
- [ ] Keep recent files on the device by add time or last-view time
- [ ] After first login on a new device, download all text notes, large files that are recent under `D-049` / `D-051` and fit the large-file size budget, and small files that fit the small-file size budget regardless of age; older large files download when opened (`D-057`, `D-125`)
- [ ] Per-device Topic pin so that Topic's files stay offline
- [ ] Sync between a client and the home server, including devices that were offline
- [ ] Hidden delete markers carry deletes across devices after sync (`D-028`, `D-035`)
- [ ] Session undo after sync writes a new restore or revert with a new time; other devices receive that restore (`D-121`)
- [ ] Hidden delete markers stay until every known signed-in device has synced past the delete; a revoked device no longer holds those markers open (`D-100`, `D-110`)
- [ ] Last-write-wins conflict handling as locked in `D-091`, `D-092`, `D-098`, `D-099`, and `D-112`, including a delete versus an edit by the time of the change
- [ ] Use the NTP four-timestamp offset on Nucleus sync; store the last successful offset; stamp offline edits as device time plus that offset; do not use NTP, SNTP, PTP, HTTP Date, or browser/OS clocks as-is (`D-092`, `D-127`)
- [ ] Two offline Topic changes collide only when they touch the same link, when one removes a Topic the other still needs, or when both change the same Topic's title or notes; sharing a Topic is not enough; if they collide, the later change wins and the earlier one is dropped; if they do not collide, both stay, earlier first then later (`D-099`)
- [ ] Username and password login, remembered per device with no time limit, including local development; sign-out by manual logout, revoke, or a password change on another device (`D-021`, `D-110`, `D-111`)
- [ ] Owner creates their own username and password on the server when the server is commissioned (`D-106`)
- [ ] Owner can create other users (`D-107`)
- [ ] Each user has their own notes; this is not a shared team notebook (`D-108`)
- [ ] Users can change their password remotely from a settings page on a phone or laptop (`D-109`)
- [ ] Settings lists signed-in devices and can revoke one (`D-110`)
- [ ] Changing the password signs out every other device (`D-111`)
- [ ] If a password change happens while a device is offline, pre-change edits still sync under last write wins; post-change edits are discarded permanently and the server keeps no record of them; the device can change notes again only after login and a full sync (`D-113`)

## 5. Topic graph

- [ ] Visual Topic graph of titled bubbles or rectangles, with unlabeled lines
- [ ] Show Days that link to a Topic, plus recent Days, on the graph
- [ ] Recent-Day graph window is a setting, default 7 days
- [ ] Solid graph lines for Topic-to-Topic; dashed graph lines for Topic-to-bullet
- [ ] Each bullet link gets its own dashed line from the Topic to that Day; one Topic and one Day can have several dashed lines (`D-114`)
- [ ] When a Topic has several originating links, style each graph line from its own far end
- [ ] If the same two Topic bubbles have both a Topic link and a bullet link, show one solid line and one dashed line
- [ ] Zoom in to show a few bullets inside a Topic or Day
- [ ] Emphasize Topics by how many other Topics they link through
- [ ] Merge by dragging Topic bubbles, or by Merge plus multi-select on a Topic page or graph
- [ ] Merge result as locked in `D-086` through `D-090`. Topic history stays in the background (`D-101`)
- [ ] Split by selecting graph lines, or linked bullets or linked Topics on a Topic page, then Split
- [ ] Selecting one Day-to-Topic dashed line selects only that bullet link; split moves only that link (`D-114`)
- [ ] Split moves selected links, requires at least one remaining link on the original Topic, and does not link the split Topics together
- [ ] A split moves links only; the original Topic keeps its own notes; the new Topic starts with empty notes (`D-124`)
- [ ] Split saves the new Topic only after it has a title; cancel before a title creates nothing (`D-120`)
- [ ] Remember graph bubble positions per device, with a reset to automatic arrangement
- [ ] Click a bubble to expand it; Open page and Collapse bubble; multiple bubbles can be expanded
- [ ] Expanded graph bubbles are view only; editing uses Open page

## 6. Attachments

- [ ] Attach files to bullets, generally on their own bullet
- [ ] File bullets display the file only; captions live on neighboring text bullets
- [ ] Store assets in the assets folder; file bullets keep a link to the asset
- [ ] Delete a bullet's file when that bullet is deleted, unless another bullet still uses it
- [ ] Store originals once on the server, addressed by content hash
- [ ] Image, video, audio, and PDF viewing
- [ ] Later: 3D mesh and CAD viewing
- [ ] Implement the locked offline cache rules in `D-047` through `D-063`

## 7. Remote private access

- [ ] Home-server deployment notes for a generic modern server
- [ ] Private remote access path from phone and laptop to the home server
- [ ] HTTPS suitable for installed web-app use, including a secure connection so the installed app can keep notes offline (`D-122`)
- [ ] On the Windows development PC, localhost is enough for same-machine use; HTTPS is preferred (`D-122`)
- [ ] A phone on the home network uses HTTPS (`D-122`)
- [ ] The server serves HTTPS on the home network and on WireGuard, using the same hostname; at home that name points at the local server; away from home, WireGuard comes first, then the same address (`D-122`)
- [ ] Public ports stay closed (`D-122`)
- [ ] Server remains usable on the local development PC without requiring WireGuard (`D-122`)
- [ ] WireGuard is not required at home (`D-122`)

## 8. Later documentation

- [ ] Developer notes migrated out of `docs/working/` where they should last
- [ ] User documentation when Kyle asks for it
