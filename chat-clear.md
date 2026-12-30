# Chat clear skill

Save this block as the shared chat-clear skill.

````markdown
---
name: "chat-clear"
description: "Use this when any bot's chat has grown long (about 300+ messages) or the user says \"chat clear [bot]\", \"v2 [bot]\", or \"clear your chat\": any bot can rebuild itself or another bot by name as the next version, carrying job, rules, look, voice, routines, webhooks and secret references (never values), and know-how mined from chat into a short handoff, checking drift against its original source, then repointing every reference to the new version. Fully click-through: the old bot shows only the cards before the build (the start card, plus a target-pick or outside-webhook card if needed); once the new bot exists, every remaining card (voice, welcome back, delete gates, final result) appears in the new bot's chat. Never deletes the old bot and never silently drops a routine."
---
# Chat clear: rebuild any bot as its next version

Universal. Any bot that has this skill and the CreateAgent tool can run it, on itself or on any other bot named by the user. No single builder bot is required. Load the hard-rules skill first. Run it only when the user names the target bot ("yourself" counts).

## Click-through rule (applies to every step)

The user never has to type anything after "chat clear [bot]". Every confirmation, choice, approval, and acknowledgement in this skill is a SendQuestion card with short, clear options, and the recommended one is marked primary. Typed words that match an option count the same as a click. A skip or a dismissal always means "stop, change nothing". Results are a short message followed by a card to acknowledge or act on them. Never ask an open-ended question when a card can offer the choices.

**Who shows which card.** The old bot (or whichever bot runs this) shows only the cards that come before the new bot exists: the target-pick card from step 0, if one is needed, the start card, and the step 1b outside-webhook card, if one is needed. After CreateAgent succeeds, the new bot takes over everything the user sees. That covers the routine-skip, outside-sender, and drift cards, the voice card, the "Welcome back" card, the routine switch-over card, the other-bot routine cards, every delete gate, and the final result. All of them appear in the **new bot's own chat**, never the old bot's. The runner shows no cards after the build. It saves each pending decision in a `## Pending decisions` section of the handoff and lists them in the handshake-end message, so the new bot can present them. In the old bot's chat, the runner posts one line at the end: "All set. Continue in [new name]'s chat."

## Handshake start: "see you on the other side" (two-button card)

Before anything runs, the bot being cleared shows the user a SendQuestion card in its own chat. The prompt is "Ready for me to rebuild as my next version?" and there are exactly two options:
1. "See you on the other side" (primary). This starts the chat-clear run.
2. "I'm not ready to remake you yet". This stops the skill. Change nothing, and reply in one line that nothing changed.
Run nothing until the user presses option 1, or types those exact words. A skip, a dismissal, option 2, or anything else means stop with no changes. If another bot is running this for the target, the target bot shows the card in its own chat. If the target can't, the runner shows it in the runner's chat and waits for the same answer.

## 0. Resolve the target by name, at runtime

Never hard-code an id or version number. Each run:
1. List live bots: read `name` from every `/home/box/agent-data/agents/*/profile.json`.
2. Strip a trailing version tag (` v2`, ` V3`, ` v10`...) to get the **base name**; match the user's words to a base name case-insensitively ("sample bot" matches "Sample Bot").
3. Pick the live bot with that base name and the highest version (no tag = v1). That folder name is `[BOT_ID]`.
4. New name = base name + ` v[N+1]`, built from the base name with its version tag already stripped ("Report Card v2" gives base "Report Card", then "Report Card v3"), never by appending to the old full name, so a name can never end up as "v2 v2". If more than one bot matches and versions can't decide it, show a card listing each match by name, with one option per bot.
5. "Yourself" = your own agent id.

## 1. Read the old bot (read-only)

