<p align="center">
  <img src="logo.png" width="96" height="96" alt="LoggerBot logo">
</p>

<h1 align="center">LoggerBot</h1>

<p align="center">Logging and moderation for Discord servers.</p>

<p align="center">
  <a href="https://loggerbot.nl/?ref=github">Website</a> ·
  <a href="https://loggerbot.nl/api/invite/site">Add to Discord</a> ·
  <a href="https://loggerbot.nl/docs?ref=github">Docs</a> ·
  <a href="https://discord.gg/wgXjGuggbu">Support server</a> ·
  <a href="https://loggerbot.nl/status?ref=github">Status</a>
</p>

LoggerBot keeps a record of what happens in your Discord server. When a message is deleted, a member is banned or a role is changed, it posts a clear log to a channel you choose, with who did it and when. Discord's own audit log only keeps 45 days and never shows what a deleted or edited message said; LoggerBot's logs stay in your channel.

## What it logs

121 log types, each with its own switch, in 9 groups:

| Group | Examples |
| --- | --- |
| Messages | deleted, edited and purged messages, threads, pins, reactions |
| Members | joins, leaves, nicknames, server tag, bots added |
| Modlogs | bans, kicks, timeouts, warnings and ban evasion, with the moderator |
| Voice | joins, leaves, moves, streams, mutes, deafens and stages |
| Roles | roles given and removed, created, changed, moved or deleted, permissions |
| Channels | channels created, changed, moved or deleted, permissions, webhooks |
| Server | name, icon, boosts, apps and onboarding |
| Actions | invites, emojis, stickers, scheduled events, soundboard, AutoMod rules |
| Config | changes your staff make to LoggerBot's settings |

## More than logs

- **Moderation commands**: `/ban`, `/kick`, `/timeout`, `/warn`, `/purge`, `/lockdown`, `/lookup` and more.
- **Auto-moderation**: spam, blocked words, links, shouting, long messages, raids and hacked accounts. It can delete the message, time the member out or put them in quarantine.
- **Back-ups**: your roles, channels, permissions and server settings are saved every day. If something gets deleted, restore it from the dashboard.
- **Server templates**: share how your server is set up with a link, so others can add it to theirs.
- **Anti-nuke** (Pro): stops mass deletes and bans, and puts deleted channels, roles and emojis back.
- **Automations**: rules that run when a log is posted, such as alerting a channel or adding a note. On Pro they can also time out, kick, ban or change roles.
- **Log Viewer**: search past logs from the dashboard.
- **Tickets** (Pro): ticket buttons with a short form, a saved copy of every ticket, and replies from the website.
- **Dashboard**: set up every log, channel and colour at [loggerbot.nl/dashboard](https://loggerbot.nl/dashboard?ref=github).
- **REST API**: read your logs and server info with a per-server token ([API docs](https://loggerbot.nl/docs/api?ref=github)).
- **20 languages**: log titles and field labels follow the language you pick.

## Get started

1. [Add LoggerBot](https://loggerbot.nl/api/invite/site) to your server.
2. Run `/setlogall` to set up every log channel in one go.
3. Fine-tune each log in the [dashboard](https://loggerbot.nl/dashboard?ref=github).

## Plans

|  | Free | Pro |
| --- | --- | --- |
| Price | €0 | €5.99 / month or €59 / year |
| Servers | 1 | up to 10 |
| Deleted text readable | 12 hours | 28 days |
| Log Viewer history | 1 hour | 30 days |
| Automation rules | 1 | 25 |
| Back-ups kept | 7 daily, 5 of your own | 30 daily, 20 of your own |
| Go back to any moment in the last 30 days | – | ✓ |
| Anti-nuke | – | ✓ |
| Own log format and colours | – | ✓ |
| A channel per log type | – | ✓ |
| CSV export | – | ✓ |

Paid servers run on their own Pro bot, which also logs removed attachments, deleted polls, pins, unpins and removed reactions. Prepaid packs (3 or 6 months) and gift links are available too. See [pricing](https://loggerbot.nl/pricing?ref=github) for everything.

**Loggy**: your own bot with your name and picture, where you pick what it does. From €59 a year, or €219 a year with everything on ([build your bot](https://loggerbot.nl/loggy?ref=github)).

**Small server?** Vote for LoggerBot on [top.gg](https://top.gg/bot/1234627061310689321/vote) 3 times in a row, each within 5 days of the one before, and your server gets a free week of Pro Lite: 12 hours of logs in the Log Viewer, 3 automations and 3 lists.

## Help

Questions or a bug? Ask in the [support server](https://discord.gg/wgXjGuggbu) or read the [FAQ](https://loggerbot.nl/docs/faq?ref=github).
