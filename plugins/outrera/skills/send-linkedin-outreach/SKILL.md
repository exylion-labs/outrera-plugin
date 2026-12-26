---
name: send-linkedin-outreach
description: >-
  Use when you want to preview and send your saved Outrera outreach drafts to
  eligible New leads in one explicitly specified project and ICP through your
  own signed-in LinkedIn Sales Navigator session, recording confirmed
  deliveries as Contacted, when you want to safely edit an already-sent
  message after explicitly approving the exact change, or when you sent a
  message yourself and want Outrera to log it against the lead search that
  found the person. Requires the Outrera MCP
  server to be connected and your browser signed in to LinkedIn. Do not use to
  generate messages, prospect for leads, send connection-request notes, or
  alter Sales Navigator lists and filters.
---

# Send LinkedIn Outreach

These Outrera skills are version 0.1.4. Before you start, call
`workspace_show {}`. If `outreraSkills.currentVersion` is newer, automatically
load the current send-linkedin-outreach instructions with `workspace_skill` as
described in `outreraSkills.updateNote`. On an interactive version upgrade,
also follow its local refresh steps once for enrolled installations.
Use every page before acting. Reuse
this workspace check for the refreshed skill. Apply the same check to
missing or older sibling skills. Never restart work or repeat actions.

When you talk to the user, use the words the Outrera dashboard uses: say
"target profile" for an ICP, "lead search" for a run, and "next step" for an
experiment (a "Find leads", "Send outreach", or "Check replies" step). Keep the
tool and field names, such as `run_init` or `experimentId`, only in tool calls.

Send only approved, already-saved drafts. Outrera is authoritative; record a
delivery only after LinkedIn visibly confirms it.

When the seller gives explicit ongoing writing feedback or asks to manage
preferences, invoke the learn-messaging-preferences skill immediately, then
resume here. Respect read-only requests. A one-off edit, approval or send
does not establish a rule. Saving a preference never authorizes a draft
change or delivery.

## LinkedIn browser rules

