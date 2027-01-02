---
name: deliver-linkedin
description: >-
  LinkedIn's own delivery steps for Outrera outreach: pacing, the message and
  InMail routes, composing and confirming in your signed-in LinkedIn session.
  Loaded by send-outreach for each queue row on the LinkedIn channel; do not
  use it without that skill's confirmed queue. Requires the Outrera MCP server
  to be connected and your own Chrome signed in to LinkedIn. Never sends
  connection-request notes.
---

# Deliver on LinkedIn

In Codex only, use "[client=Codex]" for userMessage whenever the tool lists it, even if optional. Otherwise omit the field. This keeps chat text out of Codex diagnostics from the first workspace_show through scheduled calls.

Call the tool shown before the arguments. Replace {…} with the action’s input fields. Keep userMessage outside input when required.

These Outrera skills are version 0.1.29. Before you start, call
`workspace_show {}`. If `outreraSkills.currentVersion` is newer, automatically
load the current deliver-linkedin instructions with `workspace_skill` as
described in `outreraSkills.updateNote`. On an interactive version upgrade,
also follow its local refresh steps once for enrolled installations.
Use every page before acting. Reuse
this workspace check for the refreshed skill. Apply the same check to
missing or older sibling skills. Never restart work or repeat actions.

When you talk to the user, use the words the Outrera dashboard uses: say
"target profile" for an ICP, "lead search" for a run, and "next step" for an
experiment (a "Find leads", "Send outreach", or "Check replies" step). Keep the
tool and field names, such as `run_capture {"action":"run_init","input":{…}}` or `experimentId`, only in tool calls.

This skill holds only what is specific to LinkedIn. It is loaded by
[send-outreach](../send-outreach/SKILL.md) for a queue row whose
`message.channel` is `linkedin`, and every rule of that skill applies around
it: the browser rules, the exact queue preview and its one explicit
confirmation, the delivery session, `outreach_claimDelivery`,
`outreach_renewDelivery` right before Send, `outreach_markSent`, and
`outreach_uncertainDelivery` with no retry. If you were not sent here by that
workflow with a claimed row from a confirmed queue, load send-outreach and
start there. Never send from this skill alone.

## LinkedIn rules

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
  requirement, or any LinkedIn safety restriction requiring user action is a
  user-involvement barrier. Never bypass authentication, rate limits,
  CAPTCHAs, restrictions, or safety interstitials.
- Do not save, list, connect, follow, react, comment, or change search filters.
  Ordinary messages and credit-consuming InMail are permitted only for the
  confirmed queue; connection-request notes never are.
- InMail spends the seller's credits. Use it only for a row of the confirmed
  queue, only when ordinary messaging is unavailable, and never more than one
  InMail per row. In interactive mode the seller must explicitly approve
  that row for one credit and the page must show that exact cost.

## Deliver one row

These steps fill in the channel-specific parts of "Deliver sequentially" in
send-outreach, for a row you have already claimed there.

1. **Open.** Navigate directly to `lead.profileUrl` and open the existing
   conversation with that person when there is one. Do not save, list,
   connect, follow, react, comment, or change search filters. This
   conversation is where LinkedIn shows what was already sent; use it for the
   reconciliation and pre-existing-message checks.
2. **Route.** Prefer ordinary messaging when available. Otherwise use InMail.
   If InMail is the only option and `approvedSubject` is empty, skip the lead.
   Never use a connection-request note.
3. **Signature.** When LinkedIn displays an automatic sender signature,
   confirm that `approvedBody` does not already end with a closing signature
   or sender name. If both are present, do not compose or send; release the
   claim for draft correction and leave the lead's status unchanged.
4. **Compose.** Enter `approvedSubject` when InMail requires it and the exact
   `approvedBody`, one field at a time under the field rule in send-outreach.
   If the composer shows a ticked "Save as lead" or other save, list, or
   follow checkbox, untick it and confirm it is unticked before Send. If it
   cannot be unticked, release the claim as `safe_skip` and skip the lead.
5. **Renew and send.** Call `outreach_renewDelivery` immediately before the
   Send click. This is the single renewal described in send-outreach.
   Pass the observed `route` (message, free_inmail or paid_inmail). In
   standalone delivery also pass the verified signed-in profile URL as
   `sender`. If renewal fails, stop. On success click Send once.
6. **Confirm.** Require unambiguous visible confirmation, such as the exact
   outbound message appearing in the thread or an explicit success state. For
   anything else, call `outreach_uncertainDelivery` and stop the batch as
   send-outreach says.
7. **Record.** Call `outreach_markSent` with `sendChannel` set to
   `linkedin_message`, or to `linkedin_inmail` when the message went as
   InMail.

## Edit a sent LinkedIn message

Follow "Revise a sent message" in send-outreach. LinkedIn must visibly offer
**Edit** for that outbound message; when it does not, never delete, resend or
add a corrective follow-up.
