# Changelog

All notable changes to the SecureMessage Mail MCP Server are documented here.

## [Unreleased]

## [1.4.1] - 2026-12-02

### Changed
- Re-vendored `EnchiladaCurl` and `EnchiladaHTTP` from Extras master (Extras#63): `curl_close()` calls dropped. The function is deprecated in PHP 8.5 and has had no effect since PHP 8.0; handles are freed when the last reference goes. Removes the per-request deprecation notices on stderr under PHP 8.5.

### Fixed
- SMTP session poisoning and empty-recipient sends (#38).

## [1.4.0] - 2026-10-22

### Changed
- Re-vendored the Enchilada libraries onto the merged Extras HTTP split (master 48fc849): new `EnchiladaCurl` abstract base, with `EnchiladaMultiHTTP` and the new `EnchiladaWorkerHTTP` (worker-pool executor) built on it; `EnchiladaHTTP`, `EnchiladaMCP` (adds elicitation, completion and prompt classes), `EnchiladaOAuth`, Tortilla (adds `OAuthCallbackHelper`) and Comal refreshed from canonical upstream sources

### Added
- Vendored the curl behaviour suite and door lint under `tests/enchilada-curl/` (from engineering-docs `enchilada-extras/curl-behaviour-suite/`); CI runs it against `libraries/` on FreeBSD and Windows

### Fixed
- OAuth flows are now single-flight per instance: repeated `mail_connect` calls while authorization is pending resume the existing flow (same callback listener, same consent URL) instead of minting a new localhost listener + browser tab every call. Previously each attempt opened an independent flow on a fresh random port; stale tabs then redirected to orphaned or dead callbacks and the user saw hang/timeout pages at localhost:<port> - the exact failure surface reported from remote SSH + IDE usage. Pending flows expire after 15 minutes; a provider error response now closes the flow cleanly instead of leaving the listener zombie. The callback listeners are registered through `OAuthCallbackServer::setWatchHooks()` over transport streams instead of a polling timer, which also reads fragmented requests (SSH tunnels) as they arrive
- IMAP auto-reconnect no longer re-authenticates with the stale in-memory access token from the last `mail_connect`. A dropped session now pulls a fresh token through `OAuthManager` (silent refresh) via the new `InstanceManager::setImapTokenRefresher()` hook; when no fresh token can be produced, the error tells the caller to run `mail_connect` instead of surfacing a misleading AUTHENTICATIONFAILED
- `mail_connect`'s `force_reauth` no longer deletes cached tokens up front. The silent cache/refresh path is always tried first; tokens are cleared only when refresh genuinely fails (revoked grant), and `OAuthManager::clearTokens()` now preserves the token file as `<file>.bak` and reports the backup path in the result

## [1.3.4] - 2026-09-27

### Changed
- Every tool definition is now self-contained: tools that need a session say `Requires mail_connect`, and UID parameters state that they refer to the selected mailbox (INBOX unless changed with `mail_open_mailbox`); previously this lived only in the server instructions
- Tool and parameter descriptions tightened to cut the up-front `tools/list` token cost; descriptions that only restated a parameter name are gone. `mail_search`'s `mailbox` description now states the real default (all mailboxes, not INBOX)

## [1.3.3] - 2026-09-13

### Fixed
- Re-vendored `EnchiladaMultiHTTP`: a response body that fails JSON decoding (e.g. a proxy error page) now completes the request with an error instead of leaving the await loop spinning forever
- Re-vendored Tortilla `StdioTransport`: in-flight requests are answered before stdin EOF is honoured, and a regular-file stdin degrades to blocking mode (`server < request.json` no longer hangs)

## [1.3.2] - 2026-09-13

### Fixed
- stdio stalls with hosts that close or never drain their pipes (Zed on Windows): re-vendored Tortilla `StdioTransport` bounds no-EOF read retries, and diagnostics go through `EnchiladaMCP\Logger` (silent by default; `MAIL_MCP_LOG` / `MAIL_MCP_LOG_STDERR` opt-in). Adds `--log`/`--log-level`/`--io-mode` flags

### Changed
- Re-vendored `OAuthCallbackServer` from Enchilada/Extras master (#49): `handleConnection()` is now fully non-blocking (0-timeout accept loop, per-connection buffered reads, 30s idle reap, 64KB request cap). The authorization-callback listener registered on the transport's event loop can no longer stall the MCP channel when an SSH-forwarded request trickles in
- IMAP socket I/O is now event-driven (`SocketImapClient`): the socket is permanently non-blocking after connect, all reads run through a buffered pump, and writes complete via a writability wait (large APPEND literals included). `setTransport($loop, $progress)` (wired from `bin/mail-mcp` via `InstanceManager::setImapTransport()`) picks the wait regime per call: with the reactor loop and dispatch fibers, network waits park the fiber so pings keep being answered mid-call; otherwise a bounded 100 ms poll emits progress notifications each slice (the only in-call liveness a modern MCP host gets). STARTTLS handshake and async TCP connect ride the same wait machinery. Residual inherent blocks: DNS resolution and the implicit-TLS handshake (bounded by the connect timeout)
- New functional I/O test (`SocketImapClientIoTest`) pins the non-blocking engine against an in-process fake IMAP server: split lines, slow responses with progress emission, literals, and peer-drop EOF; CI installs `php84-pcntl` for it

## [1.3.1] - 2026-09-10

### Changed
- OAuth token exchange/refresh HTTP moved from the blocking `\EnchiladaHTTP` to the loop-aware pipeline (`Enchilada\Tortilla\Oauth3LOClient` over `HttpClient` over `EnchiladaMultiHTTP`), enabled by the Extras OAuth/ split (`Oauth3LO` pure protocol core). Loop/progress wiring: `bin/mail-mcp` → `ConnectionTools::setHttpTransport()` → `OAuthManager::setHttpTransport()`. Token semantics and file format unchanged (the legacy `EnchiladaOauth3LOClient` remains vendored as a backwards-compatible wrapper)
- Vendored HTTP library layout moved from `libraries/HTTP/` to eponymous directories (`libraries/EnchiladaHTTP/`, `libraries/EnchiladaMultiHTTP/`), which the framework autoloader resolves natively for legacy global classes — the guarded `require_once` in `Mail\OAuthManager` is gone

## [1.3.0] - 2026-09-09

### Changed
- Enchilada transport split: `EnchiladaMCP` re-vendored as the slim protocol core; stdio transport now comes from the new `Enchilada\Tortilla` library with the event loop opt-in wired in the composition root (`bin/mail-mcp`). Comal is vendored, so the transport runs in reactor mode where pollable — the OAuth callback listener continues to be serviced continuously during the interactive authorization flow
- HTTP libraries moved to `libraries/HTTP/` and `EnchiladaMultiHTTP` added (MultiHTTP `setVerifySsl`/`setTimeout` parity and `getResult()` diagnostics included)

## [1.2.0] - 2026-09-04

### Added
- `attachments` parameter on `mail_reply` — attach files to replies, consistent with `mail_send` and `mail_create_draft` (#19)
- Missing-attachment heuristic (#19): if the body contains an attachment phrase ("see attached", "please find attached", etc.) but no files are attached, `mail_send` refuses to send unless `force: true` is passed; `mail_create_draft` and `mail_reply` include a `warning` field in the response without blocking
- `force` parameter on `mail_send` — override the missing-attachment block (#19)
- `mail_update_draft` — modify an existing draft (recipients, subject, body, attachments) without losing threading headers or quoted history. Replaces the draft in place via APPEND + delete since IMAP does not support editing messages (#22)

### Changed
- Re-vendored Enchilada MCP library from Extras master: MCP protocol version negotiation (echoes a supported client version; now supports 2025-06-18), unknown-tool calls now return tool-level error results with closest-name suggestions instead of protocol errors, `outputSchema`/`renamedFrom` tool metadata, structured content results, and `ToolWarningInterface` for uncertain outcomes
- Re-vendored `EnchiladaHTTP`: multipart form format support and `getLastCurlErrno()`/`getLastCurlError()` accessors
- **Breaking:** `mail_reply` defaults changed to reply-to-all and draft-first — `reply_all` now defaults to `true` (was `false`) and `draft` now defaults to `true` (was `false`). Replies are no longer sent immediately unless `draft: false` is passed explicitly (#20)
- File attachment handling in `mail_send` and `mail_create_draft` refactored into the shared `Mail\AttachmentHelper` class

## [1.1.6] - 2026-08-02

### Fixed
- `mail_search` multi-mailbox path now slices UIDs to `limit` per mailbox before fetching headers, matching the single-mailbox path (#18)
- `mail_search` multi-mailbox loop now fails fast on connection-level errors (connection lost, timeout) instead of stalling through all remaining mailboxes (#17)
- Stale IMAP connections detected via NOOP probe after 60 seconds of inactivity, triggering auto-reconnect instead of silently using a dead socket (#17)

## [1.1.5] - 2026-08-01

### Added
- `from` key in instance configuration — explicit RFC 5322 From address (with optional display name) separate from the SMTP/IMAP auth username (#16)

### Fixed
- `mail_send`, `mail_reply`, `mail_create_draft` no longer emit an invalid `From:` header when the login username is not an email address (#16)
- `MessageBuilder::setFrom()` now validates that the value contains an addr-spec (has `@`), failing loudly at build time instead of silently producing an RFC 5322-invalid message (#16)

## [1.1.4] - 2026-07-30

### Added
- `mail_get_headers` — returns the raw RFC 5322 header block exactly as transmitted, with folding, field case, and repeated fields all intact. Optionally filters to named fields, returning every instance of each in order.

### Fixed
- `mail_create_draft` with `in_reply_to` now includes the quoted original message body (#14)
- `mail_reply` / `mail_create_draft` no longer corrupt addresses when display names contain commas (e.g. `"Last, First" <user@example.com>`) (#12, #13)
- IMAP reconnect after transient auth error no longer fails due to stale connection state (#15)

## [1.1.1] - 2026-06-30

### Added
- MCP tool annotations (`readOnlyHint`) on read-only tools: `mail_get_attachments`, `mail_connection_status`, `mail_list_instances`, `mail_list_mailboxes`, `mail_open_mailbox`, `mail_get_messages`, `mail_search`, `mail_get_thread`. Vendored from updated EnchiladaMCP library. Lets MCP clients distinguish safe reads from mailbox-mutating calls.

## [1.1.0] - 2026-05-29

### Added
- `draft` parameter on `mail_reply` — save reply as draft instead of sending immediately (#9)
- `cc` and `bcc` parameters on `mail_reply` — override or add CC/BCC recipients independently of `reply_all` (#11)
- Excluded CC warning in `mail_reply` response when `reply_all` is false and original message had CC recipients (#10)

### Changed
- Repository moved from `pacyworld/mail-mcp` to `securemessage/mail-mcp` on pacyworld.dev
- All documentation URLs updated to new repository location

## [1.0.1] - 2026-05-10

### Fixed
- Added `ctype` to PHP extension requirements in README, SETUP, and AGENT_SKILL (#6)
- Fixed PHAR download URLs in documentation (Forgejo `/releases/latest/download/` returns 404)

### Changed
- Rebranded to SecureMessage Mail MCP (APPLICATION_NAME, X-Mailer header, all docs and docblocks)
- APPLICATION_WEBSITE now points to https://www.securemessage.cc/mail-mcp

## [1.0.0] - 2026-05-09

### Added
- OAuth browser auto-open for VS Code / Windsurf Remote SSH (via `$BROWSER` env, `code --open-url`, `windsurf --open-url`)
- Comprehensive OAuth setup guide (`docs/OAUTH.md`) covering Gmail, Google Workspace, Microsoft 365, and Hotmail
- PKCE support for public OAuth clients (no client_secret required)
- Token persistence at `~/.config/mail-mcp/tokens/{instance}.json` with automatic refresh

### Fixed
- OAuth callback URL uses `localhost` instead of `127.0.0.1` (Microsoft requires exact match)
- Removed `/callback` path from redirect URI (Microsoft strict URI matching for public clients)
- `client_secret` now omitted from token exchange when empty (Microsoft public clients reject it)
- StdioTransport event loop: properly removes streams when callback returns `false` (prevented crash)
- StdioTransport event loop: wraps stream callbacks in try/catch for `\Throwable` (prevented crash)
- OAuth callback error handler catches `\Throwable` (not just `\Exception`)

### Changed
- OAuth token exchange and refresh are now compatible with both confidential and public OAuth clients
- Validated against: Gmail (personal), Google Workspace, Microsoft 365 (corporate)
- Documented limitation: Personal Hotmail/Outlook.com accounts require App Passwords (Microsoft platform restriction)

## [0.3.1] - 2026-05-08

### Fixed
- Attachment fetching for multipart messages (#5)
- Added `iconv` to required extensions list (#4)

## [0.3.0] - 2026-05-07

### Added
- Draft creation tool (`mail_create_draft`) — save drafts for review before sending
- Move messages between folders (`mail_move_message`)
- Thread retrieval (`mail_get_thread`) — fetch full conversation threads
- Flag management (`mail_set_flags`) — add/remove IMAP flags and keywords
- Create mailbox tool (`mail_create_mailbox`)
- Multi-mailbox search across all folders
- CC/BCC field support in search filters
- Keyword/label search support

### Changed
- Tool count increased from 16 to 22
- Search tool expanded with 12+ filter parameters

## [0.2.1] - 2026-05-06

### Fixed
- Simplified PHAR builder — stub requires entry point directly
- Absolute config paths resolve correctly from any working directory
- Removed unnecessary `chdir()` from entry point

## [0.2.0] - 2026-05-05

### Changed
- Vendored PHAR-compatible bootstrap from Enchilada Framework
- Simplified PHAR stub to use standard framework autoloader
- Version bump for PHAR deployment improvements

### Fixed
- APPLICATION_CONFDIR default uses absolute path (not CWD-relative)

## [0.1.2] - 2026-05-04

### Fixed
- Release workflow YAML syntax error preventing automated builds

## [0.1.1] - 2026-05-04

### Fixed
- PHAR autoloader: replaced framework autoloader with phar-aware path resolution
- Vendored updated autoloader with `APPLICATION_ROOT` support

## [0.1.0] - 2026-05-03

### Added
- Initial release
- Pure PHP socket IMAP client (IMAP4rev1, STARTTLS, LOGIN, XOAUTH2)
- Pure PHP socket SMTP client (EHLO, STARTTLS, AUTH LOGIN/PLAIN, XOAUTH2)
- 16 MCP tools: connect, disconnect, status, list mailboxes, open mailbox, search, get message(s), mark read/unread, delete, send, reply, get/save attachments, list/switch instances
- Multi-instance configuration via `instances.json`
- `verify_ssl` option per instance
- PHAR builder (`bin/build-phar.php`)
- PHPUnit test suite
- Forgejo CI/CD workflows (ci.yml + release.yml)
- Plaintext connection mode (`starttls` config option)
