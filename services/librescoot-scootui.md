# librescoot-scootui (scootui-qt)

> The original Flutter/Dart scootui is deprecated and replaced by this Qt/QML version.

## Description

ScootUI is the primary user interface for Librescoot. It runs on the DBC (Dashboard Computer) and communicates with all Librescoot services via Redis.

- **Qt 6 / QML** — UI framework
- **QMapLibre** — Vector map rendering
- **Valhalla** — Routing engine
- **hiredis** — Redis client (async pub/sub + worker thread for polling)
- **CMake** — Build system

## Features

### Real-time Telemetry Display
- Speed (raw or wheel-corrected), power output, battery levels
- Odometer, trip meter, GPS status, connectivity indicators
- System warnings and fault codes

### View Modes
- **Cluster** — Speedometer and vehicle status
- **Map** — 3D-tilted navigation with turn-by-turn directions
- **Destination** — Saved locations and destination input
- **Navigation Setup** — Route preview and confirmation
- **OTA Update** — System update progress and control

### Navigation
- Offline vector map support (MBTiles via QMapLibre)
- Online map tiles (VersaTiles OSM) as alternative
- Valhalla routing (on-device or remote)
- Speed limit indicators from vector tiles
- Auto-rotating map with heading tracking

### Other
- Alarm status display
- Hop-on / hop-off combo lock screen
- Light and dark themes with auto-switching
- Configurable blinker overlay styles
- Multi-language support

## Trip history

The trip-history entry opens the completed-ride list. Selecting a ride shows its
date and compact side-by-side distance, ready-to-drive duration and average
speed, with recorded GPS maximum when available. The recorded GPS trace opens
automatically in a large inline map below those values. Metrics remain visible
while the trace loads or the map is unavailable. A ride without stored points
shows "No GPS trace" rather than a route inferred from its endpoints.

Left hold returns from the detail to the same selected list row; left hold from
the list returns to the menu. The map uses the current theme and recorded trace
only, omitting live navigation and group overlays. Invalid samples and time gaps
break the line. This view uses the existing tile-cache and point-loading paths;
it adds no rendered-preview or background-map cache.

## Connect account and SMS menus

Settings > Cloud appears only when internet reachability is connected and the MDB connection is live. Losing connectivity inside that submenu returns to Settings. Connect account starts pairing only after an explicit right-brake tap while parked or in standby. The provider-neutral screen explains the flow and shows code preparation, browser confirmation and completion as separate phases. Checking, preparing, applying and stopping have animated activity indicators; a separate waiting message appears after ten seconds. Background status polls do not disable start or stop or replace an actionable error with a loading screen.

A validated, unexpired short code is shown alongside a QR link containing that code in the URL fragment. The portal removes the fragment and fills in the code; account approval still takes place in the browser. No QR is shown without a valid code or while internet access is unavailable. If connectivity is lost with the screen open, it shows the offline state. Stopping requests a cooperative pause.

Info > SMS uses the regular menu, with unread markers and separate sender and preview lines. Selecting a message opens its plain-text reader directly. A left-brake tap scrolls down, a right-brake hold scrolls up, and a left-brake hold returns to the inbox. A right-brake tap opens a deletion confirmation with Cancel selected. The delete action retains the opened message identity and checks that it is still present in the inbox. Cached messages remain readable offline; deletion and forwarding changes require a connection.

The forwarding submenu shows the current destination and allows disabling forwarding. Its informational text explains how to enter or change the destination in the scooter web interface: open Settings, enable Advanced mode and search for SMS.

## Connection and maintenance notifications

The connection explanation, maintenance spinner and update-progress screen show
notifications in an opaque, height-bounded card at the top. The content below
reserves space for that card and the vehicle-state indicator, so errors and
warnings do not cover the connection instructions or update progress. Long
notification text scrolls inside the card.

These screens use the shared notification selection, queued severity counts,
five-second rotation and event deadlines. When navigation occupies the primary
slot, its notification companion is shown instead; navigation graphics remain
on the cluster and map screens. Dismissing or expiring the last notification
restores the full maintenance content area.

When a recent GPS fix is not accurate enough for routing, the map stays visible and an accuracy-wait explanation uses the shared notification card, including its priority selection, cycling and preemption.

Clearing Bluetooth connections requires confirmation and is available only while parked. Feedback confirms the request, not completion; when the dashboard is already disconnected, it reports an error and queues no request.

