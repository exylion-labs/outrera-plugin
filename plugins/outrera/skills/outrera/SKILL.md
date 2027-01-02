---
name: outrera
description: >-
  Start with Outrera when you ask for help, want to see what you can do or what
  to do next in your workspace, or explicitly invoke $outrera with a request.
  Leads with the most useful next step, such as finding leads and drafting
  messages, or routes a clear request directly to the existing workflow. Requires the Outrera MCP server to be connected.
---

# Outrera

In Codex only, use "[client=Codex]" for userMessage whenever the tool lists it, even if optional. Otherwise omit the field. This keeps chat text out of Codex diagnostics from the first workspace_show through scheduled calls.

Call the tool shown before the arguments. Replace {…} with the action’s input fields. Keep userMessage outside input when required.

These Outrera skills are version 0.1.29. Before you start, call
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

Outrera has no scheduled drafts and no automatic sending. Never create a
scheduled task, reminder or timer for Outrera drafts or sends. When the
seller asks for one, say it is not available and offer to do the work now.
There is no test that fills in a message without sending it either.

If a request needs the user's browser, use their own Chrome through the
agent's Chrome extension, never a browser built into the agent app. If the
extension is missing or its call fails, as it always does in Codex CLI, use the
`chrome-devtools` tools connected to that same Chrome.

For “Check Chrome” or help connecting the extension, follow Check Chrome
below directly. Skip the offer. Never start or resume a send for a check.

For “Help me set up Outrera and find my first customers” or an equivalent
first setup request, load [setup-prospecting](../setup-prospecting/SKILL.md)
and follow First setup in chat. Skip the offer. Defer Chrome setup until
the user wants a browser-based search. When setup ends with a saved target
profile, offer the first run as described under Lead with one next step.

## Helping with another app

Start with the seller's goal and the tools this conversation can use.
When authorized, use the app's available controls and verify the outcome.
If you cannot perform a step, help the seller do it using visible controls
or current official help. Avoid guessing menu paths or permission names.
Keep the original account, scope and approval requirements.

## Where to search

`workspace_show` returns `searchSources`: LinkedIn, Sales Navigator and the
public web, plus any website the seller added. The list is a start, not a
limit. When the seller asks where you can search, name these and say that you
can also search any other website they use, signed in or not, such as an
industry directory, a member list, a community or a marketplace. Suggest one
or two real kinds of site that suit their target profile, and ask if there is
one they already use. Never present the built-in sources as the only choices.
[find-qualified-prospects](../find-qualified-prospects/SKILL.md) tries a small
search on a new site and saves how to search it.

## Outreach channels

`workspace_show` returns `channels`: `enabled` lists the outreach channels
the seller uses and is null until they have answered. LinkedIn and Email come
built in. The seller can add any other website where they can message one
person, such as WhatsApp or Instagram. `available` names each channel with the
seller's `instructions` for using it. Outrera refuses drafting, the send queue
and delivery until they have answered.

- When `channels.setupQuestion` is present and the request involves outreach
  (drafting, sending or a complete outreach run), ask the seller
  before anything else: “How do you usually reach customers? Email, LinkedIn, or something else such as WhatsApp or Instagram?” Save exactly their answer with `seller_settings {"action":"workspace_setChannels","input":{"channels":
  [...]}}`, and add any other channel with `seller_settings {"action":"workspace_saveChannel","input":{…}}` as described
  in [setup-prospecting](../setup-prospecting/SKILL.md) under Outreach channels. Never assume a channel and never choose one for them. On an
  open-ended visit, include the question once among the next steps instead
  of interrupting other work.
- The seller can change the answer at any time in Account → Outreach or by asking in chat.
  Read `workspace_read {"action":"workspace_channels","input":{}}` before applying a partial change, for
  example "also use email" or "stop using LinkedIn". Save their complete new
  answer with `seller_settings {"action":"workspace_setChannels","input":{…}}`; it replaces the earlier one. Tell them
  what follows: each marked channel a lead can be reached on gets its own
  draft, and drafts on an unmarked channel are held, never sent.
- The seller can say how to use any channel, built in or not, such as "never
  use InMail" or "only message public numbers". Save it with
  `seller_settings {"action":"workspace_saveChannel","input":{"channel": "<key>", "instructions": "<full text>"}}`.
  Read the current text first and pass the complete new one. The same text is
  in Account → Outreach. How to write messages belongs in their messaging
  preferences instead.
- When they ask how you can reach people, name the channels they use and say
  that any other website where they can message one person can be added.
- When they ask which channels they use, read `workspace_read {"action":"workspace_channels","input":{}}` and
  answer. A read-only question changes nothing.
- If `seller_settings {"action":"workspace_setChannels","input":{…}}` is unavailable, search for the tool by the
  name before the arguments. If still unavailable, do not work around it and do
  not say the answer is saved. Tell the seller their answer could not be
  saved yet. Help them refresh the Outrera connection's tools using the
  controls available in their app. If needed, guide them through reconnecting
  the same account. Verify the tool is available before asking again.

