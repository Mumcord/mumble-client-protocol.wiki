# Getting started

This page walks through a small bot: connect, handle events, answer a chat message, disconnect.
It follows [`examples/text_bot.rs`](https://github.com/Mumcord/mumble-client-protocol/blob/main/examples/text_bot.rs)
in the repository, which you can run as it is:

```sh
cargo run --example text_bot -- <host> [port] [username]
```

Run it only against your own server, for example the local test servers from [[Testing]]. The
example accepts every server certificate, which is fine only there.

## Dependency

```toml
[dependencies]
mumble-client-protocol = "0.3"
tokio = { version = "1", features = ["full"] }
```

The crate brings its own TLS stack (rustls with the ring provider); you do not need OpenSSL.
It logs through [`tracing`](https://docs.rs/tracing); add a subscriber if you want to see the
logs. It never logs chat text, names or audio.

## Connecting

`connect` opens the TCP connection, runs the TLS handshake, logs in and returns once the server
has sent `ServerSync`, so the channel tree and the user list are complete when it returns.

```rust
pub async fn connect(config: ConnectConfig) -> Result<Connection, ConnectError>;
```

```rust
pub struct ConnectConfig {
    pub host: String,
    pub port: u16,                           // Mumble's default is 64738
    pub username: String,
    pub password: Option<String>,            // server password, or the user's password
    pub tokens: Vec<String>,                 // access tokens (channel passwords)
    pub identity: Option<ClientIdentity>,    // client certificate; needed to register
    pub verify_cert: CertVerifier,           // your trust decision for the server certificate
    pub login_timeout: Duration,             // limit for TCP connect + TLS + login
}

pub struct Connection {
    pub handle: Handle,                                 // commands, cloneable
    pub events: mpsc::UnboundedReceiver<Event>,         // everything the server tells you
    pub server_cert: Option<ServerCert>,                // the certificate seen in the handshake
}
```

The minimal version, exactly as in the example:

```rust
use std::sync::Arc;
use std::time::Duration;

use mumble_client_protocol::{ConnectConfig, Event, TextTarget, connect};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut connection = connect(ConnectConfig {
        host: "localhost".into(),
        port: 64738,
        username: "text-bot".into(),
        password: None,
        tokens: Vec::new(),
        identity: None,
        // Local test server only: a real client pins the certificate or asks the user.
        verify_cert: Arc::new(|_cert| true),
        login_timeout: Duration::from_secs(10),
    })
    .await?;
    println!("connected; waiting for text messages");
    // ... event loop, see below
    Ok(())
}
```

`connect_with_progress(config, Some(progress))` does the same and calls `progress(n)` with the
number of channels received so far while the initial tree streams in (useful for a loading screen
on large servers). `connect_with_tap(config, progress, Some(tap))` additionally hands every
control frame to a `PacketTap` for debugging tools.

### Server certificate checks

Mumble servers almost always use self-signed certificates, so the crate does **not** check the
certificate against a CA store, and it does not check the host name or the validity dates.
Instead it calls your `verify_cert` callback with the server's certificate during the TLS
handshake and accepts the connection only if the callback returns `true`. The TLS handshake
signature is still verified, so the server must really own the certificate it presents.

```rust
pub type CertVerifier = Arc<dyn Fn(&ServerCert) -> bool + Send + Sync>;
```

`ServerCert` carries `sha1_hex` (the fingerprint Mumble shows), `sha256_hex`, `issuer`,
`valid_from`, `valid_until` (RFC 2822 text), the DER `chain` and the leaf as `pem`.

The usual pattern is trust on first use: on the first connection show the fingerprint to the
user and store it; afterwards accept only that fingerprint. When the callback says no,
`connect` fails with `ConnectError::CertificateRejected(cert)`, which carries the certificate so
you can ask the user and connect again:

```rust
use std::sync::Arc;
use std::time::Duration;

use mumble_client_protocol::{ConnectConfig, ConnectError, ServerCert, connect};

async fn connect_pinned(
    host: &str,
    pinned_sha256: Option<String>,
) -> Result<(), Box<dyn std::error::Error>> {
    let config = ConnectConfig {
        host: host.to_owned(),
        port: 64738,
        username: "bot".into(),
        password: None,
        tokens: Vec::new(),
        identity: None,
        verify_cert: Arc::new(move |cert: &ServerCert| {
            pinned_sha256.as_deref() == Some(cert.sha256_hex.as_str())
        }),
        login_timeout: Duration::from_secs(10),
    };
    match connect(config).await {
        Ok(connection) => {
            // connected; connection.server_cert holds the certificate for an info panel
            let _ = connection;
        }
        Err(ConnectError::CertificateRejected(cert)) => {
            // Unknown or changed certificate: show cert.sha1_hex / cert.sha256_hex to the user,
            // store the fingerprint if they accept it, then connect again.
            println!("untrusted server certificate, SHA-256 {}", cert.sha256_hex);
        }
        Err(other) => return Err(other.into()),
    }
    Ok(())
}
```

Warn the user clearly when a stored fingerprint no longer matches: that is either a planned
certificate change on the server or someone in the middle.

### Client certificate (identity)

On Mumble a client certificate is the user's identity: the server registers accounts by
certificate hash. Without one (`identity: None`) the user can still connect but cannot register.
`ClientIdentity` takes the certificate chain and the private key as DER; the rustls DER types are
re-exported as `mumble_client_protocol::pki_types`:

```rust
use mumble_client_protocol::ClientIdentity;
use mumble_client_protocol::pki_types::{CertificateDer, PrivateKeyDer, PrivatePkcs8KeyDer};

fn identity(cert_der: Vec<u8>, pkcs8_key_der: Vec<u8>) -> ClientIdentity {
    ClientIdentity {
        chain: vec![CertificateDer::from(cert_der)],
        key: PrivateKeyDer::Pkcs8(PrivatePkcs8KeyDer::from(pkcs8_key_der)),
    }
}
```

The crate does not create or store certificates. Generate one with a crate such as `rcgen` (the
live tests do this) or `openssl`, and keep the private key safe: losing it means losing the
account. `ClientIdentity`'s `Debug` output never prints the key. `cert_hash(der)` gives the
SHA-1 hex that servers report for a certificate (`User::cert_hash`).

### Login errors

`ConnectError` tells you what went wrong:

| Variant | Meaning |
|---|---|
| `Resolve(io::Error)` | The host name could not be resolved. |
| `Io(io::Error)` | TCP or other network error. |
| `InvalidAddress(String)` | The host is not a valid server name. |
| `CertificateRejected(Box<ServerCert>)` | Your `verify_cert` returned `false`. |
| `Tls(rustls::Error)` | Any other TLS failure. |
| `Rejected { reason, message }` | The server refused the login; `reason` is a `RejectReason` (`WrongUserPassword`, `WrongServerPassword`, `UsernameInUse`, `ServerFull`, `NoCertificate`, `NoNewConnections`, ...). `message` is server text. |
| `Protocol(ProtocolError)` | Malformed data during login. |
| `Closed` | The server closed the connection during login. |
| `Timeout` | `login_timeout` passed. |

## The event loop

Everything the server tells you arrives on `connection.events`, an unbounded tokio channel (a
slow consumer can never stall the connection or miss keep-alive pings). The state in the handle
is already updated when an event arrives. `Event::Disconnected` is always the last event.

```rust
while let Some(event) = connection.events.recv().await {
    match event {
        Event::TextMessage(text) => {
            let sender = text.sender.as_ref().map_or("server", |u| u.name.as_str());
            println!("{sender}: {}", text.message);
        }
        Event::UserUpdated(change) if change.joined => {
            println!("{} joined", change.user.name);
        }
        Event::Disconnected(reason) => {
            println!("disconnected: {reason:?}");
            break;
        }
        _ => {}
    }
}
```

Always keep a wildcard arm: new variants can appear in any release before 1.0 (0.3.0 added
`Event::ContextAction`). All variants are described on [[Events]].

To read the current state at any time, use `handle.state()` (a cloned `ServerState`) or
`handle.with_state(|s| ...)` (no clone):

```rust
let own_channel = connection
    .handle
    .with_state(|s| s.own_user().map(|u| u.channel_id));
```

`ServerState` has `channels`, `users` (by session), `session` (own session id), `server`
(`ServerInfo`: version, welcome text, message length limits, ...), `crypt` and `permissions`,
plus helpers such as `own_user`, `children`, `users_in`, `listeners_of`, `child_by_name` and
`ancestry`.

## Sending a chat message

`Handle::send_text(&TextTarget, &str)` sends a text message. The message is Mumble HTML; escape
`<`, `>` and `&` if you send plain text. `TextTarget` can name sessions (private message),
channels and channel trees (a channel with all its sub-channels) at once:

```rust
use mumble_client_protocol::TextTarget;

// To the own channel:
if let Some(channel) = connection.handle.with_state(|s| s.own_user().map(|u| u.channel_id)) {
    connection.handle.send_text(&TextTarget::channel(channel), "hello")?;
}
// Privately to one person:
connection.handle.send_text(&TextTarget::user(session), "hi")?;
```

The example bot answers `!ping` where the message came from:

```rust
Event::TextMessage(text) => {
    if text.message.trim() == "!ping" {
        // Answer where the message came from: privately or in the same channels.
        let reply_to = match text.actor {
            Some(session) if !text.target.sessions.is_empty() => TextTarget::user(session),
            _ => text.target.clone(),
        };
        connection.handle.send_text(&reply_to, "pong")?;
    }
}
```

Commands return as soon as the message is queued; they never wait for the server. A refusal
(for example a message that is too long, or no TextMessage permission) arrives later as
`Event::PermissionDenied`. Text messages are rate-limited by the server, so the crate paces them
(a burst of 4, then one every 1.2 s); see [[Commands]].

Received `text.message` is server HTML. Sanitise it before you render it.

## Disconnecting

```rust
connection.handle.disconnect();       // stop taking commands, send what is queued, then close
connection.handle.closed().await;     // wait until the connection has stopped sending
```

`disconnect` sends what is still queued at the pace the server allows, waits until the server
has confirmed it (a ping answered after the last message) and closes; after 2 s the rest is
dropped and logged by kind and count. New commands fail with `CommandError::NotConnected` from
then on. The event stream ends with `Event::Disconnected(DisconnectReason::Requested)`. Dropping
every `Handle` clone also ends the connection with `Requested`.

To wait for the queue without closing, use `handle.flush().await`.

The other ways a connection ends are `DisconnectReason::Kicked { actor, reason, ban }`,
`Closed` (the server closed it), `Timeout` (nothing received for 30 s) and `Error(String)`.
The crate does not reconnect by itself.

## Next steps

- [[Commands]] for everything a `Handle` can do.
- [[Voice]] to send and receive Opus audio.
- [[Context Actions|Context-Actions]] to show the server's custom menu entries.