### Notice lifetimes and state changes

A map-update banner is eligible for five seconds when availability becomes true
outside `ready-to-drive`. Entering `ready-to-drive` consumes the notice immediately;
updates discovered there do not show a banner. Returning to parked or refreshing
language/status does not replay it. The menu and Navigation Setup retain their
update indicators until availability is cleared.

A manual map check reports "Maps are up to date" only after successfully comparing
the recorded installed tile sets. Failed checks and unsupported or unidentifiable
maps have distinct feedback and preserve known update flags and the last successful
check time. Busy requests do not accumulate result handlers; cancelled checks cannot
report a late success. Automatic checks remain silent when no update is found.
Coverage warnings update when the language changes.

The handlebar-lock warning evaluates the initial state, waits 1.2 seconds for a
confirmed locked reading while parked or ready-to-drive, and clears when leaving
those vehicle states even if the sensor is unknown. Unknown readings cancel a
pending warning but retain an already confirmed warning within those states.
Bluetooth health and low-temperature monitors also evaluate their initial store
values. AUX charging-warning evaluation includes voltage changes; both charging
channels retain their debounce and transient, once-per-failure notifications.

Bluetooth PINs disappear when `ble[pin-code]` is cleared or removed, or after 30
seconds. A new code restarts the deadline. The versions overlay closes outside
parked or when the menu opens; brake-release linger lasts four seconds only while
still eligible. The hibernation countdown uses held-brake values and resets on
vehicle-state changes. Shutdown shows DBC and MDB update status, version and error
text separately, so one component's pending reboot does not hide the other's work.

## Doctor

Info > Doctor opens a read-only diagnostic snapshot for both boards, independent
of whether the faults list is empty. ScootUI runs `lsc doctor --json` locally on
the DBC and through the existing `ssh mdb` connection for the MDB. Both lsc
installations must support Doctor report schema 1. Each process has a 40-second
deadline and a 256 KiB combined stdout/stderr limit. Valid diagnostic JSON with
exit status 1 is accepted, since lsc uses that status for reported faults.
Unavailable tools or boards, unsupported schemas, malformed output and timeouts
are shown as not checkable rather than healthy.

The page keeps DBC and MDB summaries separate, timestamps completed snapshots,
and lists services, board connection, kernel, updates, vehicle faults and storage.
Within each board, problems precede healthy checks. UI labels are translated;
diagnostic details and hints retain the text from lsc.

Left tap scrolls down, right hold scrolls up, right tap repeats the check, and left
hold returns to Info. A running check cannot be duplicated. Leaving the page or
leaving parked cancels its processes. An open Doctor page remains visible during
a board-connection failure. No diagnosis automatically repairs or restarts anything.

## Build

### Desktop (simulator mode)

```bash
./run-desktop.sh
```

Or manually:

```bash
cmake -B build -DDESKTOP_MODE=ON -DCMAKE_BUILD_TYPE=Debug
cmake --build build -j$(nproc)
SCOOTUI_REDIS_HOST=none ./build/bin/scootui
```

`SCOOTUI_REDIS_HOST=none` disables Redis and activates the built-in simulator.

### Target (cross-compile for i.MX6 armhf)

```bash
./cross-build.sh [Release|Debug]
```

Produces `deploy-armhf/` with binary, Qt plugins, and launcher. Deploy:

```bash
scp -r deploy-armhf/* target:/opt/scootui/
ssh target /opt/scootui/run-scootui.sh
```

### Make shortcuts

```bash
make build    # Configure and build
make run      # Build and run
make clean    # Remove build directory
```

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `SCOOTUI_REDIS_HOST` | `192.168.7.1` | Redis host. `none` = simulator mode. Supports `host:port`. |
| `SCOOTUI_RESOLUTION` | `480x480` | Display resolution (`WIDTHxHEIGHT`) |
| `SCOOTUI_SETTINGS_PATH` | _(none)_ | Path to persistent settings file |

## Ride start, telemetry and boot handoff

While parked, `vehicle[drive-start-status]` drives the shared notification card
for battery activation and retry guidance after restoring an unpowered saved
drive state. The dashboard does not authorize driving. Unchanged telemetry
values alone do not imply stale speed or power. E20 masks both, and lost
MDB telemetry trust masks speed; the bounded startup-zero presentation does
not override E20 or connection loss during a ride.

