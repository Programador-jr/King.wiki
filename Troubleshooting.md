# Troubleshooting

[← Home](Home) · [Installation and configuration](Installation-and-configuration) · [Music and Lavalink](Music-and-Lavalink)

## The bot will not start

- Check `node --version` (22.12.0 or later) and run `npm install`.
- Confirm `.env` exists and `TOKEN` and `MONGO_URI` are set.
- Read the first error in the logs; configuration errors often identify the missing variable.

## MongoDB cannot connect

- Check the URI, username, and password in `MONGO_URI`.
- In MongoDB Atlas, allow the hosting provider's IP address in the network access list.
- Check DNS and cluster connectivity; `DNS_RESULT_ORDER=ipv4first` may help in environments with IPv6 issues.

## Music will not play

- Confirm the Lavalink node is online and reachable from the bot.
- Check the host, port, password, and TLS configuration.
- Make sure the bot can connect to and speak in the voice channel.
- Check bot and Lavalink logs for source or handshake errors, and try another URL.
- Some providers require up-to-date plugins or configuration on the Lavalink server.

## The dashboard will not load or OAuth fails

- Check the configured port and whether it is accessible in the hosting environment.
- Compare `DASHBOARD_DOMAIN` and `DASHBOARD_CALLBACK` with the redirect URI in the Discord Developer Portal.
- In production, use HTTPS and a strong `DASHBOARD_SESSION_SECRET`.
- A 403 may indicate a CSRF/origin failure; a 429 means the per-process request limit was reached.

## A command does not appear

- Use `/help` or `khelp` to see commands available on the server.
- Check that slash commands have been registered and the bot can access the server.
- The prefix may have changed; check the server settings.

If the problem persists, open a [GitHub issue](https://github.com/Programador-jr/King/issues) with reproduction steps and relevant logs. Remove tokens, passwords, and private data first.

[Back to Home](Home)
