---
name: run-linkedin-outbound
description: >-
  Earlier name of run-outreach, kept so installed copies that load it by this
  name keep working. It carries the same complete instructions: run one
  complete outreach round for one of your Outrera products, from choosing a
  target profile and searching for leads to saved drafts and, after your
  confirmation of the exact messages, sending. Prefer run-outreach for new
  requests. Requires the Outrera MCP server to be connected.
---

# Run LinkedIn Outbound (now run-outreach)

In Codex only, use "[client=Codex]" for userMessage whenever the tool lists it, even if optional. Otherwise omit the field. This keeps chat text out of Codex diagnostics from the first workspace_show through scheduled calls.

Call the tool shown before the arguments. Replace {…} with the action’s input fields. Keep userMessage outside input when required.

These Outrera skills are version 0.1.29. Before you start, call
`workspace_show {}`. If `outreraSkills.currentVersion` is newer, automatically
load the current run-linkedin-outbound instructions with `workspace_skill` as
described in `outreraSkills.updateNote`. On an interactive version upgrade,
also follow its local refresh steps once for enrolled installations.
Use every page before acting. Reuse
this workspace check for the refreshed skill. Apply the same check to
missing or older sibling skills. Never restart work or repeat actions.

When you talk to the user, use the words the Outrera dashboard uses: say
"target profile" for an ICP, "lead search" for a run, and "next step" for an
experiment (a "Find leads", "Send outreach", or "Check replies" step). Keep the
tool and field names, such as `run_capture {"action":"run_init","input":{…}}` or `experimentId`, only in tool calls.

This skill was renamed run-outreach when it stopped being limited to LinkedIn
and to new target profiles. The complete current instructions follow on this
page and the pages after it. Follow them as written; there is nothing else to
load for the run itself. They still start by calling `workspace_show {}`.

# Run Outreach

In Codex only, use "[client=Codex]" for userMessage whenever the tool lists it, even if optional. Otherwise omit the field. This keeps chat text out of Codex diagnostics from the first workspace_show through scheduled calls.

Call the tool shown before the arguments. Replace {…} with the action’s input fields. Keep userMessage outside input when required.

These Outrera skills are version 0.1.29. Before you start, call
`workspace_show {}`. If `outreraSkills.currentVersion` is newer, automatically
load the current run-outreach instructions with `workspace_skill` as
described in `outreraSkills.updateNote`. On an interactive version upgrade,
also follow its local refresh steps once for enrolled installations.
Use every page before acting. Reuse
this workspace check for the refreshed skill. Apply the same check to
missing or older sibling skills. Never restart work or repeat actions.

When you talk to the user, use the words the Outrera dashboard uses: say
"target profile" for an ICP, "lead search" for a run, and "next step" for an
experiment (a "Find leads", "Send outreach", or "Check replies" step). Keep the
tool and field names, such as `run_capture {"action":"run_init","input":{…}}` or `experimentId`, only in tool calls.
Never say "attended", "unattended", "interactive" or "mode" to the seller.

One run is one round: one target profile, one lead search, a draft for every
qualified lead, and sending after the seller confirms the exact messages.

Coordinate the existing Outrera workflows without duplicating their contracts.
Outrera, reached only through the Outrera tools, is the source of truth. If the
Outrera MCP server is not connected or a tool reports the service unavailable,
stop and report the failure; never keep prospecting data anywhere else as a
fallback.

When the seller gives explicit ongoing writing feedback or asks to manage
preferences, invoke the learn-messaging-preferences skill immediately, then
resume here. Respect read-only requests. A one-off edit, approval or send
does not establish a rule. Saving a preference never authorizes a draft
change or delivery.

Outrera has no scheduled drafts and no automatic sending. Never create a
scheduled task, reminder or timer for any part of a run.

## Load authoritative workflows

Before taking any task action, load these sibling skills completely. Load a sibling skill with your agent's skill tool rather than opening its file: in Claude Code, the Skill tool with `outrera:<skill-name>`; in Codex, `$outrera:<skill-name>` (or `$<skill-name>` when the skills were installed without the plugin). Reading a file outside the user's project makes Claude Code ask for permission, so read the linked `SKILL.md` only when no skill tool is available.

