# Implementation inventory

This is the list of things that need to exist for a complete working Nucleus system. It replaces the original four phases.

Items can be built in a practical order, but the goal is the finished system, not a half-working trial product. Check an item only when it works as part of that system.

Development default: run the server on the current Windows PC and use the app in a local browser. Keep the server portable to Arch Linux ARM and other modern server OSes.

Open design items in `OPEN.md` should be closed before the related implementation work starts.

## 1. Project footing

- [ ] Working documentation in `docs/working/` is the pickup source for later chats
- [x] Close `OPEN-01` authentication
- [x] Close `OPEN-02` remaining schema details
- [ ] Close `OPEN-03` and `OPEN-04`
- [ ] Local development can start the server and open the app in a browser

## 2. Data model and server core

- [ ] Portable server project that runs on Windows for development and Linux for the home server
- [ ] SQLite schema for Days, Bullets, Topics, Topic titles, links, history, and media
- [ ] Client-generated UUIDs
- [ ] Nested bullet trees with stable ordering
- [ ] Day creation using the server timezone
- [ ] Topic title support
- [ ] Many-to-many bullet/Topic links, including whole-subtree membership
- [ ] Unlink support; removing a Topic's final link deletes the Topic
- [ ] Topic history for promote, pair, link, unlink, meta-Topic, split, and merge
- [ ] Delete behavior as locked in `D-026` through `D-038`
- [ ] Local API that the browser app can use during development

## 3. Notes app in the browser

- [ ] Daily stream for the current Day
- [ ] Nested bullets with indent, outdent, and reorder; notes stay visible with no fold
- [ ] Markdown export of a Day or a highlighted section of notes
- [ ] Empty bullets, keyboard promote/merge, and blocked single-bullet delete while sub-bullets remain
- [ ] Highlight-select a branch and mass-delete it
- [ ] Session undo/redo, including Ctrl-Z, with a reasonable step cap
- [ ] Bullet content with text, links, and checkboxes
- [ ] Topic pages with title, linked stream notes, and synthesis notes
- [ ] Topic page bottom lists linked bullets newest first; clicking one opens its Day page
- [ ] Create, link, and unlink Topic actions from the outliner
- [ ] Text-only search across bullets and Topic titles
- [ ] Search results show surrounding bullets so nearby files can be found through neighboring notes
- [ ] Usable layout on desktop and phone-sized screens
- [ ] Works in current major browsers

## 4. Offline use and sync

- [ ] Local device storage so notes can be read and edited offline
- [ ] All text notes available and searchable offline
- [ ] New offline writing, including new file bullets, kept until sync
- [ ] Keep recent files on the device by add time or last-view time
- [ ] Per-device Topic pin so that Topic's files stay offline
- [ ] Sync between a client and the home server, including devices that were offline
- [ ] Deletes stay deleted across devices after sync
- [ ] Conflict handling after `OPEN-04` is decided
- [ ] Username and password login, remembered per device with no time limit, manual logout, including local development

## 5. Topic graph

- [ ] Visual Topic graph of titled bubbles or rectangles, with unlabeled lines
- [ ] Zoom in to show a few bullets inside a Topic or Day
- [ ] Emphasize Topics by how many other Topics they link through
- [ ] Merge by dragging Topic bubbles, or by Merge plus multi-select on a Topic page or graph
- [ ] Split by selecting graph lines or linked bullets on a Topic page, then Split
- [ ] Remember graph bubble positions per device, with a reset to automatic arrangement
- [ ] Click a bubble to expand it; Open page and Collapse bubble; multiple bubbles can be expanded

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
- [ ] HTTPS suitable for installed web-app use
- [ ] Server remains usable on the local development PC without requiring the remote path

## 8. Later documentation

- [ ] Developer notes migrated out of `docs/working/` where they should last
- [ ] User documentation when Kyle asks for it
