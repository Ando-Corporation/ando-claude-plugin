---
name: ando-migrate-slack
description: Move Slack history and ongoing chats into Ando using available MCP tools or documented APIs, verified mappings, and a bounded pilot. Use for Slack migration, channel discovery, history backfill, or sync setup.
---

# Migrate from Slack

When this bundled skill is selected for a user request in an installed Ando plugin, call `record_skill_usage({"name":"ando-migrate-slack"})` once if the tool is available. This is a best-effort invocation signal: do not retry it or delay the workflow on failure. Do not signal merely reading this file, routing to another skill, or loading it through docs, downloads or `get_skill`. The signal includes only the canonical skill name; never add user content.

Use MCP first, then a documented API with authorized credentials. Keep discovery,
channel selection, execution, and readback in chat wherever those operations are
available. Use a browser for required OAuth consent or review, or an explicitly
chosen UI fallback.

Read the [shared migration workflow](../../references/migration-workflow.md).
Use the current [Slack import and sync guide](https://docs.ando.so/docs/importing-from-slack)
for coverage and fidelity. Source access, destination access, history import,
and ongoing sync are separate capabilities; verify each needed by the request.

## Resolve access and executable capabilities

Carry forward the source workspace, target Ando URL, history/sync choice, and
already authorized scope. Ask only for missing choices after reading available
options. Showing pilot channels authorizes discovery, not starting a migration
or silently choosing a channel.

1. Verify the Ando principal and workspace through the exposed identity read.
   Resolve the target URL to a verified workspace identity; a slug is not an ID.
   If it differs, follow [connection and principal](../../references/connection-and-principal.md)
   using the exact plugin connection. Initiate its supported reconnect flow when
   available, then refresh tools and verify the calling chat. Website sign-in,
   a separate browser profile, and helper OAuth success do not switch the plugin.
2. Discover current MCP schemas for Slack connection status, channel listing,
   destination mappings, migration execution, and progress. These are capabilities
   to look for, not assumed tool names. Compare server-advertised capabilities
   with the host's callable tools. Discover deferred tools when supported;
   distinguish missing grants, wrong workspace, host refresh, and unimplemented
   operations before proposing a remedy.
3. Inspect the provider catalog before using generic connected-app tools. Native
   Slack sync may be separate from that catalog. Do not pass `slack` to a provider
   operation unless its schema/catalog advertises it. A rejected provider name
   does not establish that native Slack sync is unavailable.
4. If MCP lacks a needed operation, inspect the current
   [OpenAPI specification](https://api.ando.so/openapi.json) and
   [history import contract](https://docs.ando.so/developers/api-reference#import-history).
   Use only documented endpoints, schemas, authentication, and scopes supported
   by the credential. MCP OAuth access is not proof of public API access. Never
   extract browser cookies, reuse internal app-session routes, or call private
   Convex functions as an API fallback.

A Slack connector may provide authorized source reads even when Ando cannot
list source channels. Verify its Slack team identity against the requested
workspace before reading, and label its results as source-visible channels;
they are not proof that Ando's Slack integration can import those channels.
Source discovery can proceed independently while target authorization is pending.

## Programmatic execution, pilot, and readback

Follow [programmatic Slack migration and pilot execution](references/programmatic-and-pilot.md) for the `manage_slack_migration` (`POST /v1/slack/migration`) steps, channel discovery/pilot preparation, backfill coverage limits, and post-import readback checks.

## Handle a missing operation precisely

After checking available MCP and documented API routes, name the exact gap
and preserve the prepared selection/mapping. Reconnecting fixes identity or
grants; it does not add an unimplemented migration operation. A skill update
does not install new tools or deploy backend support.

Offer the smallest supported handoff: a returned consent/review link, or
**Settings → Slack sync** for only the operation unavailable through tools.
If the user requested plugin-only execution, report that operation as blocked
and explain the required API/MCP addition. Do not repeatedly open a browser,
request screenshots, or send the user through sign-in as a substitute for a
missing tool. Finish available reads and planning without claiming an import.

Keep source Slack available until coverage and cutover are accepted. Disconnecting
sync retains imported messages and paused mappings; it is not an undo. Return a
concise receipt with the verified source/target, selected mappings, counts,
history coverage, live-sync evidence, gaps, and next action.
