# Development and contribution

[← Home](Home) · [Installation and configuration](Installation-and-configuration) · [Commands](Commands)

## Project structure

- `commands/` and `slashCommands/`: prefix and slash commands organized by category.
- `handlers/`: shared music, event, command, ticket, and dashboard logic.
- `events/`: Discord events.
- `dashboard/`: routes, EJS views, content, and static dashboard assets.
- `databases/`: data access and persistence.
- `botconfig/`: public configuration and bot defaults.
- `tests/`: automated tests using Node.js's built-in test runner.

## Recommended workflow

1. Fork or clone the repository.
2. Create a branch for your change.
3. Install dependencies with `npm install`.
4. Run relevant checks (for example, `npm test` for the full suite).
5. Make clear commits and open a pull request describing the expected behavior and changes.

## Scripts

| Command | Purpose |
| --- | --- |
| `npm start` | Start the bot. |
| `npm run dev` | Start with automatic reload through nodemon. |
| `npm test` | Run tests with `node --test`. |

## Security

Never submit `.env`, tokens, passwords, private webhook URLs, or dumps containing user data. For vulnerabilities, follow [SECURITY.md](https://github.com/Programador-jr/King/blob/master/SECURITY.md) instead of publishing details in Issues.

## Pull requests

Include the problem context, a summary of the solution, steps to test, and known limitations. Keep each PR focused and up to date with its target branch.

[Back to Home](Home)
