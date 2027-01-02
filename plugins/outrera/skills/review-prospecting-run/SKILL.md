---
name: review-prospecting-run
description: Review and save feedback for one Outrera prospecting run or all completed runs in one project, including cross-run performance, campaign feedback, and read-only reply checks for LinkedIn messages and emails in your own signed-in browser. Use when you want to review, audit, critique, compare, explain, or learn from runs; check whether contacted people replied; ask why people are not replying; create or inspect a prospecting report; promote a report finding; or retire guidance. Requires the Outrera MCP server (`outrera`) to be connected. Saves an append-only report and confirmed first-response outcomes by default; performs no writes only when you explicitly say "without saving".
---

# Review Prospecting Performance

In Codex only, use "[client=Codex]" for userMessage whenever the tool lists it, even if optional. Otherwise omit the field. This keeps chat text out of Codex diagnostics from the first workspace_show through scheduled calls.

Call the tool shown before the arguments. Replace {…} with the action’s input fields. Keep userMessage outside input when required.

These Outrera skills are version 0.1.29. Before you start, call
`workspace_show {}`. If `outreraSkills.currentVersion` is newer, automatically
load the current review-prospecting-run instructions with `workspace_skill` as
described in `outreraSkills.updateNote`. On an interactive version upgrade,
also follow its local refresh steps once for enrolled installations.
Use every page before acting. Reuse
this workspace check for the refreshed skill. Apply the same check to
missing or older sibling skills. Never restart work or repeat actions.

When you talk to the user, use the words the Outrera dashboard uses: say
"target profile" for an ICP, "lead search" for a run, and "next step" for an
experiment (a "Find leads", "Send outreach", or "Check replies" step). Keep the
tool and field names, such as `run_capture {"action":"run_init","input":{…}}` or `experimentId`, only in tool calls.

Use this as the single feedback workflow. Read and write Outrera data only
through the Outrera tools on the connected `outrera` MCP server; never keep
prospecting data in local files. If the tools are unavailable or return an
authentication error, stop and report it. Completed runs and saved reports are
immutable.

Before taking action, read the record-next-experiment skill completely. Use it
as the authoritative agenda-transition workflow after saving a report.

When the seller gives explicit ongoing writing feedback or asks to manage
preferences, invoke the learn-messaging-preferences skill immediately, then
resume here. Respect read-only requests. A one-off edit, approval or send
does not establish a rule. Saving a preference never authorizes a draft
change or delivery.

## Choose the mode

- For a run ID or unique slug, create a `run_review` linked to that run.
- For a named project, all its runs, campaign feedback, performance, or reply
  checking, create a `project_review` linked to every completed or partial run.
- For a tracked review experiment with linked outreach messages, create an
  `outreach_review` scoped to exactly those immutable message IDs. Read the
  experiment first with `review_read {"action":"experiment_show","input":{"experiment": "<experiment-id-or-slug>"}}` and stop before browser
  inspection until every message has reached its stored
  three-UTC-business-day maturity timestamp. Include zero or more causal run
  IDs without broadening the message cohort.
- If the user explicitly says **without saving**, perform the analysis and
  optional browser inspection read-only. Do not create a report, record an
  outcome, attribute a message, promote guidance, or correct run data.
- A normal invocation authorizes one report and confirmed reply outcomes. It
  does not authorize promotion, retirement, run correction, or browser writes.

## Resolve authoritative data

Resolve the exact scope with these tools:

- `workspace_show {}`
- `workspace_read {"action":"project_get","input":{"slug": "<project-slug>"}}` (use `workspace_read {"action":"project_list","input":{}}` only to resolve which project the
  user means)
- `run_read {"action":"run_validate","input":{"runId": "<run-id>"}}`
- `run_read {"action":"run_show","input":{"runId": "<run-id>"}}`
- `workspace_read {"action":"seller_get","input":{}}`
- `outreach_read {"action":"outreach_show","input":{"projectSlug": "<project-slug>"}}`
- `outreach_read {"action":"outreach_attributionAudit","input":{"projectSlug": "<project-slug>"}}`
- `review_read {"action":"report_list","input":{"projectSlug": "<project-slug>"}}`
- `review_read {"action":"guidance_list","input":{"projectSlug": "<project-slug>"}}`
- `review_read {"action":"experiment_list","input":{"projectSlug": "<project-slug>", "includeClosed": true}}`