- [`setup-prospecting`](../setup-prospecting/SKILL.md)
- [`find-qualified-prospects`](../find-qualified-prospects/SKILL.md)
- [`generate-outreach`](../generate-outreach/SKILL.md)
- [`send-outreach`](../send-outreach/SKILL.md)
- [`record-next-experiment`](../record-next-experiment/SKILL.md)

Treat those skills and the LinkedIn browser rules below as authoritative.
Follow their current preconditions, data contracts, validation, evidence,
browser, failure, and completion rules. Do not reproduce, weaken, or bypass
them here.

During qualification, follow find-qualified-prospects for each assessment.
Keep the identifying page and available direct evidence links in
`sourceUrls`, with observed titles in `sourceLabels`, including for borderline
results. Check that these survive the cumulative checkpoint before finalizing.

## LinkedIn browser rules

Before first accessing LinkedIn or Sales Navigator in this conversation,
tell the seller: “Your agent uses your signed-in browser. LinkedIn may
restrict your account for automated activity.” Wait for their explicit
choice to continue before opening either site, even for read-only work.
Combine this with an existing approval question when possible. Channel
selection alone never grants browser access. Skip the notice for public
web and email work. Never infer consent in a run without questions: ask
before it starts, or search public websites instead.

- Do all LinkedIn work in the user's existing Chrome profile that is already
  signed in to LinkedIn Sales Navigator. Use whichever browser control your
  agent has for that browser, in this order of preference:
  1. The agent's own extension in that Chrome: Claude in Chrome (in Claude), or
     the Chrome plugin with the ChatGPT extension (in Codex). Never use a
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
     or this is a run without questions with no one to ask, do not use it; report
     the exact browser barrier instead. Confirm each result with a fresh
     snapshot or screenshot.
- Never launch a separate, fresh, or headless browser profile or another
  browser worker. If no browser control reaches a Chrome profile signed in to
  LinkedIn Sales Navigator, or it is unhealthy, stop and report the exact
  browser barrier.
- When Claude in Chrome reports that the browser extension is not connected, do
  not keep retrying.
  In interactive chat, check the app's current browser controls. Guide the
  seller through reconnecting the official extension in the
  same local Chrome profile and assistant account. Check the connection
  once more after they confirm. In unattended work, report the issue and stop.
- Run this browser-active workflow as one top-level task. Do not delegate
  browser controls to a subagent. Never run browser work in parallel: keep
  every browser stage, and every round, serialized in this one task and one
  browser session.
- Treat the Chrome profile, LinkedIn authentication, account, cookies, CAPTCHA
  state, safety controls, and rate limits as shared by every browser task.
- Pace LinkedIn conservatively. After a navigation that fetches new LinkedIn
  server data finishes, wait a newly randomized 10–20-second interval before
  starting the next such navigation. This includes search pages, result
  profiles, activity views, company pages, Jobs pages and listings, and
  conversations. Local snapshots, DOM reads, and scrolling over already-loaded
  content are exempt. Never overlap or pre-open server-fetching navigations to
  defeat the interval.
- Treat a visible ordinary `Too Many Requests` response as recoverable. Stop
  issuing LinkedIn requests, cancel any still-pending navigation, close
  disposable research tabs, and preserve the one immutable search tab when the
  prospecting workflow has one. Before cooling down, prospecting must
  checkpoint and validate its complete contiguous prefix; never count an
  unfinished result. Wait 15 minutes before the first verification attempt,
  then 1 hour, 4 hours, 12 hours, and 24 hours after each later failed
  verification attempt; keep using 24 hours for subsequent failures. Use a
  yielded or recurring wait that keeps the top-level task alive and can report
  status, never a blocking sleep or busy poll. Additional rate-limit signals
  observed while the current wait is active are debounced: they neither start
  another timer nor advance the backoff step. After each wait, make exactly one
  normal visible verification navigation. On success, reset the backoff to its
  first step and resume from durable Outrera state. On another ordinary rate
  limit, advance one step and wait again.
- When LinkedIn displays an explicit temporary account restriction with a
  duration and no required user action, wait that displayed duration before one
  verification attempt; use 24 hours when no duration is shown. If the task is
  interrupted during a recoverable wait, the next invocation resumes from its
  durable Outrera checkpoint and starts a fresh backoff sequence.
