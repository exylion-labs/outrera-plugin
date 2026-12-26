---
name: outrera
description: >-
  Start with Outrera when you ask for help, want to see what you can do or what
  to do next in your workspace, or explicitly invoke $outrera with a request.
  Shows relevant options or routes a clear request directly to the existing
  workflow. Requires the Outrera MCP server to be connected.
---

# Outrera

These Outrera skills are version 0.1.4. Before you start, call
`workspace_show {}`. If `outreraSkills.currentVersion` is newer, automatically
load the current outrera instructions with `workspace_skill` as
described in `outreraSkills.updateNote`. On an interactive version upgrade,
also follow its local refresh steps once for enrolled installations.
Use every page before acting. Reuse
this workspace check for the refreshed skill. Apply the same check to
missing or older sibling skills. Never restart work or repeat actions. Reuse the result for
this invocation. If Outrera is unavailable or authentication fails, report the
connection problem and stop.

Use the words the Outrera dashboard uses: say
"target profile" for an ICP, "lead search" for a run, and "next step" for an
experiment. Show names to the user and carry exact slugs and IDs into tools.

For an explicit request to populate the LinkedIn composer without sending,
use the [Autopilot](../autopilot-outreach/SKILL.md) section **Explicit
no-send composer test**. It applies equally to a saved manual draft and a
saved Autopilot draft. It requires separate acceptance of that exact preview
and a one-use composer receipt. Only the assistant with local first-party
Chrome access may perform it. Never use delivery or a scheduled job.

For Autopilot browser setup, “Check Chrome” or help connecting the extension,
load [autopilot-outreach](../autopilot-outreach/SKILL.md) and follow Guided
browser setup directly. Skip the menu. Never start or resume a send for a check.

If a request needs the user's browser, use their own Chrome through the
agent's Chrome extension, never a browser built into the agent app. If the
extension is missing or its call fails, as it always does in Codex CLI, use the
`chrome-devtools` tools connected to that same Chrome.

For a short affirmative reply such as “Yes proceed” to a single explicit
one-time InMail send question, follow the One-time InMail section of
[autopilot-outreach](../autopilot-outreach/SKILL.md) immediately. Verify
the queue receipt instead of only acknowledging the reply.

For “Help me set up Outrera and find my first customers” or an equivalent
first setup request, load [setup-prospecting](../setup-prospecting/SKILL.md)
and follow First setup in chat. Skip the menu. Defer Chrome setup until
the user wants a browser-based search.

## Choose what to do

Check workspace_show.autopilot before composing an interactive next-steps
answer. If scheduleMissing applies to the current product, include the
setupQuestion once, even when giving recommendations only. Keep the
recommendation read-only. Never substitute a vague reminder to verify
execution or a question about something else for the offer.

- **Clear request:** skip the menu. Use the routing table to load the matching
  skill and continue with the user's original request and constraints. If a
  required project or target profile is ambiguous, ask only for that choice
  and use the matching names from `workspace_show`. A sole matching scope can
  resolve an omitted name unless the workflow requires the user to name it.
  Dashboard defaults do not establish agent scope. A named project or profile
  that cannot be found must never silently fall back to another.
- **Open-ended request:** use the workspace to offer a short set of relevant
  actions, name the project or target profile where it matters, and ask what
  the user wants to do. With no project, offer to set up the first product and
  target profile. For a project without a target profile, offer to add one.
  For an existing target profile, offer a lead search and prioritize any
  pending work you can verify. When several projects or target profiles are
  plausible, offer a focused choice using their names before reading scoped
  work. Respect any project or target profile the user already specified.

For an open-ended request with a resolved scope, use only the read tools
needed to ground the menu:

- `project_get {slug}` lists lead searches and report headlines. Offer to
  review a completed search or report when there is one in the relevant scope.
- `outreach_draftCandidates {projectSlug, icpSlug}` identifies New leads that
  can be considered for drafting. Offer to draft when candidates exist.
- `outreach_queue {projectSlug, icpSlug}` shows eligible saved drafts. Offer
  to preview the queue when it has messages, without displaying the full
  drafts in the menu.
- `experiment_list {projectSlug}` shows open next steps. Name a relevant one
  when it helps the user choose, and preserve its recorded scope and timing.

The menu performs no writes and opens no browser. Wait for the user's choice
before loading the workflow. If a scoped read fails, do not guess what work is
pending. Offer only actions supported by the workspace information available.

## Proactive Autopilot setup

On a relevant “what next?” visit, include an explicit setup question
when scheduleMissing is true, even though the generic first-time offer
is false for configured sellers. This is a recommendation, never a write.
On an open-ended visit with a target profile, read `autopilot_promptStatus {}`
once. This workspace-wide check never authorizes choosing a project.

