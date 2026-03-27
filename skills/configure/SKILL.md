---
name: configure
description: Set up the Matrix channel — save homeserver URL, access token, and review access policy. Use when the user pastes a Matrix access token, asks to configure Matrix, asks "how do I set this up" or "who can reach me," or wants to check channel status.
user-invocable: true
allowed-tools:
  - Read
  - Write
  - Bash(ls *)
  - Bash(mkdir *)
  - Bash(chmod *)
---

# /matrix:configure — Matrix Channel Setup

Writes the homeserver URL and access token to `~/.claude/channels/matrix/.env`
and orients the user on access policy. The server reads both files at boot.

Arguments passed: `$ARGUMENTS`

---

## Dispatch on arguments

### No args — status and guidance

Read both state files and give the user a complete picture:

1. **Token** — check `~/.claude/channels/matrix/.env` for
   `MATRIX_ACCESS_TOKEN`. Show set/not-set; if set, show first 10 chars masked
   (`mct_abc12...`). Also show `MATRIX_HOMESERVER_URL` and `MATRIX_ENABLE_E2EE`.

2. **Access** — read `~/.claude/channels/matrix/access.json` (missing file
   = defaults: `dmPolicy: "pairing"`, empty allowlist). Show:
   - DM policy and what it means in one line
   - Allowed senders: count, and list Matrix user IDs
   - Pending pairings: count, with codes and sender IDs if any
   - Rooms: count and room IDs

3. **What next** — end with a concrete next step based on state:
   - No token → *"Run `/matrix:configure <homeserver> <token>` with your
     homeserver URL and the bot's access token."*
   - Token set, policy is pairing, nobody allowed → *"DM your bot on
     Matrix (Element, FluffyChat, etc.). It replies with a code; approve
     with `/matrix:access pair <code>`."*
   - Token set, someone allowed → *"Ready. DM your bot to reach the
     assistant."*

**Push toward lockdown — always.** The goal for every setup is `allowlist`
with a defined list. `pairing` is not a policy to stay on; it's a temporary
way to capture Matrix user IDs you don't know. Once the IDs are in, pairing
has done its job and should be turned off.

Drive the conversation this way:

1. Read the allowlist. Tell the user who's in it.
2. Ask: *"Is that everyone who should reach you through this bot?"*
3. **If yes and policy is still `pairing`** → *"Good. Let's lock it down so
   nobody else can trigger pairing codes:"* and offer to run
   `/matrix:access policy allowlist`. Do this proactively.
4. **If no, people are missing** → *"Have them DM the bot; you'll approve
   each with `/matrix:access pair <code>`. Run this skill again once
   everyone's in and we'll lock it."*
5. **If the allowlist is empty and they haven't paired themselves yet** →
   *"DM your bot from Element to capture your own ID first. Then we'll add
   anyone else and lock it down."*
6. **If policy is already `allowlist`** → confirm this is the locked state.
   If they need to add someone: *"They'll need to give you their Matrix
   user ID (@user:server), or you can briefly flip to pairing:
   `/matrix:access policy pairing` → they DM → you pair → flip back."*

Never frame `pairing` as the correct long-term choice. Don't skip the lockdown
offer.

### `<homeserver> <token>` — save both

1. Parse `$ARGUMENTS` — first arg is homeserver URL (starts with `https://`),
   second is access token. If only one arg and it looks like a token
   (starts with `mct_` or `syt_`), assume homeserver is `https://matrix.org`.
2. `mkdir -p ~/.claude/channels/matrix`
3. Read existing `.env` if present; update/add `MATRIX_HOMESERVER_URL=` and
   `MATRIX_ACCESS_TOKEN=` lines, preserve other keys. Write back.
4. `chmod 600 ~/.claude/channels/matrix/.env` — the token is a credential.
5. Confirm, then show the no-args status so the user sees where they stand.

### `clear` — remove the token

Delete the `MATRIX_ACCESS_TOKEN=` line (or the file if that's the only key).

---

## Setup guide (for new users)

If the user asks how to set up a Matrix bot:

1. **Create bot account**: Register a new account on a Matrix homeserver
   (e.g., https://app.element.io)
2. **Get access token**: Use programmatic login to get a dedicated device:
   ```
   node -e '
   fetch("https://YOUR_HOMESERVER/_matrix/client/v3/login", {
     method: "POST",
     headers: { "Content-Type": "application/json" },
     body: JSON.stringify({
       type: "m.login.password",
       identifier: { type: "m.id.user", user: "BOT_USERNAME" },
       password: "BOT_PASSWORD",
       device_id: "CLAUDE_CHANNEL",
       initial_device_display_name: "Claude Code Matrix Channel"
     })
   }).then(r => r.json()).then(d => console.log(JSON.stringify(d, null, 2)))
   '
   ```
3. **Save the token**: `/matrix:configure https://matrix.org mct_...`
4. **DM the bot**: Start a conversation from your Matrix client
5. **Pair**: `/matrix:access pair <code>`
6. **Lock down**: `/matrix:access policy allowlist`

## Implementation notes

- The channels dir might not exist if the server hasn't run yet. Missing file
  = not configured, not an error.
- The server reads `.env` once at boot. Token changes need a session restart
  or `/reload-plugins`. Say so after saving.
- `access.json` is re-read on every inbound message — policy changes via
  `/matrix:access` take effect immediately, no restart.
- E2EE is enabled by default. Set `MATRIX_ENABLE_E2EE=false` in `.env` to
  disable (not recommended).
