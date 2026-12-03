# Deleting a captured note

## Why

A capture can go wrong (on 3 December 2026 four X posts were saved with the author's name as
their text) or turn out not worth keeping. Deleting it by hand in Obsidian leaves traces: "Seen
in" entries in concept notes, a run log entry, concepts that only that capture created. Delete
should remove the capture as if it never happened, and leave the post free to be sent again.

## Goals

- Delete one video, LinkedIn post or X post note from the web app's note view, after a confirmation.
- Remove every trace in the vault:
  - the note file;
  - its "Seen in" entry (the `### [[<folder>/<name>|…]]` heading and its bullets) in every concept;
  - a concept left with no source at all: no "Seen in" entry and no other note linking to it.
    Its "Related" bullets in other concepts go with it;
  - its entries in `_log.md`;
  - `_catalog.md`, rebuilt.
- Sync the deletion to GitHub like a run does, so it reaches the other computers and stays
  recoverable from git history.
- Sending the same post or video again afterwards writes a fresh note (this already works: the
  duplicate check looks for the note file).

## Non-goals

- Deleting a concept note directly (agreed: a concept goes only when its last source goes).
- Undo in the app: git history is the undo.
- Rewriting what other entries say about the deleted one (a later "vs before" line may still
  mention it), or the "New concepts" lines of other runs in `_log.md`: they are history.

## Anti-goals

- Deleting or rewording anything that isn't the deleted capture's own: other entries, other
  notes' text, the concepts' definitions.
- Touching the vault while a capture is running: that run edits the same concept notes.

## Approaches

1. **Server endpoint + button in the note view (chosen).** The server knows the vault layout,
   holds the git sync and can wait for the capture queue; the web app is already where notes are
   read.
2. Delete from the extension popup: the popup only knows the current page's post, and `/api/`
   is closed to extensions on purpose.
3. Ask Claude to delete it: slow, costs plan usage, and this is deterministic text editing.

## Design

- `POST /api/delete` with `{"path": "xposts/<name>.md"}`, same origin rules as the other `/api/`
  endpoints (the server's own pages and local tools only).
- The path must be a `.md` file directly inside a source's folder (sources.py) and exist.
- A lock shared with the worker: a delete waits for nothing, it answers 409 "A capture is running"
  while a job is being processed, and a job never starts mid-delete.
- Steps: sync from GitHub (as a capture does), delete the note, clean the concepts, clean
  `_log.md`, rebuild the catalog, commit and push "Delete: <name>".
- Answers the list of deleted and updated files; the page shows it, closes the note and reloads
  the brain.
- `server/data/captures.jsonl` is left alone: it is run history (time, cost) and shows no note.
  (Changed from the first proposal, which marked the run as deleted: nothing reads such a mark.)
- The text editing lives in pure functions with tests in `tests/`.

## Left to the builder

Names, the exact regexes, the button's look in the drawer bar.

## Delete experience (agreed 3 December 2026)

The first version used the browser's confirm popup, then waited 3-10 s on a disabled button
(two GitHub syncs) and closed the note without a word. Agreed instead:

- **Confirm in the note panel**, listing exactly what would go: the note, the concept notes that
  lose its entry, the concepts only it brought. The server computes it without touching anything
  (`POST /api/delete` with `"preview": true`). Cancel puts the button back.
- **Progress with real steps**: the delete streams its steps as JSON lines, like Ask does:
  getting the latest notes, removing the note and its traces, saving to GitHub. The note dims, a
  bar at the top of the panel fills step by step.
- **Done**: the panel slides away, the note's rows (recent captures, search results) fade and
  collapse, the view refreshes, and a toast says what was removed for 5 s.
- **Error**: the panel stays, the error shows in red, saying whether anything was already removed.
- Animations are skipped for people who ask their system for reduced motion.