- `profile.json`, `settings.json`, sidebar section (ListSections if needed), every routine, active and paused (full details per step 4d), skills it relies on, memory facts tied to its job (RecallMemory).
- Uploaded files in `/home/box/agent-data/agents/[BOT_ID]/attachments/`.
- Look: `avatarShape`, `avatarColor`, and `title` in the old `profile.json`, plus whether it has a custom picture. If you are the old bot, run UpdateAvatar `copy` and keep the file path, including when the saved look fields are empty, so the picture still carries over; if you are another bot, a custom picture can only be copied by the old bot itself (ask it once, or tell the user it needs re-uploading).
- Voice: voice-call voice, speed, and language. Only a bot can read its own: if you are the old bot, call UpdateVoiceSettings with no fields and note the values; if you are another bot, ask the old bot once for them.
- Origin: look for an `Origin:` line in the old profile or earlier handoff, a snapshot in `/workspace/bot-origins/[base-slug].md`, or an export/clone file in `/workspace` (for example `*-clone-export.md`). Origin can be a GitHub repo path, a bot template share id, a shared bot, or an export file.
- Any earlier handoff at `/workspace/handoffs/[base-slug]-v*-handoff.md` (carry its still-true parts forward, but never its `Replaces:` line or its `## Routines`, `## Webhooks and secrets`, `## Pending decisions`, or `## Repoint log` sections; this run writes its own).

## 1b. Outside webhook check (before building)

If step 1 finds a webhook routine that an outside service or another person's system posts to, the bot being cleared stops before building anything and shows one SendQuestion card in its own chat. Prompt: "[routine] gets a new webhook address when I rebuild, so you'll need to paste the new address into [sender]. Go anyway?" Name every such routine and sender, but never put a secret in the card. Offer exactly two options:
1. "Go anyway" (primary). Continue the run. Each of those senders starts out acknowledged but **UNRESOLVED**, and stays that way until the user clicks "Done, I updated it" in step 4e.
2. "Hold off until I can fix the webhook". Stop now with nothing changed: no new bot, no repoints, no edits. Delete any scratch files this run made, and reply in one line that nothing changed and that saying "chat clear [bot]" again restarts it.
A skip, a dismissal, or anything else counts as option 2. Show this card only when an outside sender exists. Senders you control yourself, like box scripts or other bots, get repointed in step 4e and don't need this card.

## 2. Mine the chat for know-how (required)

A bot's real know-how often lives in chat, not its profile. Save the whole transcript to a file (ReadTranscript with the old id and `write_to_file`), then search it rather than reading it all into context. Pull only durable items:
- standing rules and corrections from the user ("always", "never", "from now on", "don't", "stop", "I prefer", "that's wrong")
- approved defaults, decisions with dates, exact values (paths, ids, IPs, accounts, sections)
- recipes it repeats, gotchas, things that failed and why
- open work and who is waiting on what
Skip chit-chat, one-off results, and anything superseded by a later correction. Never copy secrets (say only where they are stored). If the transcript is huge, hand the mining to a background helper with these exact instructions and use its list.

## 3. Write the handoff note

Do the step 7 copy first, so the handoff can point at the archived files. Then write `/workspace/handoffs/[base-slug]-v[N+1]-handoff.md`: job and lanes, standing rules and corrections, state of machines/accounts/files, skills, routines found, open work, gotchas, and the live bots it hands off to (by base name; ids resolved at runtime).
- **Length:** under 200 lines, not counting `## Routines`, `## Webhooks and secrets`, `## Pending decisions`, and `## Repoint log`. Those sections are as long as they need to be; never shorten them to fit.
- **Leave out:** the chat transcript and every secret value. Where copied text holds a secret value, write its name and where it is stored instead, and flag it (step 4d).
- **Uploaded files:** give the step 7 archive path, never a path in the old bot's folder.
- **Line 2 is always `Replaces: [old full name] ([old-id])`**, using the name and id that step 0 found before the build. It is the only `Replaces:` line in the file and the permanent record of which bot is the old one. Never repoint or edit it. Once the new bot exists, step 0 would pick the new bot, so from then on take the old bot's name and id only from this line, never from `[BOT_ID]`.

The new handoff is a record, so the old id, old name, and old webhook addresses may appear anywhere in it. Step 6 never rewrites it.

## 4. Build the new version

