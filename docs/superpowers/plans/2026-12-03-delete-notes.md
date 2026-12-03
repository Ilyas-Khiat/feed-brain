# Delete a captured note: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Delete a video, LinkedIn post or X post note from the web app, with every trace of it removed from the vault.

**Architecture:** Pure text functions in `server/brain_server.py` clean concept notes and `_log.md`; `delete_note()` applies them under a lock the worker also holds, then rebuilds the catalog and syncs git. `POST /api/delete` exposes it; the note drawer gets a Delete button.

**Tech Stack:** Python 3 stdlib server, pytest, plain ES modules.

**Spec:** `docs/superpowers/specs/2026-12-03-delete-notes-design.md`

## Global Constraints

- Works on macOS, Linux and Windows; notes are written with `write_text` (LF).
- Never test against the real vault or the 8765 server: pytest's `server` fixture, then `tools/dev_server.py` (8766).
- `/api/` stays closed to extensions (existing `_origin_ok`).
- Never delete or reword anything but the deleted capture's own entries.

## Review Focus

- A note name with regex characters (`(`, `+`, `?`, `[`): matching must be literal. Test in Task 1.
- A concept still linked from another source note's `## Concepts` without a "Seen in" entry: it must stay. Test in Task 1.
- A path outside a source folder (`concepts/X.md`, `../config.json`, `xposts/sub/x.md`): 400, nothing touched. Test in Task 2.
- Delete while a capture is running: 409, nothing touched. Test in Task 2.
- A "Seen in" entry that is the last one before `## Related`: the heading `## Related` must survive. Test in Task 1.

---

### Task 1: Vault cleanup

**Files:**
- Modify: `server/brain_server.py` (new section after `append_log`)
- Test: `tests/test_brain_server.py`

**Interfaces:**
- Produces:
  - `drop_seen_entry(text: str, target: str) -> tuple[str, bool]`: removes every `### [[<target>|…` heading line and the lines under it up to the next `### ` or `## ` line; `target` is `"xposts/<stem>"`. True if one was removed.
  - `has_sources(text: str) -> bool`: the concept still has a `### [[` entry under `## Seen in`.
  - `drop_related(text: str, name: str) -> str`: removes bullet lines linking `[[concepts/<name>|` or `[[concepts/<name>]]`.
  - `drop_log_entries(text: str, target: str) -> str`: removes `## ` entries whose heading links `[[<target>|`.
  - `delete_note(rel_path: str) -> dict`: `{"deleted": [rel paths], "updated": [rel paths]}`; raises `ValueError` for a bad path.

- [ ] **Step 1: Write the failing tests**
  - `test_drop_seen_entry_removes_only_that_entry`: concept with three entries (middle one `xposts/A (b+c)`); after drop, the other two and `## Related` are intact, the middle heading and its bullets are gone, returns True; dropping an absent target returns `(text, False)`.
  - `test_drop_seen_entry_last_before_related` keeps `## Related` and its bullets.
  - `test_drop_log_entries`: a log with three entries, one linking the target: only that one is gone, header kept.
  - `test_delete_note_cleans_the_vault`: vault with post `xposts/P1` linking concepts `Shared` and `Only`; `Shared` has entries for P1 and a video, `Only` has only P1; concept `Other` lists `Only` under Related; `_log.md` has P1's entry. After `delete_note("xposts/P1.md")`: P1 file gone, `Only.md` gone, `Shared.md` has no P1 entry but keeps the video's, `Other.md` has no Related bullet for `Only`, log entry gone, `_catalog.md` doesn't mention P1 or `Only`; result `deleted == ["xposts/P1.md", "concepts/Only.md"]`, `updated` contains `concepts/Shared.md`, `concepts/Other.md`, `_log.md`.
  - `test_delete_note_keeps_a_concept_another_note_links`: `Only` has just P1's entry but a second post links `[[concepts/Only|Only]]` in its Concepts: `Only.md` stays.
  - `test_delete_note_rejects_paths`: `concepts/Shared.md`, `../x.md`, `xposts/sub/x.md`, `xposts/missing.md`, `xposts/x.txt` raise `ValueError`.

