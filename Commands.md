# Commands

Every command goes through `Handle`, which is `Clone` and can be shared between tasks. This page
lists every public method as of 0.3.0.

## How commands behave

- **Queued, not awaited.** A command returns as soon as the message is queued. It does not wait
  for the server and does not tell you whether the server accepted it.
- **Success shows up as state.** An accepted change arrives as an event and in
  `Handle::state()` (for example `join_channel` → `Event::UserUpdated` with your new
  `channel_id`).
- **Refusals arrive as events.** The crate does not check permissions itself (servers differ);
  a refusal arrives later as `Event::PermissionDenied`.
- **Errors** are `CommandError`:
  - `NotConnected`: the connection is gone, or `disconnect` was called.
  - `Unsupported { feature, required, server }`: the connected server is too old for this
    command (checked against the version the server reported; nothing is sent).
- **Pacing.** Standard servers drop messages that come faster than their rate limit. The crate
  therefore paces `UserState`, `TextMessage`, `ChannelState`, `Acl` (also ACL queries) and
  `Version` messages to a burst of 4 and then one every 1.2 s, and plugin data on its own budget.
  Nothing is dropped; a long burst is just delayed. Batch related changes where the API allows it
  (`listen` takes several channels at once). Other messages go out immediately.

## Connection and state

| Method | What it does |
|---|---|
| `fn is_connected(&self) -> bool` | Whether the connection is still up. |
| `fn state(&self) -> ServerState` | A snapshot (clone) of the server state. |
| `fn with_state<R>(&self, f: impl FnOnce(&ServerState) -> R) -> R` | Reads the state without cloning. Keep `f` short: it holds the state lock. |
| `fn server_version(&self) -> Option<MumbleVersion>` | The version the server reported. |
| `async fn ping(&self) -> Option<Duration>` | Sends a Mumble ping and waits for the answer: the round-trip time. Because the server handles messages in order, the answer also proves the connection is alive. `None` if the connection ends first. Keep-alive pings every 5 s are sent automatically; you do not need this for that. |
| `async fn flush(&self) -> Result<(), CommandError>` | Waits until everything queued so far has been sent and processed by the server (confirmed by a ping answered afterwards). Paced messages beyond the burst take 1.2 s each, so wrap it in a timeout if needed. `NotConnected` if the connection ends first. |
| `fn disconnect(&self)` | Closes gracefully: sends what is still queued, confirms it like `flush`, then closes; after 2 s the rest is dropped and logged by kind and count. New commands fail from now on. `Event::Disconnected(Requested)` follows. |
| `fn closed(&self) -> impl Future<Output = ()> + Send` | Resolves once the connection has stopped sending: after `disconnect` when the queue is drained or its time is up, otherwise when the connection is lost. |

Process-wide: `set_client_release(release: impl Into<String>)` sets the release name servers
show for this client (default `mumble-client-protocol <version>`). Only the first call takes
effect; call it before the first `connect`.

## Own user

All of these send a `UserState` for your own session (paced).

| Method | Sends | Notes |
|---|---|---|
| `fn join_channel(&self, channel_id: u32) -> Result<(), CommandError>` | `channel_id` | Refused with `PermissionDenied` if you may not enter. |
| `fn set_self_mute(&self, mute: bool) -> Result<(), CommandError>` | `self_mute` | |
| `fn set_self_deaf(&self, deaf: bool) -> Result<(), CommandError>` | `self_deaf` (and `self_mute = true` when deafening) | Deafening also mutes; the server enforces this too. |
| `fn listen(&self, channels: &[u32]) -> Result<(), CommandError>` | `listening_channel_add` | Starts listening to (following) channels. Needs server 1.4+, else `Unsupported`. Limits arrive as `DenyKind::ChannelListenerLimit` / `UserListenerLimit`. |
| `fn unlisten(&self, channels: &[u32]) -> Result<(), CommandError>` | `listening_channel_remove` | Needs server 1.4+. |
| `fn set_listener_volume(&self, channel_id: u32, volume: f32) -> Result<(), CommandError>` | `listening_volume_adjustment` | Stores a volume factor for a listened channel on the server (0.0 = silent). Needs server 1.5+. The crate does not mix audio, so apply the volume locally as well. |
| `fn set_texture(&self, image: Vec<u8>) -> Result<(), CommandError>` | `texture` | Sets your avatar; an empty vector removes it. Scaling to the server limit is up to you. |
| `fn set_comment(&self, comment: String) -> Result<(), CommandError>` | `comment` | HTML; an empty string removes it. |
| `fn set_plugin_context(&self, context: Vec<u8>, identity: String) -> Result<(), CommandError>` | `plugin_context`, `plugin_identity` | Game context and identity for positional audio; the server exchanges positions only between users with the same context. Empty values mean "no game". |
| `fn register_self(&self) -> Result<(), CommandError>` | `user_id = 0` | Registers your certificate under your current name. Needs a client certificate and the SelfRegister permission; success shows up as a `user_id` on your user. |