For project reviews, validate and show every completed or partial run. Stop if
the project is ambiguous. Include every sent project message, including legacy
messages. Treat attribution kinds separately:

- `run` means that exact same-project, same-ICP run generated the draft.
- `project_copy` means the person was discovered in another project's exact
  run or project context, then independently added to this campaign project.
- `manual` means explicit project outreach without a causal generation run.
- `legacy_unknown` is the only attribution gap.

Discovery and delivery are separate from attribution. `discoveryRunId` is the
run that surfaced the lead, set for run-generated messages, saved near matches
and manual sends the user credited to a search. `sendMethod` is
`saleos_delivery` or `manual` (empty when it was never recorded), and
`sendChannel` is `linkedin_message`, `linkedin_inmail`, `email`, or the key
of a channel the seller added. A run
review's cohort includes every sent message whose lead the run discovered, so
report manually sent messages in it separately from run-generated ones.

Every message has a `channel`: `linkedin`, `email` or one the seller added. One person may hold a
sent message on each channel in the same project, and may hold more than one
over time. These are separate messages with separate replies: count, check,
and report each message on its own, never one per person. A sent email
carries `deliveryDetails` with the `toAddress` it went to and, when recorded,
the `fromAddress` it was sent from. `outreach_read {"action":"outreach_show","input":{…}}`, `review_read {"action":"experiment_show","input":{…}}`,
`review_read {"action":"report_show","input":{…}}`, and `outreach_read {"action":"outreach_deliveryHistory","input":{…}}` return `channel`, `sendChannel`,
and `deliveryDetails` for each sent message.

A lead appearing in a later run never proves that the run generated an older
message. Never force cross-project discovery into same-project run attribution.
When repairing legacy context, use `message_history {"action":"outreach_setContext","input":{…}}` with the exact run,
project-copy record, or manual kind. If more than one source run qualifies,
show the candidates and stop instead of guessing.

## Audit the evidence

For every confirmed match, check ICP fit against its immutable snapshot,
exclusions, 90-day intent evidence (`none_observed` when no qualifying signal
was visible), and grounded personalization (a lead or account fact plus
traceable seller or project evidence, never generic flattery or invented
shared experience). Product momentum alone is not buying intent. For account
runs, separately check the captured contact's current buyer role, person
geography, stable profile URL, and evidence. Check borderlines for consistent
treatment, rejected aggregates, reviewed count versus the run's complete
accessible boundary, cross-run search quality, attribution gaps, and whether
message variants have enough mature observations to compare. Distinguish
observed facts from inference.

Rank findings by impact. Each finding needs a stable key such as `F-01`, a
category, details, recommendation, valid evidence references, and optionally
exact proposed guidance with category and project/ICP target. Recommend one
concrete next experiment.

For cross-run comparisons, report intent-signal yield as the number of
confirmed matches with verified `high`, `medium`, or `low` intent (the buying
signal the ICP defines) divided by reviewed positions. Verify that every
positive intent row is a real buying signal for the selected product and ICP
before calculating it. Show the numerator, denominator, and percentage
alongside mature reply outcomes. Raw strong-match rate may be shown only as an
unadjusted historical metric and must not be compared directly across
differing ICP snapshots or qualification standards.

## Inspect replies

On a seller-requested reply check with saving enabled, also use the
[conversation sync](../sync-conversations/SKILL.md) capture steps below
the heading “Capture a conversation” for the exact threads in scope. Tell
the seller before opening them that Outrera saves incoming and outgoing
message text. Keep the same inspection and report cohort. Do not start a
second pass, expand the search or repeat the outcome write. For an existing
first response, keep its classification and capture later messages only.
When working without saving, skip all sync writes. An unattended review
never authorizes conversation sync.

