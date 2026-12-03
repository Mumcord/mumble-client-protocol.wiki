# Events

`Connection::events` is a `tokio::sync::mpsc::UnboundedReceiver<Event>`. This page lists every
variant of `Event` as of 0.3.0.

General rules:

- **State first, event second.** When an event arrives, the server state behind
  `Handle::state()` / `Handle::with_state()` already includes the change.
- **During login.** `connect` returns after `ServerSync`. The initial channel tree, user list,
  permissions and server config sent before that go into the state only; they do not produce
  `ChannelUpdated`, `ChannelRemoved`, `UserUpdated`, `UserRemoved`, `PermissionsUpdated` or
  `ServerConfigUpdated` events. Other events sent during login (for example `CryptSetup`,
  `TextMessage`, `PermissionDenied`, `ContextAction`) are queued and are waiting for you when
  `connect` returns.
- **Untrusted input.** Every text in an event (names, messages, comments, reasons, labels) comes
  from the server. Escape or sanitise it before you render it.
- **Always add a wildcard arm.** `Event` is not `#[non_exhaustive]`, but new variants can
  appear in any release before 1.0.
- A malformed message from the server is skipped with a log line; it does not end the
  connection. Unknown message types are ignored.

## Channels

### `ChannelUpdated(Channel)`

A channel was created or changed (`ChannelState` from the server). The payload is the channel
after the change: `id`, `parent` (`None` only for the root, id 0), `name`, `description` (HTML,
may be `None` while only `description_hash` is known; fetch it with `Handle::request_blobs`),
`links`, `temporary`, `position`, `max_users`, `is_enter_restricted` and `can_enter`.

### `ChannelRemoved(Channel)`

A channel was deleted (`ChannelRemove`). The payload is the channel as it was last known.

## Users

### `UserUpdated(UserChange)`

A user joined or changed (`UserState`). `UserChange` has:

| Field | Meaning |
|---|---|
| `user: User` | The user after the change (session, name, `user_id`, `channel_id`, mute/deaf flags, comment, avatar, `cert_hash`, `listening`, `listening_volume`, ...). |
| `joined: bool` | `true` if this session was not known before. |
| `moved_from: Option<u32>` | The previous channel, if the user moved. |
| `actor: Option<u32>` | The session that caused the change, e.g. an admin moving someone. |
| `echoed_rights: u32` | The admin rights (`permissions::MUTE_DEAFEN`, `MOVE`, `REGISTER`) whose fields the message carried, so a client can tell when an admin action it sent has been confirmed. |

Your own user arrives here too (`change.user.session == state.session`).

### `UserRemoved { user, actor, reason, ban }`

Another user left, was kicked or was banned (`UserRemove`). `user` is the user as last known,
`actor` the session that removed them (`None` if they simply left), `reason` the given reason and
`ban` whether it was a ban. If **you** are removed, you get `Disconnected(Kicked { .. })`
instead.

## Chat

### `TextMessage(TextMessage)`

A text message for you (`TextMessage`).

| Field | Meaning |
|---|---|
| `actor: Option<u32>` | Sender session; `None` for messages from the server itself. |
| `sender: Option<User>` | The sender as known when the message arrived, without comment and avatar. `None` for the server or an unknown session. |
| `target: TextTarget` | Where it was sent: `sessions` (private), `channels`, `trees`. |
| `message: String` | Server HTML. Sanitise before rendering. |

## Permissions and refusals

### `PermissionDenied(PermissionDenied)`

The server refused something you sent (`PermissionDenied`). Commands never fail because of
permissions on the client side; this event is how you learn about it.

| Field | Meaning |
|---|---|
| `kind: DenyKind` | `Text`, `Permission`, `SuperUser`, `ChannelName`, `TextTooLong`, `H9K`, `TemporaryChannel`, `MissingCertificate`, `UserName`, `ChannelFull`, `NestingLimit`, `ChannelCountLimit`, `ChannelListenerLimit`, `UserListenerLimit` or `Unknown(i32)`. |
| `permission: Option<u32>` | The missing permission bit(s), see `mumble_client_protocol::permissions`. |
| `channel_id`, `session` | What the refusal is about, if the server says so. |
| `reason: Option<String>` | Server text (untrusted). |
| `name: Option<String>` | The offending name, for name-related denials (untrusted). |

