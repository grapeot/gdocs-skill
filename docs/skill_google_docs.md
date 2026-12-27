# Skill: Google Workspace

CLI tool for operating on Google Docs, Gmail, and Google Calendar via the official Python SDK. All output is JSON — designed for AI agent consumption.

- **Type**: API Guide
- **Project**: `adhoc_jobs/gdocs_skill/`
- **Updated**: 2026-09-15

## When to Use

The user asks for a Google Docs, Gmail, or Google Calendar operation:

- "Create a Google Doc" / "Publish this to Google Docs"
- "Update the doc" / "Re-sync" / "Push changes to the doc"
- "Search my docs for ..." / "Find the document about ..."
- "Share this with ..." / "Get me a link"
- "What comments are on ..." / "Reply to that comment" / "Resolve it"
- "Add a tab" / "Rename the tab" / "Add an image to the doc"
- "Download recent email" / "Search Gmail for ..." / "Read this email"
- "Inspect this Gmail message header" / "Look at cached threading headers"
- "Create an email draft" / "Draft a reply in this thread, but do not send"
- "Send an email" / "Reply to this thread" / "Reply all"
- "Archive this message" / "Mark as read" / "Apply this Gmail label"
- "Schedule a meeting" / "Create a calendar event" / "Invite ... to a call"
- "What's on my calendar" / "List events between ..."

**Default to `sync` over `publish`** when the Markdown file will be edited repeatedly. `publish` always creates a new document; `sync` binds the file to a specific doc via front matter.

For Gmail, distinguish intent before acting: use `gmail draft` for a standalone new-message draft and `gmail reply --draft` for a draft that must stay in an existing thread. `--draft` writes a real Gmail draft but never sends; `--dry-run` performs no write. When the user says reply without narrowing recipients, prefer `--reply-all` so existing participants are preserved. Never omit `--draft` when the user asked only to prepare or create a draft.

## Activation

Every command requires these two lines first:

```bash
cd /path/to/gdocs-skill
source .venv/bin/activate
```

## Success Criteria

A command succeeded when:
- Exit code is 0 (1 means error — check stderr)
- stdout contains a valid JSON object (not empty, not an error string)
- For create/publish/sync: output contains `id` and `link` fields
- For search: output is a JSON array
- For all others: output contains `"success": true` or the documented fields

If any of these fail, the command did not succeed. Do not assume success without checking exit code.

For document delivery, API success is not formatting acceptance. Read the target tab back with `documents.get(includeTabsContent=True)`, including paragraphs inside tables. Check that intended emphasis uses native `textStyle.bold`, links use `textStyle.link`, and Markdown delimiters are not left as visible text. Verify content as well as styling before sharing; preserve existing permissions when repairing a document.

## Prerequisites

API-backed Docs, Gmail, and Calendar commands require `secrets/credentials.json`. If missing, guide the user through OAuth setup (steps in the repo `README.md`). Local Gmail cache commands can run with only `data/mail/`. On first OAuth run, a browser opens for Google authorization; after that, `secrets/token.json` persists the session.

Gmail API commands require the `https://www.googleapis.com/auth/gmail.modify` scope; Calendar commands require `https://www.googleapis.com/auth/calendar.events`. Local Gmail cache commands such as `list-local`, `read`, `inspect`, and `export-md` read `data/mail/` directly and do not fetch missing messages. Auth now checks that the stored token covers every required scope and forces reauthorization when it doesn't — so the first API-backed Gmail or Calendar command on an older token will open the OAuth browser flow automatically. If that flow fails, delete `secrets/token.json` and rerun. One token then covers Docs, Drive file access, Gmail, and Calendar.

## CLI Reference

All commands output JSON to stdout, errors to stderr. Global flag: `--secrets-dir PATH` (default: `secrets/`). To add a second Google account, give it its own directory containing `credentials.json`; an optional `scopes.json` (a JSON list) replaces the default scopes requested for that account. Commands that need a further scope, such as Drive or Slides, still ask for it, and an existing broader token stays accepted. Pass a separate `--mail-data-dir` too, so the two mail caches stay apart.