- CAPTCHA, identity verification, authentication failure, an appeal
  requirement, or any safety restriction requiring user action is a
  user-involvement barrier. Never bypass authentication, rate limits, CAPTCHAs,
  restrictions, or safety interstitials.
- Navigation and read-only profile inspection are permitted. Limit script
  evaluation to read-only inspection or scrolling; never mutate LinkedIn state
  through injected DOM code, manufactured URLs, or edited query parameters.
- Do not save, list, connect, follow, react, or comment. Do not send messages
  except through the send-outreach skill after its exact queue
  preview and explicit confirmation. Never send connection-request notes.
- Only the search-discovery mode of find-qualified-prospects may build and
  refine a fresh, unsaved search before its required preview. Once the search
  is approved (directly, through this skill's combined preview, or through an
  explicitly unattended launch after the same preview is recorded for audit),
  its final URL, filters, sorting, and result boundary are immutable.

## Keep the job list

Outrera keeps a list of outreach jobs for the workspace, shared by all of the
seller's chats. One job is one run for one exact product. The seller may ask
for several runs at once, for example two target profiles for one product and
one for another, or several rounds: each is its own job.

- When the seller asks for a run, add its job before any other work:
  `job_manage {"action":"job_add","input":{"projectSlug": "<project-slug>", "request": "<the seller's words for this run>"}}`,
  with `icpSlug` when they named a saved target profile. Add one job per run,
  in the order the seller gave them, and pass the `chatKey` the first call
  returned to every later one. Tell the seller what is on the list.
- Work this chat's jobs one at a time, in that order, until none is left.
  Pass each job's `jobId` and this chat's `chatKey` to the
  find-qualified-prospects skill. It takes the hold on the seller's signed-in
  browser and waits for it when another job has it. Waiting is not a question
  and not a failure: tell the seller once and keep the task alive.
- Name each change of phase. Before the search the prospecting skill calls
  `job_manage {"action":"job_work","input":{…}}` with `"phase": "searching"` and the source as `via`. Before
  drafting, call
  `job_manage {"action":"job_work","input":{"jobId": "<job-id>", "chatKey": "<chat-key>", "phase": "drafting"}}`,
  which frees the browser for the next job. When you send this job's drafts,
  pass `jobId` and `chatKey` to `outreach_beginDeliverySession`, which makes
  sending the job's next phase.
- Finish every job with `job_manage {"action":"job_finish","input":{…}}`: `"outcome": "done"` and the `runId` at
  the round's stopping point, `needs_seller` or `paused` with the reason when
  it stops, `failed` or `cancelled` otherwise. A halt that needs the seller
  finishes only the job that hit it. The later jobs stay queued.
- On “continue”, call `workspace_read {"action":"job_list","input":{"chatKey": "<chat-key>"}}` and go on with this
  chat's unfinished jobs, each from its run's saved position.
- When the seller asks what is running or queued, call `workspace_read {"action":"job_list","input":{}}` and
  report every job with its status, whichever chat added it. Reading takes no
  job.

Job calls record the request and the hold only. They are not prospecting
records and are allowed before the plan is approved. If the seller declines
the plan, finish the job as `cancelled`.

Work only jobs this chat added. A job another chat added stays with that
chat, even when it has stopped. Only when the seller asks this chat to take a
job over, call `job_manage {"action":"job_work","input":{…}}` for it with `"takeOver": true`. If Outrera answers
that another chat is still working it, tell the seller when it was last
active and ask them to confirm. Only after their yes, call again with
`"takeOverWhileActive": true`. Continue from the run's saved position. For a
job that was sending, show the exact messages and get the seller's
confirmation again before anything is sent. To cancel another chat's job at
the seller's request, call `job_manage {"action":"job_finish","input":{…}}` with `"outcome": "cancelled"`, the
reason and `"sellerAsked": true`.

If `job_manage {"action":"job_add","input":{…}}` or `job_manage {"action":"job_work","input":{…}}` is missing, stop before any browser work. Use
your app's tool search if available. Search by the tool name before the
arguments. Both calls can use the same tool. Only if
either is still missing, ask the seller to refresh Outrera's tools in their
assistant's settings (in ChatGPT, Settings → Plugins → Outrera → Refresh tools)
and reply “continue” in this chat. Check again when they reply. Resume the
original request only when both calls are available. The browser hold is
still required.

