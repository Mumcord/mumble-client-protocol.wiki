# Voice

The crate carries voice but does not process audio. `VoiceTransport` sends and receives
**encoded Opus packets** over Mumble's encrypted UDP channel, with a fallback to the TCP tunnel.
Capturing, encoding, decoding, jitter buffering, mixing and playback are up to your application
(for example with `cpal` and an Opus binding).

## What it provides

- OCB2-AES128 encryption of the UDP voice channel, with nonce resync through `CryptSetup`.
- Both packet formats: the protobuf format (`MumbleUDP.proto`) for servers 1.5 and newer, the
  legacy format for older or unknown servers. The format is picked from the server version.
- Encrypted UDP pings every second and automatic choice of the path:
  - voice starts on the TCP tunnel and moves to UDP at the first UDP ping reply;
  - after 4 s without a valid UDP packet it falls back to TCP;
  - after 3 answered pings in a row it returns to UDP.
  Packets are accepted on both paths at all times; right after a recovery the server may keep
  sending over TCP until you talk.
- Per-packet information: speaker session, sequence number, terminator flag, positional data,
  whether the audio reached you only because you listen to the channel (`via_listener`), and
  whether it was a whisper or shout (`whisper`).
- Link statistics (loss, round-trip time, packet counters) for a bitrate controller.

Not included: Opus, any audio device handling, jitter buffer, mixing, positional audio
processing.

## Starting the transport

```rust
pub async fn start(
    handle: Handle,
    server: SocketAddr,
) -> io::Result<(VoiceTransport, mpsc::UnboundedReceiver<VoiceEvent>)>;
```

Start it after `connect`, with the server's resolved address (the same port as the TCP
connection). It uses the crypto parameters from the login (`ServerState::crypt`). Because the
control connection has a single event stream, **you must forward two events** to it:
`Event::CryptSetup` → `on_crypt_setup` and `Event::UdpTunnel` → `on_tunnel`.

This mirrors the setup in the repository's voice live test:

```rust
use std::net::SocketAddr;
use std::sync::Arc;

use mumble_client_protocol::{Event, VoiceEvent, VoiceTransport};

let server: SocketAddr = ([127, 0, 0, 1], 64738).into();
let (voice, mut voice_events) = VoiceTransport::start(conn.handle.clone(), server).await?;
let voice = Arc::new(voice);

// Forward the voice-related control events.
let forward = Arc::clone(&voice);
let mut control = conn.events;
tokio::spawn(async move {
    while let Some(event) = control.recv().await {
        match event {
            Event::CryptSetup(c) => forward.on_crypt_setup(c),
            Event::UdpTunnel(p) => forward.on_tunnel(p),
            _ => {} // handle the other events here too
        }
    }
});

// Received audio and path changes.
while let Some(event) = voice_events.recv().await {
    match event {
        VoiceEvent::Packet(p) => {
            // p.payload is Opus data from session p.session: decode and play it.
        }
        VoiceEvent::TransportChanged(t) => println!("voice now over {t:?}"),
    }
}
```

The transport stops when you drop it and also stops by itself when the control connection ends
(`is_running()` turns `false`).

## Sending audio

```rust
pub fn send_audio(&self, audio: OutgoingAudio);  // queues one packet, never waits
```

```rust
use bytes::Bytes;
use mumble_client_protocol::OutgoingAudio;

// One 20 ms Opus packet (2 frames of 10 ms) to the own channel:
voice.send_audio(OutgoingAudio::new(Bytes::from(opus_bytes), 2, false));
// The last packet of a transmission sets is_last:
voice.send_audio(OutgoingAudio::new(Bytes::from(last_bytes), 2, true));
// Whisper/shout to voice target 1, with a position:
voice.send_audio(
    OutgoingAudio::new(Bytes::from(opus_bytes), 2, false)
        .to_target(1)
        .with_position(Some([0.0, 1.5, 3.0])),
);
```

`OutgoingAudio` fields: `payload` (Opus data), `frames` (number of 10 ms frames; the sequence
number advances by this), `is_last` (terminator), `target` (0 = normal talking, 1..=30 = a
voice target defined with `Handle::send_voice_target`), `positional`.

The Opus payload must not exceed `MAX_VOICE_PAYLOAD` bytes (958: Mumble's 1024-byte packet
limit minus the largest header and a safety margin). Larger packets are dropped and counted in
`LinkStats::oversized`.

## Received audio

`VoiceEvent::Packet(VoicePacket)`:

| Field | Meaning |
|---|---|
| `session: u32` | The speaking user. |
| `seq: u64` | Sequence number in 10 ms frames. |
| `payload: Bytes` | Opus data (untrusted; your decoder must cope with garbage). |
| `is_last: bool` | Last packet of the speaker's transmission. |
| `via_listener: bool` | The audio reaches you only because you listen to the speaker's channel. |
| `whisper: Option<WhisperKind>` | `Shout` if a channel of the speaker's target reached you, `Whisper` if the target names you. |
| `positional: Option<[f32; 3]>` | The speaker's position. |
| `transport: Transport` | `Udp` or `Tcp`: the path this packet came on. |

`VoiceEvent::TransportChanged(Transport)` reports when the outgoing path changes.

## Statistics

- `voice.stats() -> LinkStats`: `transport`, `loss` (0.0–1.0 over the last seconds; always 0.0
  on TCP), `rtt` (smoothed UDP round trip, `None` on TCP or before the first measurement),
  `crypt: CryptStats` (`good`, `late`, `lost`, `resync`), `oversized`, `audio_sent`,
  `audio_received`.
- `voice.transport() -> Transport`.

The server shows other users your connection figures from the numbers your keep-alive pings
report. `VoiceTransport` does not feed those itself; if you want your UDP figures to show up,
call `Handle::report_voice_link(Some(UdpPing { avg_ms, packets }), stats.crypt)` from time to
time (with `None` for the ping while on TCP).

## Server query without connecting

The `query` module builds and reads the UDP ping that asks a server for its version, user count
and user limit (for server lists), without connecting:

- `encode_query(echo: u64) -> Vec<u8>`: the protobuf request (servers 1.5+);
- `encode_legacy_query(echo: u64) -> Vec<u8>`: the legacy 12-byte request (all servers since
  1.2.3; its version field cannot hold a patch above 255);
- `decode_answer(data: &[u8]) -> Option<QueryAnswer>` with `version`, `users`, `max_users`,
  `echo`.

Send the bytes yourself with a `UdpSocket` to the server's port. Ask in the modern format and
fall back to the legacy one so old servers answer too. Servers answer only when pings are allowed
(`allowPing`, on by default).
