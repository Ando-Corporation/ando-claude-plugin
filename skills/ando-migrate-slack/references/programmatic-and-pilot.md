# Programmatic Slack migration and pilot execution

## Native programmatic workflow when advertised

If the current catalog exposes `manage_slack_migration`, use its advertised
schema. The equivalent documented endpoint is `POST /v1/slack/migration`.
This capability requires a human API key with `slack_migration:read`, plus
`slack_migration:write` for consent initiation, plans, apply and retry. It is
workspace-gated; ordinary MCP OAuth or an agent credential does not imply these
grants. Server rollout must precede relying on this guidance.

1. Call `action: "connection"` and verify the workspace and Slack team. If
   disconnected, use `begin_connection`, return the actual authorization URL,
   and resume `get_connection_attempt` with its reference. Check the actual
   resulting workspace; a team claim can route consent elsewhere.
2. Use `list_channels` and follow `next_cursor`. A changed-directory error means
   restart pagination; `truncated: true` means the provider directory is partial
   even after the last page. Installer membership/activity is explicitly labeled.
3. Submit `plan` with `expected_slack_team_id` and up to 50 explicit selections:
   source Slack ID, an existing destination ID or a new name, `live_sync`, and
   `backfill_history`. Show the returned pairs and blockers. Planning does not
   start the onboarding preview or write channels, links, or history.
4. Apply only the authorized, unblocked plan using its ID/version and a stable
   idempotency key. Plans expire after 24 hours. Destination/name or grant drift
   requires a fresh plan. Never silently substitute another destination.
5. Poll `get_operation` by operation ID. Report setup, live sync, and history
   independently. Use `retry` only for explicitly retryable failed item IDs,
   retaining successful results. Do not retry by creating another migration.

The initial programmatic pilot maps internal public channels. Private and Slack
Connect channels can appear in discovery but carry audience-review blockers.
Mapping-only creates paused links; history requires live sync. The pilot requires
the Slack installer to already belong to a channel before enabling live sync;
`slack_installer_not_in_channel` is a blocker, not a successful sync. Existing mappings
cannot be retargeted through this capability. Keep unsupported selections visible
and explain their blocker instead of falling back to broader writes.

## Show channels and prepare the pilot

Use the authorized channel-list operation and follow its pagination. Show channel
name, stable ID, public/private/Slack Connect status, existing Ando mapping, and
sync eligibility where returned. Mark unknown eligibility explicitly. Do not
substitute Ando's chat list for Slack's available channel directory.
For a bounded search, state that scope instead of claiming a complete inventory.

Recommend a small public channel from the returned options and let the user
select it unless they already chose. Read the target channel's visibility and
membership before mapping private or Slack Connect content. Resolve identity
matches using supported identity evidence, not display names. Prepare the
source/target IDs, date coverage, file handling, unsupported content, and exact
write scope before execution. Do not enable every channel from a general request
to move a Slack workspace.

Native sync's documented coverage includes accessible public/private and Slack
Connect channels, excludes selectable DMs, and offers up to 180 days of backfill
on Pro and Business. Free and the 7-day trial import up to 90 days per channel,
and Free keeps nothing in sync afterwards (`native_backfill_max_days` in the
migration connection read gives the workspace's number). Verify current limits, private consent scopes, and the viewing member's own Slack
access before promising coverage. For older history or DMs, separately assess an
authorized export or source API and a supported history importer. History-import
endpoints alone do not establish a Slack adapter or an ongoing bridge.

## Execute and read back through the supported route

Use the discovered MCP operation or documented API for the approved pilot.
Reuse existing mappings, import IDs, source IDs, and supported idempotency keys.
If the service requires human consent or review, prepare the bounded request
first and return its actual approval URL. Continue from its status after approval;
do not restart discovery or ask for the same authorization again.

Read progress and per-channel outcomes through supported operations. Distinguish
accepted/queued, running, completed, skipped, and failed work. Resume from the
existing checkpoint and reconcile uncertain writes before retrying. If the API
has no progress operation, say so; do not invent a status endpoint or treat a
successful request as proof of complete history.

Compare source coverage with imported, skipped, and failed records. Read back
representative messages, authors, timestamps, roots/replies, source links,
reactions, and file accessibility where supported. Verify ongoing delivery
separately from historical coverage using an observed event or an explicitly
authorized test message. Outbound posting requires separate capability and sender
connection checks; inbound sync does not prove two-way fidelity.
