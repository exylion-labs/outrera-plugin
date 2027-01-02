---
name: record-next-experiment
description: >-
  Close one evidence-backed Outrera experiment stage and save its next
  structured agenda step. Use when you want to schedule the exact-cohort reply
  review after a delivery session confirmed one or more sends, or to
  turn a saved prospecting report's recommendation into the next review,
  outreach, or prospecting experiment. Requires the Outrera MCP server
  (`outrera`) to be connected. Does not send outreach, inspect LinkedIn, create
  reports, or invent an experiment before evidence exists.
---

# Record Next Experiment

In Codex only, use "[client=Codex]" for userMessage whenever the tool lists it, even if optional. Otherwise omit the field. This keeps chat text out of Codex diagnostics from the first workspace_show through scheduled calls.

Call the tool shown before the arguments. Replace {…} with the action’s input fields. Keep userMessage outside input when required.

These Outrera skills are version 0.1.29. Before you start, call
`workspace_show {}`. If `outreraSkills.currentVersion` is newer, automatically
load the current record-next-experiment instructions with `workspace_skill` as
described in `outreraSkills.updateNote`. On an interactive version upgrade,
also follow its local refresh steps once for enrolled installations.
Use every page before acting. Reuse
this workspace check for the refreshed skill. Apply the same check to
missing or older sibling skills. Never restart work or repeat actions.

When you talk to the user, use the words the Outrera dashboard uses: say
"target profile" for an ICP, "lead search" for a run, and "next step" for an
experiment (a "Find leads", "Send outreach", or "Check replies" step). Keep the
tool and field names, such as `run_capture {"action":"run_init","input":{…}}` or `experimentId`, only in tool calls.

Persist experiment transitions only through the Outrera tools on the connected
`outrera` MCP server. Carry one exact project and ICP scope; never infer either
from dashboard context (the active project and ICP are dashboard preferences
only). If the Outrera tools are unavailable or return an authentication error,
stop and report it; never write experiment state anywhere else.

## Choose one mode

- **Post-delivery:** accept the exact source experiment, ended delivery-session
  ID, confirmed or reconciled message IDs with their stored `sentAt` values,
  remaining eligible count, unresolved fences, and result run IDs from the
  calling workflow.
- **Post-review:** accept one saved report and, when present, the tracked review
  experiment that produced it. The report recommendation is the evidence for
  its successors.

Do not combine the modes. Perform no browser action.

## Record a post-delivery reply review

Require at least one delivery confirmed by Outrera. When the caller supplied no
source experiment, use the `experimentId` that `run_read {"action":"run_show","input":{…}}` returns for the run
the sent drafts came from; every run has one. Never invent or reuse an
unrelated experiment. Do not accept a Send click,
draft, browser observation, or uncertain fence as delivery evidence. After the
send-outreach skill ends its session, call
`review_write {"action":"experiment_recordReplyReview","input":{…}}` with this exact shape:

```json
review_write {"action":"experiment_recordReplyReview","input":{
  "projectSlug": "<project-slug>",
  "icpSlug": "<icp-slug>",
  "sourceExperimentId": "<experiment-id>",
  "deliverySessionId": "<ended-session-id>",
  "messageIds": ["<every message confirmed by this session>"]
}}
```

The tool validates the ended session, exact project/ICP scope, every
`confirmed_sent` lease owned by that session, and the complete message set. It
idempotently creates `reply-review-<delivery-session-id>`, links its immutable
message cohort and predecessor, and schedules it for the date on which the
latest send reaches three UTC business days of maturity. Never hand-calculate,
broaden, trim, merge, or replace that cohort.

One delivery session may confirm sends on more than one channel, including a
LinkedIn message and an email to the same person. Each confirmed message is
its own cohort member with its own `channel`: pass every one, and never keep
only one message per person or split the session into one review per
channel. The review later checks each message for a reply on its own channel.

Create no reply review when the session confirmed nothing. A legitimately
empty queue follows the caller's existing completion rule; a declined or
unsuccessful nonempty delivery remains open.

After recording the review, re-read the queue with
`outreach_read {"action":"outreach_queue","input":{"projectSlug": "<project-slug>", "icpSlug": "<icp-slug>"}}` and the fences with
`outreach_read {"action":"outreach_deliveryStatus","input":{}}`. Complete the source experiment with
`review_write {"action":"experiment_complete","input":{…}}`, passing its result run IDs and a concise delivery
outcome, only when the caller reached its intended stopping point, the exact
queue has no remaining eligible rows (rows in `heldForManualSend` need the
user to send them manually and do not block completion), and this invocation
has no unresolved fence. When the source experiment is already completed (for
example a standalone lead search closed its own step), there is nothing to
complete: report it as done rather than calling `review_write {"action":"experiment_complete","input":{…}}` again. If any delivery work remains, leave the source experiment open and
report the scheduled review for the confirmed subset. A partial review uses
lineage, not a blocking dependency, so it can mature while the source remains
open.

An uncertain delivery fence is never resolved here. Preserve it and report it;
its resolution requires the user's explicit decision in the send workflow.

## Record report-derived successors

Read the saved report with `review_read {"action":"report_show","input":{"reportId": "<report-id>"}}`, the project agenda
including closed items with `review_read {"action":"experiment_list","input":{"projectSlug": "<project-slug>", "includeClosed": true}}`,
and the tracked review experiment with `review_read {"action":"experiment_show","input":{"experiment": "<experiment-id-or-slug>"}}` when
supplied. Turn the report's concrete `nextExperiment` recommendation into one
or more agenda records through `review_write {"action":"experiment_save","input":{…}}`:

- use stable project-scoped slugs so a replacement report updates rather than
  duplicates its recommendation;
- include `sourceExperimentId` when the report came from a tracked review;
- include the report ID in `sourceReportIds`;
- split records only when their types, evidence, activation conditions, or
  dependencies differ;
- use an existing ICP slug or a planned ICP slug, never both;
- save an unscheduled recommendation as `draft` with `dueOn: null`;
- use `planned` only when the user or source evidence supplies an honest date
  (a planned or in-progress experiment always requires a due date).

Do not invent a message treatment, ICP, deadline, or speculative successor
before the report exists. Preserve the same source lineage on replacement
reports; lineage is immutable.

Create or update every successor before completing the tracked review item.
Then call `review_write {"action":"experiment_complete","input":{…}}` with the saved report as `resultReportIds` and
a concise outcome note. Never complete a newly recommended successor.
Completion is always explicit and requires a result run, result report, or
outcome note.

## Complete

Report the source experiment, persisted successor IDs and states, exact linked
message count when applicable (with the count per channel when the cohort
holds more than one), maturity timestamp and agenda date, completion
or open status of the source, and any remaining queue rows or delivery fences.
