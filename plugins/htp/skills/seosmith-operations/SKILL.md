---
name: seosmith-operations
description: Use when the user wants to explicitly start, check, cancel, retrieve or export a bounded SEOsmith technical SEO audit, request or check a scan of a website saved in HTP, run a standalone local audit without an HTP account, or asks which SEOsmith modes (local, private worker, HTP scans) are available.
---

# Operate SEOsmith explicitly

This skill is host-specific and is not part of the shared pinned skill set. It drives
the SEOsmith **local operations adapter** (adapter_version 1) through the plugin helper
`${CLAUDE_PLUGIN_ROOT}/bin/seosmith-ops.mjs`, and requests HTP's own scans through two HTP tools (section 6). Never build SEOsmith shell commands yourself,
never run `seosmith crawl` or `serve` as a substitute, and never invent a public worker
endpoint. Reading saved HTP audits (`website_audit_history`, `website_audit_detail`) is a
separate read-only workflow and never starts a crawl.

## 1. Discover the mode before promising anything

Run `node "${CLAUDE_PLUGIN_ROOT}/bin/seosmith-ops.mjs" modes`. It reports three modes:

- **Local execution** — needs an operator-installed SEOsmith binary at an absolute path in
  `SEOSMITH_BIN`. No HTP account, no network access to HTP. Available only if `local.available`
  is true. If false and the request needs local mode, tell the user the `reason` (missing binary,
  unsupported adapter version, timeout) and stop; do not guess a path or search the working
  directory. A request to scan a website saved in HTP does not need the binary: go to section 6.
- **Configured private worker** — operator-only HTTP access on a protected network. The helper
  only reports whether `SEOSMITH_WORKER_URL` is set. This package does not drive it, and you must
  not ask for or handle its bearer token.
- **HTP scans** — HTP scans a website saved in the signed-in account on its own scanner. Needs the
  `request_website_scan` and `get_website_scan` tools; see section 6. The helper cannot see HTP.
  Sections 2 to 5 are for local mode only.

Capability flags are authoritative. `advanced.evidence_v2`, `authorized_staging` and
`ci_baseline` are false in adapter version 1: do not offer evidence v2, staging profiles or
baseline-aware CI, and do not pass flags the adapter does not advertise.

## 2. Start one explicit, bounded audit (local mode)

Confirm with the user: the exact seed URL (no credentials, query, fragment or custom port; scope is
the exact host), pages, resources, duration (10–7200 s), delay (1000–60000 ms) and whether to check
external links. Every bound is required; there are no defaults. Then:

1. `node "${CLAUDE_PLUGIN_ROOT}/bin/seosmith-ops.mjs" prepare --root <absolute private dir> --url … --pages N --resources N --duration S --delay-ms MS`
   creates a 0700 audit directory, a 0600 request and a fresh request ID and database.
2. `node "${CLAUDE_PLUGIN_ROOT}/bin/seosmith-ops.mjs" start --database <database> --request <request>` is synchronous. Run it with the
   Bash tool's background option, because a crawl can last up to its duration bound.
3. Poll `node "${CLAUDE_PLUGIN_ROOT}/bin/seosmith-ops.mjs" status --database <database> --id <id>` from a separate invocation at a bounded interval.

A new intended audit needs a fresh `prepare`. Retry only the exact same request file after an
uncertain start (for example a helper timeout); it returns existing status and never re-crawls.
Never retry with a new ID automatically.

## 3. Interpret status honestly

- `execution_state: unknown` means a queued/running record has no live worker (for example a killed
  process). Report it as interrupted or unknown, not as complete or running.
- `partial`, `failed`, `cancelled`, a missing report or zero findings are **not** a clean audit.
- `delivery_state: disabled` is independent of crawl completion. Local audits are not sent to HTP.
- Error `kind: timeout` has an uncertain outcome. Query `status` before saying anything else.

## 4. Cancel, retrieve and export

