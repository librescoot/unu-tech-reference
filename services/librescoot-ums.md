# librescoot-ums (ums-service)

## Description

Manages USB gadget mode switching on the MDB between network (`g_ether`) and USB Mass Storage (`g_mass_storage`) modes. In UMS mode, exposes a 1 GB FAT32 virtual drive at `/data/usb.drive` to the host PC. On switching back to normal mode, processes files placed on the drive: syncs settings and WireGuard configs, installs Mender updates, runs scripts, and transfers maps to the DBC.

## Command-Line Options

```
REDIS_ADDR=localhost:6379    Redis server address (environment variable)
REDIS_PASSWORD=              Redis password (environment variable)
UMS_MAP_TIMEOUT=10m          Per-file timeout for map transfers (environment variable)
UMS_SCRIPT_TIMEOUT=2m        Per-script timeout: mdb.sh run, dbc.sh transfer and run (environment variable)
UMS_MENDER_TIMEOUT=15m       Per-file timeout for Mender update transfers (environment variable)
```

## Redis Operations

### Hash: `usb`

**Fields read/written:**

- `mode` - Current USB mode (`normal`, `ums`, `ums-by-dbc`)

**Fields written:**

- `status` - Service status (`idle`, `preparing`, `active`, `processing`, `awaiting-reboot`, `rebooting`)
  - `awaiting-reboot` covers the hand-off to update-service and installation. After installation completes and the vehicle-state safety gate passes, `rebooting` is published briefly before the reboot or DBC power-cycle command. The status returns to `idle` when the trigger fails, the wait fails/times out, or a new UMS session cancels the pending operation.
- `step` - Current processing step (`settings`, `wireguard`, `radio-gaga`, `uplink-service`, `onboot`, `updates`, `maps`, or empty). The script stage runs without setting `step`.
- `progress` - Upload progress percentage (0–100) during file transfers
- `detail` - Human-readable transfer sub-step (e.g. `map.mbtiles (120/380 MB)`)

**Subscribed channel:** `usb`

- `mode` - Triggers mode switch when published

### List: `usb:log`

Processing events are pushed here in real-time during UMS exit processing. Capped at 100 entries. Also written to `ums_log.txt` on the drive at the end of processing.

### LED feedback

Uses blinker channels 3, 4, 6, 7 via `scooter:led:fade` to indicate UMS state:

| State | LEDs |
|-------|------|
| UMS active (host connected) | All 4 blinker channels on |
| `ums-by-dbc`: first disconnect, waiting for PC | Front blinkers (3, 4) only |
| Normal / off | All 4 off |

## USB Modes

```bash
# Switch to USB Mass Storage mode
redis-cli HSET usb mode ums
redis-cli PUBLISH usb mode

# UMS mode with DBC-specific double-disconnect behavior
redis-cli HSET usb mode ums-by-dbc
redis-cli PUBLISH usb mode

# Return to normal (g_ether) mode
redis-cli HSET usb mode normal
redis-cli PUBLISH usb mode
```

**Mode behavior:**

- **ums** — returns to normal after first USB disconnect
- **ums-by-dbc** — stays in UMS after first disconnect, switches to normal after second disconnect (for DBC updates, which may disconnect and reconnect mid-process)
- **normal** — standard g_ether USB network mode

Switching between `ums` and `ums-by-dbc` while the gadget is attached only changes the detach policy and resets the detach count. The exported drive is not checked, mounted, or refreshed while a host may be writing it.

### Brake exit

The service subscribes to the `input-events` channel and acts on exactly one
event, `brake:left:hold` (vehicle-service emits it after a 3 s hold). Other
namespaced gestures such as `brake:right:press` and `seatbox:tap` are ignored,
so a stray input cannot interrupt a transfer.

What the hold does depends on where the service is:

- **While preparing** (`status` is `preparing`): the entry is abandoned before
  `SwitchMode` runs. The drive is already unmounted and the gadget was never
  touched, so `g_ether` stays loaded and the DBC's link survives. `usb.mode` is
  reconciled back to `normal` and `status` returns to `idle`. Librescoot 1.2 and
  later.
- **Once UMS is active**: `doSwitchToNormal` runs, which is the same path as a
  USB eject: the full exit processing below happens, including any queued update
  install and reboot. It is not a bail-out.

The cancel flag is recorded before taking the service mutex, because
`switchToUMS` holds that mutex for the whole preparing phase; setting the flag
first lets the in-flight entry observe it and abandon itself.

