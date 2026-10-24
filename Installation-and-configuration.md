# Installation and configuration

[← Home](Home) · [Music and Lavalink](Music-and-Lavalink) · [Troubleshooting](Troubleshooting)

## Requirements

- Node.js 22.12.0 or later and npm.
- MongoDB locally or through Atlas.
- A bot application created in the [Discord Developer Portal](https://discord.com/developers/applications).
- A Lavalink server for music playback.

## Install the bot

```bash
git clone https://github.com/Programador-jr/King.git
cd King
npm install
```

Copy `.env.example` to `.env` and fill in the required credentials. Do not publish the `.env` file.

## Main environment variables

| Variable | Purpose |
| --- | --- |
| `TOKEN` | Discord bot token. |
| `MONGO_URI` | MongoDB connection URI. |
| `LAVALINK_LOCAL` | When `true`, connect only to the local node configured below. |
| `LAVALINK_HOST` | Hostname of the local Lavalink server. |
| `LAVALINK_PORT` | Port of the local Lavalink server. |
| `LAVALINK_SECURE` | Set to `true` when the local connection uses TLS. |
| `LAVALINK_PASSWORD` | Password configured on the Lavalink server. |
| `DASHBOARD_CLIENT_ID` / `DASHBOARD_CLIENT_SECRET` | Discord OAuth2 credentials for the dashboard. |
| `DASHBOARD_DOMAIN` | Base URL of the dashboard. |
| `DASHBOARD_CALLBACK` | OAuth2 callback URL, usually `/callback`. |
| `DASHBOARD_SESSION_SECRET` | Long, random secret used to sign sessions. |
| `PORT` | HTTP port used by the dashboard. |

Spotify, Vagalume, and Top.gg integrations are optional. See `.env.example` for the complete list and example values.

## Discord OAuth setup

1. Create or select the application in the Developer Portal.
2. Set the redirect URL to exactly match `DASHBOARD_CALLBACK` (for example, `http://localhost:5000/callback` in development).
3. Copy the Client ID and Client Secret into `.env`.
4. In production, use an HTTPS domain and a random `DASHBOARD_SESSION_SECRET` of at least 32 characters.

## Start the bot

```bash
npm start       # regular run
npm run dev     # development with automatic reload
```

The bot connects to Discord, loads commands and events, and starts the dashboard on the configured port. Dashboard sessions are stored in memory: they are lost on restart and are not shared across multiple instances.

## Local Lavalink

The Lavalink service is maintained separately in [King-Lavalink](https://github.com/Programador-jr/King-Lavalink). Follow its README to install Java and configure the YouTube source plugin. In King, set `LAVALINK_LOCAL`, `LAVALINK_HOST`, `LAVALINK_PORT`, `LAVALINK_SECURE`, and `LAVALINK_PASSWORD` to match your instance. With `LAVALINK_LOCAL=true`, the bot ignores `botconfig/lavalink.json`.

[Back to Home](Home)