Before any outcome write on any channel, inspect the entire exchange in
order, including intervening outbound messages sent outside Outrera.
Credit only the first human response that clearly answers the recorded
send. Never credit a reply to an external follow-up to an earlier campaign.
If the text and thread leave multiple plausible sends, save the history
without a reply link, report attribution as unresolved and ask the seller
which message it answers. Never treat an unresolved match as silence.
If timestamps are too coarse to establish the order, preserve the displayed
order and defer reporting until the order and reply time can be verified.

Check every sent message in scope on the channel it was sent on: a
`channel: linkedin` message in its LinkedIn conversation, and a
`channel: email` message in the sent thread of the mailbox it was sent from.
For a message on a channel the seller added, follow "Inspect replies on an
added channel" below.
A reply seen on one channel is credited only to a message sent on that
channel. When one person was reached on both channels, inspect both; a reply
on one says nothing about the other.

A message whose channel you could not inspect is **not checked**. Put it in
`failedMessages` with the reason, leave it out of `checkedMessageIds`, and say
"not checked" in the summary. Never report it as "no reply", and never let a
reply found on LinkedIn stand in for an unread mailbox, or the reverse. When
one channel is unavailable, still inspect the other and save a `partial`
report.

The browser rules below apply to both channels: the same signed-in Chrome
profile, the same order of browser controls, one top-level task, no parallel
browser work.

## Inspect LinkedIn replies

Before first accessing LinkedIn or Sales Navigator in this conversation,
tell the seller: “Your agent uses your signed-in browser. LinkedIn may
restrict your account for automated activity.” Wait for their explicit
choice to continue before opening either site, even for read-only work.
Combine this with an existing approval question when possible. Channel
selection alone never grants browser access. Skip the notice for public
web and email work. Never infer consent in an unattended run.

LinkedIn work happens in the user's existing Chrome profile that is already
signed in to LinkedIn. To reach it, use whichever browser control your agent
has for that browser, in this order of preference:
1. The agent's own extension in that Chrome: Claude in Chrome (in Claude), or
   the Chrome plugin with the ChatGPT extension (in Codex). Never use a browser
   built into the agent app or a cloud browser, even when it is offered first.
2. A Chrome DevTools MCP server attached to that same Chrome, for page
   selection, navigation, snapshots, and clicking or typing in visible controls.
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

When Claude in Chrome reports that the browser extension is not connected, do
not keep retrying.
In interactive chat, check the app's current browser controls. Guide the
seller through reconnecting the official extension in the
same local Chrome profile and assistant account. Check the connection
once more after they confirm. In unattended work, report the issue and stop.

Never launch a separate, fresh, or headless browser profile or another browser
worker. Run browser inspection in this one top-level task; do not delegate
browser controls to a subagent and never run browser work in parallel. Keep
every browser stage serialized. Treat the Chrome profile, LinkedIn
authentication, account, cookies, CAPTCHAs, safety controls, and rate limits as
shared across all tabs and tasks.

### Pacing and rate limits

- After a navigation that fetches new LinkedIn server data finishes (profiles,
  conversations, search pages, company pages, activity views), wait a newly
  randomized 10–20-second interval before starting the next such navigation.
  Local snapshots, DOM reads, and scrolling over already-loaded content are
  exempt. Never overlap or pre-open server-fetching navigations to defeat the
  interval.
- Treat a visible ordinary `Too Many Requests` response as recoverable. Stop
  issuing LinkedIn requests, cancel any still-pending navigation, and close
  disposable conversation tabs while retaining the checked-message state.
  Wait 15 minutes before the first verification attempt, then 1 hour,
  4 hours, 12 hours, and 24 hours after each later failed verification
  attempt; keep using 24 hours for subsequent failures. Use a yielded or
  recurring wait that keeps the task alive and can report status, never a
  blocking sleep or busy poll. Additional rate-limit signals observed while the
  current wait is active neither start another timer nor advance the backoff
  step. After each wait, make exactly one normal visible verification
  navigation. On success, reset the backoff to its first step and continue the
  remaining inspections. On another ordinary rate limit, advance one step and
  wait again.