CreateAgent with the new name, same sidebar section, and a profile that:
- opens with: "Start here: you replace the previous version of [base name]. Before your first task, read /workspace/handoffs/[base-slug]-v[N+1]-handoff.md in full."
- carries the job, how-to-work, sources, anti-jobs, approval rules
- includes verbatim: "Rules: Load the hard-rules skill before every task." and "Reliability: Same error twice, stop and tell me — never loop. No done without proof — verify the real end state before claiming done."
- includes: "When a bot's chat gets long or the user asks, run the chat-clear skill."
- names other bots by base name and says to resolve the current version from `/home/box/agent-data/agents/*/profile.json` at runtime
- names only live bots
Copy settings from the old bot. The id CreateAgent returns is `[new-id]`. If the new profile or settings still hold the old id, fix that now with the step 6 replacement order. Routines are handed over in step 4d, which is mandatory.

## 4b. Copy look and voice (color, icon, title, picture, voice)

CreateAgent can't set the look, and only a bot can change its own look. So send the new bot one SendToAgent message (priority true): "Set your look to match the previous version: UpdateProfile avatar_shape=[old avatarShape], avatar_color=[old avatarColor], title=[old title]; UpdateVoiceSettings voice=[old voice], speed=[old speed], language=[old language]; and, if a picture path is given, UpdateAvatar set [path]. Then read your profile.json back, call UpdateVoiceSettings with no fields, and reply once with all the values." Skip any value the old bot doesn't have; if its saved look fields are empty, still pass the picture path from UpdateAvatar `copy`. One message, no back-and-forth.

## 4d. Routine handover (mandatory, never silently drop a routine)

