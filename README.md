# CRIPSIZE Discord Bot

All-in-one Discord bot for the CRIPSIZE family community: moderation, applications, voting, temp voice channels, squad events and audit logging.

![Banner](banner.png)

---

## 🛡️ Features

- **Moderation:** kick, ban, bulk delete, anti-spam timeout, anti-raid protection
- **Applications:** interactive form, recruiter review, accept / reject buttons, DM notifications
- **Voting:** rank up/down and family warn/kick votes with configurable quorum
- **Reports:** warn removal, AFK, farm AFK, promotion and contract requests
- **TempVoice:** auto-created channels with a full GUI panel
- **Squad events:** `/pluse` with main and reserve slots, check-in and MVP selection
- **Audit log:** messages, roles, voice activity, channels, bans

## 📸 Preview

<p align="center">
  <img src="tempvoice_ui.png" alt="TempVoice panel" width="480">
</p>

## 💬 Commands

| Group | Commands |
|---|---|
| General | `/help` `/ui` `/si` `/ava` `/banner` `/time` `/boosters` `/guess` |
| Moderation | `/clear` `/kick` `/ban` `/unban` `/access` |
| Reports | `/warn-template` `/afkreport` `/farmafk` `/promote` `/contract` `/afk_list` |
| Voting | `/rangup` `/rangdown` `/famwarn` `/famkick` |
| TempVoice | `/voicepanel` `/voice <name, limit, lock, unlock, invite, kick, ban, unban, region, transfer>` |
| Events | `/pluse` `/mptag` `/send_application_panel` |

## 🛠️ Stack

`Python 3.10+` `discord.py` · `SQLite (aiosqlite)`

## 📁 Structure

```
run.py        entry point
config.json   channel, role and limit settings
bot/
  cogs/       commands and event handlers
  ui/         buttons, modals and panels
  database.py tables and migrations
```

## ⚡ Getting started

**Requirements:** Python 3.10+, a Discord bot token, and the Members, Message Content and Presence intents enabled.

```bash
git clone https://github.com/bqquiet/crip-bot-dc.git
cd crip-bot-dc
pip install discord.py aiosqlite python-dotenv
```

Create a `.env` file:

```
DISCORD_TOKEN=your_bot_token_here
```

Fill in `config.json` (guild, channel and role IDs, spam and raid limits), then run:

```bash
python run.py
```

The SQLite database and tables are created automatically on first start.

---

## 📬 Contact

- **Email:** [bakalejkoandrij@gmail.com](mailto:bakalejkoandrij@gmail.com)
- **LinkedIn:** [linkedin.com/in/andrii-bakaleiko](https://linkedin.com/in/andrii-bakaleiko)
- **GitHub:** [github.com/bqquiet](https://github.com/bqquiet)

---

<p align="center"><b>made by <a href="https://github.com/bqquiet">bqquiet</a></b></p>