### Document Commands

```bash
# Publish Markdown as a new Google Doc (one-shot, always creates)
python -m gdocs publish file.md --title "Title"
python -m gdocs publish file.md --title "Title" --share user@example.com --role writer
# Output: {"id": "...", "link": "https://docs.google.com/document/d/..."}

# Idempotent sync: bind Markdown file to a Google Doc via YAML front matter
python -m gdocs sync file.md --title "Title"          # First sync — creates doc
python -m gdocs sync file.md                           # Subsequent — updates bound doc
python -m gdocs sync file.md --gdoc-id ID --tab-id t.x # Bind to existing doc+tab
python -m gdocs sync file.md --dry-run                 # Preview without side effects
# Create output: {"action": "create", "doc_id": "...", "link": "...", "front_matter_updated": true}
# Replace output: {"action": "replace", "doc_id": "...", "tab_id": "...", "link": "...", "front_matter_updated": true}
# Dry-run output: {"dry_run": true, "action": "create|replace", ...}

# Create empty document
python -m gdocs create --title "Title"
# Output: {"id": "...", "link": "..."}

# Delete (trash by default — recoverable 30 days)
python -m gdocs delete DOC_ID
python -m gdocs delete DOC_ID --permanent

# Search accessible docs
python -m gdocs search "keyword"
python -m gdocs search "keyword" --max-results 20
# Output: [{"id", "name", "link", "modifiedTime"}, ...]

# Share with a user
python -m gdocs share DOC_ID --email user@example.com
python -m gdocs share DOC_ID --email user@example.com --role reader
python -m gdocs share DOC_ID --email user@example.com --role commenter --message "Please review"
# Output: {"success": true, "link": "..."}

# Rename / get link
python -m gdocs title DOC_ID "New Title"
python -m gdocs link DOC_ID
python -m gdocs link DOC_ID --public
```

### Tab Commands

```bash
python -m gdocs tab list DOC_ID               # List all tabs
python -m gdocs tab add DOC_ID "Title"        # Add empty tab
python -m gdocs tab add DOC_ID "Title" file.md # Add tab with content
python -m gdocs tab delete DOC_ID TAB_ID      # Delete a tab
python -m gdocs tab rename DOC_ID TAB_ID "New" # Rename a tab
python -m gdocs tab replace DOC_ID TAB_ID file.md  # Replace tab content (default markdown)
python -m gdocs tab replace DOC_ID TAB_ID file.txt --format plain
```

### Comment Commands

```bash
python -m gdocs comment list DOC_ID                      # All comments
python -m gdocs comment list DOC_ID --unresolved-only     # Only unresolved
# Output: [{id, author, content, quoted_text, created_time, resolved, replies}, ...]

python -m gdocs comment reply DOC_ID COMMENT_ID "Reply text"
# Output: {id, author, content, created_time}

python -m gdocs comment resolve DOC_ID COMMENT_ID
# Output: {id, resolved: ...}
```

### Image Command

```bash
python -m gdocs image DOC_ID chart.png
python -m gdocs image DOC_ID chart.png --width 468 --index 2050 --tab-id t.abc
# Output: {"success": true, "doc_id": "...", "drive_file_id": "...", "index": N}
```

- Image is uploaded to Drive and made publicly readable for inline display
- `--width` defaults to 468pt (full body width)
- Without `--index`, appends to end of doc (or specified tab)

When inserting images that correspond to `![alt](path.png)` in a Markdown file: publish the Markdown first (alt text becomes plain text), then scan the doc for the alt text positions, and insert images from bottom to top to avoid index drift.

### Drive Upload Commands

Upload a local file or directory to Google Drive.

