# Changelog (Typefully Skill)

All notable user-facing changes to the Typefully skill and its CLI are documented here.

The format is based on Keep a Changelog.

## 2026-12-28

### Changed

- The skill no longer says it may be outdated just because 30 days have passed. It says so when the API rejects something it documents, or when you ask for a feature it doesn't cover.

## 2026-10-27

### Changed

- Substack Notes now accept video: a note takes up to 6 images/GIFs, or a single video on its own (max 512 MB, 15 minutes). A video can't be mixed with images or GIFs, or combined with `--quote-post-url` (restack).

## 2026-10-19

### Added

- LinkedIn first comments: `--linkedin-first-comment "<text>"` on `drafts:create` and `drafts:update` (and the `create-draft` / `update-draft` aliases) sets a comment that Typefully posts on the LinkedIn post right after it publishes. On `drafts:update` the flag works on its own and keeps the post text, `null` or `""` removes the comment, and updates without the flag keep the existing comment. See `references/platforms/linkedin.md`.

## 2026-09-30

### Added

- `--quote-post-url` now quotes Threads, Bluesky, and Mastodon posts and restacks Substack notes and posts, not just X posts. In a multi-platform draft, the quote applies only to the platform the URL belongs to. See `references/quotes.md` for each platform's limits.

### Changed

- `--quote-post-url` now quotes from the first post of a thread, or from the new post with `--append`, instead of from every post.
- `drafts:update --append` now appends to each platform's own posts instead of copying the first platform's posts to every platform, so per-platform edits and quotes survive.

### Fixed

- `drafts:update --append` no longer deletes an existing Threads, Bluesky, Mastodon, or Substack quote, and `--hide-link-preview` no longer deletes an existing Threads or Substack quote.

## 2026-08-27

### Added

- X Article Markdown now supports fenced code blocks with optional language tags. Use a fence longer than any backtick run inside the code so content round-trips literally.

## 2026-08-05

### Added

- Planned drafts: `--plan <iso|next-free-slot>` on `drafts:create` and `drafts:update` puts a draft on the queue/calendar at a date **without arming auto-publish** (mutually exclusive with `--schedule`). New `drafts:plan <draft_id> --time <...>` command mirrors `drafts:schedule`. Confirm a plan into a real schedule with `drafts:schedule`, publish it with `drafts:publish`, or clear it with `drafts:update --plan null`. Filter with `drafts:list --status planned`. A planned draft whose date has passed is not overdue and not a failure — replan or confirm it.

## 2026-07-29

### Added

- Substack Notes support: target it with `--platform substack` on `drafts:create` and `drafts:update`, combine it with other platforms in one draft, and filter comments with `--platform substack`. When connected, it is also included in `--all` and in platform auto-selection.
- Substack Notes take a single post per draft: the CLI now rejects thread content (`---` separators or `--append`) targeting `substack` with a clear error before calling the API.
- Link-preview cards now also publish on Substack Notes: API-created notes containing a URL get a rich link card, matching editor behavior (the card is skipped when the note has images). `--hide-link-preview` now supports `substack` alongside LinkedIn and Threads.

## 2026-07-27

### Added

- Link-preview cards are now documented for LinkedIn, Threads, and Bluesky: when a post contains a URL, Typefully automatically fetches Open Graph metadata and publishes a rich preview card — no flag needed.
- New `--hide-link-preview` flag (also `--hide_link_preview`) on `drafts:create` and `drafts:update` publishes the URL as plain text with no card. Supported on LinkedIn and Threads only, matching the Typefully editor; the flag errors when neither platform is targeted. On `drafts:update` it works without `--text` to hide the card on an existing draft.

## 2026-07-09

### Changed

- Skill frontmatter and top-level instructions now explicitly trigger on Typefully draft URLs such as `https://typefully.com/?a=<social_set_id>&d=<draft_id>`.
- Draft URL guidance now maps `a` to `social_set_id`, `d` to `draft_id`, and shows the `drafts:get` command with the default-social-set fallback.

### Fixed

- `--help` (and `-h`) now shows usage on any command, e.g. `drafts:create --help`. Previously subcommands rejected it with `--help requires a value`.
- `drafts:update` no longer crashes with `Cannot read properties of null (reading 'enabled')` when the draft response contains null platform entries (e.g. `x_article` on regular drafts). This affected every update that didn't pass `--platform`, plus all `--append` updates.
- `drafts:update --append` and X-only metadata updates (`--quote-post-url`, `--paid-partnership`, `--made-with-ai` without `--text`) now strip response-only and platform-specific fields from fetched posts before re-sending them. The API's tightened request schemas reject platform-specific fields on the wrong platform with HTTP 422, so re-sending X post fields to LinkedIn/Threads/etc. previously failed.
- Updates without `--platform` no longer try to write regular posts to a draft's `x_article` platform.

## 2026-07-08

### Fixed

- Invalid or expired API keys now return a clear authentication failure with setup guidance instead of a generic `HTTP 401`, including during setup and default social set configuration.
- Skill instructions now tell agents to stop on missing or broken API keys instead of falling back to browser, web UI, or localhost draft access.
- X Article guidance now warns agents not to flag Typefully-normalized bold/link Markdown as broken when the rendered article is correct.

