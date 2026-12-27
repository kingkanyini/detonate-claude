# DETONATE for Claude Code

The DETONATE connector for Otherside admins. It lets Claude bring men into DETONATE from GoHighLevel or a CSV, check a cohort against GoHighLevel, run the daily sweep, correct a man's mask or core block, bring back a man who was cut, clear the days a man wants to redo, and move a man's time zone. Claude acts as you, signed in with your own DETONATE admin login.

This repo holds no passwords, keys or tokens. On its own it can do nothing: only an Otherside admin who has been switched on for the connector can sign in.

The full guide, including how to connect DETONATE on claude.ai and run a scheduled routine while your computer is off: https://detonate-connector-mcp.vercel.app

## Set it up (once)

You need Claude Code and git.

1. In Claude Code, type:
   ```
   /plugin marketplace add kingkanyini/detonate-claude
   /plugin install detonate@detonate-claude
   ```
2. Type `/mcp`, pick **plugin:detonate:detonate-real**, choose **Authenticate**, and sign in with your DETONATE admin login in the browser. Press **Approve**.
3. Still in `/mcp`, pick **plugin:detonate:leadconnector** and sign in to GoHighLevel the same way.
4. In Claude's privacy settings, switch off **Help improve Claude**.
5. Turn on updates: `/plugin`, then **Marketplaces**, pick **detonate-claude**, choose **Enable auto-update**.

On Windows, if step 1 says it can't reach GitHub, run this once in a terminal and try again: `setx CLAUDE_CODE_PLUGIN_PREFER_HTTPS 1`, then restart Claude Code.

Before you touch real men, do the practice lesson on staging (ask Kanyini for the Practice folder).

## Use it

Open Claude Code in any folder and type one of these:

| Type | What happens |
|---|---|
| `/detonate:intake` | Brings a cohort's men in from GoHighLevel |
| `/detonate:csv` | Loads men from a GoHighLevel CSV export you saved in the folder you opened Claude in |
| `/detonate:reconcile` | Checks a cohort in DETONATE against GoHighLevel. Changes nothing |
| `/detonate:sweep` | The daily check: who hasn't set up, who's gone quiet, whose Telegram is failing, missing Zoom links filled, new REBORN picks |
| `/detonate:correct` | Fixes a man's mask or core block when he saved the wrong one. Shows the change and waits for your yes |
| `/detonate:reinstate` | Brings back a man who was cut at his strikes, when it's warranted. Shows what changes and the note he gets, and waits for your yes |
| `/detonate:clear` | Clears a man's saved answers for the days he wants to redo, after a cohort move or on his ask. Shows each day and what clearing it may knock on, and waits for your yes |
| `/detonate:timezone` | Moves a man's time zone when he has moved or it was set wrong. Runs at once, or books it for the next allowed time, after your yes |
| `/detonate:strike` | Undoes one of a man's strikes, by its day. Never spends his free pass. Shows his strikes before and after and what his phone hears, and waits for your yes |
| `/detonate:pause` | Pauses or resumes a man's clock. He falls a day behind his cohort for every midnight he is paused, and nothing resumes him by itself. Waits for your yes |
| `/detonate:remove` | Removes a man (a refund that was given, or a removal that is due): the removal cohort, then deactivate. All his data stays. Waits for your yes at each step |
| `/detonate:mark` | Marks a stuck step done for a man who did the work and whose app would not record it (a Mark complete or a tap that would not take). Never his written answers, a photo, the anchor or the fork. Shows the evidence first and waits for your yes |
| `/detonate:stuck` | Finds which step a buyer is stuck at, and whether the next move is his or ours, with the proof. Give it an email or a name. Changes nothing |

Claude asks before each DETONATE tool the first time. Reading is safe to allow for the session. Answer every change each time.

## What keeps it safe

- Claude checks it is on DETONATE REAL and signed in as you before anything else.
- Nothing changes until Claude has shown you what it will do and you've said yes. Risky changes need a second yes.
- If a keyholder has switched on send-now for you, the invitations go out as soon as the accounts are made. Otherwise they are **held**, and nobody gets an email until someone presses **Approve** on the DETONATE page. Your switch decides this, not anything you type to Claude. At most 100 invitations go out an hour.
- One email per man per 15 minutes, unless you say yes twice.
- A man already in DETONATE is never made twice.
- Claude changes GoHighLevel only after showing you the change and getting your yes.
- If Claude or the connector is down, the DETONATE admin pages work as always.

## Updates

Claude reads DETONATE's own rules and field map at the start of every session, so a change to them reaches you without a plugin update. If Claude says "This plugin is out of date", type `/plugin marketplace update detonate-claude`, then `/reload-plugins`.