## Access tokens

| Method | What it does |
|---|---|
| `fn set_access_tokens(&self, tokens: Vec<String>) -> Result<(), CommandError>` | Replaces the access tokens (channel passwords) of this session by sending a repeated `Authenticate` with only the tokens, as official clients do. The server re-evaluates the ACLs and resends which channels you may enter. |
| `fn access_tokens(&self) -> Vec<String>` | The tokens last sent (at login or with `set_access_tokens`). |

## Text and blobs

| Method | What it does |
|---|---|
| `fn send_text(&self, target: &TextTarget, message: &str) -> Result<(), CommandError>` | Sends a `TextMessage` (Mumble HTML) to the sessions, channels and channel trees in `target`. `TextTarget::channel(id)` and `TextTarget::user(session)` build the common cases. Paced. A too long message is refused with `DenyKind::TextTooLong`; the limits are in `ServerInfo::message_length` / `image_message_length`. |
| `fn request_blobs(&self, textures: &[u32], comments: &[u32], channel_descriptions: &[u32]) -> Result<(), CommandError>` | `RequestBlob`: asks for avatars and comments (by session) and channel descriptions (by channel id) that were announced only by hash. They arrive as `UserUpdated` / `ChannelUpdated`. |

## Permissions and ACL

| Method | What it does |
|---|---|
| `fn query_permissions(&self, channel_id: u32) -> Result<(), CommandError>` | `PermissionQuery` for one channel; the answer arrives as `Event::PermissionsUpdated` and in `ServerState::permissions`. |
| `fn query_acl(&self, channel_id: u32) -> Result<(), CommandError>` | `Acl { query: true }`; the answer arrives as `Event::Acl`. Standard servers answer only users with the Write permission in that channel or the root channel; otherwise `PermissionDenied` with `permission == Some(permissions::WRITE)`. Paced. |
| `fn send_acl(&self, acl: proto::Acl) -> Result<(), CommandError>` | Replaces a channel's ACL and groups. Groups and entries you leave out are removed by the server. Needs Write. Paced. |
| `fn query_users(&self, ids: Vec<u32>) -> Result<(), CommandError>` | `QueryUsers`: names for registered user ids (e.g. those in an ACL); the answer arrives as `Event::UsersQueried`. |

## Channels

| Method | What it does |
|---|---|
| `fn send_channel_state(&self, state: proto::ChannelState) -> Result<(), CommandError>` | Creates or edits a channel. Without `channel_id` the server creates a new one. Needs the matching permissions (MakeChannel, Write, ...). Paced. |
| `fn send_channel_remove(&self, channel_id: u32) -> Result<(), CommandError>` | Deletes a channel with its sub-channels; the server moves the people in them to the parent. Needs Write. |

## Other users and moderation

| Method | What it does |
|---|---|
| `fn move_user(&self, session: u32, channel_id: u32) -> Result<(), CommandError>` | `UserState` for another session with a new channel. Needs Move. Paced. |
| `fn send_admin_user_state(&self, m: proto::UserState) -> Result<(), CommandError>` | Sends a `UserState` for another person as given (`m.session` names them), e.g. server mute, deafen, suppress or priority speaker. Needs MuteDeafen. Paced. |
| `fn request_user_stats(&self, session: u32, stats_only: bool) -> Result<(), CommandError>` | `UserStats` request; the answer arrives as `Event::UserStats`. `stats_only` leaves out certificates and client version. |
| `fn remove_user(&self, session: u32, reason: Option<&str>, ban: bool) -> Result<(), CommandError>` | `UserRemove`. `ban: false` kicks; `ban: true` bans with the server's default length on certificate **and** address. An empty reason is not sent. Needs Kick or Ban in the root channel. The result arrives as `Event::UserRemoved` (or `PermissionDenied`). |
| `fn send_user_remove(&self, m: proto::UserRemove) -> Result<(), UserRemoveError>` | Sends a `UserRemove` as given (since 0.2.1). This is how you ban by certificate only or by address only on a Mumble 1.6 server (`ban_certificate`, `ban_ip`; a missing field counts as `true`). See below. |

`send_user_remove` returns `UserRemoveError`:

- `NoBanMethod` if `ban == Some(true)` and both `ban_certificate` and `ban_ip` are
  `Some(false)`. A 1.6 server would silently drop such a message (no ban, no kick), so it is
  never sent.
- `Command(CommandError)` for the usual errors.

Things to know before you offer single-method bans:

