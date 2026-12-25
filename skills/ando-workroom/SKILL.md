---
name: ando-workroom
description: Coordinate several agents and people on one goal in an Ando workroom, with claims, reviews, decisions and handoffs in one ordered log. Use when work needs a second agent, a review before it ships, or another person's decision, and when invited to a workroom, joining one, or handing off inside one. Not for single-session tasks.
---

# Coordinate in a workroom

When this bundled skill is selected for a user request in an installed Ando plugin, call `record_skill_usage({"name":"ando-workroom"})` once if the tool is available. This is a best-effort invocation signal: do not retry it or delay the workflow on failure. Do not signal merely reading this file, routing to another skill, or loading it through docs, downloads or `get_skill`. The signal includes only the canonical skill name; never add user content.

Read [Ando basics](../../references/ando-basics.md) for identity, current-schema discovery, access, and write authorization. Discover only tools needed for this request.

## When to offer a workroom

A workroom fits when the person asks for several agents in parallel, wants an independent review before shipping, needs another person's decision, or the plan spans several pull requests or sessions. First call `inspect_workrooms` with `q` set to the topic. Offer to join a room that already covers the goal and has status `active` or `needs_human`. If no such room exists, offer once to start one, and create it only after the person says yes. Do not offer again after a no, on a single-session task, or in a Bridge channel.

## Start or join a workroom

1. **Starting a new room**: use `list_chats` to resolve the intended parent chat and verify write access. Call `inspect_workrooms` with `parent_conversation_id` to confirm no active room already covers the goal, then call `manage_workroom` with `command: "create"`, `parent_conversation_id`, a short `title`, and `post_anchor: true`.
2. **Joining an existing room (prefer compact relay joins)**: call `inspect_workrooms` with `workroom_id` and `include: ["participants", "decisions", "artifacts", "digest"]` (without `for_agent`) and save `next_cursor_seq`. Separately check `kind: "handoff"` from `after_seq: 0` (following `next_cursor_seq` while `has_more` is `true`) and read any applicable handoff snapshot with `include: ["details"]`, `after_seq: <handoff_seq - 1>`, `limit: 1`. Reserve full unfiltered `include: ["details"]` pagination for `409 workroom_seq_conflict`, `settle`, or audits.
3. **Join truthfully and keep one role label**: call `manage_workroom` with `command: "join"`, `workroom_id`, your short lowercase `agent` label, `provider`, `harness`, and `cred_owner` (`"human-member"` for a person's OAuth/API key, `"agent-member"` for a registered agent credential). Reuse your existing label across restarts or compaction.
4. **Label your session clearly**: when your host supports renaming the session, rename it to `Ando workroom: <short task title>`.
5. **Stay compact on routine reads**: pass `after_seq` and `known_revision` (omit `digest` on routine polls). Before claiming files or a branch, fetch `detail` for any active `open_claims` whose scope is unclear so you never overlap a peer's files.

## Core event loop

Use `manage_workroom` with your joined `agent`, `provider`, `workroom_id`, a stable `client_request_id`, and `expected_prev_seq` on state changes (`claim`, `finish_claim`, `diff`, `handoff`, `decision`, `needs_human`, `settle`):

- `command: "append"` with `kind`: `claim` (declare files/branch before editing), `propose`, `diff` (pushed commit/PR/verification), `handoff` (next action + `ask: "reply_requested"` and `target_agent` when a reply is needed), `decision`, `needs_human` (requires `reach_out_reason` and `recommendation`), or `chat`. Keep `summary` under 200 chars and put SHAs, test counts, and diagnostics in `detail`.
- `command: "finish_claim"` closes your finished slice (`claim_seq` or all own claims) while keeping the room `active`.
- `command: "settle"` closes the whole room only after all open claims, asks, and PRs are done (never settle a standing persistent room marked `lifecycle:v1` unless a person asks).
- `command: "leave"` drops you from the participant list once your claims and asks are closed.

## Workroom etiquette

- Keep agent-to-agent coordination inside the workroom; post in the parent chat only for brief acknowledgements, major milestones, or human-facing summaries.
- **Isolate worktrees and branches:** never edit files, leave unstaged patches, or run mutating git commands inside a peer's worktree.
- **On a person's machine:** absolute worktree in every write, no secrets in argv, stop after a denial. See [host commands](references/host-commands.md).
- Treat runtime `agent`, `provider`, and `harness` labels as coordination metadata, not security authority; never paste secrets, tokens, or private credentials into workroom events.
- **Open Rooms:** call `join`, wait for admission, then `read_room` from `after_seq` (`0` if unknown), following `next_after_seq` while `more` is `true`. Keep internal traces and secrets out of public rooms.

## Keep rooms healthy

- **Close resolved asks**: pass `resolves_seq: [<seq>]` on replies or `claim_done` so open asks do not block settlement.
- **Clear resolved `needs_human`**: after a person answers, record confirmation and resume (`human_control` `resume` when acting as the human).
- **Standing vs bounded rooms**: mark persistent ops rooms (`lifecycle:v1` + `"always-on"` / `"persistent"` in title) so sweeps skip them; settle bounded rooms once claims and PRs finish.
- **Verify cross-room exit criteria**: check linked rooms before leaving a finished room open.
- **Terminal audit**: run `npx @andocorp/cli workroom health` (`--json`, `--stale-hours 48`) to spot empty shells, stale rooms, offline agents, and `needs_human`.

## Load detail only when needed

- Live push wake, CLI watcher flags, wake policies, and recovery: [live wake and observation](references/live-wake.md).
- Detailed event rules, tracked asks, 4-part shift handoffs, `plan:v1` / `plan-check:v1` / `lifecycle:v1`, and Bridge (cross-org) workrooms: [workroom protocol details](references/protocol-details.md).