```bash
# Upload a single file (optionally into a folder, optionally grant access)
python -m gdocs drive upload ./handoff.zip
python -m gdocs drive upload ./handoff.zip --folder-id FOLDER_ID --name handoff.zip
python -m gdocs drive upload ./handoff.zip --share partner@example.com --role writer

# Upload a directory recursively (creates one Drive folder named after the local dir)
python -m gdocs drive upload ./handoff --folder-id FOLDER_ID

# Preview the plan without uploading
python -m gdocs drive upload ./handoff --dry-run
# Output: {"success": true, "dry_run": true, "top_folder": "handoff", "file_count": N, "folder_count": M,
#          "files": [{"path", "name"}, ...], "skipped": [{"path", "reason": "symlink"}, ...]}

# A real upload returns what was created
# Output: {"success": true, "folder_id": "...", "share_target_id": "...", "uploaded_count": N,
#          "files": [{"name", "type", "id", "size", "link"}, ...], "skipped": [...]}
```

- A file uploads as one file; a directory creates a Drive folder named after the local directory (or `--name`) and mirrors the tree, skipping `.DS_Store`. Other hidden files such as `.env` or `.git/` are uploaded, so check the dry-run list before sharing.
- Symlinks are never followed: inside a directory they are skipped and listed under `skipped`; a symlink as the upload source is refused. This keeps files outside the tree from being uploaded and shared, and avoids symlink loops.
- `--share` grants one user access after a successful upload: the uploaded file for a single-file upload, the created top folder for a directory upload. `--role` is `reader` (default), `writer`, or `commenter`. Google sends that user a notification email. It never makes anything publicly readable.
- If sharing fails, the upload result is still printed with `share: {"success": false, "error": ...}` and the command exits 1, so you can retry the share instead of re-uploading.
- If an upload fails midway, the command returns `success: false` with everything already created (`folder_id`, `files`) and the failing path under `failed`, and exits 1. Re-running uploads a fresh copy, so delete or reuse the partial folder first.
- Uploaded files are created by the app, so `drive.file` covers them. `--folder-id` must be a folder this app created (or omit it to upload to My Drive); a folder you created in the browser is not writable under `drive.file` and fails with 403/404.
- `--dry-run` prints the plan and makes no Drive writes.
- Large files upload resumably. Uploading into a Shared Drive uses `supportsAllDrives`.

### Drive Download Commands

Download individual files or recursive folder trees from Google Drive/Docs.

```bash
# Download a folder recursively into an output container directory
python -m gdocs drive download FOLDER_ID --output-dir ./downloads

# Download via sharing URL (supports folders, files, /d/, open?id=, resource keys)
python -m gdocs drive download "https://drive.google.com/drive/folders/FOLDER_ID?resourcekey=KEY" --output-dir ./downloads

# Export Google Docs/Sheets/Slides to PDF instead of default Office formats (DOCX/XLSX/PPTX)
python -m gdocs drive download FILE_ID --output-dir ./downloads --export-format pdf

# Set custom OAuth browser authorization timeout in seconds (default: 120)
python -m gdocs drive download FOLDER_ID --output-dir ./downloads --auth-timeout 60

# Preview download plan and metadata without downloading bytes or creating output files
python -m gdocs drive download FOLDER_ID --output-dir ./downloads --dry-run
# Output includes: {"success": true, "dry_run": true, "files": [{"id": "...", "status": "planned"}]}
```

- **Output Container & Naming**: `--output-dir` is a container directory; the command creates
  the source root folder or file inside it. Path separators and invalid characters are sanitized;
  collisions are resolved case-insensitively by appending `__<id>`. Local symlinks in paths or
  ancestors are refused.
- **Folder Recursion & Shared Drives**: Recursively traverses nested folders, creates empty
  directories, and paginates listings with shared-drive API flags (`supportsAllDrives=True`,
  `includeItemsFromAllDrives=True`).
- **Binary Downloads & Verification**: Ordinary binary files download in 8 MiB chunks with chunk
  retries. Validates size and MD5 checksum against Drive metadata when provided. Downloads stream
  to temporary files and publish atomically without replacing destinations; incomplete temporary
  downloads are cleaned up.
