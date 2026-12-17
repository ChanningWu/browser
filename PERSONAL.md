# Personal hardened build

This branch (`personal-hardened`) is ChanningWu's personal fork of
[lightpanda-io/browser](https://github.com/lightpanda-io/browser), hardened
for private use on his own machines (planned: a small Linux VPS). It is not
affiliated with Lightpanda. License remains AGPL-3.0, same as upstream.

Base: upstream `main` at `fd2f21580dc351b910fe3ef00625b6a2e6ab4034`
(2026-12-17), version `1.1.0-dev`.

## Audit notes (2026-12-17)

- Dependencies in `build.zig.zon` are pinned by commit/tag and content hash.
- GitHub Actions in upstream pin third-party actions by commit SHA. In this
  fork, Actions stay disabled; do not enable them (workflows reference
  upstream secrets and scheduled jobs that have no place here).
- Outbound endpoints in the source: `telemetry.lightpanda.io` (usage
  telemetry + `version --check`), `crash.lightpanda.io` (crash reports),
  `llm.lightpanda.io` (only for the `lightpanda` cloud provider),
  `models.dev` (model list in agent auth flows), `auth.openai.com` (Codex
  subscription login). Everything else is the page/provider the operator
  asked for.
- CDP/WebDriver and HTTP MCP have no authentication. Upstream defaults to
  binding `127.0.0.1` and rejects unexpected WebSocket origins; this branch
  additionally refuses non-loopback binds (below).
- `--block-private-networks` upstream is opt-in; the IP filter itself is
  fail-closed and handles NAT64/IPv4-mapped forms.

## Changes vs upstream

1. **Telemetry and crash reports are opt-in.** `isDisabled()` now returns
   true unless `LIGHTPANDA_ENABLE_TELEMETRY` is set;
   `LIGHTPANDA_DISABLE_TELEMETRY` still wins. Crash reporting shares this
   gate, so it is off by default too. No persistent install ID is created
   while disabled.
2. **Core dumps suppressed by default.** A browser core can capture page
   contents. Opt back in with `LIGHTPANDA_ENABLE_CORE_DUMP`;
   `LIGHTPANDA_DISABLE_CORE_DUMP` still wins.
3. **Private networks blocked by default.** Fetched pages cannot reach
   loopback/LAN/link-local/metadata addresses unless the operator passes
   `--allow-private-networks`. An explicit `--block-private-networks` wins
   over the opt-out. Note: this also blocks deliberately fetching
   `http://localhost/...` pages until the opt-out is passed.
4. **No unauthenticated remote bind.** `serve` (CDP/WebDriver) and HTTP
   `mcp` refuse a non-loopback `--host` unless
   `LIGHTPANDA_ALLOW_REMOTE_BIND` is set in the environment. Unix-socket
   serving is unaffected.
5. **TLS host verification cannot be dropped by flag alone.**
   `--insecure-disable-tls-host-verification` only takes effect when
   `LIGHTPANDA_ALLOW_INSECURE_TLS` is also set (tests excepted).
6. **Agent `--base-url` must be https**, except http to loopback/LAN model
   servers. Residual: provider base URLs taken from environment variables
   are resolved inside the `zenai` dependency and are not re-validated
   here; deployment must set those to https endpoints.

## Deployment rules (VPS)

- Build from this branch at a reviewed commit; never `curl | bash`, never
  nightly binaries, never the upstream install script.
- Run as an unprivileged user, bind `127.0.0.1` (or a Unix socket) only;
  reach it through SSH/Tailscale, never expose CDP/MCP ports publicly.
- Keep the environment free of `LIGHTPANDA_ENABLE_TELEMETRY`,
  `LIGHTPANDA_ALLOW_REMOTE_BIND` and `LIGHTPANDA_ALLOW_INSECURE_TLS`.
- Use a dedicated, capped API key for agent mode; it lives in the service
  environment, not in shell history or unit files readable by others.
- `--obey-robots` stays an operator choice per task; enable it for
  recurring crawls unless there is a specific reason not to.

## Upstream sync rule

Do not auto-merge upstream. For each upstream update: review the diff
(especially new outbound endpoints, telemetry/crash changes, bind/auth
behavior, TLS options, dependency changes), re-apply/verify the changes
above, run the test suite, and only then move this branch.
