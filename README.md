# Lenin v2 — Privileged Gateway Intent Verification Evidence

This repository hosts live, redacted screenshots demonstrating **Lenin v2** (`Lenin ♪`, maintained by **Lenin Development**) in support of its Discord Privileged Gateway Intent verification application, along with the bot's public [Privacy Policy](./PRIVACY_POLICY.md).

> **Privacy note:** Third-party usernames, display names, user IDs, avatars, and invite codes have been redacted from screenshots prior to publication. No bot tokens, webhook URLs, API keys, or private credentials are included.

---

## Evidence by Intent

### 1. Application Overview (Non-Privileged Baseline)
These screenshots show Lenin v2's Anti-Nuke protection operating on standard Gateway intents (`Guilds`, `GuildModeration`).

- **Rogue Channel Removal:** [`overview/antinuke-channel-delete.png`](./overview/antinuke-channel-delete.png)
  ![Rogue Channel Removed](./overview/antinuke-channel-delete.png)
- **Automated Anti-Nuke Ban:** [`overview/antinuke-ban.png`](./overview/antinuke-ban.png)
  ![Anti-Nuke Ban](./overview/antinuke-ban.png)

---

### 2. Server Members Intent (`GUILD_MEMBERS`)
Demonstrates real-time handling of `GUILD_MEMBER_ADD`, `GUILD_MEMBER_UPDATE`, invite tracking, welcome dispatch, and Member Security Wall role enforcement.

- **Welcome Greeting on Member Join:** [`guild-members/welcome-join.png`](./guild-members/welcome-join.png)
  ![Welcome Card](./guild-members/welcome-join.png)
- **Invite Tracker Member Join Log:** [`guild-members/invite-tracker-join.png`](./guild-members/invite-tracker-join.png)
  ![Invite Tracker Join Log](./guild-members/invite-tracker-join.png)
- **Member Security Wall Role Assignment:** [`guild-members/wall-role-assign.png`](./guild-members/wall-role-assign.png)
  ![Wall Role Assignment](./guild-members/wall-role-assign.png)

---

### 3. Guild Presences Intent (`GUILD_PRESENCES`)
Demonstrates the `presencerole` configuration interface used to grant or revoke a non-admin role in real time based on a member's Discord Custom Status keyword.

- **Presence Role Management Panel:** [`guild-presences/presencerole-panel.png`](./guild-presences/presencerole-panel.png)
  ![Presence Role Management Panel](./guild-presences/presencerole-panel.png)

> *Additional live demo showing the role being assigned/removed on a `PRESENCE_UPDATE` Custom Status change (and `spotify`/`snow` Rich Presence output) will be added as captured.*

---

### 4. Message Content Intent (`MESSAGE_CONTENT`)
Demonstrates automated reading of a guild message that does **not** mention the bot to trigger a server-configured `autoresponder` rule.

- **AutoResponder Trigger (non-bot mention):** [`message-content/autoresponder-demo.png`](./message-content/autoresponder-demo.png)
  ![AutoResponder Demo](./message-content/autoresponder-demo.png)

> *Additional demonstrations for AutoMod (`antilink`, `antibadword`, `mediachannel`) and `messageLogs` will be added here as captured.*

---

## Policy & Support
- **Privacy Policy:** [PRIVACY_POLICY.md](./PRIVACY_POLICY.md)
- **Support Server:** https://discord.gg/BKHP6StN6F
