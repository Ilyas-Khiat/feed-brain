# Changelog

Versions follow [semantic versioning](https://semver.org). The server (`__version__` in `server/brain_server.py`) and the extension (`extension/manifest.json`) always share one version, and a release tag must match it.

## [Unreleased]

### Added
- A post that was clearly read wrong is refused, with the reason at the bottom of the page, instead of becoming a note: a text that is its author's name, a quoted post whose text is its author's name, an X article without its body. On an X post's own page it's also checked against the tab's title, which X writes as the author and the start of the text: a different author, or a text that doesn't match, is refused. LinkedIn and X redesign their pages without notice, so a reader that falls behind now shows up as an error, not as a wrong note.

### Fixed
- A capture could be reported as failed ("Claude finished without writing…") although its note was written, when the title held a character Claude types differently: an accent stored as two characters, an unusual space as in "10 000 €", or an invisible character. File names are now made of plain characters, and a note Claude still saves under a look-alike name is moved to the expected name, with the links that run wrote to it.
- An X article was saved with its author's bio as its text, from the "About the author" box under it, and none of the article: X's new layout has none of the markers the extension looked for. On its page the whole article is read again (title, headings, pictures and their captions, links), and in a timeline its card is noticed, so the extension reads the rest from its page.

## [1.1.0] - 2026-12-03

### Added
- Delete a video's or a post's note from the web app: *Delete note* at the bottom of its view shows exactly what would go, then each step as it happens. It also removes its entries in concept notes, the concepts it was the only source of, and its run log entries, then syncs, so the vault's git history keeps it. Sending the video or post again writes a fresh note. While a capture is running it refuses, so the two never edit the same concept notes at once.

### Changed
- Only saving (LinkedIn) or bookmarking (X) a post sends it, besides right-clicking it. Likes, reactions and reposts no longer send anything, and their switch is gone from the popup.

### Fixed
- Saving a LinkedIn post from its `…` menu could send the feed's first post instead, with your own name as its author. A menu now belongs to the post you opened it from, and a block holding several posts is never sent.
- X posts were saved with their author's name as their text, and a quoted post with its author's name as its text: X now puts the name in the same kind of box as the text, above it. The text is read again, on a post's own page and in the timeline, and a long post's "Show more" is noticed again.
- Sending a video failed, and the extension showed the server as offline, once a LinkedIn or X post had been captured.
- With two computers syncing one vault, a push rejected because the other computer pushed in between is now pulled and retried (up to 3 times) instead of reported.

## [1.0.0] - 2026-11-12

First public release.

### Runs on macOS, Linux and Windows
- `server/start.sh` starts the server on macOS and Linux, and `server/start.command` lets you double-click it in Finder. `start.cmd` is unchanged on Windows.
- Claude Code is found where the native installer puts it (`~/.local/bin`) even when that folder isn't on the PATH.
- CI runs the tests, and starts the server with each launcher like a new user would, on Ubuntu, macOS and Windows.

### Capture
- One click on a YouTube video (or a Short) turns it into a note sized to the video: a spoiler, 3 to 8 key claims with an example and a timestamp link each, the sources it cites, and a verdict.
- LinkedIn and X posts go in when you save or bookmark them, or right-click them (likes and reposts too, unless switched off in the popup), including X articles and the pictures and documents in posts.
- Ideas are filed into shared concept notes, and the main claims are checked on the web.
- Every run is checked afterwards: unfinished sections, word budget, broken links, rewording, edits outside the allowed folders.

### Web app
- A dashboard, a topic graph (Louvain clusters, bundled links between topics), and BM25F search down to single claims, with filters in the query.
- *Ask the brain*: answers from your notes only, with every point cited, by reading the vault's own links instead of an embeddings index. [Evaluated](evals/ask/README.md) on 12 multi-hop questions: 41/41 gold facts, 22/25 required notes cited.

### Sync
- Several computers can capture into one vault through a private git repo. The server adds the merge rules this needs to new vaults.

### Fixed in this release
- On a timeout, a capture run could hang forever on Windows, with Claude left running: only the `.cmd` wrapper was stopped, and the server then waited on Claude's output. Claude and everything it started are now stopped, on every OS.
- *Ask the brain* dropped citations to notes whose title ends with a period.
- `vault_name` now defaults to the vault folder's name, so "Open in Obsidian" links work whatever the folder is called.

[1.1.0]: https://github.com/Ilyas-Khiat/feed-brain/releases/tag/v1.1.0
[1.0.0]: https://github.com/Ilyas-Khiat/feed-brain/releases/tag/v1.0.0
