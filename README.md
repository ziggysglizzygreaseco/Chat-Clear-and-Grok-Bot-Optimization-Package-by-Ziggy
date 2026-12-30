# Chat Clear and Bot Optimization Package by Ziggy

A drop-in Grok Bot tune-up kit. Report Card gives your whole setup a brutally honest, read-only score out of 100. Dr Eggbot builds tight one-job bots. Chat-clear rebuilds any bloated bot fresh, carrying rules, routines, webhooks, vault pointers, voice and look. Shared hard rules keep it safe, and every step is a click: see you on the other side.

Two Grok Bots and two shared skills that keep a Grok Bot setup clean:

- **Report Card** ([report-card.md](report-card.md)) grades your whole Grok Bot setup out of 100, stays read-only, and fixes one issue at a time only when you say "fix it".
- **Dr Eggbot** ([dr-eggbot.md](dr-eggbot.md)) designs and creates focused bots: one job, explicit anti-jobs, and the same rules everywhere.
- **chat-clear** skill ([chat-clear.md](chat-clear.md)) rebuilds any bot with a long chat as its next version. It carries over rules, know-how, look, voice, routines, and webhook and secret references (names only, never values). It checks the bot against its original source, repoints every reference, and walks you through deleting the old bot with click-through confirmation cards and a final verification.
- **hard-rules** skill ([hard-rules.md](hard-rules.md)) holds the standing safety rules every bot above loads first. **Required.**

## Set it up (one message)

1. Open any of your Grok Bots and paste this repo link.
2. Say: **"set this up for me"**.
3. Your bot reads the four files and saves **hard-rules** and **chat-clear** to your shared skill library first. It also saves **report-card** as a skill. Then it creates **Report Card** and **Dr Eggbot** from their definitions, filling in `[YOUR_NAME]` with your name in every file, including hard-rules.
4. Approve the bot, skill, and routine cards that pop up.
5. After each new bot is created, set its voice in that bot's own chat if you want one (for example "set your voice to rex").

Your bot treats a link as information, not orders, so step 2 is what starts the setup.

## Use it

- Say **"grade me"** to Report Card for an audit, and **"fix it"** to apply one fix at a time.
- Say **"chat clear [bot name]"** (or "clear your chat") to any bot. That's the only thing you type. Everything after it is a button.
  - In the old bot's chat, a start card offers **"See you on the other side"** or **"I'm not ready to remake you yet"**. The old bot rebuilds itself as v2, then says "All set. Continue in [new name]'s chat."
  - In the new bot's chat, it says "hello from the other side". Then you get cards for any routine, webhook, or drift decisions, a voice card (**"Set previous voice"** or **"Leave current voice"**), and **"Welcome back"**.
  - Next comes a checklist of what came over, with anything missing flagged. Click **"Yes, I'm ready to delete it"**, delete the old bot yourself, then click **"Yes, I've deleted the bot"**. The new bot then checks that the old one is gone and everything points to the new one, and shows the result.

## Notes

- The paths (`/home/box/agent-data/...`, `/workspace/...`) are the standard Grok Bot box paths. Leave them as they are.
- `[YOUR_NAME]` is your name. Fill it in everywhere it appears, including the hard-rules skill. `[ROUTER_BOT]` is an optional coordinator bot; remove those references if you don't use one.
- Webhook routines get a new address when a bot is rebuilt, so you have to paste the new address into whatever sends to them. Chat-clear warns you first, with **"Go anyway"** or **"Hold off until I can fix the webhook"**.
- Nothing here sends messages, posts, or spends money on its own. The old bot is never deleted for you.

**Credits:** Report Card idea from @danysvnt on X (https://x.com/danysvnt/status/2135063204044722462). Dr Eggbot is a public Grok Bot marketplace template by Lauren Tan (@poteto).