- When LinkedIn displays an explicit temporary account restriction with a
  duration and no required user action, wait that displayed duration before
  one verification attempt; use 24 hours when no duration is shown.
- Do not save a `partial` report merely because a recoverable wait is active.
- Never bypass authentication, rate limits, CAPTCHAs, restrictions, or safety
  interstitials. Never mutate LinkedIn state through injected page scripts,
  manufactured URLs, or edited query parameters; limit any script evaluation
  to read-only inspection or scrolling.

### Inspect each message

For each sent `channel: linkedin` message in scope without an outcome:

1. If the user says the profile is already open, claim and inspect that exact
   browser tab before navigating elsewhere. Otherwise navigate to the stored
   stable profile URL.
2. Wait for the authenticated lead-page heading, then read a fresh page
   snapshot. Resolve the profile-header message control defensively:
   - Prefer `Message <full name>`.
   - Accept an exact generic `Message` button scoped to the main lead header;
     LinkedIn may omit the lead name from its accessible label.
   - If several generic candidates exist, use the candidate beside the lead's
     identity and current-role block. Never select a relationship, list, or
     shared-connection control by position alone.
   - Do not gate discovery on a raw snapshot substring that requires the
     personalized label.
3. Open the control without typing, then verify that the dialog is identified
   as `Conversation with <full name>` before reading its timeline. An incorrect
   or ambiguous recipient is a failed inspection, not permission to proceed.
4. Identify the first human response to the stored send using the attribution
   rules above. Do not infer a reply from notifications or connection state.
5. Never send, connect, save, list, follow, react, comment, change filters, or
   include verbatim replies in outcome notes. Messages are sent only through the
   send-linkedin-outreach skill after its exact queue confirmation.
6. When saving, immediately record each confirmed reply with
   `message_history {"action":"outreach_recordOutcome","input":{…}}` so progress survives interruption.

Pass `messageId`, ISO `firstReplyAt`, ISO `observedAt`, `timePrecision`
(`exact`, `date`, or `observed`), `disposition` (`positive_interest`,
`question`, `referral`, `not_now`, `no_fit`, `objection`, `wrong_person`, or
`opt_out`), `sentiment`, objection tags, next step, and private notes. Notes
must summarize classification context without quoting the reply. Repeating the
same outcome is safe; a conflicting classification must stop rather than
overwrite history.

The same canonical person may have sent messages in multiple projects, or
more than one on the same channel. Outrera compares a reply only with messages
sent on the same channel as the `messageId` you pass, so a LinkedIn message
and an email to one person never compete. If the tool reports ambiguous reply
attribution, show every candidate message with its project, ICP, channel,
send time, and provenance. Require the user to select exactly
one causal outbound, then retry with the complete candidate ID set in
`resolvedCandidateMessageIds` and the selected message in `messageId`. Never
credit one inbound reply to multiple messages or advance multiple pipelines.

Track every inspected message ID and failures.

## Inspect replies on an added channel

Check these too, read-only, on the website the channel's `instructions` in
`channels.available` name, in the same signed-in Chrome. Otherwise Outrera
could send someone a second message after they answered.

1. Read `deliveryDetails.toAddress` and `deliveryDetails.fromAddress`. The
   account signed in now must be `fromAddress`. If it is not, or the recipient
   is missing, ask the user. Never check another account on a guess.
2. Before opening the first conversation, tell the user once that opening it
   may mark new messages there as read, as when they open it themself. With no
   one to tell, leave these messages not checked.
3. Find the conversation by the recipient and match the stored message in it.
   Apply the attribution rules above. Exclude automatic greetings and
   away messages.
4. When saving, record a confirmed first reply with `message_history {"action":"outreach_recordOutcome","input":{…}}`
   against that message's own `id`.
   Use the time the website shows, with `timePrecision: date` when it shows
   only a day.

Never reply, react, delete, archive, block or change anything. Open only these
conversations. On a sign-in, a CAPTCHA or a warning, stop for the user. A
message you cannot find or read is not checked, never "no reply".

## Inspect email replies

