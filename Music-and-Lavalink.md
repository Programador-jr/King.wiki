# Music and Lavalink

[← Home](Home) · [Installation and configuration](Installation-and-configuration) · [Commands](Commands) · [Troubleshooting](Troubleshooting)

## How it works

King uses Lavalink to resolve and stream audio. The bot process must be able to reach at least one configured Lavalink node. For local installations, the service is maintained in the separate [King-Lavalink](https://github.com/Programador-jr/King-Lavalink) repository. For hosted deployments, configure nodes in `botconfig/lavalink.json` or use the local setup described in [[Installation and configuration]].

## Playback and queue

- Use `/music play` or the `kplay` prefix command followed by a song name or a URL supported by the provider.
- A text search selects only the first result, so search candidates do not fill the queue as if they were a playlist.
- A link that resolves to a playlist keeps its tracks in the queue.
- Use `/queue` to view the queue and queue commands to remove, move, or clear items.
- Playback depends on the sources and plugins installed in Lavalink. If resolution fails, check the node logs and whether the link is supported.

## Music commands

See [[Commands]] for playback, controls, lyrics, and filter commands.

## Autoplay and repeat

Autoplay and repeat are separate controls: repeat can keep the current song or the queue going, while autoplay attempts to continue playback when there are no items left. Music controls in Discord can also change these options.

## Lavalink nodes

The client selects among available nodes and can switch nodes when it encounters search or connection problems. Check that the host, port, password, and TLS settings match the server configuration. Never commit real passwords to versioned files.

## Quick checks

1. Confirm that both the bot and Lavalink server are online.
2. Check credentials and permissions to connect to and speak in the voice channel.
3. Review bot and Lavalink logs for handshake or audio source errors.
4. Try a short public track, then try the link that failed.
5. See [[Troubleshooting]] for more checks.

[Back to Home](Home)