System information converts ECU `energy:consumed` and `energy:recovered` from
mWh to kWh. Missing or invalid values remain unknown.

On a configured framebuffer overlay, the GPU renders live UI frames to fb1
while the animation continues on fb0. After the first UI frame, the overlay
fades in over one second, then the animation is stopped. A failed or timed-out
fade attempts direct reveal; failure exits for service restart. Without an
overlay, the KMS first-frame handoff applies. The fbdev integration preserves
the requested depth and stencil buffers used for geometry and clipping.

## Redis Operations

### Subscriptions (pub/sub + periodic HGETALL)

| Channel | Store | Poll interval |
|---------|-------|--------------|
| `engine-ecu` | EngineStore | 200 ms |
| `vehicle` | VehicleStore, AutoStandbyStore | 500–1000 ms |
| `buttons` | VehicleStore, ShortcutMenuStore | event-driven |
| `battery:0`, `battery:1` | BatteryStore | 30 s |
| `gps:tpv` (pub/sub) + `gps` hash | GpsStore | push + 5 s safety poll |
| `motion:heading` (5 Hz) + `motion:sensors` (10 Hz) pub/sub + `motion` hash | MotionStore | push + 5 s safety poll |
| `ble` | BluetoothStore | 5 s |
| `internet` | InternetStore | 5 s |
| `modem` | ModemStore | 5 s |
| `navigation` | NavigationStore | 5 s |
| `settings` | SettingsStore | 5 s |
| `ota` | OtaStore | 5 s |
| `usb` | UsbStore | 5 s |
| `speed-limit` | SpeedLimitStore | 5 s |
| `cb-battery` | CbBatteryStore | 30 s |
| `aux-battery` | AuxBatteryStore | 30 s |
| `dashboard` | DashboardStore | 500 ms |

Additionally polled (no subscription): `system`, `version:mdb`, `version:dbc` (30 s).

### HSET Writes

| Hash | Field | Value | When |
|------|-------|-------|------|
| `dashboard` | `ready` | `true` | Startup and every Redis reconnect |
| `dashboard` | `serial-number` | Hardware serial | Startup (if readable) |
| `dashboard` | `backlight-enabled` | `true`/`false` | On backlight control |
| `navigation` | `latitude`, `longitude`, `address`, `timestamp`, `destination` | lat/lon (6 dp), address string, ISO-8601 UTC, `lat,lon` | When the rider picks a destination in the UI (then publishes `navigation` = `updated`) |
| `settings` | `dashboard.*` | user values | On settings changes via menu |
| `settings` | `updates.{mdb,dbc}.channel`, `.method`, `.check-interval` | user values | Settings > System > Updates; channel only after confirmation |
| `usb` | `mode` | `normal`/`ums-by-dbc` | On USB mode change |

Note: scootui is not consume-only on the `navigation` hash. When the rider sets a destination in the UI, NavigationService writes the destination fields above and publishes `navigation` = `updated`; clearing the destination blanks the same fields and publishes `navigation` = `cleared`.

### LPUSH Commands

| List | Commands | Written by |
|------|----------|-----------|
| `scooter:blinker` | `left`, `right`, `both`, `off` | Blinker/hazard controls |
| `scooter:hop-on` | `engage`, `engage-learning`, `release` | HopOnStore |
| `scooter:update:{mdb,dbc}` | `check-now`, `preview-channel:<channel>` | Settings > System > Updates |

### HDEL

- `navigation destination`, `latitude`, `longitude`, `address`, `timestamp` — on destination clear

### LRANGE

- `usb:log` (indices 0–19) — UMS transfer log, polled while `usb status` is `processing`

## Settings

Settings are stored in the `settings` Redis hash. Managed by settings-service.

