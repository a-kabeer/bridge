# Bridge — Gemini Web Neon File-Only v1.0.0

This branch contains the source changes validated in the Windows workspace for Bridge 1.2.1.

## Source files
- `bridge.js`: launcher support for `--gemini-file-only` and locked Review approval mode.
- `secure-folder-mcp/server.js`: file-only profile, shell disabled, sensitive-file bypass disabled, allowlist enforced at the central `handleToolCall` boundary, and project switching disabled.
- `cloudflared.test.js`: Windows PATH executable test compares the resolved file's fixture contents, avoiding false failures caused by equivalent long-path and 8.3 path spellings.

## Reported local test results
- Patch-kit tests: 4 passed.
- Patch self-test: 21 assertions passed.
- Host binding: 4 passed.
- Context: 7 passed.
- Activity: 6 passed.
- Attach input: 5 passed.
- Command policy: 3 passed.
- Cloudflared: 18 passed, 3 skipped, 0 failed.
- Tunnel manager: 15 passed.
- `npm test`: manual protocol/security harness completed successfully in normal (non-file-only) mode. Its output included a non-fatal server-version assertion message; its 29-tool listing is not evidence of the file-only allowlist.

## Manual Gemini Web Neon checks reported
- Gemini was confined to the selected disposable workspace.
- An outside-root read was blocked.
- A Review-approved file write succeeded.
- A Review-denied write was not created.
- Review remains locked in Gemini file-only mode.

## Verification boundary
The direct HTTP runtime behavior of `/call` and `/api/set-directory` in Gemini file-only mode was not separately exercised in the reported session. The central allowlist and explicit 403 project-switching guard were confirmed by source inspection. Do not treat the ordinary-mode `npm test` as a file-only-mode test.

## Use
Apply this branch's changes to the matching Bridge 1.2.1 source revision. Start the patched local Bridge instance with Gemini file-only mode; do not substitute the unpatched npm `npx` launcher. Keep the dashboard available for Review approvals. Never publish the tokenized MCP URL.