1. Get the full list: every routine on the old bot, active and paused. Only a bot can read its own routines, so if you are the old bot, call ListRoutines, then UpdateRoutine `get` on each one. If you are another bot, ask the old bot once to send the full `get` output for every routine, with any secret value replaced by its name and where it is stored. For each one, record: name, state, schedule or trigger (with eventFilter), timing/early/late minutes, deliverTo, lifetime/expiresAt, and the full prompt word for word. Make only two changes to the prompt: replace a secret value with its name and where it is stored, and replace a path to the old bot's uploaded files with the step 7 archive path. Flag every routine that held a secret value. If that secret isn't saved in the Vault or a secret file yet, the routine can't be moved until the user saves it, so treat it as in item 5.
2. Write all of it into a `## Routines` section of the handoff note, so nothing is lost even if migration fails.
3. Migrate: only a bot can create its own routines, so send the new bot one SendToAgent message (priority true) listing every routine that can be moved, with all its fields. Before sending, apply the step 6 replacement order to the prompt, deliverTo, trigger, and eventFilter, so none of them still points at the old bot. Tell the new bot to:
   - create each one with UpdateRoutine `create`, with the same name, schedule or trigger (with eventFilter), timing, deliverTo, lifetime/expiresAt (keep the original end date, don't restart it), and prompt
   - keep each one paused until the switch-over in item 6, so it can't fire on both bots. If one starts out active, or becomes active when the user approves it, pause it right away. The one exception is a webhook routine that was active on the old bot: leave it active, because each post goes to only one address and can't fire twice
   - reply once with the ListRoutines output and the full `get` output for each routine, never showing a secret value

   Any routine-confirmation card shows up in the new bot's chat, so tell the user to approve it there.
4. Verify: compare the new bot's routines against the list from item 1, one by one. These count as matching: the step 6 repoints, a new webhook address, a secret's name in place of its value, and a routine paused only because the switch-over hasn't happened yet. Every routine has to be migrated with matching fields, waiting on the user's approval card, or marked "skip pending" (item 5).
5. Skipping a routine needs the user's yes. For each routine that can't be migrated, or whose approval the user declines, the runner (or the new bot, after the handshake end) writes "skip pending: [routine name], [reason]" in `## Pending decisions` and carries on. After the handshake end, the new bot shows a card in its own chat: "[routine name] couldn't be moved: [reason]", with the options "Skip it (details are saved in the handoff)" and "Keep trying". After "Skip it", mark it "skipped with the user's yes". After "Keep trying", try once more, following item 3; if it works, mark it "migrated", and if it fails again, leave it as "skip pending". The platform's own routine-approval cards show up in the new bot's chat. Point the user to them with a one-line note, and never ask them to type.
6. Switch-over: after "Welcome back", once every routine is approved or skipped, the new bot shows a card in its own chat: "Switch routines to [new name]? First pause these on [old full name]: [list]." The options are "I've paused them, switch over" (primary) and "Not yet". List only migrated routines that were active on the old bot and are still paused on the new one, and leave webhook routines off, because the old ones stay live until every sender has moved (step 4e). If the list is empty, skip the card. After "I've paused them, switch over", turn on the listed routines on the new bot, leave the ones that were already paused on the old bot paused, read them back, and confirm in one line. After "Not yet", leave them paused and wait. Never pause the old bot's routines yourself.

## 4e. Webhooks, endpoints, and secrets (mandatory)

Never display, read aloud, copy into chat or the handoff, or write out any secret value. Work only with references: the field or variable name and where it lives.
1. Inventory: from the old bot's `profile.json`, `settings.json`, routines (step 4d), handoff, and any scripts it uses, list every webhook routine and its URL, every API endpoint, every Vault entry or env secret name, and every secret file path or signature header. Put that list (names, locations, URLs; never values, and leave out any part of a URL that is itself a secret) in a `## Webhooks and secrets` section of the handoff.
2. Vault and env secrets: these belong to the user, not to one bot, so the new bot already has the same entries. Make sure the new profile, prompts, and scripts use the same entry names in the same fields. Never create a new copy.
3. Endpoints and secret paths: carry each URL, secret file path, and header name into the same field of the new profile or routine.
4. Webhook routines: the platform gives a recreated webhook routine a new URL, and usually a new secret. When the routines skill allows it, keep the same sender secret through its `set_sender_secret` / `secretFile` path, so the value is never shown. Then list every sender that posts to the old URL (box scripts, other bots, outside services) and repoint each one you control to the new URL. For each outside sender the user has to update, the new bot shows a card in its own chat: "Update [sender] to the new webhook address", with the options "Done, I updated it" and "Remind me later". A sender the user already acknowledged with "Go anyway" in step 1b stays UNRESOLVED until "Done, I updated it" is clicked. The address goes in the card text, and the secret never does. Keep the old routine live until every sender has switched over, so nothing is missed in between.
5. Verify: field by field, the new bot has the same references (entry names, paths, headers, endpoints) as the old one. Each webhook sender is either repointed or listed for the user. A test request to the new webhook succeeds when a safe test is possible. Report each item as passed or failed, using names only.

## 4c. Source compliance (only if an origin exists)

1. Get the original definition: read the snapshot in `/workspace/bot-origins/[base-slug].md` or the export file; for a GitHub origin read the file at that repo path (GitHub connector or WebFetch of the raw file); for a template or shared bot use SearchBotTemplates or the share link. If none exists yet, save what you fetched to `/workspace/bot-origins/[base-slug].md` as the baseline.
2. Compare the original's job, rules, anti-jobs, approval rules, procedures, and sources against the new profile plus handoff.
3. List each drift as: original rule, then current state (dropped / changed / added). Do not auto-revert: some drift is the user's own later corrections (check the handoff's standing corrections). Flag the rest with one card listing the drift, shown by the new bot in its own chat, with the options "Keep as is" (primary) and "Revert the flagged items". Revert only after that click.
4. Put an `Origin: [type] [location]` line in both the new profile and the handoff so the next version carries it.
If no origin is found, write `Origin: unknown (built in Grok Bot)` in the handoff and say so in the report.

## 5. Verify on disk

Read back the new `profile.json` and `settings.json`: exists with the right name; hard-rules line; both reliability lines; chat-clear line; handoff path present and file exists; line 2 of the handoff is exactly `Replaces: [old full name] ([old-id])`, with the old bot's name and id, and no other line starts with `Replaces:`; every webhook, endpoint, and secret reference matches step 4e (names only); every old routine is accounted for (migrated with matching fields, waiting on the user's approval, skipped with the user's yes, or marked "skip pending" in `## Pending decisions`; a pending skip passes here, and Gate 1 holds until the user decides); `avatarShape`, `avatarColor` and `title` match the old bot (and the picture is set if the old bot had one); voice is NOT a pass/fail check here: a mismatch is expected (the new bot can only set its voice after the user clicks its voice card), so record it as a warning for the voice card and the final report and keep going; an `Origin:` line is present when an origin was found; no dead-bot names and no old id in the new profile or settings; no secret- or token-looking strings in the profile, settings, or handoff. Only the items above (not voice) can fail this step. Fix a failure once; same failure twice, stop and report.