| Key | Values | Default | Description |
|-----|--------|---------|-------------|
| `dashboard.show-raw-speed` | `true`/`false` | `false` | Raw ECU speed vs wheel-corrected |
| `dashboard.show-gps` | `always`/`active-or-error`/`error`/`never` | `error` | GPS icon visibility |
| `dashboard.show-bluetooth` | `always`/`active-or-error`/`error`/`never` | `active-or-error` | Bluetooth icon |
| `dashboard.show-cloud` | `always`/`active-or-error`/`error`/`never` | `active-or-error` | Cloud connection icon. Only shown when `internet[unu-cloud]` is present (a cloud client is running); hidden on de-clouded scooters |
| `dashboard.show-internet` | `always`/`active-or-error`/`error`/`never` | `active-or-error` | Cellular icon. `active-or-error` shows when `internet[connectivity]` is `connected`/`disconnected`/`failed`, hides on `disabled`/`no-sim`/`denied` |
| `dashboard.show-clock` | `always`/`date-time`/`alternate`/`never` | `always` | Clock format and visibility |
| `dashboard.theme` | `light`/`dark`/`auto` | `auto` | UI theme |
| `dashboard.blinker-style` | `icon`/`overlay` | `icon` | Blinker indicator style |
| `dashboard.language` | `en`, `de`, … | `en` | UI language |
| `dashboard.battery-display-mode` | `percentage`/`range`/`icon` | `percentage` | Battery display |
| `dashboard.power-display-mode` | `kw`/`amps` | `kw` | Power unit |
| `dashboard.mode` | `speedometer`/`navigation`/`debug` | `speedometer` | Default screen |
| `dashboard.map.type` | `online`/`offline` | `offline` | Map source |
| `dashboard.map.render-mode` | `vector`/`raster` | `vector` | Offline map rendering |
| `dashboard.map.traffic-overlay` | `true`/`false` | `false` | Traffic overlay (online only) |
| `dashboard.valhalla-url` | URL | `http://127.0.0.1:8002/` | Valhalla routing endpoint |
| `dashboard.maps.check-for-updates` | `true`/`false` | `false` | Auto-check for map updates |
| `dashboard.maps.auto-download` | `true`/`false` | `false` | Auto-download map updates |
| `dashboard.milestones.mode` | `off`/`regular`/`all` | `off` | No milestone output, regular milestones at 10 km and every 100 km, or all milestones |
| `dashboard.milestones.presentation` | `notice`/`banner`/`banner-and-confetti` | `banner-and-confetti` | Brief notice at the crossing, optionally followed by a ticket and confetti when parked |
| `dashboard.hop-on-combo` | pipe-delimited tokens | _(empty)_ | Custom hop-on unlock combo |

Advanced cluster color settings apply at runtime and are not exposed in the
dashboard menu. Colors accept `#RRGGBB` or `#AARRGGBB`; unset or malformed values
fall back to their defaults.

| Key | Default | Description |
|-----|---------|-------------|
| `dashboard.speedometer.regen-color` | `#4DFF0000` | Recuperation track tint, including opacity |
| `dashboard.speedometer.error-color` | `#F44336` | ECU-disconnect error arc and pulse |
| `dashboard.power.regen-color` | `#43A047` | Recuperation power-bar fill |
| `dashboard.power.discharge-color` | `#1E88E5` | Normal discharge power-bar fill |
| `dashboard.power.boost-color` | `#FB8C00` | Discharge power-bar fill above the boost threshold |
| `dashboard.speedometer.regen-min-power` | `50` | Minimum charging power in watts for the recuperation track tint; integer 0–10000 |

Charging power is derived from `engine-ecu[motor:voltage]` and
`engine-ecu[motor:current]`. The tint activates at or above the minimum and fades
back to neutral below it. A minimum of 0 enables the tint for any negative motor
current. This threshold does not affect the power bar; regen-unavailable reason
icons retain their theme-dependent colors.

