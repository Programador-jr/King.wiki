# Dashboard and moderation

[← Home](Home) · [Installation and configuration](Installation-and-configuration) · [Commands](Commands) · [Troubleshooting](Troubleshooting)

## Dashboard

The web dashboard uses Discord OAuth2 login. Configure the credentials, domain, callback, and session secret in `.env`; these values must match those registered in the Developer Portal. The default development address is `http://localhost:5000`.

The dashboard provides server settings, queue controls, tickets, and moderation features. Access requires an authenticated user with permissions in the server.

### Sessions and proxy

Sessions are stored in memory: restarting the process invalidates logins, and multiple instances do not share sessions. Use one dashboard instance until a persistent store compatible with your hosting setup is configured. Set `DASHBOARD_TRUST_PROXY=1` only behind a trusted reverse proxy.

State-changing requests use CSRF protection and origin checks. A 403 may indicate an invalid CSRF token or a request from another origin; a 429 means the request limit was exceeded.

## Automoderation

Configure rules, filters, and penalties using the bot's administrative features and dashboard. Test changes in a development server and grant the bot only the permissions needed for the configured actions.

## Tickets

The dashboard lets you configure ticket categories and messages. Ticket owners can close or reopen their own tickets; configured support staff and administrators can manage any ticket. Only support staff and administrators can delete closed tickets.

## Good practices

- Use HTTPS in production and keep OAuth URLs consistent.
- Store credentials only in environment variables.
- Limit administrative access and review the bot's roles and permissions.
- See [[Installation and configuration]] to prepare `.env`.

[Back to Home](Home)