## 6. Repoint every reference to the new version

The user asked for this as part of chat-clear, so do it without a separate ask, then report each change:
1. Search the **search list** for the old id and the old full name:
   - every live bot's `profile.json`/`settings.json`, except the old bot's (never open its folder for editing; step 8)
   - the team roster (`/workspace/roster.md` if present)
   - `/workspace/handoffs/*.md`
   - `/home/box/agent-data/workflows/*/SKILL.md`
   - scripts anywhere in `/workspace` (such as `.sh`, `.py`, `.js`, `.ts`), except installed packages

   Never edit the **allowed hits**, and never count them as leftovers:
   - the whole new handoff (`/workspace/handoffs/[base-slug]-v[N+1]-handoff.md`)
   - every older handoff for the same base name (`/workspace/handoffs/[base-slug]-v*-handoff.md`)
   - the `Replaces:` line and `## Repoint log` section of any other handoff
   - everything in `/workspace/archive/` and `/workspace/bot-origins/`
   - this chat-clear skill (its examples are generic)
   - the new bot's own "replaces the previous version" line
   - an old webhook address kept because its routine is "skip pending" or skipped, or because the user accepted that its sender will stop working

   Also check your own memory (RecallMemory) for the old id and the old full name. List each hit in the report, and don't edit it.
2. Replace in this order, so an early step never breaks a later one:
   - a. `[old full name] ([old-id])` becomes `[new name] ([new-id])`, both parts together.
   - b. An old webhook address becomes the new address from step 4e, as a whole. Never swap only the id inside it.
   - c. A path inside `/home/box/agent-data/agents/[old-id]/attachments/` becomes the same file in the step 7 archive folder, because the new bot's own attachments folder doesn't have those files.
   - d. Every other old id becomes the new id.
   - e. The old full name becomes the new name, only if the old full name has a version tag.

   Use UpdateAgent for other bots' profiles, UpdateProfile for yourself, UpdateSkill for skills, and file edits for the roster, handoffs, and scripts. Change nothing else in those files.

   **Whole match (used everywhere in this skill).** A name matches only as the exact, case-sensitive full name, with no letter or digit right before or after it. A version tag must match in full, so "v2" never matches inside "v20". Skip any spot where the name is already followed by a version tag (" v2", " v3"...) or is part of a longer live bot name, so "Report Card v2" inside "Daily Report Card v2" is never touched; list every live bot's full name before you start. An id matches the same way, and also needs no hyphen or underscore right before or after it, so an id inside a longer id is never touched. If something only nearly matches, such as a name in different capitals, and it is outside the allowed hits, list it in the report as a near-miss and don't edit it.

   **First version (no version tag).** If the old full name has no version tag (a v1 bot such as "Report Card"), it is the same as the base name, so plain mentions of it are base-name references, not old-version references. Do a to d only, and leave every plain-name mention alone, including skill titles, examples, and roster lines. Bots resolve the current version by base name at runtime, so those mentions keep working. Don't list them as near-misses or memory hits either.
3. Read each changed file back and confirm that no old id is left outside the allowed hits. Write every change (file, old text, new text, never a secret value), including the senders repointed in step 4e, into a `## Repoint log` section at the end of the new handoff. That section is the repoint log the gates refer to.
4. Other bots' routines: only a bot can read its own. If you are neither the old bot nor the new one, check your own first. Then send every other live bot (not the old or new one) one SendToAgent message: "[old full name] ([old-id]) is now [new name] ([new-id]). Check your own routines (prompt, deliverTo, trigger, and eventFilter) for the old one, fix any you find using step 6 of the chat-clear skill, and reply once with what you changed, or 'none'." Include the new webhook addresses and the archive folder if they apply. List each bot in `## Pending decisions` as answered (with what it changed) or **NO ANSWER** (also use this if it says something is still not fixed), and update that line if a reply comes in later. Don't wait for replies to finish the run; Gate 1 holds for them.