## Choose how to run

A run either checks with the seller at each decision or asks nothing after it
starts. Internally these are interactive and unattended; the seller only
hears plain words.

When you offer a run, or the request does not say which the seller wants, ask
this one question: “Should I check the plan with you first, or just do it and
come back with the drafts?”

- “Check with me”, a plain “yes”, or anything unclear means interactive.
- Unattended needs the seller's own clear words in the current request or in
  their answer to that question, such as “just do it”, “don't ask me”,
  “without asking”, “while I'm away”, “overnight” or “unattended”. Do not infer
  it from a request merely to work quickly, continue for a long time, or avoid
  unnecessary questions. A message handed over from the dashboard that names
  no preference is not such a request: ask the question.

Unattended runs one round unless the seller gives a positive number of
rounds. Do not impose a maximum. Each run requires one exact project. When
the seller names several runs, each is its own job (see Keep the job list),
and everything below applies to each run in turn.

### Ask everything before an unattended run starts

Unattended means no questions after the start, so settle these first, in one
message when you can:

- which product, when the workspace has several and none was named;
- the outreach channels, when `workspace_show` returns `channels.setupQuestion`:
  ask and save exactly the seller's answer with `seller_settings {"action":"workspace_setChannels","input":{…}}`. Never
  choose a channel for them;
- LinkedIn access, when the search would use LinkedIn or Sales Navigator: give
  the notice in the LinkedIn browser rules and wait for their choice. If they
  decline or do not answer, search public websites instead.

A target profile is optional. Do not ask for one.

Treat the unattended launch request as caller-owned authorization for all of
the following within that exact project and number of rounds:

- choose a saved target profile, or persist one newly derived target profile,
  for each round, together with its immutable search package;
- review the complete accessible cohort without numeric truncation and save
  every eligible draft on the channels the seller uses;
- repeat draft generation while it makes progress until no eligible lead lacks
  a saved draft.

The number of rounds is a ceiling, not a success target. Number rounds from 1
through the requested count; a round that fails or cannot finish still
consumes its slot. Do not add review or replacement limits that the seller did
not supply. Keep all rounds sequential in this top-level task and the same
browser session. Never split them into parallel tasks or browser workers.

Keep one unattended round active through exhaustive qualification and draft
completion. A prospecting checkpoint preserves that round; it never consumes
the round or permits the task to pause or return a final response. Resume
immediately from the prospecting run's returned `nextSourcePosition` until the
authoritative prospecting skill reaches a permitted terminal state.

Unattended authorization never permits delivery. Do not invoke the
send-outreach skill, begin a delivery session, open a LinkedIn
conversation or compose surface, open a mail account, consume InMail credits,
send a message, or change a lead's pipeline status. Leave every generated
message unsent and every eligible lead New so a later, separately invoked
sending workflow can preview and request approval for its exact queue.

## Choose the target profile

Resolve one exact, complete product project (use `workspace_read {"action":"project_list","input":{}}` and
`workspace_read {"action":"project_get","input":{"slug": "<project-slug>"}}`). Inspect its seller context
(`workspace_read {"action":"seller_get","input":{}}`), every existing ICP (`workspace_read {"action":"icp_get","input":{…}}`) and prospecting run
(`run_read {"action":"run_show","input":{…}}`), saved reports (`review_read {"action":"report_list","input":{"projectSlug": "<project-slug>"}}`,
`review_read {"action":"report_show","input":{…}}`), and active guidance
(`review_read {"action":"guidance_list","input":{"projectSlug": "<project-slug>"}}`). Also call
`review_read {"action":"experiment_list","input":{"projectSlug": "<project-slug>", "includeClosed": true}}`.

- **Interactive:** ask “Which target profile?” and list the saved ones by
  name, followed by “a new one”. Skip the question when the request already
  names one. With exactly one saved, propose it and still offer “a new one”.
  With none saved, say so and define a new one with the seller.
- **Unattended:** use the target profile the request names. Otherwise choose
  one yourself for each round and record why in the audit preview: prefer a
  saved target profile whose completed searches produced qualified leads and
  whose reports and guidance do not argue against it, when a search that
  differs from its earlier ones is still available. Otherwise derive a new
  one. Never ask.

