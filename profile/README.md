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

102 log types, each with its own switch, in 9 groups:

| Group | Examples |
| --- | --- |
| Messages | deleted, edited and purged messages, threads, pins, reactions |
| Members | joins, leaves, nicknames, roles given and removed, bots added |
| Modlogs | bans, kicks, timeouts, warnings and ban evasion, with the moderator |
| Voice | joins, leaves, moves, streams, mutes, deafens and stages |
| Roles | roles created, changed, moved or deleted, permissions, icons |
| Channels | channels created, changed, moved or deleted, permissions, webhooks |
| Server | name, icon and boosts |
| Actions | invites, emojis, stickers, scheduled events, soundboard, AutoMod rules |
| Config | changes your staff make to LoggerBot's settings |

## More than logs

- **Moderation commands**: `/ban`, `/kick`, `/timeout`, `/warn`, `/purge`, `/lockdown` and more.
- **Auto-moderation**: spam, blocked words, link filtering and anti-raid.
- **Automations**: rules that run when a log is posted, such as alerting a channel or adding a note. On Pro they can also time out, kick, ban or change roles.
- **Log Viewer**: search past logs from the dashboard.
- **Dashboard**: set up every log, channel and colour at [loggerbot.nl/dashboard](https://loggerbot.nl/dashboard?ref=github).
- **REST API**: read your logs and server info with a per-server token ([API docs](https://loggerbot.nl/docs/api?ref=github)).
- **20 languages**: log titles and field labels follow the language you pick.

## Get started

1. [Add LoggerBot](https://loggerbot.nl/api/invite/site) to your server.
2. Run `/setlogall` to set up every log channel in one go.
3. Fine-tune each log in the [dashboard](https://loggerbot.nl/dashboard?ref=github).

## Plans

|  | Free | Pro Lite | Pro |
| --- | --- | --- | --- |
| Price | €0 | €2.99 / month | €5.99 / month |
| Servers | 1 | up to 10 | up to 10 |
| Deleted text readable | 12 hours | 12 hours | 28 days |
| Log Viewer history | 1 hour | 12 hours | 30 days |
| Automation rules | 1 | 3 | 25 |
| Own log format and colours | – | ✓ | ✓ |
| A channel per log type | – | ✓ | ✓ |
| CSV export | – | – | ✓ |

Paid servers run on their own Pro bot, which also logs removed attachments, deleted polls, pins, unpins and removed reactions. Prepaid packs (3 or 6 months) and gift links are available too. See [pricing](https://loggerbot.nl/pricing?ref=github) for everything.

## Help

Questions or a bug? Ask in the [support server](https://discord.gg/wgXjGuggbu) or read the [FAQ](https://loggerbot.nl/docs/faq?ref=github).