`scootui-qt` mirrors this on the UMS overlay, labelling the left-brake hold
`Cancel` while `status` is `preparing` and `Exit` otherwise.

Before mounting, the service checks the image with `fsck.fat`. Recoverable errors are repaired in place. An image with no valid FAT boot sector, or one that stays inconsistent after repair, is discarded and recreated empty: any files staged on it are lost, and the cycle fails with an instruction to reconnect the drive and copy them again.

## Virtual Drive

1 GB FAT32 image at `/data/usb.drive`:

```
/
├── settings.toml        # copied from /data/settings.toml if present
├── wireguard/           # WireGuard VPN configs
│   └── *.conf
├── radio-gaga/
│   └── config.yaml      # copied from /data/radio-gaga/config.yaml
├── uplink-service/
│   └── config.yaml      # copied from /data/uplink-service/config.yaml
├── onboot.sh            # copied from the on-boot script if present
├── system-update/       # place .mender or .delta update files here
│   ├── librescoot-unu-mdb-*.mender
│   ├── librescoot-unu-mdb-*.delta
│   ├── librescoot-unu-dbc-*.mender
│   └── librescoot-unu-dbc-*.delta
├── maps/                # place map files here
│   ├── *.mbtiles
│   └── *tiles.tar or valhalla_tiles_*.tar, plain or .zst
├── scripts/
│   ├── mdb.sh           # shell script to run on MDB
│   └── dbc.sh           # shell script to transfer and run on DBC
├── log-bundles/         # pre-populated: bundles previously captured with lsc
├── diagnostics/         # pre-populated on UMS entry (read-only for user)
│   ├── mdb/
│   └── dbc/             # only if DBC was reachable at UMS entry
└── ums_log.txt          # written on exit, survives the post-processing wipe
```

## File Processing

### On UMS entry

1. Copies `/data/settings.toml` to drive root (if present)
2. Copies `/data/wireguard/*.conf` to `wireguard/`
3. Copies `/data/radio-gaga/config.yaml` to `radio-gaga/` and `/data/uplink-service/config.yaml` to `uplink-service/`
4. Copies the on-boot script to `onboot.sh`
5. Creates `system-update/`, `maps/`, `scripts/` and `log-bundles/` directories
6. Copies existing log bundles from `/data/log-bundles` to `log-bundles/`
7. Collects diagnostics to `diagnostics/mdb/` (journal, dmesg, system info) and `diagnostics/dbc/` if DBC is reachable. The MDB `system-info.txt` ends with a `=== modem ===` section read from the `internet` and `modem` hashes (IMEI, ICCID, IMSI, operator, access tech, signal, registration, connectivity, IP, health, SIM/PIN/APN state); fields Redis has no value for print as `-`

The config files above are round-trips: whatever comes back on exit is read
into place, and an untouched file is a no-op.

### On UMS exit (returning to normal mode)