- Cancel only when asked: `node "${CLAUDE_PLUGIN_ROOT}/bin/seosmith-ops.mjs" cancel --database <database> --id <id>`.
  An accepted cancellation is not termination. A cancel response with `cancellation_terminal: true` confirms
  termination. Otherwise poll status at a bounded interval and report stopped only if `state` is `cancelled`,
  `execution_state` is `terminal`, and `worker_active` is exactly `false`. Null, missing or unknown values
  do not confirm termination; stop polling after a bounded period and report the outcome as unconfirmed.
- `node "${CLAUDE_PLUGIN_ROOT}/bin/seosmith-ops.mjs" report --database <database> --id <id>` returns the retained report as parsed JSON
  plus its exact byte length. Keep `schema_version`, `outcome`, `stop_reason`, `coverage_complete` and partial coverage
  visible. The parsed object is not a byte-for-byte copy; use `export` when exact retained bytes matter. Unavailable or
  oversized reports (16 MiB limit) are failures, not empty audits.
- `node "${CLAUDE_PLUGIN_ROOT}/bin/seosmith-ops.mjs" export --database <database> --id <id> --output <new absolute file>` writes to a path that must not exist and returns a byte
  count and SHA-256. An export without that receipt is not verified.

## 5. Failure handling

Helper output is JSON with `ok`. On `ok: false`, relay `error.kind` and `message` plainly:
`missing_binary`, `unsupported_adapter`, `unsupported_command` (do not substitute another command),
`invalid_request` (fix the bounds), `operation_failed` with `reason` (for example `run_not_found`,
`report_unavailable`, `database_scope_conflict_use_fresh_database`), `timeout`, `bad_output`.
If the machine is offline the local mode still works; HTP mode will report needing sign-in or being
disconnected, which must not be presented as an empty result.

Never place credentials in URLs, request files, arguments or chat. Retained reports can contain customer
evidence; filesystem permissions are the local authorization boundary.

## 6. Scans by HTP

Discover `request_website_scan` and `get_website_scan` in the session; if absent, say the mode is
unavailable and do not substitute another tool. Both take only `website_id` (resolve it with
`list_websites`). A website ID you are given is never authorization; HTP decides ownership, and a
website the account does not own is an error with status 404. There are no bounds to choose and no
cancel tool.

HTP also scans every saved website again 48 hours after its last scan (6 hours after a failed one),
so request a scan only when the user asks for one.

1. Read `get_website_scan` first. If the user asked only for the status, report `active` and `last` and
   stop here, also when `active` is null: a question about the status is never a request for a scan.
   If `active` is not null, a scan is already under way: report it and do not request another.
2. If the user asked for a scan, call `request_website_scan`. `outcome` `created` is a new scan and
   `active` is the one already under way; `scan.active` holds its `id`. `too_soon` (status 429) means the
   website was scanned less than an hour ago: tell the user `available_at` and do not retry before it.
3. Check with `get_website_scan`. One scan runs at a time across all websites, and each can run for
   up to an hour: report the state and `ahead` (scans in front of it) rather than polling in a loop.

`active.state` is `waiting`, `scanning` or `paused`. **While `active` is not null, `paused` and
`scanner_offline: true` mean that scan continues by itself when the scanner is back and must not be
requested again.** Neither is a failure. When `active` is null, there is no scan to continue:
`scanner_offline: true` then says only that no scanner is at work.

`last` is the latest ended scan: `state` `done` or `failed`, with a fixed `error` word when failed.
It can be older than the scan just requested. While `active` is set, never present `last` as the result
of the new request. When `active` is null again, compare: `last` is the requested scan only if
`last.id` is the `id` from the request. If you no longer have that `id`, a `last.finished_at` before the
time of the request means an earlier scan. Always give the time of the scan you report.

When `last.report_saved` is true, read the report with `website_audit_detail`, using `last.id` as the
`delivery_id`. If that returns `EXPORT_REQUIRED`, follow the
[complete audit export workflow](../website-management/SKILL.md#complete-audit-export-contract-120-activation-gated).
If export is unavailable, say that the full report could not be read; that is a coverage limitation,
not a clean audit. A failed scan can have a saved report (for example `site_unreachable`); it is not a
clean audit, and a `done` report can still have partial coverage. `site_unreachable` means that
the report's outcome is `failed` (for example, `robots.txt` was unavailable), or that no page answered
with a 2xx status, which includes a website that only redirects.