- **Workspace Exports & Limits**: Google Docs export to DOCX, Sheets to XLSX, Slides to PPTX, and
  Drawings to PDF (or all supported types to PDF via `--export-format pdf`). Exports are subject to
  Google's 10 MB `files.export` limit.
- **Skips, Errors & No Overwrite**: Shortcuts (not followed), unsupported Google types (Forms/Sites),
  and owner-restricted downloads are skipped. Any skip or failure sets `"success": false` and exits
  with code 1, while returning per-file status in JSON. Existing files are never overwritten;
  reruns after partial failure require a new or clean output directory.
- **On-Demand OAuth**: Requires `https://www.googleapis.com/auth/drive.readonly`, requested on demand
  without altering the default base scopes. Add the optional scope to the OAuth consent screen if
  needed. Browser access alone does not grant `drive.file` access to arbitrary shared files.
  Bounded auth (`--auth-timeout N`, default 120s) preserves the existing token content on timeout or
  failure. Standard commands preserve optional grants on refresh; do not delete the token to retry.
- **Dry-Run Mode**: Queries Drive API metadata to construct the full plan without downloading bytes
  or writing output files. It may still prompt for OAuth authorization and update `secrets/token.json`.
  Cloud file content is read-only throughout.

### Gmail Commands

All Gmail commands live under `python -m gdocs gmail ...`. Server-side searches use native Gmail query syntax (`from:`, `subject:`, `newer_than:`, `is:unread`, `label:`, etc.). Local reads use the SQLite + `.eml` cache under `data/mail/` unless `--mail-data-dir` overrides it.

```bash
# Profile
python -m gdocs gmail profile
# Output: {"emailAddress": "...", "messagesTotal": N, "threadsTotal": N}

# Download recent messages to local cache
python -m gdocs gmail download
python -m gdocs gmail download --days 14 --limit 100 --label INBOX
python -m gdocs gmail download --query "from:user@example.com" --include-spam-trash

# Search Gmail server-side
python -m gdocs gmail search "subject:meeting newer_than:7d"
python -m gdocs gmail search "is:unread" --limit 50
# Output: [{"gmail_id": "...", "thread_id": "..."}, ...]

# List, read, and inspect locally cached messages
python -m gdocs gmail list-local --limit 10
python -m gdocs gmail read --latest
python -m gdocs gmail read --index 0 --full
python -m gdocs gmail read --gmail-id MSG_ID
python -m gdocs gmail inspect --gmail-id MSG_ID
python -m gdocs gmail inspect --gmail-id MSG_ID --thread
# Inspect output includes gmail_id, thread_id, subject, headers, and raw_header_text.
# --thread adds locally cached same-thread messages only; it never fetches missing messages.

# Export cached messages as Markdown
python -m gdocs gmail export-md --limit 50
python -m gdocs gmail export-md --subject "budget" --force
python -m gdocs gmail export-md --output-dir data/mail/custom_exports

# Draft, send, and reply. Use --dry-run before real sends.
python -m gdocs gmail draft --subject "Hello" --body-file body.html
python -m gdocs gmail draft --to user@example.com --subject "Hello" --body-file body.html
python -m gdocs gmail draft --to user@example.com --subject "Invoice" --body-file body.html --attach invoice.pdf
python -m gdocs gmail send --to user@example.com --subject "Hello" --body-file body.html --dry-run
python -m gdocs gmail send --to user@example.com --cc reviewer@example.com --subject "Status" --body-file report.html --body-format html
python -m gdocs gmail draft --to user@example.com --subject "Hello" --body-file body.md --body-format markdown
python -m gdocs gmail reply --gmail-id MSG_ID --body-file reply.md --draft --body-format markdown
python -m gdocs gmail send --to user@example.com --subject "Report" --body-file body.md --attach report.pdf
python -m gdocs gmail reply --gmail-id MSG_ID --body-file reply.md --dry-run
python -m gdocs gmail reply --gmail-id MSG_ID --body-file reply.md --reply-all --draft
python -m gdocs gmail reply --gmail-id MSG_ID --body-file reply.md --attach chart.png

# Message state
python -m gdocs gmail archive GMAIL_ID
python -m gdocs gmail unarchive GMAIL_ID
python -m gdocs gmail trash GMAIL_ID --dry-run
python -m gdocs gmail mark-read GMAIL_ID
python -m gdocs gmail mark-unread GMAIL_ID

# Labels
python -m gdocs gmail label list
python -m gdocs gmail label apply GMAIL_ID --label "Important"
python -m gdocs gmail label remove GMAIL_ID --label INBOX
```