Source: [SettingsStore.h](https://github.com/librescoot/scootui-qt/blob/main/src/stores/SettingsStore.h),
[SpeedometerDisplay.qml](https://github.com/librescoot/scootui-qt/blob/main/qml/widgets/speedometer/SpeedometerDisplay.qml),
[PowerDisplay.qml](https://github.com/librescoot/scootui-qt/blob/main/qml/widgets/power/PowerDisplay.qml).

Settings > System > Updates also writes the update-service keys. Each entry writes both
components at once, so the two boards never end up on different channels:

| Key | Values | Description |
|-----|--------|-------------|
| `updates.{mdb,dbc}.channel` | `stable`/`testing`/`nightly` | Release channel. Written only after the rider confirms on the channel-switch screen |
| `updates.{mdb,dbc}.method` | `delta`/`full` | Update type |
| `updates.{mdb,dbc}.check-interval` | duration, `0` to disable | How often to look for updates |

Neither of the two entries that write these applies on the tap that lands on it:
Change Update Type and Switch Release Channel both open a list of checkable rows,
because a single stray brake tap on a cycle would have turned the next update into
a full-image download with no confirmation. Both rows carry their current value
beside the chevron.

The Switch Release Channel entry does not apply a selection directly either. It first pushes
`preview-channel:<channel>` to both `scooter:update:mdb` and `scooter:update:dbc`, sums
the two `ota[preview-size:*]` answers, and shows the total on a confirm screen; only
confirming writes the setting and pushes `check-now` to both components. With no
connectivity there is nothing to preview and nothing that could download, so the same
screen instead explains that the target channel's `.mender` can be installed over
Update Mode. See [update-service](librescoot-update.md) for the preview protocol.

When `dashboard.theme` is `auto`, startup uses an asynchronous local ambient-light sample. A completed sample snap-selects the theme before the first frame and initial map-style composition, without dwell or GUI-thread sensor I/O. Explicit light/dark settings remain authoritative. Missing, invalid or slow local samples use a bounded Redis fallback.

The local sample takes precedence over retained `dashboard[brightness]` until a producer brightness notification is followed by a fresh field fetch. Ongoing ambient changes use the dashboard pub/sub channel and a 1 s poll, with hysteresis (dark below 8 lux, light above 20 lux), a 2.5 s dwell and a 10 s reverse-flip lockout.

## Hardware Interfaces

### Serial Number

Primary: `/sys/devices/soc0/serial_number`

Fallback (OTP fuses): `/sys/fsl_otp/HW_OCOTP_CFG0` + `HW_OCOTP_CFG1`

### Boot Animation

The player runs as `boot-animation.service`; ScootUI signals only processes named `boot-animation` in that unit's cgroup (`/sys/fs/cgroup/system.slice/boot-animation.service/cgroup.procs`).

1. At process start, `SIGUSR1` cues the player to leave its opening hold, so the finale overlaps the rest of UI startup.
2. Once the dashboard is ready, `SIGUSR2` asks the player to finish at its next exit point. ScootUI waits up to 1.5 s for it to exit, leaving its last frame on screen.
3. With the `eglfs_fbdev` overlay, it crossfades the dashboard in over 250 ms via `imx-overlay-alpha`; if the overlay cannot be revealed, ScootUI exits so it is restarted.
4. `systemctl stop boot-animation.service` cleans up whatever is left.

### Shutdown

On SIGTERM or `vehicle state` → `shutting-down`: `ShutdownStore::forceBlackout()` blacks out the display.

## Multi-stop route continuation

The durable route plan belongs to settings-service; the dashboard edits it through
[route-plan RPC](librescoot-settings.md). A plan and its current stop survive a
dashboard restart. Recovery waits for the routing engine when it is not ready yet.

At a reached intermediate stop, `NavigationService` starts a 30-second countdown
only in `ready-to-drive`. Expiry advances to the next stop through `plan.advance`.
Opening the riding shortcut menu holds the countdown. With that menu closed, a
seatbox-switch press pauses the plan. Leaving drive mode also cancels the
countdown and pauses the plan; after a reached stop, entering drive mode again
advances to the next stop. A paused, unfinished leg can resume on entering
`parked`, but a reached stop waits for `ready-to-drive`.

Brake gestures do not confirm or reject the arrival prompt: `InputHandler`
forwards brake menu input only while parked. The shortcut menu's keep-stop action
uses `plan.unreach` to retain the current target and suppress drive-mode arrival
until dismount. Skipping is a separate action and does not mark a stop reached.

Source: [NavigationService.cpp](https://github.com/librescoot/scootui-qt/blob/1e4b3a150d965ad4355416535f39489409486184/src/services/NavigationService.cpp),
[NavigationService.h](https://github.com/librescoot/scootui-qt/blob/1e4b3a150d965ad4355416535f39489409486184/src/services/NavigationService.h),
[InputHandler.cpp](https://github.com/librescoot/scootui-qt/blob/1e4b3a150d965ad4355416535f39489409486184/src/services/InputHandler.cpp)
and [ShortcutMenuStore.cpp](https://github.com/librescoot/scootui-qt/blob/1e4b3a150d965ad4355416535f39489409486184/src/stores/ShortcutMenuStore.cpp).

## Map Tiles

A singleton installation reads `/data/maps/map.mbtiles` on the DBC. The app watches `/data/maps/` via inotify and reloads map services when the file appears or changes. A regional installation reads `tiles_<slug>.mbtiles` and the matching `valhalla_tiles_<slug>.tar`; a recent GPS fix selects a named pack using its MBTiles `bounds`. If `map.mbtiles` exists, regional selection requires `/data/valhalla/tiles.tar` to be a symlink, so named files alone do not change a singleton installation.

What is installed is recorded in `/data/maps/metadata.json` (region slug, per-artifact SHA-256, upstream publication time, last update check) and mirrored into the [`maps`](../redis/README.md#installed-maps-maps-librescoot-only) Redis hash on the MDB. scootui-qt republishes the hash on every Redis reconnect, because the MDB's valkey keeps nothing across a reboot. The same values back the System > Info > Maps screen, so the dashboard and an MDB-side consumer cannot report different things.

Routing tiles live separately at `/data/valhalla/tiles.tar`, which Valhalla mmaps as its `tile_extract` and which therefore has to resolve to an uncompressed seekable tar. In regional mode the dashboard swaps that symlink atomically and restarts Valhalla when the selected region changes. A missing matching archive stops local Valhalla rather than serving another region's graph. Routes must be entirely within the active region; cross-region routing is not supported. The built-in map updater continues to serve singleton installations, while regional packs are installed through USB update mode.

`MapDownloadService` fetches both from the manifest at `downloads.librescoot.org/releases/tiles.json`, keyed by region slug. Each region's `valhalla` entry may carry an optional nested `compressed` object (`codec`, `url`, `size`, `sha256`); when it is present and the codec is `zstd`, the service downloads that instead, verifies its SHA256, and decompresses it into place at install. The parent `url`, `size` and `sha256` continue to describe the uncompressed tar, so a client that predates the compressed asset keeps working unchanged. Downloads resume via HTTP `Range` against the artifact actually being fetched; the compressed variant uses its own `.part` file.

When `hpatchz` is installed and the installed file is the base a manifest delta names (`deltas[].base_sha256` equals the recorded digest), the service downloads that delta instead of the full file, if it is smaller. Both the display map (`map.deltas`) and routing (`valhalla.deltas`) can carry them; each entry has `algorithm` (`hdiffpatch`), `base_version`, `base_sha256`, `url`, `size` and `sha256`. A routing delta patches the plain tar directly. A map delta patches a canonical stream of the MBTiles file instead (schema, rows in a fixed order, decompressed tiles; reference writer `tools/canonical-mbtiles.py` in `osm-tiles`): the installed map is serialised, patched, checked against the target stream hash in the delta's header and rebuilt, about five minutes for Berlin/Brandenburg on the DBC. The rebuilt file has the same schema, rows and decompressed tiles as the published one but recompressed tiles, so the published digest is recorded as its identity. Every failure (wrong base, corrupt download, decoder missing, hash or integrity mismatch, too little space) falls back to the full download. While installing, the dashboard repeats the `map-install` hold on `scooter:dbc-hold` about once a minute so the DBC keeps power. The installed `version` of each set is stored in `metadata.json` and mirrored as `map:version` and `routing:version` in the `maps` hash.

The `.mbtiles` is not compressed for transport. Its vector tiles are already gzipped per tile, so the archive only compresses by about 1.14x.

## Project Structure

```
src/
  core/           App initialization, environment config
  models/         Data models and enums
  repositories/   Redis (hiredis-based) and in-memory MDB implementations
  stores/         QML-exposed state stores
  services/       System services (navigation, settings, map, input, ...)
  routing/        Valhalla client and route models
  simulator/      Simulator service (desktop mode only)
  l10n/           Translations
qml/
  screens/        Main UI screens
  widgets/        Reusable UI components
  overlays/       Modal overlays (menu, toast, ...)
  simulator/      Simulator panel (desktop mode only)
```

## Dependencies

- Redis server
- Qt 6.4+ (Quick, Qml, Svg, Network, Sql, Concurrent)
- QMapLibre (required on target; optional in desktop mode)
- hiredis
- Valhalla routing engine

## Related Documentation

- [dashboard/README.md](../dashboard/README.md) — Complete dashboard documentation
- [dashboard/REDIS.md](../dashboard/REDIS.md) — Redis operations reference
- [Redis Operations](../redis/README.md) — Dashboard hash fields
- [States](../states/README.md) — Vehicle state display
