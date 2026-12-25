# Nucleus working documentation

This folder is the live development memory for Nucleus. It exists so a later chat, or either of us, can pick up without rediscovering decisions.

These files are temporary working notes. When a topic is settled and built, migrate the lasting parts into developer or user documentation and delete the working copy.

## How to use this folder

1. Read `STATUS.md` first. It says where we are and what to do next.
2. Read `DECISIONS.md` for anything already locked.
3. Read `OPEN.md` for unresolved questions and the proposals already written.
4. Read `WORK.md` for the implementation inventory.
5. Append to `LOG.md` when a discussion changes a decision, a proposal, or the next step.

## File roles

| File | Purpose |
| :--- | :--- |
| `STATUS.md` | Current pickup point, next discussion, and what is blocked. |
| `DECISIONS.md` | Locked product and engineering decisions. |
| `OPEN.md` | Unresolved questions, proposals, and downselection notes. |
| `WORK.md` | Things that must be implemented for a complete system. |
| `LOG.md` | Chronological record of discussions so reasoning is not lost. |

## Source documents

The original baseline still lives at the repo root:

- `SYSTEM_DESCRIPTION.md`
- `SYSTEM_IMPLEMENTATION.md`
- `TRADE_STUDIES.md`

If a working decision conflicts with those files, the working decision wins until the baseline is updated.

## Discussion style

Resolve open questions one at a time. Write the outcome into `DECISIONS.md`, mark the item closed in `OPEN.md`, and update `STATUS.md` before moving on.