Key semantics:
- `archive` removes the `INBOX` label; `unarchive` restores it. Gmail does not have an Archive folder. Both verify the returned labels and update an already-cached message's `labels_json`; they do not create cache rows or rewrite MIME. Existing Markdown exports remain snapshots until explicit `--force` re-export.
- `trash` calls Gmail's recoverable trash endpoint.
- `label` accepts system label names (`INBOX`, `UNREAD`, `STARRED`, etc.), raw label IDs, or user label names.
- `--body-format` accepts `text`, `html`, `markdown`, or `md`. Without it the format follows the body file's extension: `.md`/`.markdown` → markdown, `.txt` → text, anything else (including `.html`) → html. This keeps HTML the default without sending a Markdown or text file verbatim as HTML, which would collapse newlines and swallow anything in angle brackets. `html` sends the file verbatim as `text/html`. `markdown`/`md` are converted to simple HTML (headings, bold/italic, inline code, links, lists; content is HTML-escaped first, so raw HTML in a Markdown file is inert). Plain `text` stays plain and is only for an explicit request.
- `draft` creates a Gmail draft and never sends. `--to`, `--cc`, and `--bcc` are optional so agents can save no-recipient drafts for human review.
- `reply --draft` creates a real draft in the original Gmail thread and never sends. It preserves `In-Reply-To`, `References`, and Gmail `threadId`; `--reply-all` retains existing participants while excluding the authenticated account.
- `reply --draft` and `reply --dry-run` are mutually exclusive: the former writes a server draft, while the latter performs no Gmail mutation.
- `--attach` accepts one or more file paths and is supported by `draft`, `send`, and `reply`. Each file is inline-attached with auto-detected MIME type. The output includes `attachment_count` and per-file `name`/`size`. This is equivalent to `mail draft --attach` in Outlook Skill.
- `--dry-run` is available on Gmail send, reply, archive, unarchive, trash, mark-read, mark-unread, label apply, and label remove.
- `inspect` parses the cached raw `.eml` for `Message-ID`, `In-Reply-To`, `References`, `Subject`, `From`, `To`, `Cc`, and `Date`, plus `raw_header_text` for direct experiment comparison. With `--thread`, it lists only same-thread messages already in SQLite and `messages/`.
- `export-md --output-dir` refuses paths outside `data/mail/` unless `--unsafe-output-dir` is set. Treat exported Markdown as private email data.

### Calendar Commands

All Calendar commands live under `python -m gdocs calendar ...`. Times are RFC 3339 strings (`2026-05-20T10:00:00-07:00` or `2026-05-20T17:00:00Z`); `--calendar-id` defaults to `primary`.

```bash
# Create an event, optionally inviting attendees
python -m gdocs calendar create-event \
  --summary "Planning sync" \
  --start "2026-05-20T10:00:00-07:00" \
  --end "2026-05-20T10:30:00-07:00" \
  --attendee user@example.com --attendee teammate@example.com \
  --description "Quarter kickoff" --location "Zoom" --timezone "America/Los_Angeles"
# Output: {"event_id": "...", "html_link": "...", ...}

# Update an existing event (only --summary is settable for now)
python -m gdocs calendar update-event EVENT_ID --summary "New title"

# Delete an event
python -m gdocs calendar delete-event EVENT_ID

# List events in a window
python -m gdocs calendar list-events \
  --time-min "2026-05-20T00:00:00-07:00" \
  --time-max "2026-05-21T00:00:00-07:00" \
  --max-results 20
# Output: [{"event_id", "summary", "start", "end", "html_link"}, ...]
```