Emailed messages are checked the same way, read-only, in the user's own
webmail in the same signed-in Chrome profile. The steps are written for any
webmail; Gmail is the tested reference. Use the browser controls in the order
given above. Never use a mail API, connector, password, or another mail
client instead, and never sign in for the user.

Before opening the first thread, tell the user once that opening a thread
with a new reply marks it as read in their mailbox, exactly as when they open
it themself. That is the only change this check may cause. In an unattended
or scheduled review with no one to tell, do not open the mailbox: leave every
emailed message not checked.

For each sent `channel: email` message in scope without an outcome:

1. Read `deliveryDetails.toAddress`, `deliveryDetails.fromAddress`, the
   stored `subject`, and `sentAt`. When `toAddress` is missing (an email the
   user logged by hand), ask the user which address they wrote to; do not
   guess it from the person's current work email. Without an address the
   message is not checked.
2. Confirm the mailbox. Read the signed-in account's address from the
   webmail's own account control and compare it with `fromAddress`. When they
   differ, or `fromAddress` was not recorded, ask the user which mailbox sent
   it and let them open it. Never check a different mailbox on a guess; if
   the right one cannot be opened, the message is not checked.
3. Find the sent thread with the webmail's own search box, by recipient and
   subject among sent mail (in Gmail: `in:sent to:<toAddress>` plus the
   subject words). Open the thread whose sent message matches the stored
   recipient, subject, and send time. If several match and none is clearly
   the stored message, treat it as a failed inspection.
4. Read the thread in time order. The first message after the stored send
   that a person wrote in answer to it is the first reply. Also search once
   for mail from `toAddress` received after `sentAt` outside the thread; a
   separate message counts only when it plainly answers this outreach.
5. Use the exact time the webmail shows for that reply, as an ISO timestamp,
   with `timePrecision: exact`. Do not round it to a date.
6. When saving, immediately record it with `message_history {"action":"outreach_recordOutcome","input":{…}}` against
   the email message's own `id`, never the person's LinkedIn message. Notes
   summarize the classification. Save message bodies only in conversation history.

Read only. Never reply, forward, compose, send, archive, delete, move, label,
star, snooze, mute, mark as read or unread, report spam, unsubscribe, block,
open attachments, follow links in a message, or change a filter or setting.
Open only the threads this check needs. Mail from anyone else is out of
scope: do not read it and do not mention it.

### Automatic messages are not replies

- **Out-of-office or other auto-reply.** Record no outcome. Keep reading the
  thread for a later reply the person wrote themself. The message counts as
  checked. Mention the auto-reply and any stated return date in the report so
  a quiet week is read correctly.