### A saved target profile

Use it exactly as stored. Never alter, rename or overwrite it for a run.
Read its earlier lead searches and design one that differs from each of them
in source, filters, keywords, geography or period, so the round reaches
people those searches did not. If no such search remains, say so in
interactive mode and offer a new target profile; in unattended mode derive a
new one for that round.

A search on a saved target profile needs no reservation. Pass an
`experimentId` to the prospecting skill only when an open next step the seller
selected describes this exact search; never attach work to a merely similar
or unstructured item.

### A new target profile

Reuse an explicitly selected open agenda item only when its structured proposal
snapshot describes this exact experiment; never attach work to a merely similar
or unstructured item.

Call `review_read {"action":"experiment_prospectingContext","input":{"projectSlug": "<project-slug>"}}` and
retain its revision. Compare both stored ICPs and every non-cancelled proposal
reservation it returns, including completed historical experiments.

Derive one falsifiable lead ICP that is materially different from every prior
ICP in the project. Compare account segment, buyer role, must-haves,
exclusions, and intent hypothesis, not only its name or filters. Never reuse,
overwrite, or cosmetically rename an existing ICP. In unattended mode, reload
this context at the start of every round so earlier rounds in the same
request become comparison evidence. Stop early before browser work if
the available evidence supports neither a genuinely new target profile nor
another search on a saved one.

Unless an exact structured reservation was explicitly selected, before browser
work atomically call `review_write {"action":"experiment_reserveProspecting","input":{…}}` with the context revision,
stable experiment and planned ICP slugs, human-readable description, and a
structured proposal snapshot containing account segments, buyer roles,
must-haves, exclusions, and intent hypothesis. This draft agenda record is the
only pre-approval write. If the tool reports a stale revision, reload the
context, repeat the material-difference comparison, and reserve again. An
identical open proposal fingerprint is non-overridable.

Revise a semantically overlapping proposal by default. Proceed with an overlap
only after the user explicitly approves a concise material-difference rationale
against each compared experiment. Unattended authorization never supplies this
approval: cancel the affected reservation when one exists (`review_write {"action":"experiment_update","input":{…}}`),
record a concise outcome note, consume the round, and continue with the next
numbered round. Include current-context experiment IDs as
`overlapResolutions` only for an interactive, user-approved overlap; never
invent approval or reuse evidence from an older revision:

```json
{
  "overlapResolutions": [
    {
      "experimentId": "<current-context experiment UUID>",
      "rationale": "<user-approved material difference>",
      "approvedAt": "<current ISO 8601 timestamp>"
    }
  ]
}
```

Treat completed proposals as historical comparison evidence even though only
`draft`, `planned`, and `in_progress` proposals block an identical active
fingerprint.

## Choose where to search

Use the source the seller named, including any website that is not built in:
find-qualified-prospects tries a small search there first and saves how to
search it. `searchSources` in `workspace_show` lists the ones saved, with the
seller's instructions. Otherwise, when you may ask, suggest where people who
fit this target profile are listed and what each place is good for. When you
may not ask:

- search LinkedIn or Sales Navigator only when a tool in this chat reaches the
  seller's own Chrome and the seller agreed to the LinkedIn notice;
- search public websites in every other case. Never add a new site in a run
  that asks nothing.

Judge by the tools available in this chat, never by the app or device name,
and never open the browser to find out. Name the source in the plan. Without
a tool that reaches the seller's Chrome the run still searches public
websites and saves drafts; sending then waits until the seller asks from a
chat on their computer.

## Preflight through the prospect skill

Follow the preflight of the find-qualified-prospects skill for the chosen
source, with the stored or draft ICP, a lead search, and the complete
accessible cohort. Require it to return the exact proposed search package, or
for public websites the criteria, queries and run name, without an Outrera
write. Do not restate or independently implement its filter construction,
sampling, boundary, or failure rules.

## Approve the plan

Preview all of the following together:

- the target profile; for a new one, how it differs materially from each
  prior one; for a saved one, how this search differs from its earlier ones;
- the source, and the exact search URL, keywords, sort order and filter
  selections, or the criteria, queries and lookback window for public websites;