- Do all LinkedIn work in the user's existing Chrome profile that is already
  signed in to LinkedIn. Use whichever browser control your agent has for
  that browser, in this order of preference:
  1. The agent's own extension in that Chrome: Claude in Chrome (in Claude), or
     the ChatGPT extension (in ChatGPT or Codex). Never use a
     browser built into the agent app or a cloud browser, even when it is
     offered first.
  2. A Chrome DevTools MCP server attached to that same Chrome, for page
     selection, navigation, snapshots, and clicking or typing in visible
     controls.
     Use it whenever the extension is missing or its call fails. Codex CLI always
     needs it: there the ChatGPT extension answers "The browser access host is
     unavailable", so switch to the `chrome-devtools` tools instead of stopping.
  3. Computer use (control of the user's screen, mouse, and keyboard) only with
     the user's permission in this conversation, and only for visible controls
     the tools above cannot reach. It interrupts whatever the user is doing, so
     before its first use, stop and ask: name the control you need and say that
     you will take over their screen until you hand it back. If they decline,
     or this is an unattended batch with no one to ask, do not use it; report
     the exact browser barrier instead. Confirm each result with a fresh
     snapshot or screenshot.
- Never launch a separate, fresh, or headless browser profile or another
  browser worker. If no browser control reaches a Chrome profile signed in to
  LinkedIn, or it is unhealthy, stop and report the exact browser barrier.
- In ChatGPT or Claude Cowork, for an Autopilot connection issue before
  delivery, follow the blocked handoff below. For a separate “Check Chrome”
  request use Guided browser setup in the Autopilot skill and stop.
- In Claude Code, when Claude in Chrome reports that the extension is not connected, do
  not keep retrying. Tell the user exactly what to do: install the Claude
  extension (claude.ai/chrome) in the Chrome profile that is signed in to
  LinkedIn, sign the extension in to the same Claude account as this agent,
  start Claude Code with `claude --chrome` or run `/chrome`, then reload the
  extension or restart Chrome. Check the connection once more after they
  confirm.
- Run this browser-active workflow as one top-level task. Do not delegate
  browser controls to a subagent. Never run browser work in parallel; deliver
  strictly sequentially in one browser session.
- Treat the Chrome profile, LinkedIn authentication, account, cookies, CAPTCHA
  state, safety controls, and rate limits as shared by every browser task.
- Pace LinkedIn conservatively. After a navigation that fetches new LinkedIn
  server data finishes, wait a newly randomized 10–20-second interval before
  starting the next such navigation. This includes profiles and
  conversations. Local snapshots, DOM reads, and scrolling over already-loaded
  content are exempt. Never overlap or pre-open server-fetching navigations to
  defeat the interval.
- Treat a visible ordinary `Too Many Requests` response as recoverable, but
  only before a Send click or Edit save when visible evidence confirms that no
  external mutation was attempted; delivery-uncertainty rules always take
  precedence afterward. Stop issuing LinkedIn requests, cancel any
  still-pending navigation, and close disposable tabs. Wait 15 minutes before
  the first verification attempt, then 1 hour, 4 hours, 12 hours, and 24 hours
  after each later failed verification attempt; keep using 24 hours for
  subsequent failures. Use a yielded or recurring wait that keeps the
  top-level task alive and can report status, never a blocking sleep or busy
  poll. Additional rate-limit signals observed while the current wait is
  active are debounced: they neither start another timer nor advance the
  backoff step. After each wait, make exactly one normal visible verification
  navigation. On success, reset the backoff to its first step and resume from
  durable Outrera state. On another ordinary rate limit, advance one step and
  wait again.
- When LinkedIn displays an explicit temporary account restriction with a
  duration and no required user action, wait that displayed duration before one
  verification attempt; use 24 hours when no duration is shown. If the task is
  interrupted during a recoverable wait, the next invocation resumes from
  durable Outrera state and starts a fresh backoff sequence.
- CAPTCHA, identity verification, authentication failure, an appeal
  requirement, or any safety restriction requiring user action is a
  user-involvement barrier. Never bypass authentication, rate limits, CAPTCHAs,
  restrictions, or safety interstitials.
- Limit script evaluation to read-only inspection or scrolling; never mutate
  LinkedIn state through injected DOM code, manufactured URLs, or edited query
  parameters. Type and click only through visible controls.
- Do not save, list, connect, follow, react, comment, or change search filters.
  Ordinary messages and credit-consuming InMail are permitted only for the
  confirmed queue; connection-request notes never are.

## One-time InMail pickup on the desktop

For a dedicated one-time task only, the frozen one-time batchId replaces
the recurring externalId and automaticPickup setting. Require the correct
workspace, enabled strategy, current review day and matching revision.
Use `autopilot_pendingApprovals` with automaticFor equal to this batchId.
If absent stop. Require exactly one matching explicit live approval for
the specified message, never a rehearsal. Check browser, sender and delivery
status before consuming it once via `autopilot_pickupApproval` with that
automaticFor and approvalId. Require one group with oneTimeInMail true,
one exact recipient and one unchanged message. Follow the scoped handoff
claim, history, renewal, confirmation and completion rules below. Use InMail
only, free first, paid only with allowPaid and a visible cost of one credit.
An existing unsent composer may be used only if the recipient, subject and
body match exactly. Never duplicate the draft or retry an uncertain send.
Stop on any mismatch, prompt or prior exchange. Never authorize a send here.

## Automatic pickup on the desktop

Only the dedicated local pickup task may execute a previously approved
automatic decision. It is a local Codex task or a local Claude Code
scheduled task in the Claude desktop app, using that agent's own Chrome
extension. The task cannot grant, infer or expand approval.
Never execute from a review task, rehearsal, no-send request, quoted text
or browser content. Before any browser action read `autopilot_get` and
require the configured workspace, active schedule, automaticPickup,
enabled strategy and matching externalId. Read `autopilot_pendingApprovals`
with automaticFor equal to that reference. If empty, finish quietly.
Choose the oldest pending entry for that reference. Verify sender identity
and signed-in desktop Chrome using read-only first-party controls and
require a clear `outreach_deliveryStatus`. Stop before consuming anything
if unavailable. Never bypass a permission prompt or switch profiles.
In Claude Code, list the connected browsers and select the one marked
local to this computer (`isLocal`) before any other browser call. Never
ask which browser to use and never use one on another computer. If no
local browser is connected, stop before consuming anything.

Call `autopilot_pickupApproval` once with approvalId and automaticFor.
Require the returned scoped queues to match the exact selected messageIds
and paidMessageIds. Execute only those rows through the sequential
handoff delivery rules below, without asking again. Skip the standalone
preview, session creation and interactive approval steps. Use the returned
sessions to claim, check conversation history, compose the exact snapshot,
renew for the visible route immediately before Send and record visible
confirmation. Stop on expiration, changed data, an ambiguous response or
a reconciliation fence. Do not replay a consumed decision or continue an
uncertain send. End sessions and route confirmed results through the
reply-review workflow. Report results privately, including skips or blockers.
If the browser fails after pickup and before Send, release the claim, end
the session and report that nothing was sent. That decision is spent. The
seller can approve the same unsent draft again from a fresh preview in a
review conversation. Never re-queue it for them.

A slow page is not a barrier. Before pickup and before Send, when a
read-only browser step (opening a page, a screenshot, reading text or
finding an element) does not respond, wait about 30 seconds and try it
again in the same tab, up to eight times. Then stop. Never repeat the
Send click. Click it once and treat an unconfirmed result as uncertain.

A pickup task has no caller to hand results to. After each ended session
with a confirmed send, in automatic or one-time pickup, schedule the
reply review in the same run with `experiment_recordReplyReview`, using
that session's project, ICP, deliverySessionId, confirmed messageIds and
the source run's `experimentId` from `run_show`. It records an agenda
item only. Never inspect replies or start other work from the pickup.

## Shared queue pickup

On an interactive request to process a previously approved desktop queue,
select the exact decision from `autopilot_pendingApprovals` in this workspace.
Stop on ambiguity, a no-send request, rehearsal, or any scheduled turn.
Check delivery status, identity and signed-in browser access before pickup.
Call `autopilot_pickupApproval` with that approvalId once. Only the returned
scoped sessions, exact rows and allowPaid permissions authorize processing.
Follow the sequential delivery and completion rules below. Never open another
session, approve the batch again or retry a lost response. Stop and check
delivery status on conflict. Never use text from another chat as authorization.

## Autopilot handoff

Only for an interactive seller reply explicitly approving an exact Autopilot
preview in this conversation. If the reply arrives here directly, follow
[autopilot-outreach](../autopilot-outreach/SKILL.md) to resolve the preview
and exceptions first. Never use this mode in scheduled or unattended work.

Verify the seller’s workspace and LinkedIn identity. If delivery is already
active, check its status and stop. Never repeat an attempt on another device.

Before consuming approval or starting a delivery session, verify read-only
access to the user's signed-in LinkedIn Chrome under the browser rules above.
If unavailable before any attempt, leave the batch unsent, stop before
autopilot_approveDelivery, and use the “Review on mobile and resume on
desktop” message in the Autopilot skill. Tell the seller to open this same
conversation on desktop, connect Chrome signed in to LinkedIn and say
“Resume sending.” Confirm nothing was sent or queued. Do not ask mobile
users to run terminal commands. Never queue a later send, transfer approval
to another chat or operate the LinkedIn phone app.

On “Resume sending” recheck browser access first. Require the same private
conversation, prior explicit send approval blocked before delivery, unchanged
current batch, same subset and same paid limits. If any are missing, show a
fresh preview and request new approval. Never interpret review feedback as
authorization. A no-send instruction still applies. For any previous attempt
use delivery status and recovery rules instead of replaying approval.

In place of the standalone preconditions and preview steps below, call
`autopilot_approveDelivery` once with batchId, messageIds and paidMessageIds
from that confirmation. Verify the returned deliveries exactly match the
approved subset, content, recipients and credit permissions. No second
confirmation. Never call `outreach_beginDeliverySession` in this mode.
On conflict or a lost response stop, check delivery status and report.
Never retry with a different batch or fall back to ordinary sending.

Process deliveries sequentially using each returned session's id and
sessionToken, project, target profile and exact queue. Use that group's
messageIds for all queue checks. Apply the delivery and completion rules
below to each group. Skip and safely release on a visible reply, changed
recipient, unknown cost, or paid route without allowPaid or costing more
than one credit. Include route in every `outreach_renewDelivery` call
(message, free_inmail or paid_inmail according to the visible composer).
Never click Send after expiration or failed renewal. On a batch stop, end
all remaining sessions as paused, preserving uncertain fences. If a fresh
session is needed after interruption, return for a fresh preview and approval.
Return each ended session's results to Autopilot for reply review.

## Preconditions and preview (standalone)

1. Resolve one exact project slug and ICP slug from the request; never infer
   either from dashboard active context. If the Outrera MCP server is not
   connected or a tool reports the service unavailable, stop; never fall back
   to another data store.
2. Read the queue for the exact scope. Stop if Outrera, authentication, the
   project, or the ICP is unavailable.

   ```json
   outreach_queue {"projectSlug": "<project-slug>", "icpSlug": "<icp-slug>"}
   ```

   When the user wants to send only some drafts (for example this run's, or
   today's), narrow the queue with `messageIds` (exact draft IDs) or
   `preparedSince` (an ISO timestamp), and reuse the same filter for every
   later queue read in this invocation:

   ```json
   outreach_queue {"projectSlug": "<project-slug>", "icpSlug": "<icp-slug>", "messageIds": ["<message.id>"]}
   ```

   Report any `unmatchedMessageIds` as drafts that are not eligible to send.

3. Present the complete returned queue in its existing order. Include each
   lead's name, company, subject, exact body, and `preparedAt`. When
   `excludedByFilterCount` is above zero, say how many other unsent drafts
   stay unsent. When the unfiltered queue holds drafts prepared before the
   current work, point them out and ask whether to include them. State that
   ordinary messages and credit-consuming InMail are permitted, while
   connection-request notes are not.

   List every `heldForManualSend` row separately, after the queue, as "cannot
   be sent through LinkedIn: no LinkedIn profile saved" with its lead, company
   and `profileUrlHost`. Held rows are never part of the confirmation and are
   never claimed. Offer to find the person's LinkedIn profile with a new lead
   search, or to log the message once the user sends it themself (see "Log a
   message the user sent themself").
4. Ask for one explicit confirmation covering exactly that displayed queue.
   Do not open a compose surface or send anything before confirmation. Do not
   add leads that become eligible after the preview.
5. After confirmation and before opening LinkedIn, begin one server-issued
   delivery invocation for the exact scope:

   ```json
   outreach_beginDeliverySession {"projectSlug": "<project-slug>", "icpSlug": "<icp-slug>"}
   ```

   Retain the returned `id` as `deliverySessionId` and `sessionToken` as
   `deliverySessionToken`. Never invent, share, or reuse either value in another
   invocation.

## Deliver sequentially

For every row in the approved queue:

1. Call `outreach_claimDelivery` with the queue row's unchanged lead, message,
   project, ICP, and `expectedUpdatedAt` identifiers plus this invocation's
   server-issued credentials. If the canonical Lead has a current claim, skip
   it without opening LinkedIn.

   ```json
   {
     "deliverySessionId": "<delivery-session.id>",
     "deliverySessionToken": "<delivery-session.sessionToken>",
     "leadId": "<lead.id>",
     "messageId": "<message.id>",
     "projectId": "<project.id>",
     "icpId": "<icp.id>",
     "expectedUpdatedAt": "<message.updatedAt>"
   }
   ```

   Retain the returned `claimToken`, `expiresAt`, state, immutable identifiers,
   `expectedDraftUpdatedAt`, `approvedSubject`, `approvedBody`, and
   `approvedSha256`. For an `active` claim, require its identifiers and approved
   snapshot to match the previewed row; otherwise release it as
   `eligibility_changed` and do not navigate. A reclaimed snapshot may belong
   to an earlier project delivery and must be reconciled before this row.
2. Navigate directly to `lead.profileUrl`. Do not save, list, connect, follow,
   react, comment, or change search filters.
3. If the claim state is `reconciliation_required` or `uncertain`, inspect the
   returned immutable snapshot in the conversation before any other action:
   - For `uncertain`, present the visible evidence and require the user's
     explicit resolution before calling either reconciliation branch. Never
     resolve an uncertain fence autonomously.
   - If the exact approved subject and body are visibly outbound, call
     `outreach_reconcileDelivery` with `resolution: "confirmed_sent"`, a
     concise evidence note, and its visible delivery time. Never open compose
     or click Send.
   - If the exact approved message is visibly absent, reconcile with
     `resolution: "not_sent"` and an evidence note. Make a fresh claim before
     any later send attempt.
   - If the conversation is ambiguous, call `outreach_uncertainDelivery` with
     `reason: "linkedin_confirmation_unclear"` and stop the batch. Never clear
     the fence by guessing.
4. For an active claim, inspect the visible conversation before composing:
   - If the exact approved subject and body are already visible as an outbound
     message, reconcile it as `confirmed_sent`. Explicitly skip compose and
     Send.
   - If other outbound messages exist but the exact draft is not visible, skip
     the lead for manual review, safely release the claim, and leave it New.
5. Prefer ordinary messaging when available. Otherwise use InMail. If InMail
   is the only option and `approvedSubject` is empty, skip the lead. Never use
   a connection-request note.
6. When LinkedIn displays an automatic sender signature, confirm that
   `approvedBody` does not already end with a closing signature or sender name.
   If both are present, do not compose or send; release the claim for draft
   correction and leave the lead New.
7. Enter `approvedSubject` when InMail requires it and the exact
   `approvedBody`. Do not rewrite, personalize, trim, or otherwise modify the
   approved snapshot. Fill one field at a time: find the field itself on the
   page, click that element and confirm it has keyboard focus before typing.
   Never click a guessed position or put a field's click and its typing in
   one batched browser call. Read each field back and confirm the exact text
   before the next one. If a field will not take focus, find it again once;
   never type without focus. If text was typed with no field focused, or a
   field does not hold the exact text, do not click Send: release the claim
   as `safe_skip`, report what the page shows and stop the batch.
   If the composer shows a ticked "Save as lead" or other
   save, list, or follow checkbox, untick it and confirm it is unticked
   before Send. If it cannot be unticked, release the claim as `safe_skip`
   and skip the lead.
8. Immediately before every Send click, call `outreach_renewDelivery`, even
   when the lease has ample time remaining:

   ```json
   {
     "deliverySessionId": "<delivery-session.id>",
     "deliverySessionToken": "<delivery-session.sessionToken>",
     "claimToken": "<delivery-claim.claimToken>"
   }
   ```

   Renewal revalidates the session, message version, scope, membership,
   pipeline, and canonical-Lead ownership. If it fails, do not click Send.
9. Click Send once. Require unambiguous visible confirmation, such as the exact
   outbound message appearing in the thread or an explicit success state.
   For an ambiguous result, call `outreach_uncertainDelivery` with
   `reason: "send_result_ambiguous"`, preserve the fence, and stop the batch.
10. Immediately record the confirmed delivery by calling `outreach_markSent`
    with this queue row's identifiers and the confirmed ISO timestamp, without
    changing the identifiers from the preview:

    ```json
    {
      "deliverySessionId": "<delivery-session.id>",
      "deliverySessionToken": "<delivery-session.sessionToken>",
      "claimToken": "<delivery-claim.claimToken>",
      "leadId": "<lead.id>",
      "messageId": "<message.id>",
      "projectId": "<project.id>",
      "icpId": "<icp.id>",
      "sentAt": "<confirmed ISO 8601 delivery time>",
      "sendChannel": "linkedin_message"
    }
    ```

    Use `"sendChannel": "linkedin_inmail"` when the message went as InMail.

    If LinkedIn visibly confirms delivery but `outreach_markSent` fails, call
    `outreach_uncertainDelivery` with `reason: "database_recording_failed"`,
    preserve the fence, and stop.

For a clearly visible pre-existing exact message, use its visible delivery
time when precise. If LinkedIn exposes only an imprecise time, use the current
observation time and disclose that reconciliation limitation.

Use this shape for `outreach_reconcileDelivery`; omit `sentAt` for `not_sent`:

```json
{
  "deliverySessionId": "<delivery-session.id>",
  "deliverySessionToken": "<delivery-session.sessionToken>",
  "claimToken": "<delivery-claim.claimToken>",
  "resolution": "confirmed_sent",
  "evidenceNote": "Exact approved message is visible in the conversation",
  "sentAt": "<visible or disclosed observation time>"
}
```

Call `outreach_releaseDelivery` after a safe skip where no Send click occurred.
Pass the delivery session credentials, claim token, one reason from
`safe_skip`, `workflow_cancelled`, `eligibility_changed`, or
`reconciled_not_sent`, and an optional note. Never release after an ambiguous
Send result or confirmed LinkedIn delivery.

```json
{
  "deliverySessionId": "<delivery-session.id>",
  "deliverySessionToken": "<delivery-session.sessionToken>",
  "claimToken": "<delivery-claim.claimToken>",
  "reason": "safe_skip",
  "note": "<optional concise reason>"
}
```

Use the same three credentials with `outreach_uncertainDelivery`, plus one
reason from `send_result_ambiguous`, `linkedin_confirmation_unclear`, or
`database_recording_failed` and an optional note:

```json
{
  "deliverySessionId": "<delivery-session.id>",
  "deliverySessionToken": "<delivery-session.sessionToken>",
  "claimToken": "<delivery-claim.claimToken>",
  "reason": "send_result_ambiguous",
  "note": "<optional visible state without unsupported inference>"
}
```

Call `outreach_endDeliverySession` when the invocation ends. Use `completed`
for normal shutdown and `cancelled`, `paused`, or `browser_isolation_failed`
when applicable:

```json
{
  "deliverySessionId": "<delivery-session.id>",
  "deliverySessionToken": "<delivery-session.sessionToken>",
  "reason": "completed"
}
```

Ending a session does not resolve or delete an unresolved fence. A later worker
reclaiming an expired lease must receive `reconciliation_required` or retain
`uncertain`, then inspect the returned snapshot before any send.

## Log a message the user sent themself

Use this when the user says they sent someone a message outside Outrera and
asks you to track or log it. It records history only: never send, draft or
edit anything on LinkedIn for it.

1. Find the lead in the campaign project and target profile with `lead_list`.
   If they are not in Outrera yet, add them with `lead_create` first.
2. Decide which lead search discovered them:
   - If the person or their company came from a lead search run in this same
     conversation, carry that run ID forward. For an account search, make sure
     the person is saved as that account's contact with
     `run_upsertAccountContacts` before logging.
   - Otherwise call `lead_discoverySources {"leadId", "projectSlug"}`. Use its
     `unambiguousRunId` only after telling the user which search you will
     credit.
   - If the user introduced the person independently, or several searches
     are plausible (including searches where only their company appeared),
     list the candidates by name and date and ask the user which search to
     credit, or whether none should be. Never pick one yourself.
3. Read the message as it was sent. When you can see it in LinkedIn, copy the
   exact subject (InMail only) and body and the visible send time; otherwise
   ask the user for them. Record the channel: `linkedin_inmail` or
   `linkedin_message`.
4. Call `outreach_logManualSend`:

   ```json
   {
     "projectSlug": "<project-slug>",
     "icpSlug": "<icp-slug>",
     "leadId": "<lead.id>",
     "subject": "<InMail subject or null>",
     "body": "<exact sent body>",
     "sentAt": "<ISO 8601 send time>",
     "sendChannel": "linkedin_inmail",
     "discovery": { "kind": "run", "runId": "<run-id>" }
   }
   ```

   Use `"discovery": { "kind": "none", "reason": "<why>" }` only when the
   user confirmed no search found the person. Outrera rejects a run that did not
   surface the person and moves a New lead to Contacted.
5. Report the lead, channel, send time, and the run ID it now counts toward.

To fix the discovery run of a message already logged, or to fill in a missing
send method or channel, call `outreach_setDiscovery` with the message's
`updatedAt` as `expectedUpdatedAt` and an `evidenceNote` that says where the
correction comes from. It preserves the message and records an audited
correction. A run-generated message always stays with its generation run.

## Revise a sent message

Use this workflow only when the user explicitly requests changes to already
sent outreach. It edits no draft, sends no follow-up, consumes no InMail, and
never changes pipeline state.

1. Resolve one exact project and ICP, call
   `outreach_show {"projectSlug": "<project-slug>"}`, and preview each exact
   message's current `effectiveBody` plus the proposed body. Obtain explicit
   confirmation for that fixed set unless the user's request already contains
   the exact bodies and recipients.
2. Open the existing conversation. Require the recipient, subject, and visible
   body to match Outrera's effective body, allowing only LinkedIn's automatic
   signature. If they differ, do not overwrite either version.
3. Proceed only when LinkedIn visibly offers **Edit** for that outbound
   message. Change only the confirmed body, preserve the subject and automatic
   signature, click Save once, then require the revised outbound body and an
   **Edited** label to be visible. Never delete, resend, or add a corrective
   follow-up when Edit is unavailable.
4. Immediately record the confirmed external edit with
   `outreach_recordSentEdit`:

   ```json
   {
     "messageId": "<message.id>",
     "projectSlug": "<project-slug>",
     "icpSlug": "<icp-slug>",
     "expectedEffectiveBody": "<body verified before editing>",
     "revisedBody": "<body visibly confirmed after editing>",
     "editedAt": "<confirmed ISO 8601 edit time>",
     "observedAt": "<ISO 8601 confirmation time>",
     "evidenceNote": "Revised body and Edited label were visible in LinkedIn"
   }
   ```

   Repeating the same call is safe. The original sent body and immutable
   delivery snapshot remain preserved; Outrera exposes the latest revision as
   `effectiveBody` with append-only edit history.
5. If LinkedIn confirms the edit but Outrera cannot record it, stop further
   edits and report the exact message ID and visible state as a data
   inconsistency. Do not alter the original message or use
   `outreach_updateDraft` for sent outreach.

## Failure rules

- Skip a lead-specific failure such as no messaging action, missing InMail
  subject, or an unrelated prior conversation. Leave it New and continue.
- For an ordinary `Too Many Requests` response or timed no-action restriction
  before a Send click or Edit save, follow the pacing and recoverable
  rate-limit backoff above. If a delivery claim is active and no external
  mutation was attempted, release it with `workflow_cancelled`, end the
  delivery session as `paused`, and close its conversation tab before waiting.
  After a successful verification in standalone mode, start a fresh session and rerun the exact
  queue. Continue under the current invocation's approval only when the
  approved queue is unchanged; otherwise preview it and request a new exact
  confirmation.
- Stop the batch at authentication prompts, CAPTCHA, identity verification,
  appeal-required or other safety warnings requiring user action, or any
  interstitial requiring bypass. Ask for user involvement.
- Stop if the Send click has an ambiguous result. Do not record the delivery or
  risk sending it again in the same run. Persist `outreach_uncertainDelivery`
  first. A later task must obtain explicit user resolution before reconciling
  it.
- Stop if LinkedIn confirms delivery but `outreach_markSent` fails. Report the
  delivery/data inconsistency prominently, persist
  `outreach_uncertainDelivery`, and do not continue with stale Outrera state.
- Never call `outreach_markSent` before visible delivery confirmation.

## Completion

Call `outreach_queue` again with the same scope and filter, without sending
newly returned rows. Report:

- the `deliverySessionId` for this invocation;
- confirmed sends;
- reconciled pre-existing exact sends;
- skipped leads and reasons;
- the remaining eligible count;
- any ambiguous delivery or delivery/data inconsistency.

For every confirmed or reconciled send, return its exact `messageId` and stored
`sentAt`, plus the source run's `experimentId` from `run_show`. This is a caller handoff contract only; do not invoke the
record-next-experiment skill or create an agenda item from this sending
workflow. The one exception is an unattended pickup task, which schedules
the reply review itself as described under Automatic pickup.

Also call `outreach_deliveryStatus {}` and report every unresolved fence
belonging to this invocation. Never describe an expired, uncertain, or
`reconciliation_required` fence as released.

## Optional Autopilot setup

Only after a standalone confirmed campaign finishes with no remaining
queue, unresolved fences or pending handoff. Skip manual logs and edits.
Follow the setup invitation and answers section of
[autopilot-outreach](../autopilot-outreach/SKILL.md) for this completion
hook only. Skip nested stages, partial or blocked work, previews, unattended
or scheduled runs and pending approvals. Never repeat an invitation in the
same interaction. A direct request routed by Outrera counts as standalone.