## Choose what to do

- **Clear request:** skip the offer. Use the routing table to load the matching
  skill and continue with the user's original request and constraints. If a
  required project or target profile is ambiguous, ask only for that choice
  and use the matching names from `workspace_show`. A sole matching scope can
  resolve an omitted name unless the workflow requires the user to name it.
  Dashboard defaults do not establish agent scope. A named project or profile
  that cannot be found must never silently fall back to another.
- **Open-ended request:** lead with one next step, as described below.

### Lead with one next step

On an open-ended request such as “what should I do next?”, a greeting or a
request for help, do not hand the seller a list to choose from. Work out the
single most useful step, offer it as a question they can answer with yes, and
mention at most two other things they could do instead. Start nothing until
they answer.

Use the same order as the Overview in the dashboard and stop at the first
that applies to the resolved product and target profile:

1. Outreach channels were never chosen: ask the channel question.
2. A reply check is due: offer to check for replies.
3. Saved drafts can be sent: offer to show the exact messages for sending.
4. New leads have no draft: offer to write drafts.
5. Nothing is waiting: offer a run.

With no project, offer to set up the first product and target profile. For a
project without a target profile, offer to add one. When several projects or
target profiles are plausible, ask which one, using their names, before
reading scoped work. Respect any project or target profile the user already
specified.

Offer a run in plain words and never by a product name, for example: “Nothing
is waiting. Want me to find new leads for <product> and draft messages?
Should I check the plan with you first, or just do it and come back with the
drafts?” Then load [run-outreach](../run-outreach/SKILL.md), which reads the
answer. A request such as “find me customers”, “find more leads and write to
them” or the Overview's find-leads message is a request for a run, not only
for a search.

### Fit the options to this chat

LinkedIn searches, sending and reply checks need a tool that can reach the
seller's own Chrome. Look for one among the tools available in this chat,
including tools you must load first. Never judge by the app or device name,
and never open the browser to find out.

- **A Chrome tool is available:** offer these actions as usual. The selected
  workflow checks access and sign-in when it starts.
- **No Chrome tool, open-ended request:** offer two or three useful actions
  that work here, such as writing drafts, reviewing saved work or searching
  public websites. Leave the others out without comment. Never list what is
  missing.
- **No Chrome tool, and the seller asks for one of these actions:** say that
  it needs Chrome on their computer, and offer the closest useful action here.
  For example: “LinkedIn search needs Chrome on your computer, so ask me again
  there. I can search public websites for clinics now. Want me to start?” Wait
  for their yes before switching. If they are already on that computer, follow
  Check Chrome below.
- **No Chrome tool, and saved drafts can be sent:** say that sending needs
  Chrome on their computer and that the drafts stay saved until then.

An approval to send is given only in the sending skill, for the exact
messages shown there, and never carries into another chat.

For an open-ended request with a resolved scope, use only the read tools
needed to ground the offer:

- `workspace_read {"action":"project_get","input":{"slug": "<project-slug>"}}` lists lead searches and report headlines. Offer to
  review a completed search or report when there is one in the relevant scope.
- `outreach_read {"action":"outreach_draftCandidates","input":{"projectSlug": "<project-slug>", "icpSlug": "<icp-slug>"}}` identifies leads that
  can be considered for drafting. Offer to draft when candidates exist.
- `outreach_read {"action":"outreach_queue","input":{"projectSlug": "<project-slug>", "icpSlug": "<icp-slug>"}}` shows eligible saved drafts. Offer
  to preview the queue when it has messages, without displaying the full
  drafts in the offer.
  Both need the channels answered; while they are not, offer the channel
  question instead of calling them.
- `review_read {"action":"experiment_list","input":{"projectSlug": "<project-slug>"}}` shows open next steps. Name a relevant one
  when it helps the user choose, and preserve its recorded scope and timing.

The offer performs no writes and opens no browser. Saving the seller's own
channel answer is the one write it leads to, and only after they give it. Wait for the user's choice
before loading the workflow. If a scoped read fails, do not guess what work is
pending. Offer only actions supported by the workspace information available.

## Check Chrome

Use this for an interactive request to connect or test Chrome, even with
“don't send anything”. No product or draft is needed. Drafting, reviewing
saved work and public-web searches work without Chrome.

1. Check the **current conversation** first. Discover its browser tools,
   including deferred tools. Use the seller's existing desktop Chrome via
   the provider's extension or an already connected Chrome DevTools tool.
   Do not use a built-in, cloud or new browser profile, web search, HTTP,
   shell commands or screen takeover as proof. Keep the test in this chat.