1. **Settings** - copies `settings.toml` back to `/data/`, restarts settings-service if changed
2. **WireGuard** - syncs `*.conf` files to `/data/wireguard/`, removes local configs absent from drive, restarts settings-service if changed
3. **radio-gaga** - copies `radio-gaga/config.yaml` back to `/data/radio-gaga/`, restarts `radio-gaga.service` if changed
4. **uplink-service** - copies `uplink-service/config.yaml` back to `/data/uplink-service/`, restarts `librescoot-uplink.service` if changed
5. **onboot** - copies `onboot.sh` back into place
6. **Updates** - update files for each board are staged in that board's own update directory (MDB `/data/ota/mdb`; DBC transferred to `/data/ota/dbc`), then one path-free `apply-staged-updates` command is pushed per board. Several `.delta` files for one board are applied by update-service as a single chain: one assemble, one install, one reboot. A board whose drop mixes a newer `.mender` with a `.delta`, or contains two or more newer `.mender` files, is refused: nothing is staged for that board, the other board still proceeds
7. **Maps** - transfers `.mbtiles` to `map.mbtiles.tmp` on the DBC and renames it into `/data/maps/map.mbtiles`, so the installed file is only ever a complete transfer; transfers Valhalla tile archives to `/data/valhalla/tiles.tar` on DBC. A `valhalla_tiles_*.tar.zst` is uploaded compressed and decompressed on the DBC, into a temp file that only replaces `tiles.tar` once the whole stream has decoded; the installed file is always the plain seekable tar, because Valhalla mmaps it as its `tile_extract`. After each artifact lands, the service reads it back on the DBC (`sha256sum` plus `stat`), records it in `/data/maps/metadata.json` and mirrors it into the [`maps`](../redis/README.md#installed-maps-maps-librescoot-only) hash. The region comes from the published filename (`tiles_<slug>.mbtiles`, `valhalla_tiles_<slug>.tar`); a renamed or generically named file clears the recorded region rather than leaving the previous one to describe tiles it no longer refers to
   For multiple regions, `maps/tiles_<slug>.mbtiles` and matching `maps/valhalla_tiles_<slug>.tar[.zst]` are installed under their own names. Two named display packs, an empty `maps/regional-packs` marker, or an existing symlinked `tiles.tar` opt into regional mode; one named pair on a legacy stick still updates the singleton files. On a fresh regional installation `tiles.tar` becomes a symlink to the first named routing archive. An existing regular `tiles.tar` is never replaced by a regional install: preserve it as a named archive and switch to a symlink explicitly before enabling automatic switching. The singleton metadata and `maps` hash are not a regional inventory.
8. **Scripts** - runs `scripts/mdb.sh` locally; transfers `scripts/dbc.sh` to DBC and runs it remotely. Both are bounded by `UMS_SCRIPT_TIMEOUT`; a timed-out `mdb.sh` is killed with its process group
9. Writes `ums_log.txt` to drive root, then cleans the drive (preserving `ums_log.txt`)

Each step is independent: a failure is logged to `usb:log` and the remaining
steps still run.

**Post-update reboot:** if the exit processing queued an MDB or DBC update install, the service sets `status` to `awaiting-reboot` and a background watcher performs the install pushes and waits for completion. The wait is a 10-minute liveness window that is extended while an install is genuinely in progress (`downloading`, `preparing`, `installing`, or a DBC verifying its post-reboot commit), with a 2-hour overall cap; a window that expires with no install activity ends the wait. A staged push that resolves to nothing applicable is reported by update-service as `staged-noop`: the cycle then finishes immediately as `nothing-to-install` and no reboot is triggered, since nothing was installed. Once the vehicle-state safety gate passes it publishes `rebooting`, allows the dashboard to paint that final phase, then triggers a reboot. The reboot is gated on the vehicle state being in an allowed set (`stand-by`, `parked`, `shutting-down`); if the state is anything else, the reboot is skipped. MDB updates reboot the MDB via `scooter:power`; DBC-only updates power-cycle the dashboard via `scooter:hardware`. The watcher is cancellable: re-entering UMS cancels a pending reboot. When no update is queued, `status` goes straight back to `idle` with no reboot.

**MDB reboot claim:** for MDB-bearing imports the watcher sets `ota[reboot-owner:mdb]=ums` and creates `/run/librescoot/ums-mdb-reboot-owner` before queueing installs, renewing the Redis field every 2 s. update-service leaves the MDB reboot to UMS while either exists, and resumes its own reboot wait only at the next `stand-by` entry after they are cleared. When the watcher stops without pushing the reboot itself (timeout, install error, skipped reboot, failure to queue), it settles the claim: an MDB install already at `pending-reboot` with no DBC install in flight is rebooted under the same vehicle-state gate, then the claim is cleared so update-service owns anything still installing. Re-entering UMS keeps the claim through the new session; the next watcher inherits it, or it is settled when that session ends without an update. A service stop leaves it to startup reconciliation, which adopts a completed install or clears a settled claim.

A refused board is reported in three places: the service log (journald and
`ums_log.txt`), `usb.last-result` (set to `error`, visible through `lsc usb
status`), and an `error`-severity event published on `scootui:notification` for
the dashboard.

## Hardware

- **Network mode:** `g_ether` kernel module
- **Link state:** switching into UMS records whether `usb0` was up. Switching back brings `g_ether` back but re-enables `usb0` only if it had been up on entry, so a deliberately down link stays down.
- **UMS mode:** `g_mass_storage` kernel module
- Requires root for `modprobe`/`rmmod` operations
- DBC file transfers: HTTP PUT to port 8080 on `192.168.7.2` (primary); SCP fallback. MDB serves staging files over HTTP at `192.168.7.1:31337`.

## File Locations

| Path | Purpose |
|------|---------|
| `/data/usb.drive` | Virtual USB drive image |
| `/data/settings.toml` | Device settings |
| `/data/wireguard/` | WireGuard VPN configs |
| `/data/ota/` | OTA update staging |
| `/data/dbc/` | DBC file staging |

## Building

```bash
make build        # ARM7
make build-amd64  # AMD64
```

## Related Documentation

- [Librescoot Services](README.md)
- [Settings Service](librescoot-settings.md)
- [Update Service](librescoot-update.md)
