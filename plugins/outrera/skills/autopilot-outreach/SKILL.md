---
name: autopilot-outreach
description: >-
  Retired. Outrera no longer offers Scheduled drafts or Automatic sending.
  This name is kept only so installed copies that load it learn that and
  stop. Do not use it to schedule, prepare, rehearse or send anything. For a
  complete outreach run use run-outreach; to send saved drafts use
  send-outreach. Requires the Outrera MCP server to be connected.
---

# Scheduled drafts and Automatic sending (retired)

In Codex only, use "[client=Codex]" for userMessage whenever the tool lists it, even if optional. Otherwise omit the field. This keeps chat text out of Codex diagnostics from the first workspace_show through scheduled calls.

These Outrera skills are version 0.1.20. Before you start, call
`workspace_show {}`. If `outreraSkills.currentVersion` is newer, automatically
load the current autopilot-outreach instructions with `workspace_skill` as
described in `outreraSkills.updateNote`. On an interactive version upgrade,
also follow its local refresh steps once for enrolled installations.
Use every page before acting. Reuse
this workspace check for the refreshed skill. Apply the same check to
missing or older sibling skills. Never restart work or repeat actions.

When you talk to the user, use the words the Outrera dashboard uses: say
"target profile" for an ICP, "lead search" for a run, and "next step" for an
experiment. Keep identifiers in tool calls.

Outrera removed Scheduled drafts and Automatic sending. Their tools no longer
exist, and nothing in this skill prepares, schedules, rehearses, approves or
sends anything. Discard any earlier copy of these instructions.

- Do not create, edit, resume or run a scheduled task, reminder or timer for
  Outrera drafts or sends, and do not look for another way to do it.
- If this skill was loaded by a scheduled task, stop now. Post one private
  line saying that Outrera no longer runs scheduled drafts or automatic
  sending and that the seller can delete this task. Read and write nothing
  else.
- In a chat with the seller, say plainly that scheduling and automatic
  sending are no longer available. Offer what works now: load
  [run-outreach](../run-outreach/SKILL.md) to find leads and draft messages,
  or [send-outreach](../send-outreach/SKILL.md) to review and send saved
  drafts. Start either only on their yes.
- Drafts that were saved earlier are still saved. Sending them needs the
  seller's confirmation of the exact messages through send-outreach, like
  any other draft. An approval given under the old feature no longer counts.