## 7. Archive the old bot's uploaded files

Do this right before step 3, because the handoff, the routines, and step 6 all point at the copies. Copy (never move) everything in `/home/box/agent-data/agents/[old-id]/attachments/` to `/workspace/archive/old-[base-slug]-v[N]-files-[YYYY-MM-DD]/` and confirm each copy with `cmp`. If there are no files, skip this step.

## 8. Stop line

Never delete, pause, or edit the old bot itself, and never pause or delete its routines (copy them per step 4d; the user retires the old ones). Deleting the old bot is always the user's call. If the old bot was the user's primary bot, tell them to switch primary to the new version.

## Handshake end: "hello from the other side"

Only after step 5 passes, repoints are confirmed, every other live bot has been asked about its routines, and files are archived, send the new bot one SendToAgent message (priority true): "You're live. In your own chat, say exactly 'hello from the other side' to the user. In the same message, repeat the voice-call settings you were given (voice, speed, language) and say whether each one is set yet (call UpdateVoiceSettings with no fields to check). Then show the user cards in your own chat, one at a time: (0) Each item under '## Pending decisions' in your handoff (routine skips, outside senders, drift), using the card the chat-clear skill gives for it. Write each answer next to its item. Leave other bots' routines for section 9. (1) Voice: show a card with the prompt 'Voice for [new name]: previous voice was [voice], speed [speed], language [language].' and exactly two options, 'Set previous voice' (primary) and 'Leave current voice'. After 'Set previous voice', call UpdateVoiceSettings with the old voice, speed and language (it's the user's own turn now, so it's allowed), read the settings back, and confirm in one line. After 'Leave current voice', change nothing. (2) Handoff: 'Confirm the handoff?' with the options 'Welcome back' (primary) and 'Something's wrong'. After 'Welcome back', reply in one line that the handoff is confirmed, then run the delete gates in section 9 of the chat-clear skill. After 'Something's wrong', ask which part with a card listing the checklist items, fix it, then show this card again." If any check failed, skip this and report the failure instead. The handoff counts as confirmed only when the user clicks (or says) "Welcome back" in the new bot's chat.

## 9. Delete gates (run by the new bot, in its own chat, after "Welcome back")

The new bot runs these, because in a self-rebuild the old bot won't be there afterward. Load this skill, read the runner's report (or the handoff), and take [old full name] and [old-id] only from the handoff's `Replaces:` line (never from step 0's `[BOT_ID]`, which is now the new bot, or from text that may have been repointed). Then:

**Before Gate 1, settle what's still open.** Read `## Pending decisions` again, then show one card at a time, only for what's still open, and write each answer next to its item:
1. Routines: point the user to any approval card still waiting, and show the step 4d card again for each "skip pending" routine.
2. Switch-over: show the step 4d switch-over card.
3. Each outside sender the user hasn't marked "Done, I updated it": "[sender] still posts to the old bot's webhook." with the options "I've updated it now" (primary) and "I accept it will stop working".
4. Each other bot marked NO ANSWER: "[bot] hasn't confirmed that its routines point to [new name]." with the options "Ask it again" (primary) and "I accept they may break". After "Ask it again", send it the step 6 message once more yourself and wait for the reply.

A skip or dismissal leaves that item open, and Gate 1 holds.