- the headline total, accessible result boundary, and review workload;
- the channels drafts will be written for, from `channels.enabled`;
- the run name and the fact that approval will, for a new target profile,
  create it, then run the search and automatically save unsent drafts after a
  successful complete run. Say that nothing is sent without a second
  confirmation of the exact messages.

In interactive mode, require explicit approval of that preview before any ICP,
run, lead, or draft write. Disclose an existing draft reservation. Search
preflight is not approval. If the user declines, cancel any reservation with
a concise outcome note and stop.

In unattended mode, emit the same complete preview as an audit record without
waiting for a response. Pass the exact project, the positive number of rounds,
and the current round number as caller-owned unattended authorization to the
find-qualified-prospects skill. The launch authorization replaces only this
combined approval; after the audit preview, freeze the returned search package
and ICP definition as immutable inputs.

For a new target profile, schedule the reserved agenda item before run
initialization (`review_write {"action":"experiment_update","input":{…}}`). Use timing supplied by the user; when no
due date was supplied, preview and use the current date because execution is
beginning now. Retain the experiment ID for the authoritative handoffs.

## Execute the authoritative handoffs

Perform the stages in this order:

1. For a new target profile only, follow the setup-prospecting skill to
   persist the approved definition as a new, complete ICP (`targeting_save {"action":"icp_save","input":{…}}`). Do not
   alter an existing ICP.
2. For a new target profile only, update the reserved experiment
   (`review_write {"action":"experiment_update","input":{…}}`) to link the stored ICP, clear its `plannedIcpSlug`,
   and set it to `planned` with the approved due date.
3. Resume the find-qualified-prospects skill with the authorized project,
   complete stored ICP, unchanged preflight package, and the agenda experiment
   ID when there is one. Pass through either the interactive combined approval
   or the caller-owned unattended authorization so it does not request
   duplicate search approval. Its existing run interface (`run_capture {"action":"run_init","input":{…}}`,
   `run_capture {"action":"run_initLinkedin","input":{…}}` or `run_capture {"action":"run_initPublic","input":{…}}`, and the run tools it names)
   persists the search and links the run to its experiment. Keep the
   `experimentId` the run returns.
4. Continue only when the exhaustive run finalizes as `complete` and passes its
   final validation (`run_read {"action":"run_validate","input":{…}}` without `allowInProgress`). Stop before
   drafting when the run remains in progress or finalizes as `partial`.
5. Follow the generate-outreach skill for the exact project and target
   profile. Let that workflow save all currently eligible unsent drafts
   automatically, one for each channel the seller uses that a lead can be
   reached on. Never add or drop a channel yourself.
6. In interactive mode only, follow the send-outreach skill for the
   exact project and ICP queue, including any older eligible drafts returned in
   that scope. Never activate or otherwise change dashboard context
   (`workspace_setup {"action":"workspace_setActiveContext","input":{…}}`) for an agent workflow.
7. After that delivery session ends with one or more confirmed or reconciled
   sends, follow the record-next-experiment skill in post-delivery mode with
   the exact session ID, confirmed message IDs, result run ID, remaining queue
   count, and fence status. Let it schedule the immutable reply-review cohort
   and decide whether the current experiment can close.

Report meaningful progress in the seller's terms during a long search, such
as “I've reviewed 40 of 120 leads and found 3 strong matches so far”. A
progress line is never a question.

## Complete unattended drafts or protect the interactive send gate

In unattended mode, inspect the result of each draft-generation pass. The
remaining eligible count is the number of leads returned by
`outreach_read {"action":"outreach_draftCandidates","input":{"projectSlug": "<project-slug>", "icpSlug":
"<icp-slug>"}}` after the pass. Repeat the authoritative generation workflow
only while that count is positive and the pass saved at least one new draft.
Do not write or save a draft outside the generate-outreach workflow
and its quality rules, delete an existing message, or change eligibility to
force progress.

Treat the round as draft-complete when the remaining eligible count reaches
zero. A complete run with no eligible leads is a successful zero-draft
outcome. If a pass makes no progress or a systemic failure leaves eligible
leads without drafts, consume the round, leave its agenda item open, report
every missing draft or stop reason, and continue later rounds only when the
failure is isolated. Read and present the exact project/ICP queue
(`outreach_read {"action":"outreach_queue","input":{"projectSlug": "<project-slug>", "icpSlug": "<icp-slug>"}}`)
as an unsent audit snapshot without invoking the sending workflow.

