# mumble-client-protocol

`mumble-client-protocol` is the client side of the [Mumble](https://www.mumble.info/) voice chat
protocol in Rust, built on tokio. Use it to write a Mumble client or a bot that talks to standard,
unmodified Mumble servers (murmur / mumble-server). It needs nothing on the server side.

- crates.io: <https://crates.io/crates/mumble-client-protocol>
- API documentation: <https://docs.rs/mumble-client-protocol>
- Repository: <https://github.com/Mumcord/mumble-client-protocol>
- Changelog: [CHANGELOG.md](https://github.com/Mumcord/mumble-client-protocol/blob/main/CHANGELOG.md)

Current version: **0.3.0**. Licence: `MIT OR Apache-2.0` (the vendored `.proto` files and the
OCB2 voice crypto keep Mumble's BSD-3-Clause licence). Minimum Rust version: 1.90, edition 2024.
Below 1.0 the interface can change in any release; every change is listed in the changelog and on
[[Migrating]].

## What the crate covers

| Area | What you get |
|---|---|
| Control channel | TLS connection (rustls + ring) with an optional client certificate, login, keep-alive pings, every protobuf message of the protocol (`proto` module). One `Handle` for commands and one stream of `Event`s. |
| Server state | Channel tree, connected users, own permissions and server settings, kept up to date from the server's messages (`ServerState`). |
| Commands | Text messages, joining and managing channels, self mute/deaf, comments and avatars, whisper and shout targets, channel listening and listener volume, ACL queries and changes, kick and ban, the ban list, registered users, permission queries, user statistics, access tokens, plugin data and server-defined context actions. See [[Commands]]. |
| Rate limits | Messages the server rate-limits are paced on the client so none are dropped; `flush`, `disconnect` and `closed` let you wait for the queue. |
| Voice transport | OCB2-AES128 encrypted UDP in the legacy and the protobuf packet format, automatic fallback to the TCP tunnel when UDP is blocked and recovery back to UDP. It carries already encoded Opus frames. See [[Voice]]. |
| Server query | Version, user count and user limit through the UDP ping, without connecting (`query` module). |
| Debugging | A read-only packet tap (`PacketTap`) that sees every control frame. |

## What it does not do

- **No audio.** No capture or playback, no Opus encoder or decoder, no jitter buffer, no mixing,
  no echo cancellation. The voice transport sends and receives encoded Opus payloads; your
  application encodes and decodes them.
- No user interface and no HTML sanitiser. Text, names, comments and context-action labels that
  come from the server are untrusted input; sanitise or escape them before you show them.
- No certificate store. The crate hands the server certificate to your callback and lets you
  decide; pinning and storing fingerprints is up to you. It also does not generate or store client
  certificates.
- No reconnect logic. When the connection ends you get `Event::Disconnected` and connect again
  yourself.
- No server-side code and no private protocol extensions.

## Supported Mumble servers

The live tests run against local Docker servers of these versions:

| Server | Notes |
|---|---|
| Mumble 1.6 (1.6.1001) | Single-method bans (`ban_certificate`, `ban_ip`), `RejectReason::NoNewConnections`, rolling packet statistics. |
| Mumble 1.5 (1.5.735) | Protobuf UDP packet format, listener volume stored on the server. |
| Mumble 1.4 (1.4.230) | Channel listening, plugin data; legacy UDP packet format. |
| Mumble 1.3 | No channel listening or plugin data. |

Features that need a newer server than the one you are connected to (channel listening and
plugin data need 1.4, listener volume needs 1.5) are refused with
`CommandError::Unsupported` instead of being sent. The client announces itself as Mumble 1.5.0
with the release name `mumble-client-protocol <version>` (change it with `set_client_release`).

## Pages

- [[Getting Started|Getting-Started]]: dependency, connecting, the event loop, sending a message,
  disconnecting.
- [[Events]]: every `Event` variant, what triggers it and what it carries.
- [[Commands]]: every `Handle` method, what it sends and how it fails.
- [[Context Actions|Context-Actions]]: server-defined context-menu entries (new in 0.3.0).
- [[Voice]]: the encrypted UDP voice transport.
- [[Testing]]: local test servers and the live tests, for contributors.
- [[Migrating]]: breaking changes from 0.1 to 0.2 to 0.3.

## Origin

The crate started as the protocol crate of [Mumcord](https://github.com/Mumcord/mumcord), a
Mumble-compatible desktop client, and was extracted from it for 0.1.0.
