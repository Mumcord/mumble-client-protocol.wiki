# Migrating

Below 1.0 any release may change the interface. This page lists every breaking change from the
[changelog](https://github.com/Mumcord/mumble-client-protocol/blob/main/CHANGELOG.md) with the
code you have to adjust. Releases not listed here (0.2.1) are additions only.

The general advice that avoids most of these breaks: keep a wildcard arm (`_ => {}`) when you
match on the crate's enums, and build `proto` messages with `..Default::default()`.

## 0.2 → 0.3

```toml
mumble-client-protocol = "0.3"
```

### New `Event::ContextAction` variant

`Event` has the new variant `ContextAction(ContextActionChange)` for server-defined context-menu
entries. A `match` on `Event` without a wildcard arm no longer compiles.

Before (0.2):

```rust
match event {
    Event::ChannelUpdated(c) => { /* ... */ }
    // ... every other variant listed explicitly ...
    Event::UserStats(stats) => { /* ... */ }
    Event::Disconnected(reason) => { /* ... */ }
}
```

After (0.3), either handle it:

```rust
match event {
    // ... as before ...
    Event::ContextAction(change) => { /* see Context-Actions */ }
    Event::Disconnected(reason) => { /* ... */ }
}
```

or ignore it and future additions:

```rust
match event {
    // ... the variants you care about ...
    _ => {}
}
```

New in 0.3 without breaking anything: `Handle::send_context_action`, `ContextActionTarget`,
`ContextActionChange` and the `context_action` module with the `SERVER`, `CHANNEL` and `USER`
bits. See [[Context Actions|Context-Actions]].

## 0.2.0 → 0.2.1

No breaking changes. Added `Handle::send_user_remove` (send a `proto::UserRemove` as given, for
single-method bans on Mumble 1.6) and `UserRemoveError::NoBanMethod`. `Handle::remove_user` is
unchanged.

## 0.1 → 0.2

```toml
mumble-client-protocol = "0.2"
```

0.2.0 added the Mumble 1.6 protocol additions. They extend public types.

### New `RejectReason::NoNewConnections`

A Mumble 1.6 server can refuse a login because it takes no new connections (for example while
its database is read-only). Matches on `RejectReason` (or on `proto::reject::RejectType`)
without a wildcard arm have to handle it.

Before (0.1):

```rust
match err {
    ConnectError::Rejected { reason, message } => match reason {
        RejectReason::None => {}
        RejectReason::WrongVersion => {}
        RejectReason::InvalidUsername => {}
        RejectReason::WrongUserPassword => {}
        RejectReason::WrongServerPassword => {}
        RejectReason::UsernameInUse => {}
        RejectReason::ServerFull => {}
        RejectReason::NoCertificate => {}
        RejectReason::AuthenticatorFail => {}
        RejectReason::Unknown(code) => {}
    },
    _ => {}
}
```

After (0.2):

```rust
match err {
    ConnectError::Rejected { reason, message } => match reason {
        // ... as before ...
        RejectReason::NoNewConnections => {
            // the server is up but takes no new connections right now: try again later
        }
        RejectReason::Unknown(code) => {}
    },
    _ => {}
}
```

### New fields in `proto::UserRemove`

`proto::UserRemove` has the new fields `ban_certificate: Option<bool>` and
`ban_ip: Option<bool>`. Struct literals without `..Default::default()` no longer compile.

Before (0.1):

```rust
let m = proto::UserRemove {
    session,
    actor: None,
    reason: Some("spam".into()),
    ban: Some(true),
};
```

After (0.2):

```rust
let m = proto::UserRemove {
    session,
    reason: Some("spam".into()),
    ban: Some(true),
    ..Default::default() // ban_certificate and ban_ip stay None: ban on both, as before
};
```

`Handle::remove_user` sends neither field, which a 1.6 server treats as a ban on certificate and
address, so its behaviour did not change.

### New field in `proto::UserStats`

`proto::UserStats` has the new field `rolling_stats: Option<proto::user_stats::RollingStats>`
(rolling packet statistics from Mumble 1.6 servers). Struct literals without
`..Default::default()` no longer compile.

Before (0.1):

```rust
let m = proto::UserStats {
    session: Some(session),
    stats_only: Some(true),
    // ... every other field listed explicitly ...
};
```

After (0.2):

```rust
let m = proto::UserStats {
    session: Some(session),
    stats_only: Some(true),
    ..Default::default()
};
```

To ask for statistics you do not need to build the message at all:
`handle.request_user_stats(session, true)`.

## Coming from Mumcord's `mumcord-protocol`

0.1.0 was extracted from the Mumcord `crates/protocol` crate (`mumcord-protocol`) and
relicensed under `MIT OR Apache-2.0`. The only behaviour change at that point: the default
client release name servers show is now `mumble-client-protocol <version>`;
`set_client_release` still overrides it.
