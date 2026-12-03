# Context actions

*New in 0.3.0.*

## What context actions are

Mumble servers can add their own entries to a client's context menus: "context actions". A
standard server never adds any on its own. They come from **server-side scripts** that talk to
the server through its RPC interface (Ice; some older server versions also had an experimental
gRPC interface). A script registers a callback for one connected user, the server sends that
user a `ContextActionModify` message, and the client shows a new menu entry, for example
"Move to AFK" on people or "Show stats" on the server.

When the user picks the entry, the client sends a `ContextAction` message back with the entry's
`action` id and what it was used on (the server, a channel or a person). The server passes that
to the script, which does whatever it wants: move someone, post a text message, nothing at all.
Standard servers send no answer to the client.

Entries belong to one connection. A new connection starts without any, and the script has to
add them again.

## Receiving entries: `Event::ContextAction`

```rust
pub enum Event {
    // ...
    ContextAction(ContextActionChange),
    // ...
}

pub enum ContextActionChange {
    /// An entry was added, or an existing one with the same `action` replaced.
    Added { action: String, text: String, context: u32 },
    /// The entry with this `action` was removed.
    Removed { action: String },
}
```

- `action`: the entry's id. Opaque; you send it back unchanged when the user picks the entry.
- `text`: the label to show.
- `context`: bit flags saying where the entry belongs. Several can be set at once.

How the crate reads `ContextActionModify`:

- A message without `operation` counts as `Added`, as on servers before Mumble 1.2.4, which do
  not send the field.
- A message with an unknown `operation` is skipped (logged at trace level).
- Missing `text` or `context` become `""` and `0`.
- `action` and `text` are passed through **unchanged**: not cleaned, not shortened, never logged.
- Context bits beyond the three known ones are kept, not dropped.
- The crate keeps **no list** of entries. Keep your own map, keyed by `action`.

## The context constants

In `mumble_client_protocol::context_action`:

| Constant | Value | The entry belongs to |
|---|---|---|
| `context_action::SERVER` | `0x01` | the server (e.g. a server menu) |
| `context_action::CHANNEL` | `0x02` | channels |
| `context_action::USER` | `0x04` | people |

## Triggering an entry: `Handle::send_context_action`

```rust
pub fn send_context_action(
    &self,
    action: &str,
    target: ContextActionTarget,
) -> Result<(), CommandError>;

pub enum ContextActionTarget {
    Server,        // neither a session nor a channel is sent
    Channel(u32),  // one channel, by id
    User(u32),     // one person, by session
}
```

It sends a `ContextAction` with `action` and only the field that belongs to the target
(`channel_id` for `Channel`, `session` for `User`, neither for `Server`). It fails only with
`CommandError::NotConnected`. It is **not paced**: the server does not rate-limit this message,
so a client has to limit repeated clicks itself.

`ContextActionTarget` and `ContextActionChange` are re-exported at the crate root. The
conversions are also available on their own as `context_action::from_message` and
`context_action::to_message`.

## Example

A bot that keeps the current entries and triggers one on a person:

```rust
use std::collections::BTreeMap;

use mumble_client_protocol::{
    ContextActionChange, ContextActionTarget, Event, context_action,
};

struct Entry {
    label: String,
    context: u32,
}

let mut entries: BTreeMap<String, Entry> = BTreeMap::new();

while let Some(event) = connection.events.recv().await {
    match event {
        Event::ContextAction(ContextActionChange::Added { action, text, context }) => {
            entries.insert(action, Entry { label: text, context });
        }
        Event::ContextAction(ContextActionChange::Removed { action }) => {
            entries.remove(&action);
        }
        Event::Disconnected(_) => {
            entries.clear(); // entries belong to the connection
            break;
        }
        _ => {}
    }
}

// Later, when the user picks an entry on a person:
fn trigger(
    handle: &mumble_client_protocol::Handle,
    entries: &BTreeMap<String, Entry>,
    action: &str,
    session: u32,
) -> Result<(), mumble_client_protocol::CommandError> {
    match entries.get(action) {
        Some(entry) if entry.context & context_action::USER != 0 => {
            handle.send_context_action(action, ContextActionTarget::User(session))
        }
        _ => Ok(()), // unknown entry, or not meant for people
    }
}
```

Menus by place:

- server menu: entries with `SERVER` set, triggered with `ContextActionTarget::Server`;
- channel menu: entries with `CHANNEL` set, triggered with `ContextActionTarget::Channel(id)`;
- person menu: entries with `USER` set, triggered with `ContextActionTarget::User(session)`.

## Security advice for clients

Everything in a context action comes from the server, and through it from whatever script the
server runs. Treat it as untrusted input:

- **Show `text` as plain text.** Escape it; never render it as HTML or Markdown, and never
  interpret it as a link or a command.
- **Cap the length** of the label you display (for example a few dozen characters, cut with an
  ellipsis). The crate passes even very long texts through unchanged, so a server can send
  labels of many kilobytes.
- **Cap the number of entries** you keep and show, so a server cannot fill the menu or memory.
  Remember that `Added` with a known `action` replaces the entry, so a map keyed by `action`
  handles repeats.
- **Rate-limit triggers.** `send_context_action` is not paced and the server does not
  rate-limit it. Debounce clicks and limit how often an entry can be triggered, so a user (or a
  bug) cannot flood the server's script.
- **Do not act on your own.** A client only sends what the user picked; never trigger entries
  automatically, and never derive local actions from `action` ids.
- **Do not log** labels or ids at a level that ends up in shared logs; they can contain personal
  data. The crate itself never logs them.
- Treat a `context` without any known bit as "nowhere": do not show the entry.
- Clear all entries when the connection ends; a new connection starts empty.