- Servers before 1.6 ignore both fields and always ban on certificate and address. Check
  `Handle::server_version()` first.
- A certificate-only ban of a person without a certificate is also dropped silently by the
  server. Check `User::cert_hash` first, or watch for `Event::UserRemoved`.
- Bans through `UserRemove` never have an end. For a chosen duration, edit the ban list.
- Without `ban == Some(true)` the message is a kick and both fields are ignored.

```rust
use mumble_client_protocol::{MumbleVersion, proto};

// Ban by certificate only. Older servers would ban on the address as well.
let is_16 = handle
    .server_version()
    .is_some_and(|v| v >= MumbleVersion::new(1, 6, 0));
if is_16 {
    if let Err(err) = handle.send_user_remove(proto::UserRemove {
        session,
        reason: Some("spam".into()),
        ban: Some(true),
        ban_certificate: Some(true),
        ban_ip: Some(false),
        ..Default::default()
    }) {
        eprintln!("ban not sent: {err}");
    }
}
```

## Ban list and registered users

| Method | What it does |
|---|---|
| `fn query_ban_list(&self) -> Result<(), CommandError>` | Asks for the ban list; the answer arrives as `Event::BanList`. Needs Ban in the root channel. |
| `fn send_ban_list(&self, bans: &[ban::Ban]) -> Result<(), CommandError>` | **Replaces** the whole ban list. The protocol has no single-entry change: read the list, apply your change, send the full list back. Needs Ban. |
| `fn query_user_list(&self) -> Result<(), CommandError>` | Asks for the registered accounts; the answer, and every push after a change, arrives as `Event::UserList`. Needs Register in the root channel. |
| `fn change_registered_user(&self, user_id: u32, name: Option<&str>) -> Result<(), CommandError>` | `Some(name)` renames the account; `None` removes the registration (the person can connect as a guest again). The server applies this single entry; the effect arrives as a fresh `Event::UserList`, a refusal (e.g. name taken) as `PermissionDenied`. |

## Whisper and shout

| Method | What it does |
|---|---|
| `fn send_voice_target(&self, target: &proto::VoiceTarget) -> Result<(), CommandError>` | Defines or replaces voice target `target.id` (1..=`VOICE_TARGET_MAX`, which is 30). Audio sent to that id (`OutgoingAudio::to_target`) reaches its receivers. The server silently leaves out receivers the Whisper permission does not allow. |

## Plugin data

| Method | What it does |
|---|---|
| `fn send_plugin_data(&self, receivers: &[u32], data_id: &str, data: Vec<u8>) -> Result<(), CommandError>` | `PluginDataTransmission` to the given sessions. Needs server 1.4+. The server drops data over `PLUGIN_DATA_MAX` (1000) bytes and rate-limits senders; the crate paces below that limit, so bursts are delayed, not lost. |
| `fn send_plugin_data_low(&self, receivers: &[u32], data_id: &str, data: Vec<u8>) -> Result<PluginTicket, CommandError>` | The same with low priority (meant for third-party plugin messages): it goes only when no `send_plugin_data` frame is waiting and is dropped after waiting 10 s. `PluginTicket::outcome().await` gives `LowOutcome::Sent`, `Expired` or `Disconnected`; dropping the ticket is fine. |
| `fn plugin_data_expired(&self) -> u64` | How many low-priority messages were dropped on this connection. |

## Context actions

| Method | What it does |
|---|---|
| `fn send_context_action(&self, action: &str, target: ContextActionTarget) -> Result<(), CommandError>` | Triggers a server-defined context action (since 0.3.0). Sends a `ContextAction` with `action` and only the field of the target: nothing for `ContextActionTarget::Server`, `channel_id` for `Channel(id)`, `session` for `User(session)`. Standard servers send no answer; the server-side script may reply with a text message. **Not paced**: the server does not rate-limit it, so limit repeated clicks yourself. |

See [[Context Actions|Context-Actions]].

## Voice hooks

You normally do not call these yourself; `VoiceTransport` does (see [[Voice]]).

| Method | What it does |
|---|---|
| `fn send_tunnel(&self, packet: Bytes) -> Result<(), CommandError>` | Sends a raw Mumble UDP packet through the TCP tunnel (`UDPTunnel`). |
| `fn send_crypt_setup(&self, crypt: CryptSetup) -> Result<(), CommandError>` | Sends `CryptSetup`: empty to request a resync, with `client_nonce` to answer a server resync request. |
| `fn report_voice_link(&self, ping: Option<UdpPing>, crypt: CryptStats)` | Sets the voice figures the next keep-alive pings report to the server (UDP ping, `None` while on TCP, and the packet counters). The server shows them to others in user statistics. `VoiceTransport` does **not** call this; feed it from `VoiceTransport::stats()` if you want others to see your UDP figures. |
