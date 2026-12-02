# Voltar

Voltar is a Discord bot for server protection and giveaway management. Its React dashboard uses Discord sign-in and shows management controls based on your role in each server.

| Feature | Who can manage it |
| --- | --- |
| Anti-Nuke settings and protection toggles | Server owner |
| Giveaway creation and early ending from the dashboard | Server owner and administrators |
| Server selection | Eligible users in servers where Voltar is installed |

## Run locally on Windows

1. Install Python and Git for Windows, then open a terminal in the Voltar source folder.
2. Install the project dependencies with `python -m pip install -r req.txt`.
3. Copy `.env.example` to `.env`. Set `DISCORD_TOKEN`, `DISCORD_CLIENT_ID`, and `DISCORD_CLIENT_SECRET` using the same Discord application. Keep `.env` out of Git.
4. In the [Discord Developer Portal](https://discord.com/developers/applications), register `http://127.0.0.1:8080/oauth/callback` under OAuth2 Redirects. Configure the bot's Gateway intents to match the source and invite it to your test server.
5. Run `start.bat` or `python main.py`. Open [the local dashboard](http://127.0.0.1:8080) once the bot connects, sign in with Discord, and select your server.

The dashboard binds to the machine running Voltar. Moderation actions depend on the bot's Discord permissions and role position. Test protections in a test server before enabling them on a live community.

## Terms and support

Read the [Terms of Service](TOS.md). For support or a data request, contact the maintainer through a private support channel listed on the bot's Discord profile. Keep credentials and private server details out of public issues.

## Publish these files

Extract this kit into the root of your existing Voltar Git clone. Run `push-voltar.bat` and review the branch and file list before confirming. Git uses your existing account credentials.
