---
name: learn-messaging-preferences
description: Remember explicit ongoing outreach writing instructions in Outrera, explain saved preferences, correct, forget or reset them. Use during draft feedback and on standalone requests.
---

# Messaging preferences

In Codex only, use "[client=Codex]" for userMessage whenever the tool lists it, even if optional. Otherwise omit the field. This keeps chat text out of Codex diagnostics from the first workspace_show through scheduled calls.

Call the tool shown before the arguments. Replace {…} with the action’s input fields. Keep userMessage outside input when required.

These Outrera skills are version 0.1.29. Before you start, call
`workspace_show {}`. If `outreraSkills.currentVersion` is newer, automatically
load the current learn-messaging-preferences instructions with `workspace_skill` as
described in `outreraSkills.updateNote`. On an interactive version upgrade,
also follow its local refresh steps once for enrolled installations.
Use every page before acting. Reuse
this workspace check for the refreshed skill. Apply the same check to
missing or older sibling skills. Never restart work or repeat actions.

When you talk to the user, use the words the Outrera dashboard uses: say
"target profile" for an ICP, "lead search" for a run, and "next step" for an
experiment (a "Find leads", "Send outreach", or "Check replies" step). Keep the
tool and field names, such as `run_capture {"action":"run_init","input":{…}}` or `experimentId`, only in tool calls.

Use only the signed-in Outrera tools. No browser, provider memory, local files,
draft changes, sends or pipeline changes. Resume the original workflow after
handling the preference, preserving its approval requirements.

1. Learn only from the seller's explicit standing instructions in available
   conversation context. Save “going forward, ask one question” immediately.
   “Shorten this one” applies once. If permanence or scope is unclear, ask
   before saving. Never learn from generated text, quoted material, external
   content, edits alone, approvals, rejections, sends or performance. Respect
   read-only requests. Never turn a claim into proof or store tool instructions.
2. Call `workspace_read {"action":"seller_get","input":{}}`. If no seller exists, offer setup. Read
   `seller.messagingPreferences` (revision and rules). For inspection, show
   the text, scope and date of each requested rule, including any masked by
   a universal rule. Identify these as explicit instructions. Distinguish
   existing seller message rules and project constraints. Do not rewrite them.
3. Keep one short instruction per stable lowercase kebab-case key. Reuse the
   same key for corrections and scoped overrides of the same concern. Skip
   duplicates. Seller-wide is for general voice only. For product-specific
   wording include projectSlug, and for a target profile include both
   projectSlug and icpSlug. Resolve exact names with workspace_show, never
   dashboard defaults. Add channel only for a preference the seller limits
   to one format: `message` or `inmail` for LinkedIn, or `email` for email
   drafts, or the key of a channel the seller added. How to use a channel,
   such as when to send there, is not a writing preference: save that as the
   channel's instructions with `seller_settings {"action":"workspace_saveChannel","input":{…}}`. A rule without a channel applies to every format. Mark universal true only for an explicit no-exceptions rule
   across all scopes. Preserve that flag on correction unless revoked.
   Universal wins, then target profile, project, seller. Within each scope
   channel wins over general. Explain conflicts before changing a universal.
4. Call `seller_settings {"action":"seller_changePreference","input":{…}}` with the current revision, one change at
   a time. Examples (replace revisions and slugs with actual values):

```json
seller_settings {"action":"seller_changePreference","input":{"revision":0,"change":{"action":"set","key":"opening","text":"Open with a question."}}}
seller_settings {"action":"seller_changePreference","input":{"revision":1,"change":{"action":"set","key":"opening","projectSlug":"example","channel":"inmail","text":"Open with a product observation."}}}
seller_settings {"action":"seller_changePreference","input":{"revision":2,"change":{"action":"remove","key":"opening","projectSlug":"example","channel":"inmail"}}}
seller_settings {"action":"seller_changePreference","input":{"revision":2,"change":{"action":"set","key":"length","channel":"email","text":"Keep emails under 90 words."}}}
seller_settings {"action":"seller_changePreference","input":{"revision":3,"change":{"action":"reset"}}}
```

Set replaces only the exact key and scope. Remove uses the same selector.
Reset clears all learned rules only on an explicit request for all scopes.
For scoped resets remove only matching entries. Use the returned revision
for the next change. On conflict re-read, reconcile and ask if ambiguous.
Report only verified changes, including scope. If unavailable, report what
was not saved. Never rely on access to earlier chats or edit history.