- [ ] **Step 2: Run them, expect failures** `server/.venv/Scripts/python -m pytest tests/test_brain_server.py -k "drop_ or delete_note" -q` → FAIL (names not defined).

- [ ] **Step 3: Implement** the five functions. `delete_note` order: validate (`Path(rel_path).parts` is exactly `(folder, name.md)` with folder in `NOTE_DIRS` folders, file exists) → `git_sync("Sync edits")` (log a problem) → unlink note → for each concept: `drop_seen_entry`; if dropped and not `has_sources` and no remaining source note contains `[[concepts/<name>|` or `[[concepts/<name>]]` → unlink it and remember the name; else write if changed → `drop_related` over the remaining concepts for each removed name → `drop_log_entries` on `LOG` → `write_catalog()` → `git_sync(f"Delete: {stem}")` (a problem goes in the result as `"warning"`). Regexes use `re.escape`.

- [ ] **Step 4: Run them, expect PASS**, then the whole suite.

- [ ] **Step 5: Commit** `Delete a captured note and its traces from the vault` (only when the user asks).

### Task 2: Lock and endpoint

**Files:**
- Modify: `server/brain_server.py` (`VAULT_LOCK` next to `GIT_LOCK`; `worker()`; `do_POST`)
- Test: `tests/test_brain_server.py`

**Interfaces:**
- Consumes: `delete_note(rel_path) -> dict` (Task 1).
- Produces: `POST /api/delete {"path": str}` → 200 `{"deleted": [...], "updated": [...], "warning"?: str}`; 400 `{"error"}` bad path; 409 `{"error": "A capture is running. Delete it once it's done."}`.

- [ ] **Step 1: Write the failing tests** (HTTP, like `test_video_capture_after_a_post_job`):
  - `test_api_delete` → 200 and the file is gone.
  - `test_api_delete_bad_path` (`concepts/X.md`) → 400, file still there.
  - `test_api_delete_while_a_capture_runs`: hold `server.VAULT_LOCK` → 409, file still there.
  - `test_api_delete_refuses_extensions`: `Origin: chrome-extension://abc` → 403.
- [ ] **Step 2: Run, expect FAIL.**
- [ ] **Step 3: Implement.** `VAULT_LOCK = threading.Lock()`; `worker()` holds it around process + `finish_job`; the handler does `VAULT_LOCK.acquire(blocking=False)` (409 if busy), calls `delete_note`, releases in `finally`; `ValueError` → 400. Add `/api/delete` to `do_POST`'s allowed paths.
- [ ] **Step 4: Run, expect PASS**, then the whole suite.
- [ ] **Step 5: Commit** (when asked).

### Task 3: Delete button in the note drawer

**Files:**
- Modify: `server/web/ui.js` (`openNote`, new `deleteButton(note)`), `server/web/app.css`

**Interfaces:**
- Consumes: `POST /api/delete` (Task 2).

- [ ] **Step 1: Implement.** For a source note only (`sourceOf(note.kind)` set), a "Delete note" button at the end of the drawer body. Click → `confirm("Delete “<title>”? Its note, its entries in concept notes, and concepts it alone created are removed. It stays in git history, and you can send it again.")` → POST → on 200: `closeDrawer()`, `loadBrain()`, and if `warning`, `alert` it; on error: show the error under the button. Disabled while the request runs.
- [ ] **Step 2: Check** `node --check server/web/ui.js`.
- [ ] **Step 3: Dev server**: `tools/dev_server.py`, open an X note, delete it, check the dashboard, graph and a search no longer show it and the concept notes were cleaned. No Claude calls.
- [ ] **Step 4: Commit** (when asked).
