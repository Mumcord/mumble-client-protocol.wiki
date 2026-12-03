# Testing

This page is for contributors. The crate has two kinds of tests:

- **Unit tests** (`cargo test`): need nothing but Rust. They cover the wire formats, the state,
  the rate limiter, the voice crypto and packet formats, context actions and more.
- **Live tests** (`tests/*.rs`, marked `#[ignore]`): connect to real, unmodified Mumble servers
  that run locally in Docker. They **only** connect to these local servers, never to public or
  third-party ones. Please keep it that way in new tests.

Before a pull request, run what CI runs:

```sh
cargo fmt --all
cargo clippy --all-targets -- -D warnings
cargo test
cargo doc --no-deps
```

Changes to the protocol handling should also pass the live tests.

## The local test servers (`testenv/`)

Requirements on the host: Docker with compose, `openssl` and `sqlite3`.

```sh
testenv/up.sh                 # start all five servers
testenv/up.sh v15 v14         # or only some of them
testenv/down.sh               # stop them
testenv/down.sh --purge       # stop them and delete their data
```

| Service | Server | Host port (TCP and UDP) |
|---|---|---|
| `v15` | Mumble 1.5.735 | 64738 |
| `v14` | Mumble 1.4.230 | 64739 |
| `v13` | Mumble 1.3 (Debian bullseye `mumble-server` package, built locally on first start) | 64740 |
| `limit` | Mumble 1.5.735 with channel listening disabled | 64741 |
| `v16` | Mumble 1.6.1001 | 64742 |

On first use `up.sh` creates:

- `testenv/.env` with a random SuperUser password (account `SuperUser`) and an empty server
  password;
- `testenv/certs/` with a self-signed server certificate.

Both are throwaway values for these local servers, stay on your machine and are git-ignored.
Never commit them. On the first start of each server, `up.sh` also adds the channels Lobby, Raid
and AFK below Root directly in the server's SQLite database. Autoban is switched off, because the
tests reconnect often.

### Running several instances

Two optional variables move the servers, for example when the default ports are taken or two
checkouts test at the same time:

```sh
MUMBLE_PORT_BASE=65100 MUMBLE_PROJECT=mine testenv/up.sh
MUMBLE_PORT_BASE=65100 MUMBLE_LIVE=1 cargo test --tests -- --ignored --test-threads=1
MUMBLE_PROJECT=mine testenv/down.sh
```

- `MUMBLE_PORT_BASE` (default 64738) is the port of `v15`; `v14`, `v13`, `limit` and `v16`
  follow at +1 to +4.
- `MUMBLE_PROJECT` (default `mcp-testenv`) is the compose project name; each project keeps its
  data in `testenv/data/<project>/`.

## Running the live tests

```sh
testenv/up.sh
MUMBLE_LIVE=1 cargo test --tests -- --ignored --test-threads=1
```

`--test-threads=1` matters: several tests change server-wide state (ban list, registered users).
To run one file, name it, e.g.
`MUMBLE_LIVE=1 cargo test --test live_kick_ban -- --ignored --test-threads=1`.

| Variable | Meaning |
|---|---|
| `MUMBLE_LIVE=1` | Runs the live tests when they are selected with `--ignored`. |
| `MUMBLE_PORT_BASE` | Port of the `v15` server, as above. |
| `MUMBLE_TESTENV_DIR` | Directory with the `.env` file (default: `testenv/`). |
| `MUMBLE_TEST_SERVER_PASSWORD` | Server password, if your servers have one. |
| `SUPERUSER_PASSWORD` | SuperUser password instead of the one in `.env`. |

The tests read the SuperUser password from `testenv/.env` unless `SUPERUSER_PASSWORD` is set.
They create their own client certificates with `rcgen` and accept the servers' self-signed
certificate.

### What the live tests cover

| File | Servers | Covers |
|---|---|---|
| `tests/live.rs` | v15, v14, v13, limit | Full login and command flow, listening and listener volume, the 1.3 refusal of listening, listener limits as typed denials, certificate rejection with the fingerprint, version before Authenticate, ACL queries. |
| `tests/voice_live.rs` | v15, v14 | UDP audio, listener detection, whisper and shout, fallback to TCP and back. |
| `tests/live_kick_ban.rs` | v15, v16 | Kick and ban, and single-method bans on Mumble 1.6. |
| `tests/live_ban_list.rs` | v15 | Reading and writing the ban list. |
| `tests/live_registered_users.rs` | v15 | The registered-user list, renaming and unregistering. |
| `tests/live_drain.rs` | v15 | `disconnect` sends what is still in the rate-limited queue. |

Context actions (0.3.0) are covered by unit tests only: a standard server sends
`ContextActionModify` only on request of a script through its RPC interface, which the test
servers do not run.

## CI

The `live` job in `.github/workflows/ci.yml` does the same on every run: it installs `sqlite3`,
runs `testenv/up.sh`, runs the live tests with `MUMBLE_LIVE=1` and one thread, prints the last
server log lines on failure and finally runs `testenv/down.sh --purge`.

## Troubleshooting

- **"tls handshake eof" or refused logins after many runs:** a server may have banned your host.
  The test servers have autoban off; if you changed their config, restart with
  `testenv/down.sh --purge && testenv/up.sh`.
- **Ports taken:** use `MUMBLE_PORT_BASE` and `MUMBLE_PROJECT` as shown above.
- **A server does not come up:** `up.sh` waits up to 120 s per server for its database and
  prints the last log lines if it times out. `docker logs <container>` shows more; the
  containers' names start with the project name (`mcp-testenv-` by default).