### `PermissionsUpdated { channel_id, flush }`

Your effective permissions changed (`PermissionQuery` from the server). The new bits are in
`ServerState::permissions` (channel id → bits). `flush: true` means the server dropped every
cached permission, e.g. after an ACL or group change; ask again with `Handle::query_permissions`
for the channels you need.

## Answers to queries

### `Acl(Box<proto::Acl>)`

A channel's groups and ACL entries, the answer to `Handle::query_acl`. Standard servers send it
only to users with the Write permission; otherwise you get `PermissionDenied` with
`kind == DenyKind::Permission` and `permission == Some(permissions::WRITE)`.

### `UsersQueried(proto::QueryUsers)`

Names for registered user ids (or ids for names), the answer to `Handle::query_users`.

### `BanList(Vec<ban::Ban>)`

The server's ban list, the answer to `Handle::query_ban_list`. Needs the Ban permission in the
root channel. Each `Ban` has `address`, `mask`, `name`, `hash`, `reason`, `start`, `duration`
and helpers (`mask_bits`, `bans_hash`, `start_time`, `end_time`, `is_expired`, `key`).

### `UserList(Vec<registered::RegisteredUser>)`

The server's registered accounts (`user_id`, `name`, `last_seen`, `last_channel`), the answer to
`Handle::query_user_list` and every list the server pushes after a change. Needs the Register
permission in the root channel. `last_seen` and `last_channel` stay `None` on servers that do not
report them.

### `UserStats(Box<proto::UserStats>)`

Connection figures of a person, the answer to `Handle::request_user_stats`. Which fields are set
depends on your permissions; text fields are untrusted.

## Server

### `ServerConfigUpdated(ServerInfo)`

The server sent `ServerConfig` after login. The payload is the full `ServerInfo` after the
change: `version`, `release`, `os`, `max_bandwidth`, `welcome_text`, `allow_html`,
`message_length`, `image_message_length`, `max_users`, `recording_allowed`.

### `ContextAction(ContextActionChange)` (since 0.3.0)

The server added or removed a context-menu entry for this connection (`ContextActionModify`):

- `ContextActionChange::Added { action, text, context }`: a new entry, or a replacement for the
  entry with the same `action`.
- `ContextActionChange::Removed { action }`: the entry with this `action` is gone.

A message without `operation` counts as `Added` (servers before Mumble 1.2.4 do not send it); a
message with an unknown `operation` is skipped. `action` and `text` are passed through unchanged.
The crate keeps no list of entries. Details and security advice: [[Context Actions|Context-Actions]].

## Plugins

### `PluginData(PluginData)`

Data another client sent through the server's plugin data channel (server 1.4+). `sender` is the
sender session as stamped by the server, `data_id` says what the data is (ignore ids you do not
know), `data: Bytes` is untrusted and unvalidated.

## Voice hooks

These two exist for the voice transport. If you use `VoiceTransport`, forward them to it; see
[[Voice]].

### `CryptSetup(CryptSetup)`

UDP crypto parameters (`key`, `client_nonce`, `server_nonce`), passed through as received. Also
emitted during login; the latest value is in `ServerState::crypt`. Forward to
`VoiceTransport::on_crypt_setup`.

### `UdpTunnel(Bytes)`

A voice packet tunnelled through the TCP connection (a raw, unencrypted Mumble UDP packet).
Forward to `VoiceTransport::on_tunnel`.

## End of the connection

### `Disconnected(DisconnectReason)`

Always the last event; the handle stops working afterwards.

| Reason | Meaning |
|---|---|
| `Requested` | `Handle::disconnect` was called or every `Handle` was dropped. |
| `Kicked { actor, reason, ban }` | The server removed you (kick or ban). |
| `Closed` | The server closed the connection. |
| `Timeout` | Nothing received for 30 s. |
| `Error(String)` | Network or protocol failure. |

Messages the server sends that are not listed here (for example `Version` or `ServerSync`) only
update the state, or are handled internally (`Ping`).