- **Bounce** (a delivery failure notice from a mail system, such as "Address
  not found" or "Delivery Status Notification (Failure)"). The email did not
  reach the person. Record no outcome and count the message as checked, since
  its thread was read; name it as bounced in the summary and a finding so the
  reply rate is not read as silence. Then tell the user which address
  bounced and ask whether to flag it. Only after their explicit yes in this
  conversation, call `prospect_edit {"action":"lead_saveWorkEmail","input":{"leadId": "<lead-id>", "review": "<what you checked>"}}` with a short note
  such as "Bounced on <date>: address not found". That removes the address
  and holds further email drafts for the person until a new address is
  verified. Without that yes, including every **without saving** or
  unattended review, leave the address unchanged and list it for the user.
  If the tool refuses because a delivery is still open for the person,
  report that and do not retry.
- **Temporary delivery delay** ("still trying", mailbox full). Not a bounce
  and not a reply. Record nothing, never flag the address, and mention it.
- **Auto-reply saying the person left or naming someone else.** Still not a
  reply: record no outcome and no `referral`. Report it to the user and treat
  the address as in the bounce rule, flagging it only on their explicit yes.
- **A person other than the recipient answers in the thread** (a colleague or
  assistant the email was passed to). This is a real reply to that message:
  record it, and say in the notes that someone else answered.
- **An unsubscribe or "stop emailing me" written by the person** is a real
  reply with disposition `opt_out`.

Take one thread at a time and do not open threads in parallel. If the webmail
shows a sign-in page, a two-step verification prompt, a CAPTCHA, or a
security warning, stop mailbox work and leave it to the user; the remaining
emailed messages are not checked. An isolated failure on one thread goes in
`failedMessages` and the check continues with the next message.

## When inspection stops

If the browser becomes unavailable, authentication expires, or a CAPTCHA,
identity verification, appeal-required restriction, or safety barrier requiring
user action appears, stop browser work and leave it to the user. Continue the
stored-data audit and save a `partial` report with checked, unchecked, and
failed coverage.

If the message control or verified dialog is absent, first let the same page
settle, take a new snapshot, and resolve the control once more. Reload at most
once, and only when the stable profile URL will not discard user state. A
selector or layout mismatch alone is not evidence of bot detection. Record an
isolated profile or conversation failure in `failedMessages` and continue with
later messages. An ordinary rate limit follows the recoverable policy above;
only a browser-wide failure, authentication barrier, CAPTCHA, identity or
appeal requirement, or safety restriction requiring user action stops the
remaining inspections. Coverage is `complete` only when every sent message in
scope is checked and none failed.

When a review immediately supersedes a partial report, carry forward checked
message IDs only if it is the same user-directed review and no material delay
or new outreach could have changed those conversations. Otherwise inspect them
again. This applies to each channel on its own.

## Save the report by default

Derive analysis text from evidence, but let the server derive all counts,
maturity cohorts, attribution counts, and reply rate. Call `review_write {"action":"report_create","input":{…}}` with
one JSON object.

Include `projectSlug`, optional `icpSlug`, `type`, unique `runIds`, exact
`messageIds` for an `outreach_review`, `verdict`
(`pass`, `pass_with_concerns`, or `needs_revision`), `coverageStatus`, ISO
`asOf`, `title`, Markdown `summary`, ordered `findings`, Markdown
`nextExperiment`, `checkedMessageIds`, `failedMessages`, and optional
`supersedesReportId`. Reports are append-only: use a replacement report to
correct an earlier report; never edit it. Report success with the report ID,
coverage, mature inspected cohort, reply rate, the per-channel counts in
`metricsSnapshot.channelCounts` whenever more than one channel was sent, the
`run`/`project_copy`/`manual`/`legacy_unknown` breakdown, findings, and next
experiment. Only `legacy_unknown` counts as an attribution gap. Run reviews
include only messages with causal `run` attribution to that run; project
reviews include all messages in the campaign project. Outreach reviews include
only the immutable messages linked to their tracked review experiment,
including run, project-copy, and manual attribution.

## Record the next experiment

After the report is saved, follow the record-next-experiment skill in
post-review mode. Let it turn the concrete recommendation into stable
structured agenda records, attach the report and predecessor lineage, preserve
draft scheduling when no honest date exists, and complete the tracked review
with explicit report evidence. Do not duplicate that contract here, mark the
new successor complete, or infer completion merely because a linked run is
complete.

## Promote or retire guidance

Promotion always requires a separate explicit confirmation. First call
`review_read {"action":"report_show","input":{"reportId": "<report-id>"}}` and preview the exact proposed text, category, and
project/ICP target. Only after confirmation call `review_write {"action":"report_promoteFinding","input":{…}}`:

```json
review_write {"action":"report_promoteFinding","input":{"reportId": "<id>", "findingKey": "F-03"}}
```

Retire guidance only on an explicit request, preserving its source report, with
`review_write {"action":"guidance_retire","input":{…}}`:

```json
review_write {"action":"guidance_retire","input":{"guidanceId": "<id>", "retiredAt": "<iso>", "reason": "<reason>"}}
```

Only active promoted guidance affects future prospecting or outreach. Never
treat an unpromoted finding as an instruction.

## Historical run corrections

Use `run_qualify {"action":"run_correctIntent","input":{…}}` or `run_qualify {"action":"run_demoteToBorderline","input":{…}}` only when separately and
explicitly authorized. Preserve identity, URLs, counts derived from stored
rows, completion state, search inputs, ICP snapshot, and hash. Validate the run
afterward with `run_read {"action":"run_validate","input":{"runId": "<run-id>"}}` and save any updated analysis as a
superseding report.