In interactive mode, present the exact complete queue using the
send-outreach skill and freeze it before opening any compose surface.
Require a second explicit confirmation covering that queue; the earlier plan
approval never authorizes sending. If the user declines or does not provide
send confirmation, stop with the drafts saved and unsent and leave lead
pipeline states unchanged. Report an empty queue without requesting
confirmation. Delegate every approved delivery, reconciliation, pipeline
update, and failure decision to the send-outreach skill without
modifying its queue or text.
Do not create a reply review for an empty queue, a declined send, or a session
with no confirmed deliveries. Do not pre-create a speculative outreach or
prospecting test; the scheduled reply review will record that evidence-backed
successor later.

When no tool in this chat reaches the seller's Chrome, do not start the
sending workflow. Say the drafts are saved and that sending needs Chrome on
their computer, and stop there.

## Continue or halt an unattended run

Use best-effort continuation only for isolated failures. Report lead-specific
draft skips, stalled draft generation, partial runs, and other safe
round-local failures; leave their durable records in the state required by
the authoritative sibling skill and consume the round.

Do not classify elapsed time, context compaction, token or turn boundaries,
cohort size, checkpoints, or meaningful progress as round-local failures.
While an exhaustive run remains safely actionable with a non-null
`nextSourcePosition`, continue the same round instead of reporting or ending
it.

A visible ordinary `Too Many Requests` response or a timed temporary
restriction requiring no user action follows the pacing and recoverable
rate-limit backoff above; it does not halt the run, consume the round, or
finalize the active prospecting run as `partial`. After a successful
verification attempt, reset the backoff and continue the same round from its
durable Outrera position.

Halt the entire unattended run for authentication loss, CAPTCHA, identity
verification, appeal-required or other LinkedIn safety warnings requiring user
action, browser failure, an unavailable Outrera MCP server, a data-integrity
failure, or a systemic draft-saving failure. Never bypass a shared safety
control. Say exactly what the seller needs to do, and that saying “continue”
resumes from where it stopped. Stop early when neither a new target profile
nor another search on a saved one remains.

## Complete

After an authorized workflow reaches its intended stopping point, explicitly
complete the round's agenda item (`review_write {"action":"experiment_complete","input":{…}}`) with the result run
ID and a concise outcome note. In unattended mode, draft completion is the
intended stopping point; delivery is a separate future workflow. A
legitimately zero-draft outcome is complete when no eligible lead remains. In
interactive mode, an empty queue is also a completed outcome. If the user
declines sending interactively or another required stage remains in either
mode, leave the item open and report its current state; a completed
prospecting run alone does not complete the round.
In interactive mode after confirmed delivery, delegate this completion
decision to the record-next-experiment skill: partial confirmed sends receive
their own scheduled reply review while the source item remains open until
required delivery work and fences are cleared.

Lead with the outcome. Report each round's number and outcome, target profile
and whether it was saved or new, run identity and counts, qualified-lead
yield, drafts saved by channel, remaining eligible count, unchanged dashboard
context, exact unsent queue scope, skips, and limitations. Include confirmed
sends and delivery reconciliation only for interactive mode. Do not check
replies or judge campaign response in the same invocation; route later
learning to the review-prospecting-run skill.

For an unattended run, finish with requested, attempted, completed, failed,
and unstarted totals plus the shared halt reason when applicable, and close
in the seller's words, for example: “Done. 120 leads reviewed for <target
profile>, 12 strong matches, 19 drafts saved. Nothing was sent. Say ‘send
them’ to review and send.” Ask nothing else.

## Offer another round

In interactive mode only, after the round reaches its stopping point and its
report is given, ask once: “Want more leads like these?” Name the target
profile. Skip the question when the run halted on a barrier, a fence is
unresolved, or the seller declined the plan.

A yes starts another round on the same target profile, as described under
A saved target profile: design a search that differs from the earlier ones,
show the plan and wait for approval as before. The yes approves another
round, never a search the seller has not seen and never a send. If no
different search remains, say so and offer a new target profile instead.
Never repeat the question after a no.
