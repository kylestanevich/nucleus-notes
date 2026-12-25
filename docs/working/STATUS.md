# Status

**Last updated:** 2026-12-25  
**Current mode:** Design alignment. No application code yet.  
**Next action:** In a fresh chat, continue `OPEN-03d2` dashed vs solid graph lines, then remaining merge results, then `OPEN-04`.

## Where we are

The original concept, implementation spec, and trade studies are written. A first review found gaps. Kyle answered the first clarification round on 2026-12-24. Those answers are recorded in `DECISIONS.md` and `LOG.md`.

Authentication is locked in `D-020` through `D-025`. Login has no time limit; logout is manual.

User-facing delete is locked in `D-026`: a deleted bullet or Topic is gone from the notes, with no archive view and no visible deletion time. Offline devices must sync when they return (`D-027`), and delete must stay deleted across devices (`D-028`). A single bullet with sub-bullets cannot be deleted until those sub-bullets are gone (`D-029`). Empty bullets, keyboard merge/promote, and mass delete of a selected branch are locked in `D-030` through `D-032`. Deleting a Topic removes its title, own notes, history, and links (`D-033`) and does not alter the linked daily bullets (`D-034`). To the user, delete is permanent; a hidden delete history exists only so later sync can carry the delete (`D-035`). Removing a Topic's final link is the same as deleting the Topic (`D-014`, `D-036`). Undo is Ctrl-Z style for the current session, with a reasonable cap (`D-037`). Deleting a bullet also deletes its file unless another remaining bullet still uses that file (`D-038`). Delete cases under `OPEN-02a` are closed. Files generally live on their own bullet, stored in the assets folder, with the bullet holding a link to the asset (`D-039`, `D-040`). A file bullet is the file only; captions go on a neighboring text bullet (`D-041`). Search is text-only, and results show surrounding bullets so nearby files can be found through neighboring notes (`D-042` through `D-044`). Notes stay visible always, with no fold (`D-045`). A Day or highlighted section can be exported as Markdown (`D-046`). Offline text, new offline writing, recent files by add or last-view time, and per-device Topic pins are locked in `D-047` through `D-050`. The recent-file window is a per-device setting, default 30 days (`D-051`). A file counts as viewed only when opened closely (`D-052`). Uncached file bullets show a thumbnail or placeholder, and each device has an offline file-storage limit (`D-053` through `D-055`). Large files use the recent-days window plus a large-file size limit. Thumbnails and other small files use a separate size limit and can outlive 30 days (`D-049`, `D-051`, `D-055`, `D-056`). A new device downloads text, recent large files, and thumbnails that fit those limits (`D-057`). Starting defaults are 1 GB for large files and 200 MB for small files (`D-058`). A file is small if it is a thumbnail or an original under 1 MB (`D-059`). Low storage warns first, then drops oldest unpinned files if needed so the app keeps working (`D-060`). File sync may use cellular whenever the server is reachable (`D-061`). Offline Markdown export includes text and only the files stored on this device (`D-062`). Unpinning a Topic returns its files to the normal cache rules (`D-063`). `OPEN-02e` is closed. A Day is named by its date only (`D-064`). `OPEN-02` is closed. The graph is a secondary view of titled Topic bubbles with unlabeled lines; zoom can reveal a few bullets; more-connected Topics get more emphasis (`D-065` through `D-069`). Line comments from the original spec are withdrawn. Days appear as their own least-important graph bubbles (`D-070`). Bubble positions are remembered per device, with a reset (`D-071`). Clicking a bubble expands it, with Open page and Collapse bubble, and multiple bubbles can be expanded (`D-072`, `D-073`). Topic pages list linked bullets newest first, and clicking one opens its Day page (`D-074`, `D-075`). Merge and split work from both the graph and Topic pages (`D-076` through `D-079`). Graph Day-Topic lines are drawn to Days rather than individual bullets (`D-080`). Topics and Topic bullets can link to other Topics (`D-081`). Split creates a new titled Topic linked to the selected far-end bullets or Topics (`D-082`).

This chat paused because it was running out of room. A fresh chat should start from this file.

Several items still need a guided downselection before schema and server work should start:

1. `OPEN-03d2` dashed vs solid graph lines
2. `OPEN-03d3` what happens to the original Topics after merge
3. `OPEN-04` Offline edit conflicts

## Pickup instructions

1. Read this file, then `DECISIONS.md`, `OPEN.md`, and `WORK.md`.
2. Continue the current open item. Do not reopen locked decisions unless Kyle asks.
3. After a decision, update `DECISIONS.md`, `OPEN.md`, `STATUS.md`, and `LOG.md`.
4. Do not start application code until Kyle says the current design footing is enough, or until the open items that block the data model are closed.

## Development default

Until remote networking exists, develop on Kyle's current Windows PC:

- Run the Nucleus server locally on that PC.
- Use the notes app in a local browser.
- Keep the server generic enough to run later on the Arch Linux ARM home server and on other modern server OSes.

## What is not in scope right now

- Public-facing user documentation
- Backup, redundancy, and disk strategy for the person running the server
- Native app-store packaging
