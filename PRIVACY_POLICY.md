# Privacy Policy — Lenin v2

**Last updated:** December 19, 2026  
**Developer / Operator:** gani.js dev (`Lenin Development`)  
**Contact / Support / Data Requests:** https://discord.gg/BKHP6StN6F

This Privacy Policy describes how **Lenin v2** ("the Bot") accesses, processes, stores, and deletes Discord API data when added to a Discord server.

---

## 1. Data Processed by Privileged Gateway Intents

### Server Members Intent (`GUILD_MEMBERS`)
- **Processed data:** Member join, leave, and update events (`guildMemberAdd`, `guildMemberRemove`, `guildMemberUpdate`), roles, nicknames, boost status, and guild member rosters solely when an administrator runs setup/recovery actions (e.g., Member Security Wall setup or role recovery).
- **Stored data:** Per-server configuration, invite-join mappings (user ID, inviter ID, invite code, timestamp), moderation records, ticket metadata, and user-specific AutoNick templates configured by server administrators. In-memory anti-nuke role snapshots are held only in volatile RAM and are not persisted to disk.

### Guild Presences Intent (`GUILD_PRESENCES`)
- **Processed data:** Live `PRESENCE_UPDATE` payloads (Custom Status text, online status, and Spotify Rich Presence metadata) evaluated in real time for `presencerole`, `supporttag`, and on-demand commands (`/spotify`, `snow`, `strack`, `profile`).
- **Stored data:** **None.** Presence status, Custom Status text, and Spotify activity are processed transiently in memory and discarded immediately. No behavioral or activity history is stored. Only each server's configured rule (`guildId`, `roleId`, `keyword`, `enabled`) is saved.

### Message Content Intent (`MESSAGE_CONTENT`)
- **Processed data:** `content`, `embeds`, and `attachments` on guild messages for real-time AutoMod (`antilink`, `antibadword`, `mediachannel`), `autoresponder`, `autoreact`, moderation/audit logging (`messageLogs`), `snipe`/`editsnipe`, `starboard`, ticket closing, and optional server backups.
- **Stored data:**
  - AutoMod filters, `autoresponder`, `autoreact`, and `mediachannel` inspect message content transiently in memory and discard it immediately after evaluating the rule.
  - Message activity stats (`StatsTrackerService`) record only numeric message counts and timestamps — never message text.
  - `snipe`, `editsnipe`, and `purgeSnipes` store recent deleted/edited messages strictly in volatile RAM (cleared on restart; purge history capped at 25 entries per channel).
  - **Starboard:** When a message reaches a server's configured star threshold, its content is stored in SQLite to maintain the starboard post.
  - **Server Backups (Admin Opt-In):** If a server administrator explicitly selects the optional `messages` category during backup creation (disabled by default), recent channel messages (content, up to 3 embeds, and attachment metadata) are archived in SQLite (`retentionDays` defaults to 90).
  - **Ticket Transcripts:** Closing a ticket generates an HTML transcript file temporarily in `src/utils/temp/` for server staff use.
  - **Audit & Command Logs:** Edited/deleted message logs are forwarded to a server's configured Discord log channel inside Discord. Command telemetry webhooks record only command name, user ID, channel ID, and guild ID — never raw message content.

---

## 2. How Data Is Stored & Protected
- Operational data and configurations are stored locally in an embedded **SQLite** database (`node-sqlite3-wasm`) on the bot's host machine.
- Access to the host, database, and credentials is restricted strictly to the Bot operator (`gani.js dev` / `Lenin Development`).
- Discord API data is **not** sold, rented, scraped, or shared with advertisers or data brokers.
- **No AI / ML Training:** Message content obtained through Discord's APIs is **not** used to train machine-learning or AI models (including LLMs).

---

## 3. Data Retention & Deletion
- Server owners and administrators control enabled modules, whitelists, and backup creation.
- Users may hide or clear their own Discord Custom Status or Spotify listening activity at any time via Discord's privacy settings.
- Removing the Bot from a server removes core guild settings automatically (`prefix`, ignored channels, 24/7 voice config, and bot profile settings).
- To request deletion of remaining guild or user records (such as invite records, stats, backups, moderation history, or user profiles), or to report a privacy/abuse issue, contact the operator through our support server: **https://discord.gg/BKHP6StN6F**.

---

## 4. Changes to This Policy
This policy may be updated to reflect changes in Lenin v2's features or Discord's Developer Policy. The latest version will remain publicly accessible at this URL.