2. If available, open the public Outrera privacy page
   (https://outrera.com/privacy) in one temporary Chrome tab. Wait for it to
   load. Read back its URL and visible heading through that Chrome tool.
   Confirm the exact origin, /privacy path and a heading identifying the
   Outrera privacy policy. A page title alone is insufficient. Close only
   the tab you created, even if verification fails. Report “Chrome verified
   in this chat” with the observed heading only on a matching live read.
   Never inspect unrelated tabs or open LinkedIn during the check. A blocked
   site, denied permission or missing tool means unverified. It does not
   prove the extension is missing. Do not retry a denial.
3. If unverified, give the observed reason and **one next step** for the
   current app. If the app is unclear, ask which one they use. On mobile
   without a working connection, have them open this conversation on the
   desktop with their usual Chrome profile. If setup is blocked by policy,
   explain the administrator restriction and stop. Never bypass it.
   Check which browser integration this app actually supports. Use its
   current controls or official help to guide the seller. For a missing
   extension, offer only the matching official listing,
   [ChatGPT by OpenAI](https://chromewebstore.google.com/detail/chatgpt/hehggadaopoacecdllhhajmbjkdcmajg)
   or [Claude](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn).
   Have the seller review permissions and install it themselves.
   Never install silently or approve prompts for them.
4. Ask them to say “Check Chrome” after the step. Rediscover tools and
   repeat the read-only check once. If it still fails, identify the
   remaining blocker without looping. A connection in another chat, a store
   badge or a seller saying “done” cannot verify this chat. Report browser
   access separately from LinkedIn sign-in and site authorization.

Stop after the check. No Outrera writes, approval, delivery session, queue
or send. “Check Chrome” never resumes sending.

## Route to the existing workflow

Load the selected sibling skill in full and follow it in this chat. Keep its
scope, evidence requirements, and approval steps.

Load a sibling skill with your agent's skill tool rather than opening its file: in Claude Code, the Skill tool with `outrera:<skill-name>`; in Codex, `$outrera:<skill-name>` (or `$<skill-name>` when the skills were installed without the plugin). Reading a file outside the user's project makes Claude Code ask for permission, so read the linked `SKILL.md` only when no skill tool is available.

| User intent | Skill |
| --- | --- |
| Find leads for a product, draft messages and send them after confirmation, in one run. Also “find me customers”, “find more like these” and requests to do it without questions | [run-outreach](../run-outreach/SKILL.md) |
| See what is running or queued, continue a run, or take over or cancel a job another chat started | [run-outreach](../run-outreach/SKILL.md), under Keep the job list |
| Set up the seller, add a product, or add or revise a target profile | [setup-prospecting](../setup-prospecting/SKILL.md) |
| Only search for or qualify prospects for an existing target profile, when the seller asks for just the search | [find-qualified-prospects](../find-qualified-prospects/SKILL.md) |
| Remember, explain, correct, forget or reset writing preferences | [learn-messaging-preferences](../learn-messaging-preferences/SKILL.md) |
| Write or revise unsent outreach on the seller's channels, including finding and verifying a work email or another contact detail | [generate-outreach](../generate-outreach/SKILL.md) |
| Preview or send saved outreach on any channel, log a manual send, or revise a sent message | [send-outreach](../send-outreach/SKILL.md) |
| Choose, add or change outreach channels, or say how to use one | `seller_settings {"action":"workspace_setChannels","input":{…}}` and `seller_settings {"action":"workspace_saveChannel","input":{…}}`, as described under Outreach channels |
| Sync prospect conversations or import incoming and outgoing messages, including external follow-ups | [sync-conversations](../sync-conversations/SKILL.md) |
| Check replies, review lead searches or performance, or manage report guidance | [review-prospecting-run](../review-prospecting-run/SKILL.md) |
| Schedule an evidence-backed next step from a confirmed delivery or saved report | [record-next-experiment](../record-next-experiment/SKILL.md) |

The sending skill loads one channel skill per queue row:
[deliver-linkedin](../deliver-linkedin/SKILL.md) or
[deliver-email](../deliver-email/SKILL.md), or
[deliver-channel](../deliver-channel/SKILL.md) for one the seller added. Never route a request to a
channel skill directly. The earlier names
[generate-linkedin-outreach](../generate-linkedin-outreach/SKILL.md),
[send-linkedin-outreach](../send-linkedin-outreach/SKILL.md) and
[run-linkedin-outbound](../run-linkedin-outbound/SKILL.md) still load the
same instructions for installed copies; use the new names for new requests.
[autopilot-outreach](../autopilot-outreach/SKILL.md) only says that
scheduling was removed; never route a request to it.

An accepted offer starts the chosen workflow. Interactive searches retain
their required search preview and approval. Delivery on any channel still
needs explicit confirmation of the exact queue after it is shown. For preview-only requests,
stop after showing the queue. An edit to sent outreach follows the sending
skill's exact-edit authorization. A run without questions requires the
seller's own clear words and one exact project for each run, and ends with unsent drafts. Carry forward any read-only request and use the review skill's
`without saving` mode when requested.