## 2026-07-07

### Added

- `--api-base-url <url>` global CLI option to override the API base URL for one command; `/v2` is appended when omitted.
- X Article draft support via `drafts:create` and `drafts:update` with `--platform x_article`.
- `--content-markdown <markdown>` for X Article content.
- `--cover-media-id <media_id|null>` for X Article cover images; pass the literal `null` on update to remove an existing cover.
- `X_ARTICLES.md` guide with detailed X Article payload examples, supported markdown blocks, embeds, covers, and comment workflows.
- `comments:create --platform x_article --selected-text "..." --text "..."` for comments anchored on visible X Article text without `--post-index`.

### Changed

- `--all` remains limited to connected post platforms and does not include standalone X Articles.

## 2026-05-05

### Added

- Per-draft comment-thread CRUD:
  - `comments:list <draft_id>` — list threads with `--platform`, `--status` (`unresolved` / `resolved` / `all`), `--limit`, `--offset` filters.
  - `comments:create <draft_id> --post-index <n> --selected-text "..." --text "..."` — create a thread anchored on a span. Optional `--platform`, `--occurrence`.
  - `comments:reply <draft_id> <thread_id> --text "..."` — append a comment to an existing thread.
  - `comments:resolve <draft_id> <thread_id>` — resolve a thread (also strips its markers from the post text).
  - `comments:update <draft_id> <thread_id> <comment_id> --text "..."` — edit a comment's text (comment-author only).
  - `comments:delete <draft_id> <thread_id> [comment_id]` — delete the whole thread, or a single comment within it.
- `--exclude-comment-markers` (alias: `--exclude_comment_markers`) on `drafts:get` and `drafts:update` to render `posts[*].text` without inline `<typ:comment-thread>` markers (read-only / display use; round-trip back to `drafts:update` will lose comment anchors).
- `--force-overwrite-comments` (alias: `--force_overwrite_comments`) on `drafts:update` to accept submitted text whose markers don't cover every stored comment thread; missing threads are resolved server-side and their anchors stripped.
- SKILL docs cover the comment-thread workflow, marker round-trip rules, and when to use the new flags.

## 2026-04-24

### Added

- `--paid-partnership` / `--paid_partnership` and `--made-with-ai` / `--made_with_ai` for X draft create/update disclosure flags.
- Typefully skill docs now explain how to check `publishing_quota` with `social-sets:get`.

## 2026-02-26

### Added

- `--quote-post-url <url>` (alias: `--quote-url`) for:
  - `drafts:create`
  - `drafts:update`
- X quote-post payload support in draft create/update (`platforms.x.posts[].quote_post_url`).
- CLI help/usage examples for creating and updating quote posts on X.
- LinkedIn mention resolver command:
  - `linkedin:organizations:resolve [social_set_id] --organization-url <linkedin_company_or_school_url>`
  - Also accepts `--organization_url` and `--url` aliases.
  - Returns mention metadata including `mention_text` (for example `@[Typefully](urn:li:organization:86779668)`).
- LinkedIn mention workflow documentation in `SKILL.md`, including mention syntax and resolver-to-draft examples.

### Changed

- Quote URLs are now pre-validated as X-only in the CLI:
  - clear client-side error when quote flags are used without targeting X.
  - unchanged behavior for non-quote draft create/update flows.
- API `400 VALIDATION_ERROR` responses are surfaced as explicit validation messages in CLI output.

## 2026-02-19

### Added

- Queue commands:
  - `queue:get [social_set_id] --start-date <YYYY-MM-DD> --end-date <YYYY-MM-DD>`
  - `queue:schedule:get [social_set_id]`
  - `queue:schedule:put [social_set_id] --rules '<json-array>'`
- `queue:get` accepts both kebab-case and snake_case date flags (`--start-date/--end-date` and `--start_date/--end_date`).
- LinkedIn mention resolver command:
  - `linkedin:organizations:resolve [social_set_id] --organization-url <linkedin_company_or_school_url>`
  - Also accepts `--organization_url` and `--url` aliases.
  - Returns mention metadata including `mention_text` (for example `@[Typefully](urn:li:organization:86779668)`).
- LinkedIn mention workflow documentation in `SKILL.md`, including mention syntax and resolver-to-draft examples.

### Fixed

- Queue command validation now returns clear CLI errors for missing required date flags and invalid `--rules` JSON input.
- Clarified queue docs in `SKILL.md` to explain that queue data is scoped per social set and includes that social set's scheduled drafts/posts.

## 2026-02-10

### Added

- `create-draft` and `update-draft` alias commands to create/update drafts with simpler arguments.
- `--tags` support for `drafts:update` (tag-only updates keep existing draft content unchanged).
- `--social-set-id` / `--social_set_id` flag support as an alternative to positional `social_set_id` for commands that take a social set.

### Fixed

- `update-draft` no longer overwrites draft content when you run it with only flags (for example, adding tags).
- Clear CLI errors when a value-taking flag is provided without a value (instead of crashing).
- Thread splitting on `---` now works with both LF and CRLF line endings.