Key semantics:
- `--attendee` is repeatable; each occurrence adds one invitee. Google sends invitation emails automatically.
- `update-event` is currently scoped to title changes. Reschedules/attendee edits aren't exposed via CLI yet — fall back to `delete-event` + `create-event`.
- `list-events` requires `--time-min`. `--time-max` is optional but recommended to bound results.

### Slides Commands

All Slides commands live under `python -m gdocs slides ...` and take a presentation ID or a Google Slides URL. Pages are 1-based. Positions and sizes are in points (a 16:9 deck is 720 × 405 pt). They need the Google Slides API enabled in the Cloud project. `inspect` and `backup` read through `drive.readonly`. `apply` can write with the existing `drive.file` scope only to decks this app created (for example by uploading a PPTX through this tool); for a deck someone else created, add `--presentations-scope`, which triggers a one-time reauthorization. A 403/404 from `apply` says so.

```bash
# See what is on pages 13-15: element ids, kinds, text, boxes, speaker notes
python -m gdocs slides inspect "https://docs.google.com/presentation/d/ID/edit" --page 13 --page 14 --page 15

# Back up before editing: presentation.json, export.pdf, export.pptx, manifest.json (hashes + revision)
python -m gdocs slides backup ID --output-dir backups/deck_before_edit

# Preview the batchUpdate requests, then apply
python -m gdocs slides apply ID --spec edits.json --dry-run
python -m gdocs slides apply ID --spec edits.json
```

Spec format. `pages` maps a page number to a list of ops; nothing outside these pages is touched.

```json
{"page_fingerprints": {"13": "<fingerprint from inspect>"},
 "pages": {"13": [
  {"op": "move", "element": "p8_i3", "x": 36, "y": 70, "w": 300, "keep_aspect": true},
  {"op": "set_text", "element": "p8_i4", "text": "New caption", "font_size": 12, "color": "#555555"},
  {"op": "add_text", "id": "p13_take", "text": "Review: ~26 h → under 3 h", "x": 380, "y": 70, "w": 300, "h": 40, "font_size": 18, "bold": true},
  {"op": "add_image", "id": "p13_chart", "path": "charts/review_time.png", "x": 380, "y": 120, "w": 300, "h": 114},
  {"op": "delete", "element": "p8_i9"},
  {"op": "set_notes", "text": "Speaker notes, replacing whatever was there."}
]}}
```

