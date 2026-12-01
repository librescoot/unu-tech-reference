# librescoot-lsd (lsd)

## Description

The Librescoot Daemon is a web management interface for the scooter. It runs on the MDB, is built from the [lsc repository](https://github.com/librescoot/lsc) (`cmd/lsd`) and installed by the lsc package, and serves an embedded single-page UI plus a small HTTP API over the same Redis interfaces the vehicle services already expose. It also serves the bounded `cloud:pairing` RPC for the dashboard's explicit Connect flow.

Pages: dashboard with live vehicle, battery, connectivity, board and fault state and the vehicle commands; a schema-driven settings editor; navigation destination and saved locations; keycard management; a file browser for `/data`; cloud connectivity (Connect code pairing, Sunshine bootstrap, radio-gaga and uplink-service configs); updates (per-board status, channel, local `.mender` and `.delta` install); Librescoot systemd units; log bundles, journal viewer, map and modem details.

## Command-Line Options

```
  -addr string          HTTP listen address (default "192.168.7.1:8090")
  -wg-interface string  Also listen on this WireGuard interface when -token is
                        set (default wg0 with the default -addr)
  -redis-addr string    Redis server address (default "localhost:6379")
  -data string          Data directory exposed in the file browser and used for
                        keycard, OTA and log-bundle paths (default "/data")
  -token string         Require this bearer token on every request and enable
                        the shell and the WireGuard listener (default: no
                        auth, no shell, usb0 only)
  -allow-host string    Comma-separated extra hostnames accepted in the Host
                        header
  -sunshine-url string  Sunshine instance for the Cloud page (default "https://sunshine.rescoot.org")
  -no-shell             Disable the shell page and its API even when -token
                        is set
  -version              Print version and exit
```

## Systemd Unit

`librescoot-lsd.service`, MDB only, enabled by default. `After=valkey.service librescoot-netconfig.service`, `Requires=valkey.service`. The binary is `/usr/bin/lsd`.

The primary address is the MDB's usb0 address, so its reachability follows the usb0 link: that listener is available while the dashboard is powered or the usb0 gate is held open (`system[usb0-gate]`, `scooter.usb0-policy`). While the address cannot be bound (usb0 down, UMS mode) the daemon retries every five seconds instead of exiting. When `-token` is set, an independent listener also follows the IPv4 address of `wg0` (with the default `-addr`) or of the interface named by `-wg-interface`. Without a token there is no WireGuard listener. Neither listener binds to the mobile-network interface.

## Redis Operations

### Hashes read

`vehicle`, `engine-ecu`, `battery:0`, `battery:1`, `aux-battery`, `cb-battery`, `power-manager`, `power-mux`, `system`, `scooter`, `gps`, `internet`, `modem`, `alarm`, `dashboard`, `keycard`, `navigation`, `ota`, `maps`, `settings`, `version:mdb`, `version:dbc`; the key `settings:schema`; the sets `vehicle:fault`, `engine-ecu:fault`, `battery:0:fault`, `battery:1:fault`; the stream `events:faults`.

### Subscribed channels

The same names as the hashes above plus `keycard:events`. Each notification is turned into one Server-Sent Event carrying the field's new value (or the fault set, or the keycard event), which is how the UI stays live without polling.

### Hashes written

- `settings` - setting writes (`HSET`, or `HDEL` to restore a default), followed by `PUBLISH settings <key>`; saved locations under `dashboard.saved-locations.<id>.*` with `PUBLISH settings dashboard.saved-locations.<id>`
### Route-plan RPC

Navigation changes use the existing `settings:route-plan` Redis IPC channel: `plan.get`, `plan.replace`, `plan.clear`, `plan.append`, `plan.remove`, and `plan.advance`. A compatible settings-service owns the plan and projects it into `navigation`; LSD does not write the destination hash directly. Removing a stop checks the expected revision, and skipping a stop checks the expected plan and stop IDs., `destination` last

### Cloud pairing RPC

The MDB daemon consumes `cloud:pairing` requests with methods `start`, `status` and `stop`. Requests use a unique ID, a matching `cloud:pairing:reply:<id>` pub/sub channel, an empty payload and a deadline no more than 15 seconds ahead. The dashboard subscribes before enqueueing. The daemon checks the current `vehicle[state]` for `stand-by` or `parked` before starting; stale requests and arbitrary reply channels/arguments are rejected. Replies contain only the bounded pairing state, short display code, fixed Connect URL and expiry, never polling or cloud credentials. The explicit worker is shared with the web and Bluetooth interfaces; stopping requests a cooperative pause between steps.

Status reads and mutations use separate bounded queues with one worker each. Slow status reads do not block start or stop. Mutations execute in FIFO order. Requests recheck their deadline before execution, and start also checks the current vehicle state. Queue overflow returns a bounded failure response without starting more workers.

### Lists pushed

| List | Payloads |
|------|----------|
| `scooter:state` | `lock`, `unlock` |
| `scooter:seatbox` | `open` |
| `scooter:horn` | `on`, `off` (a "honk" is `on` followed by `off` after 400 ms) |
| `scooter:blinker` | `off`, `left`, `right`, `both` |
| `scooter:alarm` | `arm`, `disarm`, `stop`, `start:5` |
| `scooter:power` | `run`, `hibernate`, `hibernate-manual`, `hibernate-for:<seconds>`, `hibernate-cancel`, `reboot` |
| `settings:overlay` | `apply:service`, `clear:service` |
| `scooter:keycard` | `add:<uid>`, `remove:<uid>`, `set-master:<uid>`, `learn:start`, `learn:stop`, `learn:master:start`, `learn:master:stop`, `reset`; the daemon waits for `keycard[command-result]` |
| `scooter:update:<board>` | `check-now`, `preview-channel:<channel>`, `update-from-file:<path>#sha256=<hex>` |
| `scooter:hardware` | `dashboard:on`, before copying a DBC update file to the dashboard |

## HTTP API

Every request must name lsd in its `Host` header: the IP and port of the listener it arrived on, `localhost` or a loopback address at any port, or a name given with `-allow-host`. Other hosts get `421 Misdirected Request`, which defeats DNS rebinding. All routes accept the optional bearer token as `Authorization: Bearer` or `?token=`. State-changing requests carrying a foreign `Origin` or `Sec-Fetch-Site` are rejected.

| Request | Behaviour |
|---|---|
| `GET /` | Embedded UI |
| `GET /api/info` | Version, data directory, Sunshine URL, whether a token is required, whether the shell is enabled |
| `GET /api/status` | Snapshot: the hashes above plus the fault sets |
| `GET /api/stream` | Server-Sent Events: a `status` snapshot, then `{h, f, v}` field patches, `{h, f: "fault", set}` fault sets, and `keycard:events` payloads |
| `GET /api/faults`, `GET /api/events` | Fault sets; recent `events:faults` entries |
| `GET /api/settings`, `GET /api/settings/schema`, `PUT /api/settings/set` | Values, schema, validated batch write `{values: {key: value}}` |
| `POST /api/control` | `{action}` from the fixed table above |
| `GET/POST /api/navigation`, `POST /api/navigation/plan`, `PUT/DELETE /api/navigation/locations` | Destination, ordered route plan, guarded stop edits and saved locations |
| `GET /api/keycards`, `POST /api/keycards/command` | UID lists and `scooter:keycard` commands with their result |
| `GET/PUT/DELETE /api/files`, `POST /api/files/mkdir`, `GET /files/<path>` | File browser under `-data`; folders download as tar |
| `GET/POST /api/cloud/pairing` | Read pairing state or explicitly start/stop (`{action: "start"}` or `"stop"`); no-store response |
| `GET /api/cloud`, `POST /api/cloud/bootstrap`, `POST /api/cloud/config` | Identity and service state; Sunshine bootstrap with a token or online installer URL; install a pasted config |
| `GET /api/updates`, `PUT /api/updates/upload`, `POST /api/updates/action` | OTA state; stage a `.mender` or `.delta` under `/data/ota/<board>`; check, preview, channel switch, install, delete |
| `GET /api/services`, `POST /api/services/action` | Known units; start, stop, restart, enable, disable |
| `GET/POST /api/system/logs`, `GET /api/system/journal` | Log bundles via `lsc logs`; journal tail per unit or dmesg |
| `POST /api/shell`, `POST /api/shell/signal` | Run one `sh -c` command as root with streamed output; signal a running command. Only with `-token`; also require `Content-Type: application/json` and `X-Lsd-Shell: 1` |

### Sunshine setup

The Cloud page's Connect account flow starts an explicit worker and displays a code for approval at `connect.librescoot.org/pair`. The dashboard's Settings > Cloud > Connect account uses the same worker and a static QR for that URL. Existing owners approve their own scooter, retaining existing credentials. The scooter must be online; radio-gaga verifies and applies its own configuration.

Alternatively, generate an installer credential in [Sunshine Account settings](https://sunshine.rescoot.org/account/security#bootstrap-tokens); developer mode is not required. The Cloud page accepts its bootstrap token or an online installer URL (`/install/u/<token>` or `/a/<code>`). Installer URLs must point to the instance selected by `-sunshine-url`. LSD submits hardware identifiers to `POST /api/v1/scooters/bootstrap` and installs the returned radio-gaga configuration. Any pending scooter claim must be accepted in Sunshine; another account's credential cannot take ownership of an already-owned scooter.

Offline claim URLs (`/c/<code>` and `/i/<code>`) run in the scooter's shell, not in LSD's bootstrap form.

### DBC updates

The DBC's update-service runs on the DBC with its own `/data`. A file uploaded for the DBC is staged on the MDB under `/data/ota/dbc`; on install the daemon powers the dashboard on if needed, copies the file to the DBC's `/data/ota/dbc` through the DBC's data-server on `192.168.7.2:8080`, and queues `update-from-file` with the file's SHA-256 on `scooter:update:dbc`.

## Security

The daemon runs as root and has full control over the scooter. The browser shell is served only when `-token` is set, which puts every request on every listener behind the token; `-no-shell` disables it even then. The shipped unit sets no token, so the shell is off and the other pages work over usb0 without authentication. Without `-token` lsd listens only on usb0. The WireGuard listener requires `-token`, since every peer on the tunnel could otherwise control the scooter, including unlock. Neither listener binds to the mobile-network interface. The `Host` allowlist keeps a web page in a browser on either link from reaching lsd through DNS rebinding. There is no TLS; USB is point-to-point and WireGuard encrypts its traffic.