**Gate 1, ready to delete.** Send one checklist message, with each item marked done or not done. Items marked (critical) must be done before the old bot can go:
- [ ] (critical) job, rules, hard-rules and reliability lines, chat-clear line
- [ ] (critical) handoff note written (path and line count), with the correct `Replaces:` line
- [ ] look copied (shape, color, title, picture)
- [ ] voice set (voice, speed, language), or still waiting on the user
- [ ] (critical) every routine migrated, or skipped with the user's yes (list each). A routine waiting on approval or marked "skip pending" is not done.
- [ ] (critical) routines switched over: every routine that was active on the old bot and wasn't skipped is on in the new bot
- [ ] (critical) webhooks, endpoints, and secret references carried over, with senders repointed or listed (names only)
- [ ] (critical) outside webhook senders: each one updated, or accepted by the user as going to stop working. Any other sender, including one marked "Remind me later" or acknowledged with "Go anyway" in step 1b, is listed here as **UNRESOLVED**.
- [ ] source check done, drift flagged
- [ ] (critical) all references repointed
- [ ] (critical) other bots' routines: every live bot answered, or the user accepted the risk (list each)
- [ ] (critical) uploaded files archived and cmp-checked, or there were none
- [ ] old routines: list each one still live on the old bot. Deleting the old bot retires them.

Under "not brought over", flag anything that failed or is missing, plainly. Then:
- **If any critical item is not done,** say "Do not delete the old bot yet." and give the reason. Show a card with only the options "Fix the flagged items first" (primary) and "Not yet". Never offer the delete option here.
- **If every critical item is done,** say "You are allowed to delete the old bot [old full name] now." Then ask with SendQuestion: "Ready to delete [old full name]?" with the options "Yes, I'm ready to delete it" (primary) and "Not yet". If a non-critical item failed, add a third option, "Fix the flagged items first".

After "Not yet", stop and wait. When the user comes back, run Gate 1 again from "Before Gate 1". After "Fix the flagged items first", fix what you can, say plainly what only the user can do, then run Gate 1 again the same way. If the same item fails twice, stop and report it. Never delete the old bot yourself.

**Gate 2, deleted.** After a yes, tell the user to delete the old bot themselves, then ask with SendQuestion: "Have you deleted [old full name]?" with the options "Yes, I've deleted the bot" and "Not yet". If the answer is "Not yet", stop and wait, and show the same card again only when the user comes back. Never verify before this confirmation.

**Gate 3, final verification** (only after "Yes, I've deleted the bot"):
1. The old bot is gone: `/home/box/agent-data/agents/[old-id]/` no longer exists, and no live bot is named exactly [old full name]. Take both from the handoff's `Replaces:` line, never from step 0's `[BOT_ID]`. A longer name, like the new " v[N+1]" name, does not count.
2. Search the step 6 search list for the old id, and for the old full name if it had a version tag, using the step 6 whole match. There are no hits outside the step 6 allowed hits. List near-misses and memory hits too, but they don't fail this check.
3. Outside the allowed hits, every mention that pointed at the old bot now uses the new id, the new name, the new webhook address, or the archive path, as step 6 says. Check the changed files against the `## Repoint log`. If the old bot had no version tag, plain base-name mentions may stay.
4. The new bot's routines still match the handoff's routine list, including which ones are on or paused. Use the matching rules in step 4d item 4, except that a routine still paused for the switch-over now fails. Leave out routines skipped with the user's yes and ones that have since expired.

Report each check as passed or failed. If every check passes, send the result with a card: "Chat-clear complete for [new name]", with the options "Got it" (primary) and "Show details".

If check 1 fails, say what is still there and show the Gate 2 card again. After the next yes, run Gate 3 again from check 1. Never delete the bot or its folder yourself, and don't show "Fix it now" for this check. If it still fails after a second yes, stop and report it.

If only checks 2 to 4 fail, list each failure with file and line, say the cleanup is not complete, and show a card with the options "Fix it now" (primary) and "Leave it for now". "Fix it now" covers only references and the new bot's routines, never deleting anything. Then run Gate 3 again. Never claim success while a check is failing. Fix a failure once; same failure twice, stop and report it with the same card.

## Report back

New name and id, handoff path and line count, look and voice copied (values, and whether the new bot's voice card is still waiting on the user), origin and any drift found, top know-how items pulled from chat, the step 5 checklist, every routine (migrated / waiting on approval / skip pending / skipped with the user's yes), any routine whose prompt held a secret value (name only), every webhook, endpoint, and secret reference (names and locations only, plus any outside sender the user must update), every repoint made (file, old text, new text), near-misses and memory hits left for the user, which other bots have answered about their routines, archive folder and file count, and: "the old version is still live; the new bot will walk you through deleting it (section 9)."
````