| Op | Fields | Notes |
|----|--------|-------|
| `set_text` | `element`, `text`, optional `font_size`, `bold`, `color` (#RRGGBB), `font_family`, `align` | Replaces all text in a shape. New text usually inherits the style of the remaining paragraph; pass style fields when the look must match exactly, and check the render |
| `move` | `element`, any of `x`, `y`, `w`, `h`, optional `keep_aspect` | Absolute placement of the rendered box; `keep_aspect` derives the missing side from the other. Elements that `inspect` marks `rotated` (rotated, sheared or flipped) can only be translated |
| `delete` | `element` | Deletes the element |
| `add_text` | `text`, `x`, `y`, `w`, `h`, optional `id` and the `set_text` style fields | Creates a text box. `id` must be 5–50 characters (letters, digits, `_ - :`) and new to the deck; without it a random id is generated, so re-running a spec does not collide |
| `add_image` | `path`, `x`, `y`, `w`, `h`, optional `id` | Local image; see the temporary-upload note below |
| `set_notes` | `text` | Replaces the page's speaker notes |

Key semantics:
- The spec is validated against the live deck before anything is uploaded or written: page out of range, unknown op, or an element that is not on its page aborts the run.
- Two guards against overwriting a co-author. `inspect` prints a `fingerprint` per page (a hash of its elements and notes); put the target pages' fingerprints in `page_fingerprints` and `apply` refuses if any of those pages changed since you inspected them. Edits on other pages do not block you. Separately, the batch is sent with `writeControl.requiredRevisionId` set to the revision `apply` read (or `required_revision_id` from the spec), which catches edits during the few seconds of the apply itself. Without `page_fingerprints` or `required_revision_id`, `apply` warns that edits made between your `inspect` and `apply` go undetected.
- `apply` refuses to write if the API returns no `revisionId` (no edit access), and sends nothing for an empty spec.
- `add_image` takes PNG, JPEG or GIF up to 50 MB; every image path is checked before anything is uploaded. It uploads a temporary Drive copy, grants anyone-with-link read so the Slides API can fetch it, and deletes the copy after the batch, also on failure. If a delete fails, it revokes the public permission and reports the file id (`temporary_uploads_left_behind`, or a note on the raised error). The image stays in the deck; Slides stores its own copy at insertion. Workspace domains that forbid "anyone" sharing make `add_image` fail at the permission step.
- `backup` refuses a non-empty output directory, so an earlier backup is never overwritten, and flags `revision_changed_during_backup` if the deck changed while exporting. Drive exports are capped at 10 MB; very image-heavy decks may fail the PPTX export.
- `--dry-run` reads the deck and prints the requests; it never uploads or writes.

## Front Matter Contract (sync)

`sync` reads and writes YAML front matter in the Markdown file:

```yaml
---
gdoc_id: <Google Doc ID>
gdoc_tab_id: <tab ID, optional — defaults to t.0>
gdoc_last_synced: <ISO 8601 timestamp>
---
```

The file body (everything after the second `---`) is what gets written to Google Docs. The front matter is stripped before publishing.

Resolution priority: `--gdoc-id` CLI argument > front matter `gdoc_id` field > create new document.

## Supported Markdown

All commands that accept files default to `--format markdown`. Supported conversions:

| Markdown | Google Docs |
|----------|-------------|
| `# text` / `## text` / `### text` | Heading 1 / 2 / 3 |
| `**bold**` / `*italic*` / `***both***` | Bold / Italic / Bold+Italic |
| `` `code` `` | Courier New monospace |
| `[text](url)` | Hyperlink |
| `- item` / `1. item` | Unordered / ordered list |
| `---` / `***` / `___` | Horizontal rule (gray centered line) |
| `> text` | Blockquote (indent + gray left border) |
| `| col \| col \|` | Native table with literal cell text; header row bolded |

Not supported: code blocks with syntax highlighting, merged table cells, column widths, image syntax (`![]()`). Images must be inserted separately.

**Inline formatting applies to text blocks, not table cells.** The current table converter inserts each cell string literally and only bolds the header row. For example, `**Important**` in a body cell remains visible with its asterisks; italic, inline-code and Markdown-link syntax are also not parsed there. Use plain cell text unless you will apply native formatting afterward. Google Docs does not interpret Markdown passed through the API's `insertText` request.

## Error Handling

Errors go to stderr as JSON:

```json
{"error": "<message>", "status_code": 429, "response": "<API body or null>"}
```

Decision tree by HTTP status:

- **429 or 5xx** — Transient. The tool auto-retries 4 times with exponential backoff. If it still fails, retry the whole command after waiting. Do not fall back to manual `create` + `tab replace` chains.
- **400** — Bad request. Read the `response` field for the specific API error.
- **401 or 403** — Authentication problem. Delete `secrets/token.json` and re-run. For 403, also verify the user's email is in the OAuth consent screen Test users list. If that secrets directory has a `scopes.json`, check that it includes the scope the command needs.
- **404** — Document not found or no permission.

If the whole tab was inserted as plain text, re-convert it in the existing doc: `python -m gdocs tab replace DOC_ID TAB_ID file.md --format markdown`. Use `tab list DOC_ID` to obtain the actual tab ID, and reconcile any edits made in Docs before replacing its content. Do not create a new document. This does **not** fix literal Markdown inside table cells; those use the same limited converter on every run.

## Known Pitfalls

These are real failure patterns encountered in production:

**Literal bold markers in tables.** A document can have native headings, tables and body emphasis while table cells still show `**text**`. Re-running `sync` or `tab replace --format markdown` reproduces this limitation. To repair the existing doc, read its current tab structure, retain a private snapshot, and use `documents.batchUpdate` to set `updateTextStyle` with `textStyle: {"bold": true}` and `fields: "bold"` on the enclosed text, then delete only its opening and closing markers. Use the actual `tabId`, UTF-16 code-unit indices and `writeControl.requiredRevisionId` from that read to avoid overwriting concurrent edits. Process spans from the end backward, deleting the closing markers before the opening markers so earlier indices remain valid. Read back to verify native bold, no remaining unintended markers, and unchanged content apart from the removed delimiters. Native repairs are not persisted in the Markdown binding: a later sync will undo them, so avoid unsupported cell markup or repeat native styling and verification after conversion.

**OAuth 403 with no visible error page.** When the OAuth consent screen is External + testing mode, the user's Gmail must be in the Test users list. Skipping this causes a raw `Error 403: access_denied` — not the expected "unverified app" page. Guide the user to add their email at https://console.cloud.google.com/auth/audience.

**Publish transient failure cascade.** If `publish` fails with transient errors, do not fall back to `create` → debug → `tab replace` → `share`. This creates cleanup burden and masks the real issue. Auto-retry handles most transient cases; if it exhausts retries, wait and re-run the full command.

**Search scope limitation.** `drive.file` scope means the tool can only search files it created or the user explicitly opened with it. Documents created manually in the Google Docs UI won't appear. This is a scope constraint, not a bug.

**Large files (>15,000 words).** May occasionally trigger 5xx errors. Auto-retry usually handles this. If persistent, split content across multiple tabs.

**Gmail/Calendar token reauthorization.** Adding a new scope to an existing token used to surface as an auth error on the first command. The auth module now compares stored scopes against `SCOPES` and reruns the OAuth flow when a scope is missing, so the first Gmail or Calendar command on an old token simply opens the browser. If the auto-flow fails, delete `secrets/token.json` and re-run.

**Gmail download deduplication.** `gmail download` skips messages whose `gmail_id` already exists in the local store. Re-running the same query fetches only new messages.

**Gmail inspect is cache-only.** `gmail inspect --gmail-id ID [--thread]` opens the local SQLite index and cached `.eml` file. It does not initialize the Gmail API client and will fail if the message is missing locally.

**Gmail send is final.** `--dry-run` prints what would be sent without calling the API. Without `--dry-run`, Gmail sends the message.

## Constraints

- OAuth scopes include `documents`, `drive.file`, `gmail.modify`, and `calendar.events`. Drive access remains limited to app-created or user-opened files. Gmail access uses Google's restricted `gmail.modify` scope, so this repo uses a bring-your-own OAuth client. Calendar access is limited to events (not calendar list management).
- All output is JSON. Parse stdout for results, stderr for errors. Exit code 0 = success, 1 = error.
- Credentials live in `secrets/` (gitignored, `chmod 600`). Never commit them.
- Gmail cache lives in `data/mail/` by default (gitignored). It contains private `.eml` files, Markdown exports, and SQLite metadata.
- Export paths outside `data/mail/` require `--unsafe-output-dir`; avoid using it inside a git-tracked project unless the target path is ignored.
- `token.json` auto-refreshes. Only delete it if refresh fails entirely.
- `publish` always creates a new document. For repeated updates to the same doc, use `sync`.
- The `image` command uploads files to Drive; these Drive files persist after insertion and are not cleaned up.