- If offer is true, require evidence the seller has reviewed drafts for
  this product and target profile. Follow the Autopilot invitation rules.
  Suggest setup only when drafting is a sensible next step
  for the resolved product and target profile. Confirm eligible New leads via
  `outreach_draftCandidates`. Skip the pitch on a generic help request, when
  scope is unclear, or when a review, reply check, blocker or approval needs
  attention. Never use another product's history to justify the suggestion.
- For first_search, help them run their first lead search. Never pitch
  scheduling during onboarding.
- For configured, read `autopilot_get {}` and show effective status. Respect
  paused or disabled strategies without pitching reactivation. When enabled,
  name the saved scheduler, days, local time and time zone. Say where
  reviews appear if verified. Never imply that a VM timer posts to ChatGPT
  or Claude. For pending, check the existing task and first run. Never propose
  a duplicate review task. For Full Autopilot check the local pickup separately. For scheduleMissing, quote scheduleSummary and end a relevant
  next-steps answer with one direct question naming the current provider,
  e.g. “Your weekday plan has no scheduler. Would you like me to connect it
  to ChatGPT here so you can review drafts privately?” Use Claude Cowork
  in Claude. A diagnosis alone is incomplete. No setup until agreement.
  Skip unrelated products, a prior decline, a request to omit suggestions,
  and an in-progress approval. Never infer omitted profiles or days from
  shortened tool output. Use the full list or leave membership unconfirmed.
  Check autopilot_plan.configChanged before reporting shortfalls. A different
  plan's completed batch cannot establish today's shortage. Never propose
  a local fallback or replace an existing job. For a configured job follow
  the Autopilot execution verification guidance using read-only evidence.
  Link today's private review only when verified and accessible to the
  seller. Distinguish a pending first run from a confirmed result. Offer to
  review ready drafts, check replies or adjust the schedule. If a read-only
  `autopilot_plan {}` shows low supply, suggest a separately approved search.
- For manual, later, or a failed check, omit the invitation and hint.

For clear requests skip this menu entirely. Let the selected skill finish
first and use its completion rule, including when called directly. Never
duplicate an offer in the same interaction or interrupt an approval.

### Setup invitation

When the conditions above hold, follow the setup invitation and answers in
[autopilot-outreach](../autopilot-outreach/SKILL.md). Reuse the status and
scoped results. Explain weekday drafts and sending after approval in one
short question. Never repeat an ignored offer within the conversation.

## Route to the existing workflow

Load the selected sibling skill in full and follow it in this chat. Keep its
scope, evidence requirements, and approval steps.

Load a sibling skill with your agent's skill tool rather than opening its file: in Claude Code, the Skill tool with `outrera:<skill-name>`; in Codex, `$outrera:<skill-name>` (or `$<skill-name>` when the skills were installed without the plugin). Reading a file outside the user's project makes Claude Code ask for permission, so read the linked `SKILL.md` only when no skill tool is available.

| User intent | Skill |
| --- | --- |
| Set up or verify ChatGPT, Codex, Claude Cowork or Claude Code scheduled drafts and optional local pickup after explicit automatic approval, including guided setup, ask for approval and send after approval, configure or pause Autopilot, review its batch or give feedback | [autopilot-outreach](../autopilot-outreach/SKILL.md) |
| Set up the seller, add a product, or add or revise a target profile | [setup-prospecting](../setup-prospecting/SKILL.md) |
| Find or qualify prospects for an existing target profile | [find-qualified-prospects](../find-qualified-prospects/SKILL.md) |
| Remember, explain, correct, forget or reset writing preferences | [learn-messaging-preferences](../learn-messaging-preferences/SKILL.md) |
| Write or revise unsent LinkedIn outreach | [generate-linkedin-outreach](../generate-linkedin-outreach/SKILL.md) |
| Preview or send saved outreach, log a manual send, or revise a sent message | [send-linkedin-outreach](../send-linkedin-outreach/SKILL.md) |
| Check replies, review lead searches or performance, or manage report guidance | [review-prospecting-run](../review-prospecting-run/SKILL.md) |
| Schedule an evidence-backed next step from a confirmed delivery or saved report | [record-next-experiment](../record-next-experiment/SKILL.md) |
| Run a complete LinkedIn outbound experiment for an existing product | [run-linkedin-outbound](../run-linkedin-outbound/SKILL.md) |

A menu selection starts the chosen workflow. Interactive searches retain
their required search preview and approval. Delivery still needs explicit
confirmation of the exact queue after it is shown. For preview-only requests,
stop after showing the queue. An edit to sent outreach follows the sending
skill's exact-edit authorization. Unattended outbound requires an explicit
request naming one project and a positive attempt count and ends with unsent
drafts. Carry forward any read-only request and use the review skill's
`without saving` mode when requested.
