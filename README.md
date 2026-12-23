# MLand Bot

A Discord bot I wrote in Python between April and June 2021, when I was about 15. It ran moderation and a few games on MongollLand, my school's gaming community. Its original name was MongollBot, and its messages are in Spanish.

The community's website is in [MLand](https://github.com/davidgrca/MLand).

## Commands

The prefix is `.`

| Group | Commands |
|---|---|
| Moderation | `warn`, `mute`, `unmute`, `tempmute`, `kick`, `ban`, `clear` |
| Server management | `captcha` (welcomes a member and gives them the member role), `tell`, `dm`, `poll`, `sorteo` (timed giveaway) |
| Everyone | `help`, `info`, `invit`, `ppt` (rock, paper, scissors), `random10`, `random100`, `repe`, `didyouknow`, `joya` |
| Voice | `join`, `leave` |

Moderation and management commands check the user's role and reply with an error message when the role or an argument is missing.

## Files

- `main.py`: the bot and all its commands.
- `keep_alive.py`: a small Flask server that runs next to the bot, so that it can be reached over HTTP.

## Status

This is an old project, kept as it was. It is not maintained and won't run on a current setup without changes:

- It was written for an old version of `discord.py` (1.x).
- The role and channel IDs of the original server are written in the code.
- Music playback was never finished. The bot can only join and leave a voice channel.
- `random10` and `random100` can return 11 and 101, because `random.randint` includes the upper limit.

The bot reads its token from the `TOKEN` environment variable.

Before publishing, I edited the history to remove an old bot token, a command with private jokes about members, and two lines of the server rules. The dates and the rest of the code are the originals.
