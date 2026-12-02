# Redis Interface Documentation

## Connection Details

The scooter runs the datastore on the MDB accessible at:

- Host: 192.168.7.1  
- Port: 6379

Local connection command:
```bash
redis-cli -h 192.168.7.1 -p 6379
```

### Redis or Valkey - Librescoot Only

Librescoot 1.2 replaced Redis with Valkey 9 (wrynose's meta-oe ships it; the
tuned config was ported over directly). It speaks the same protocol on the same
port and `redis-cli` remains as a compat symlink, so everything documented here
applies unchanged, as do the `--redis-*` flags across the services.

What did change is the systemd unit name: service units now order against
`valkey.service`, not `redis.service`. Anything that hardcodes the old unit name
will not find it on 1.2 or later.

Stock ScooterOS and Librescoot 1.1 and earlier still run Redis.

## Key Structure

The Redis database uses hash sets for system state storage. All fields default to empty strings ("") when data is unavailable unless otherwise noted.

For potential values, also see the [Bluetooth reference](../bluetooth/README.md).

### Vehicle State (`vehicle`)
```
hgetall vehicle
```

| Field | Type | Description | Example |
|-------|---------|------------|---------|
| handlebar:position | "on-place"/"off-place" | Handlebar position | "on-place" |
| handlebar:lock-sensor | "locked"/"unlocked" | Handlebar lock state | "unlocked" |
| main-power | "on"/"off" | Main power state | "off" |
| kickstand | "up"/"down" | Side stand position | "down" |
| seatbox:button | "on"/"off" | Seat open button state | "off" |
| seatbox:lock | "open"/"closed" | Seat lock state | "closed" |
| horn:button | "on"/"off" | Horn button state | "off" |
| horn:chirp-capability | "v1:<boot-id>" | Present when the bounded `chirp` horn command is supported; carries the current boot ID | - |
| brake:left | "on"/"off" | Left brake state | "off" |
| brake:right | "on"/"off" | Right brake state | "off" |
| blinker:switch | "left"/"right"/"both"/"off" | Blinker switch position | "off" |
| blinker:state | "on"/"off" | Blinker active state | "off" |
| state | "stand-by"/"parked"/"hop-on"/"hop-on-learning"/"ready-to-drive"/"waiting-seatbox"/"shutting-down"/"updating"/"waiting-hibernation"/"waiting-hibernation-advanced"/"waiting-hibernation-seatbox"/"waiting-hibernation-confirm" | Vehicle operating state | "stand-by" |
| drive-start-status | string | Pending ride-start guidance: empty, `waiting-battery`, or `timeout` when an unpowered saved drive state requires a new rider request | "waiting-battery" |
| auto-standby-deadline | integer (Unix timestamp) | When auto-standby will trigger (only present when timer active) | "1734567890" |
| auto-standby-remaining | integer (sec) | Seconds left until auto-standby (absent when the timer is not running) | "900" |
| engine-power | "on"/"off" | Motor controller power enable | "off" |
| dashboard:power | "on"/"off" | Dashboard power state | "off" |
| handlebar:lock-state | "locked"/"unlocked" | Handlebar lock state as last commanded or confirmed | "unlocked" |
| dbc-updating | "true"/"false" | A DBC update is in progress | "false" |
| update:status | string | Aggregated update status surfaced to the UI | "idle" |

### Engine ECU (`engine-ecu`)
```
hgetall engine-ecu
```

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| kers-reason-off | string | Reason KERS is disabled | "none" |
| kers | "on"/"off" | KERS active state | "on" |
| boost | "on"/"off" | Boost mode state | "off" |
| kers-accepted-voltage | integer (mV) | EBS regen voltage cap the ECU accepted, echoed after clamping (Bosch) | "0" |
| kers-accepted-current | integer (mA) | EBS regen current limit the ECU accepted (Bosch) | "0" |
| regen-available | "on"/"off" | Derived: can regen happen right now | "on" |
| regen-reason | string | Derived: none/cold/hot/off/standstill/full | "none" |
| regen-expected | integer (mA) | Derived: expected regen current envelope (0 on non-Bosch) | "0" |
| motor:voltage | integer (mV) | Motor voltage | "52140" |
| motor:current | integer (mA) | Motor current (signed; negative during regen) | "0" |
| power | integer (mW) | Instantaneous power | "0" |
| energy:consumed | integer (mWh) | Cumulative energy consumed | "0" |
| energy:recovered | integer (mWh) | Cumulative energy recovered via regen | "0" |
| updated-at | Unix milliseconds | Receive time of the latest published motion status; updated and notified at most once per second | "0" |
| rpm | integer | Motor RPM | "0" |
| speed | integer (km/h) | Vehicle speed after calibration and moving-average filtering | "0" |
| raw-speed | integer (km/h) | Speed as reported by the ECU, before calibration or filtering | "0" |
| corrected-speed | integer (km/h) | Calibrated speed from the latest ECU sample, without filtering | "0" |
| throttle | "on"/"off" | Throttle state | "off" |
| brake | "on"/"off" | Brake state | "off" |
| gear | integer | Current gear (1-3, 0 if unknown) | "1" |
| fw-version | hex string | ECU firmware version | "0445400C" |
| odometer | integer (m) | Total distance | "632900" |
| temperature | integer (°C) | ECU temperature | "16" |
| fault:code | integer (32-bit) | Current fault code (0 when no fault) | "0" |
| fault:description | string | Active fault description (empty when no fault) | "" |

### ECU motion freshness

The `updated-at` field records the kernel receive time of a valid motion status
frame, in Unix milliseconds. ECU-service writes it and publishes `updated-at`
on `engine-ecu` at most once per second while such frames arrive. It is not
refreshed by a timer during silence or by unrelated status frames.
After an ECU-service restart, `updated-at`, the motion fields and the derived
`regen-available`, `regen-reason` and `regen-expected` fields are absent until
the first motion status frame arrives; absent means unknown.
Battery-service reads this field with `rpm`, `raw-speed` and `throttle` when
it considers adding a supply. See the
[battery admission gates](../services/librescoot-battery.md#experimental-dual-pack-admission).

### Battery Management (`battery:0` and `battery:1`)
```
hgetall battery:0
hgetall battery:1
```

Note: When battery is not present (`"present": "false"`), all fields will show default values as shown in examples.
While a pack's tag reads all zero or reports 0 mV pack voltage, battery-service keeps the fields of the last frame read from that tag. Before any frame has been read from it, the pack shows `"present": "false"` with default values, and no fault is raised.

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| present | "true"/"false" | Battery presence | "false" |
| state | string | Battery state | "unknown" |
| voltage | integer (mV) | Battery voltage | "0" |
| current | integer (mA) | Battery current | "0" |
| charge | integer (%) | Battery charge level | "0" |
| temperature:0-3 | integer (°C) | Battery temperature sensors | "0" |
| temperature-state | string | Temperature status | "unknown" |
| cycle-count | integer | Battery cycle count | "0" |
| state-of-health | integer (%) | Battery health | "0" |
| sample:timestamp | Unix milliseconds | Start of STATUS0 NFC acquisition, retained across state-only publications | "0" |
| sample:valid | "true"/"false" | Complete non-artifact acquisition from a present, confirmed pack; consumers must also check age | "false" |
| remaining-capacity | integer (mAh) | Remaining pack capacity | "0" |
| full-capacity | integer (mAh) | Full pack capacity | "0" |
| fault-code | integer | Pack fault code (0 when none) | "0" |
| low-soc | "true"/"false" | Pack low-SOC flag | "false" |
| serial-number | string | Battery serial number | "" |
| manufacturing-date | string | Manufacturing date | "" |
| fw-version | string | Firmware version | "" |

### Auxiliary Battery (`aux-battery`)
```
hgetall aux-battery
```

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| data-stream-enable | "0"/"1" | Enable data streaming | "0" |
| voltage | integer (mV) | Battery voltage | "11919" |
| charge | integer (%) | Battery charge level | "25" |
| charge-status | string | Charging status | "not-charging" |

### Connectivity Battery Box (`cb-battery`)
```
hgetall cb-battery
```

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| charge | integer (%) | Battery charge level | "72" |
| current | integer (μA) | Current draw | "-51041" |
| remaining-capacity | integer (μWh) | Remaining capacity | "16830000" |
| temperature | integer (°C) | Battery temperature | "21" |
| cycle-count | integer | Battery cycle count | "5" |
| time-to-empty | integer (sec) | Time until empty | "368634" |
| time-to-full | integer (sec) | Time until full | "368634" |
| cell-voltage | integer (μV) | Cell voltage | "4016328" |
| full-capacity | integer (μWh) | Total capacity | "23270000" |
| state-of-health | integer (%) | Battery health | "94" |
| present | "true"/"false" | Battery presence | "true" |
| charge-status | string | Charging status | "not-charging" |
| part-number | string | Part identification | "MAX17301" |
| serial-number | string | Serial number | "T-CBB 2107245036" |
| unique-id | string | Unique identifier | "420000508ff2c826" |

### Scooter (`scooter`)

Ambient temperature measured by the onboard thermistor, relayed from the nRF52
by bluetooth-service. Also published on the `scooter` channel.

```
hgetall scooter
```

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| temperature | float (°C) | Ambient temperature, one decimal place | "18.1" |

### System Information (`system`)
```
hgetall system
```

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| mdb-version | string | MDB firmware version | "v1.15.0+430538" |
| environment | string | System environment | "production" |
| nrf-fw-version | string | NRF firmware version | "v1.12.0" |
| capabilities | string | Bluetooth-service's complete `cap:ext` registry, published at startup and refreshed on capability queries. `nav=2` advertises multi-hop navigation; `keycard=2` advertises physical-card, phone, master-list and name management. | "cap:ext:nav=2:keycard=2:usb" |
| dbc-version | string | Dashboard computer version | "v1.15.0+430553" |
| keycard-master-count | integer | Master keycards enrolled, written by keycard-service | "1" |
| keycard-authorized-count | integer | Authorized physical keycards enrolled, written by keycard-service | "3" |
| keycard-last-used-uid | string | Last authorized *physical card* used; cleared when no longer authorized (not a phone fingerprint) | "04A1B2C3" |
| keycard-learn-state | string | Current enrollment state, written by keycard-service for the dashboard | "idle" |
| cpu:governor | string | Current CPU frequency governor | "ondemand" |
| usb0-gate | string | This boot's usb0 gate decision, written by vehicle-service: `open` (link held up) or `closed` (link tracks `dashboard:power`). Absent until vehicle-service resolves the gate. | "closed" |

### Power Management (`power-manager`)
```
hgetall power-manager
```

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| state | string | Current power state | "suspending" |
| wakeup-source | string | Source that woke system | "78" |
| nrf-reset-count | integer | nRF reset counter | "2" |
| nrf-reset-reason | hex string | nRF reset reason code | "0x00000001" |
| hibernate-level | string | Hibernation level | "L1"/"L2" |
| wake-timer-seconds | integer | Requested nRF52 wake-timer duration in seconds (`0` = disarm). Written by pm-service before hibernate-for poweroff. | "300" |
| wake-timer-armed | "true"/"false" | nRF52 wake-timer armed telemetry published by bluetooth-service | "true" |
| wake-timer-ack-seconds | integer | Exact nRF52 duration echo; PM requires it to match the timed request. `0` acknowledges disarm. | "300" |
| hibernate-request-id | string | PM-session request ID checked by vehicle-service before internal preparation; empty invalidates preparation. | "ABC123" |
| hibernate-status | string | Explicit-request progress: idle, preparing-vehicle, preparing-power, waiting-inhibitors, waiting-wake-timer, powering-off, rejected, cancelled, failed. | "preparing-vehicle" |
| hibernate-error | string | Rejection, cancellation, or failure reason; empty while an accepted request progresses. | "wake timer acknowledgement timed out" |
| power-state-sent | string | nRF52 suspend-ACK published by bluetooth-service. pm-service gates entering suspend on this reaching "suspending". | "suspending" |

### Power Manager Busy Services (`power-manager:busy-services`)
```
hgetall power-manager:busy-services
```

Stores systemd inhibitors preventing suspend. Cleared and repopulated on updates.

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| <who> <why> <what> | string | Service inhibitor type: "block", "delay", "suspend-only" or "block-except-last-ditch" | "block" |

Published to `power-manager:busy-services` channel with value "updated" when changed.

### Power Multiplexing (`power-mux`)
```
hgetall power-mux
```

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| selected-input | "cb"/"aux" | Selected power input source | "cb" |

### Internet Connectivity (`internet`)
```
hgetall internet
```

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| modem-state | string | Modem power state | "off" |
| connectivity | string | Debounced connectivity classification (see below) | "connected" |
| status | string | Layer-8 reachability (`connected` / `disconnected`). With modem-service TXT verification configured, `connected` requires an exact deployment-controlled TXT value; the empty default retains the legacy permissive DNS/TCP probe | "disconnected" |
| unu-cloud | string | Legacy dashboard/fleet cloud status, dual-written alongside `remote-access`; last-writer-wins and diagnostic only. Field absent = no cloud client configured | "disconnected" |
| ip-address | string | IP address | "1.2.3.4" |
| access-tech | string | Access technology | "LTE" |
| signal-quality | integer | Signal strength (0-100) | "0" |
| sim-imei | string | SIM IMEI | "" |
| sim-iccid | string | SIM ICCID | "" |

### Remote Access (`remote-access`)

```
hgetall remote-access
```

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| radio-gaga | `connected` / `disconnected` | radio-gaga's live MQTT connection state | "connected" |
| uplink-service | `connected` / `disconnected` | uplink-service's live connection state | "disconnected" |
| *provider name* | `connected` / `disconnected` | Optional additional provider, for example a WireGuard hook | "connected" |

Providers write only their own field and publish its name on the
`remote-access` channel. Consumers determine overall reachability directly from
the provider fields: if any field is `connected`, remote access is available.

Provider fields intentionally have no TTL. Clean shutdown writes
`disconnected`; a crash may leave stale `connected`, which errs toward keeping
the scooter awake. pm-service reads all provider fields live at the suspend
decision point and gives providers five minutes after boot and each resume to
reconnect.

`internet[unu-cloud]` remains dual-written temporarily for existing dashboard
and fleet telemetry consumers; it is not the reachability contract.

### Dashboard Interface (`dashboard`)
```
hgetall dashboard
```

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| ready | "true"/"false" | Dashboard ready state | "false" |
| mode | string | Current display mode | "speedometer" |
| serial-number | string | Dashboard serial number | "379999993" |
| maps-available | "true"/"false" | A singleton or named regional MBTiles is present on the DBC | "true" |
| navigation-available | "true"/"false" | The on-device Valhalla endpoint answers | "true" |

See [Dashboard](../dashboard/README.md).

<a id="installed-maps-maps---librescoot-only"></a>

### Installed Maps `maps` Librescoot Only

```
hgetall maps
```

Which offline map and routing tiles are installed on the DBC. The artifacts live
on the DBC's `/data`, but the hash is on the MDB, so the installer, `lsc` and
anything else on the MDB can read what a vehicle has without powering the
dashboard up and going in over SSH. This hash describes singleton map bookkeeping, not every installed regional pack or the currently selected region. The dashboard selects regional files locally from GPS and filesystem state.

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| region | string | Region slug, matching the keys in `tiles.json` and the published filenames | "berlin_brandenburg" |
| region-name | string | Human-readable region. Absent until the dashboard has run | "Berlin & Brandenburg" |
| map:sha256 | string | SHA-256 of the installed `map.mbtiles` | "78d1f829…" |
| map:version | string | Map release tag, when known | "tiles-20261001T094148Z" |
| map:size | integer | Size in bytes | "208076800" |
| map:published-at | string (ISO8601) | Upstream release time. Absent when the tiles did not come from a release | "2026-08-12T16:26:27Z" |
| map:mtime | string (ISO8601) | When the file was written on the DBC | "2026-08-13T09:12:00Z" |
| routing:sha256 | string | SHA-256 of the installed `tiles.tar` | "02f5fd5b…" |
| routing:version | string | Routing release tag, when known | "tiles-20261101T130555Z" |
| routing:size | integer | Size in bytes | "202055680" |
| routing:published-at | string (ISO8601) | Upstream release time | "2026-08-09T21:30:13Z" |
| routing:mtime | string (ISO8601) | When the file was written on the DBC | "2026-08-13T09:20:00Z" |
| last-update-check | string (ISO8601) | When the dashboard last consulted the release manifest | "2026-08-20T07:00:00Z" |
| update-available | "true"/"false" | Whether that check found newer tiles (either set) | "false" |
| map:update-available | "true"/"false" | The check found a newer display tile set | "false" |
| routing:update-available | "true"/"false" | The check found a newer routing tile set | "false" |
| updated-at | string (ISO8601) | When this hash was last written | "2026-08-24T11:00:00Z" |

Reading it:

- A `<prefix>:size` field is the presence test for that artifact. An artifact
  that is not on disk has none of its four fields, so `map:size` absent means no
  display tiles, whatever else the hash says.
- `sha256` and `published-at` can be absent while `size` and `mtime` are
  present. That is a vehicle whose tiles were flashed or copied in by hand: they
  are installed, but nothing recorded where they came from. The dashboard
  computes the digest in the background on its next run and fills it in.
- `region` is absent when no install path could name it. The dashboard
  re-identifies it by matching the installed digests against the release
  manifest, which needs connectivity.
- Only one region can be installed, because the paths are fixed
  (`/data/maps/map.mbtiles`, `/data/valhalla/tiles.tar`).

Writers, in the order a given vehicle sees them:

- The **installer** writes it while provisioning, so a freshly flashed vehicle
  reports its region before the dashboard has ever started.
- **ums-service** rewrites the half it just replaced after a USB map update.
- **scootui-qt** is the authority once the dashboard runs: it republishes the
  whole hash on every Redis reconnect and after every install and update check.

Like every other DBC-sourced fact (`version:dbc`, `dashboard[serial-number]`),
this survives only as long as the MDB's valkey does. valkey runs with `save ""`
and `appendonly no`, so an MDB reboot clears it and it comes back when the
dashboard next boots.

The on-disk source of truth is `/data/maps/metadata.json` on the DBC, written by
all three writers in the shape scootui-qt's `MapMetadata` defines.

### Bluetooth Interface (`ble`)
```
hgetall ble
```

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| mac-address | string | Bluetooth MAC address (lowercase with colons) | "ce:df:f6:c0:ff:ee" |
| status | string | Connection status | "disconnected" |
| pin-code | string | Pairing PIN code (temporary, removed after pairing) | "123456" |
| firmware-update-status | string | Progress of an nRF52 firmware update, written during `firmware-update` | "idle" |

#### Bluetooth Commands

The Bluetooth service accepts commands via the `scooter:bluetooth` Redis list. Commands are sent as strings:

```bash
# Send a command to the Bluetooth service
redis-cli -h 192.168.7.1 LPUSH scooter:bluetooth "command-name"
```

Available commands:

- `advertising-start-with-whitelisting` - Start BLE advertising with whitelist filtering (only paired devices can connect)
- `advertising-restart-no-whitelisting` - Restart advertising without whitelist restrictions (any device can connect)
- `advertising-stop` - Stop BLE advertising completely
- `delete-bond` - Forget the phone connected right now, leaving other bonds alone; does nothing when nothing is connected. Needs nRF firmware v2.8.0-ls or later
- `delete-all-bonds` - Remove all paired/bonded devices from the system
- `remove` - Remove the currently connected device
- `ltc-enable` / `ltc-disable` - Enable/disable the LTC4020 aux charger
- `ltc-force-enable` / `ltc-force-disable` - Force the LTC4020 aux charger on/off (bypass safety gating)
- `ltc-status` - Query the LTC4020 aux charger state
- `data-stream-sync` - Re-push the current data-stream state to the nRF52
- `firmware-update` - Flash the newest nRF52 zip pair from `/usr/share/nrf-fw/` without a version comparison (can reflash or downgrade); ignored while another nRF update runs

#### Bluetooth Event Subscriptions

The Bluetooth service subscribes to several Redis channels and automatically updates the nRF52 module when values change:

**Vehicle State Updates:**

- `vehicle:state` - Vehicle operating state changes
- `vehicle:seatbox:lock` - Seatbox lock status changes
- `vehicle:handlebar:lock-sensor` - Handlebar lock status changes

**Battery Status Updates:**

- `battery:0:state` - Main battery 0 state changes
- `battery:0:present` - Main battery 0 presence detection
- `battery:0:charge` - Main battery 0 charge level
- `battery:1:state` - Main battery 1 state changes
- `battery:1:present` - Main battery 1 presence detection
- `battery:1:charge` - Main battery 1 charge level

**Power Management Updates:**

- `power-manager:state` - Power state changes trigger automatic data stream management

#### Bluetooth-Triggered Redis Requests

The Bluetooth service can write requests to Redis when receiving commands via BLE:

**Scooter Control:**

- `scooter:state` → `unlock` / `lock` / `lock-hibernate`
- `scooter:seatbox` → `open`
- `scooter:blinker` → `right` / `left` / `both` / `off`

**Power Management:**

- `scooter:power` → `hibernate` / `hibernate-manual`

### Keycard Authentication (`keycard`)
```
hgetall keycard
```

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| authentication | "passed" | Authentication result | "passed" |
| type | string | Credential type for vehicle auth | "scooter" |
| uid | string | Authenticated credential identifier: card UID for physical cards, `PHONE-<fingerprint>` for phones | "04A1B2C3" |

**Note**: This hash expires after 10 seconds. Authentication is published on the `keycard` channel (the field name `authentication` is sent as the message payload), not on a separate `keycard:authentication` channel.

Keycard management commands go through the `scooter:keycard` list:

```bash
redis-cli -h 192.168.7.1 LPUSH scooter:keycard learn:start
```

**Available commands**: `list`, `count`, `add:<uid>`, `remove:<uid>` (optional `:force` for the last unlock credential), `master:list`, `master:add:<uid>`, `master:remove:<uid>`, `master:clear`, `master:bootstrap-cancel`, `set-master:<uid>` (`NONE` to disable), `phone:list`, `phone:remove:<fingerprint>` (optional `:force`), `alias:list`, `alias:set:<kind>:<id>:<base64url-name>`, `alias:clear:<kind>:<id>`, `learn:start`, `learn:stop`, `learn:master:start`, `learn:master:stop`, `reset`. Phone fingerprints are 32 uppercase hex characters; `<kind>` is `card` or `phone`. Alias names are unpadded base64url-encoded UTF-8, at most 32 decoded bytes. Phone keys are learned through NFC in learn mode, not added by sending a public key over Redis.

Writers: `lsc`, bluetooth-service (BLE-initiated management), and uplink-service
(the cloud keycard commands, serialized with one request in flight so results
correlate with the request that caused them).

Command results land in the `keycard` hash fields `command-result` (prose) and `command-error` (machine-readable, empty on success). During teach-in flows, per-tap progress events (`card-learned:<uid>`, `phone-learned:<fingerprint>`, `master-learned:<uid>`, `mode-entered:master`, ...) are published on the `keycard:events` channel.

The dashboard reads Redis sets `keycard:authorized`, `keycard:masters`, `keycard:phones` (UIDs or phone fingerprints) and `keycard:aliases` (`<kind>:<id>:<plain-name>`). Empty sets are deleted. The service publishes their names on the `system` channel when refreshed; `system` also holds `keycard-last-used-uid` for physical cards and `keycard-learn-state` for enrollment. Names are scooter-owned display metadata and have no role in authentication.

Bluetooth-service advertises `keycard=2` for physical-card, phone, master-list and name management. The bundled keycard-service handles those commands via `scooter:keycard`. See [keycard-service documentation](../services/librescoot-keycard.md).

### Navigation (`navigation`)
```
hgetall navigation
```

The navigation projection is published by settings-service on the MDB and consumed by scootui-qt on the DBC. Bluetooth-service (BLE navigation), uplink-service (cloud `navigate`), `lsc nav`, and lsd's navigation API send route-plan commands to settings-service over the `settings:route-plan` Redis RPC queue; they do not write this hash. Scootui-qt renders the accepted plan and sends editing or progress commands through the same API.

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| plan | string (JSON) | Complete authoritative plan snapshot, including ID, revision, stop IDs, reached flags, and zero-based `current_step` | `{"id":"uuid","revision":3,"stops":[{"id":"uuid","lat":52.52,"lon":13.4,"label":"Home","reached":false}],"current_step":0,"keep_current_stop":false}` |
| revision | decimal string | Plan revision (increases on each committed mutation) | "3" |
| destination | "lat,lon" | Current target coordinates (6 decimal places) | "52.520008,13.404954" |
| latitude | string | Current target latitude | "52.520008" |
| longitude | string | Current target longitude | "13.404954" |
| address | string | Human-readable current target name (optional) | "Alexanderplatz" |
| timestamp | string | Last destination update | "2026-06-11T12:00:00Z" |
| waypoints | string (JSON) | Compatibility list of ordered stops, using `lat`, `lon`, and `label`; stop IDs and reached flags are available only in `plan` | `[{"lat":52.51,"lon":13.41,"label":"Work"},{"lat":52.52,"lon":13.42}]` |
| current-step | integer | Index into `waypoints` of the stop being guided to | "0" |

Read `plan` as one coherent snapshot. The destination fields point at its current stop; `waypoints` and `current-step` support consumers of the older format. Scootui-qt calculates guidance and requests guarded progress changes, but only settings-service persists and publishes the plan. Changes are serialized by its `settings:route-plan` RPC handler: `plan.get`, `plan.replace`, `plan.append`, `plan.remove`, `plan.move`, `plan.jump`, `plan.reached`, `plan.unreach`, `plan.set-keep-current`, `plan.advance`, and `plan.clear`. See [settings-service's route-plan contract](https://github.com/librescoot/settings-service#route-plan-rpc) for payloads and stale-request behavior. A cleared plan retains an empty `plan` snapshot and revision; compatibility target fields are empty strings so watchers are notified.

### GPS Data (`gps`)
```
hgetall gps
```

Published by modem-service from gpsd data.

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| latitude | string | Current latitude (6 decimal places) | "52.520008" |
| longitude | string | Current longitude (6 decimal places) | "13.404954" |
| altitude | string | Current altitude in meters (6 decimal places) | "34.500000" |
| speed | string | Speed in km/h (6 decimal places) | "0.000000" |
| course | string | Course over ground in degrees (6 decimal places) | "0.000000" |
| timestamp | string | GPS timestamp (RFC3339) | "2026-06-11T12:00:00Z" |
| updated | string | When the hash was last refreshed (RFC3339) | "2026-06-11T12:00:00Z" |
| state | string | GPS state ("off"/"searching"/"fix-established"/"error") | "fix-established" |
| mode | string | GNSS positioning mode (currently always "standalone") | "standalone" |
| fix | string | Fix mode ("none"/"2d"/"3d") | "3d" |
| snr | float | Mean signal-to-noise ratio (dBHz) | "32.4" |
| hdop / vdop / pdop | float | Horizontal / vertical / position dilution of precision | "1.2" |
| eph / eps / ept | float | Estimated position (m) / speed (m/s) / time (s) error | "8.5" |
| satellites-used | integer | Satellites used in the fix | "9" |
| satellites-visible | integer | Satellites in view | "14" |
| active | "true"/"false" | GPS has a valid fix | "true" |
| connected | "true"/"false" | Connected to gpsd | "true" |

The hash is updated silently; a pub/sub notification on `timestamp` is published only when GPS recovers after an outage. For a continuous stream, subscribe to the **`gps:tpv`** channel, which carries the full snapshot (same fields, JSON) for every fix.

GPS has no commands; modem-service manages it automatically (see `scooter:modem` below). The legacy `gps:raw` and `gps:filtered` hashes no longer exist.

### Clock Sync (`clock`)
```
hgetall clock
```

Written silently by modem-service after clock-coordinator reports fresh, selected and sufficiently converged external GPS quality. GPS samples reach chronyd through a SOCK refclock; submitting a sample alone does not confirm synchronization. This hash records a GPS confirmation, not the current clock-quality contract. PM and Bluetooth query `/run/clock-coordinator/control.sock` for boot identity, generation, source, age, residual correction, uncertainty and recovery state.

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| source | string | Selected external source confirmed by the coordinator | "gps" |
| synced-at | string | System time when GPS quality was confirmed (RFC3339) | "2026-06-11T12:00:00Z" |
| updated | string | When the hash was last written (RFC3339) | "2026-06-11T12:00:00Z" |

Redis is not persistent on Librescoot. A confirmation can still become stale during a boot; its presence alone does not establish current clock quality.

### Battery energy estimate (`energy`) - Librescoot Only

trip-service publishes signed net mWh estimated from traction-pack BMS capacity
changes. `net:mwh` equals `driving:mwh` + `parked:mwh` + `standby:mwh` +
`unassigned:mwh`. Negative values represent net capacity gain. These are phase
buckets, not a motor/charger load split or gross recuperation counters.

`source=bms-capacity-delta`, `known`, `since` (UTC RFC3339), `updated-at` (Unix
milliseconds), `status`, `intervals` and `gaps` describe origin and coverage.
Unknown is not a measured zero. State changes, missing data, sleep, restart and
pack replacement can leave unobserved intervals. The `energy` channel publishes
`updated-at` after atomic snapshot updates. See the [trip-service energy
contract](../services/librescoot-trip.md#traction-pack-energy-estimate).

### Trip Service (`trip`, `trip:counter`, and `trip:expunge`) - Librescoot Only

trip-service owns a durable vehicle-wide display counter and separate recorded
trip history. See [trip-service](../services/librescoot-trip.md) for recovery,
retention, and command details.

`trip` remains the current trip recorder status. `trip:counter` is the complete
counter snapshot, with `api-version` `"1"`, integer `distance-m` (m),
`duration-s` (s), and `average-speed-kmh` (km/h); `reset-policy` (`ride`,
`day`, `battery`, `manual`); `reset-at`, `generation`, `updated-at`; and
`reset-reason` (`initial`, `ride`, `day`, `battery`, `manual`) plus `status`
(`idle` or `recording`). `trip:ready` is a separate string liveness lease:
value `"1"`, TTL 90 seconds, refreshed every 30 seconds. Do not use a stale or
absent lease as evidence that the counter is available.

`trip:expunge` reports the independent trip-history retention pass. Its
`api-version` is `"1"`; `policy` is `never`, `age`, `count`, or `size`; and
`value` is its operand (empty for `never`). `status` is `idle`, `running`,
`deferred`, or `error`. `last-run` and `updated-at` are Unix seconds,
`deleted-trips` is the latest pass count, `db-bytes` and `wal-bytes` are bytes,
and `last-error` is a bounded diagnostic string.

Counter commands use the `scooter:trip` list with JSON
`{"id":"…","op":"counter.reset","source":"…","expires-at":<unix-ms>}`.
`source` names the requester: bluetooth-service relays BLE-initiated resets,
uplink-service's cloud `trip_reset` sends `"source":"uplink"`, and local
clients use their own name.
The required deadline must be in the future and at most 60 seconds ahead when
consumed, preventing queued resets from executing after a later service
restart. Already-expired attempts are discarded without a stale result, which
lets an ambiguous retry safely reuse its idempotency ID with a fresh deadline. The correlated `trip:command-result` channel publishes JSON with `id`,
`op`, `status`, and `error`. A successful reset publishes its new `trip:counter` snapshot before
its result. Resetting the counter never deletes history; expunging history
never changes the counter.

### Over-the-Air Updates (`ota`)
```
hgetall ota
```

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| system | string | Update system type | "foundries" |
| migration | string | Migration status | "successful" |
| status | string | Update status | "initializing" |
| fresh-update | "true"/"false" | Fresh update flag | "false" |

### Settings (`settings`)
```
hgetall settings
```

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| customer:type | string | Customer type | "D2C" |
| cloud:mqtt-ca | string | MQTT CA certificate path | "/etc/keys/unu-mqtt-production.pub" |
| cloud:url | string | Cloud URL | "cloud-iot-v1.unumotors.com" |
| cloud:key | string | Cloud key path | "/etc/keys/unu-cloud-production.pub" |
| cloud:mqtt-url | string | MQTT server URL | "zeus-iot-v3.unumotors.com:8883" |

#### Librescoot Additional Settings

Librescoot adds persistent settings managed by the settings-service:

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| alarm.enabled | "true"/"false" | Alarm system enabled | "true" |
| alarm.honk | "true"/"false" | Horn enabled during alarm | "false" |
| alarm.duration | integer (sec) | Duration of each full horn/hazard burst; further triggers do not extend it | "30" |
| alarm.seatbox-trigger | "true"/"false" | Trigger alarm on unauthorized seatbox opening | "true" |
| alarm.trigger.motion | "true"/"false" | Motion is an alarm trigger source (default true) | "true" |
| alarm.trigger.buttons | "true"/"false" | Brake, horn and seatbox button presses are an alarm trigger source (default true) | "true" |
| alarm.trigger.handlebar | "true"/"false" | Handlebar lock sensor and position are an alarm trigger source (default false; muted for 90 s after arming) | "false" |
| alarm.hairtrigger | "true"/"false" | Short first-trigger alarm after the 750 ms authentication grace; skipped on hibernation wake | "false" |
| alarm.hairtrigger-duration | integer (sec) | Hair trigger alarm duration in seconds | "3" |
| alarm.l1-cooldown | integer (sec) | L2 escalation delay after the first trigger; earlier triggers reset quiet time without escalating | "2" |
| alarm.quiet-time | integer (sec, 1-300) | Advanced: time since the last accepted trigger before rearming; a running burst finishes first | "30" |
| scooter.battery-keep-active-on-seatbox-open | "true"/"false" | Keep a running battery powered across a seatbox open | "false" |
| trip.counter-reset | enum | Vehicle-wide counter reset policy: `ride`, `day`, `battery`, or `manual` | "ride" |
| trip.expunge | string | Atomic completed/abandoned trip-history retention policy: `never`, `age:<duration>`, `count:<trips>`, or `size:<bytes>` | "age:365d" |
| cellular.apn | string | Cellular APN | "internet.provider.com" |
| pm.hibernation-timer | integer (sec) | Hibernation timeout for idle-driven auto-hibernate (0=disabled) | "259200" |
| pm.default-state | string | Default target power state when idle (run / suspend) | "suspend" |
| pm.suspend-when-online | "true"/"false" | Only relevant with no main battery present; a present/active main battery always blocks suspend. "Online" means any provider field in `remote-access` is `connected`. Default true allows suspend while online; set false to keep the scooter awake while remote access is connected (drains the auxiliary battery within a few days) | "false" |
| pm.scheduled-hibernate-enabled | "true"/"false" | Enable cron-driven scheduled hibernation | "true" |
| pm.scheduled-hibernate-cron | string | 5-field cron expression for scheduled hibernation | "0 22 * * *" |
| pm.scheduled-hibernate-duration | duration | Wake-by duration applied at each cron fire | "8h" |
| pm.wake-timer-max-seconds | integer (sec) | Safety cap on a single hibernate-for / scheduled wake-timer arm | "604800" |
| pm.wake-timer-ack-timeout | duration | How long pm-service waits for the nRF52 wake-timer ACK before aborting hibernation | "10s" |
| scooter.auto-standby-seconds | integer (sec) | Auto-lock timeout when parked (0=disabled) | "0" |
| scooter.lock-on-bluetooth-disconnect-seconds | integer (sec) | Lock (enter stand-by) this many seconds after the connected phone's Bluetooth disconnects while parked (0=disabled; floored at 5 when set) | "0" |
| scooter.brake-hibernation | "enabled"/"disabled" | Enable brake lever hibernation | "enabled" |
| scooter.open-seatbox-on-unlock | "true"/"false" | Open the seatbox whenever an unlock lands: an `unlock` request (app, cloud, or CLI), a keycard tap in stand-by or hop-on, or a hop-on release. An unlock from `parked` into `ready-to-drive` does not open it. There is no close command, so the lid has to be pushed shut, and an open seatbox makes a lock request wait in `waiting-seatbox` first | "false" |
| scooter.aux-battery.charging-system-warning | "show"/"suppress" | Dashboard AUX charging-system warning: notification, charging-condition telltale and status-bar AUX warning icon | "show" |
| scooter.cb-battery.charging-system-warning | "show"/"suppress" | Dashboard connectivity-box charging-system warning: notification and status-bar CB warning icon | "show" |
| updates.mdb.channel | string | MDB update channel | "nightly" |
| updates.mdb.check-interval | duration | MDB update check interval ("never" to disable) | "6h" |
| updates.mdb.dry-run | "true"/"false" | MDB update dry-run mode | "false" |
| updates.mdb.method | string | MDB update method | "full" or "delta" |
| updates.mdb.releases-url | string | Release index base URL for MDB | "https://downloads.librescoot.org/releases" |
| updates.mdb.last-check-time | string (ISO8601) | Last MDB update check timestamp | "2025-01-15T10:30:00Z" |
| updates.dbc.channel | string | DBC update channel | "stable" |
| updates.dbc.check-interval | duration | DBC update check interval ("never" to disable) | "6h" |
| updates.dbc.dry-run | "true"/"false" | DBC update dry-run mode | "false" |
| updates.dbc.method | string | DBC update method | "full" or "delta" |
| updates.dbc.releases-url | string | Release index base URL for DBC | "https://downloads.librescoot.org/releases" |
| updates.dbc.last-check-time | string (ISO8601) | Last DBC update check timestamp | "2025-01-15T10:30:00Z" |
| dashboard.show-raw-speed | "true"/"false" | Show raw uncorrected speed from ECU | "false" |
| dashboard.show-road-name | string | Road-name display (always/map/navigating/never) | "always" |
| dashboard.show-speed-limit | string | Speed-limit indicator visibility (always/map/navigating/over-limit/never) | "always" |
| dashboard.speedometer.max-speed | integer (km/h) | Full-scale value of the speedometer arc; labels and range follow it, the arc geometry does not change | "60" |
| dashboard.speedometer.warn-speed | integer (km/h) | Speed from which the speedometer fill ramps from blue towards purple | "55" |
| dashboard.speedometer.overspeed | integer (km/h) | Speed above which the speedometer fill pulses purple and pink | "60" |
| dashboard.show-clock | string | Clock visibility (always/date-time/alternate/never) | "always" |
| dashboard.show-gps | string | GPS indicator visibility (always/active-or-error/error/never) | "error" |
| dashboard.show-bluetooth | string | Bluetooth indicator visibility | "active-or-error" |
| dashboard.show-cloud | string | Cloud indicator visibility (hidden unless `internet[unu-cloud]` is present) | "active-or-error" |
| dashboard.show-internet | string | Internet indicator visibility (gated on `internet[connectivity]`) | "active-or-error" |
| dashboard.battery-display-mode | string | Battery display mode (percentage/range/icon) | "percentage" |
| dashboard.map.type | string | Map tile source (online/offline) | "offline" |
| dashboard.map.render-mode | string | Map rendering mode (vector/raster) | "raster" |
| dashboard.theme | string | UI theme (light/dark/auto) | "dark" |
| dashboard.mode | string | Default screen mode (speedometer/navigation/debug) | "speedometer" |
| dashboard.valhalla-url | string | Valhalla routing service endpoint | "http://localhost:8002/" |

Settings-service persists the entire route plan in `/data/settings-route-plan.json` (alongside `/data/settings.toml`) before acknowledging a mutation and republishes it after restart. The `dashboard.route-plan.*` settings may be read once to import an active plan when the snapshot file does not yet exist; scootui-qt does not write them. A standalone legacy `navigation` target is not imported at that point because it cannot reliably be distinguished from a completed trip.

uplink-service mirrors only an allowlisted subset of these fields to the
cloud: `updates.*`, `pm.*`, `alarm.*`, `trip.*`, `engine-ecu.*`,
`dashboard.service-mode-active`, `scooter.developer-mode`, and
`scooter.dual-battery`. Everything else — including `cellular.*` credentials
and saved/recent locations — stays on the vehicle, as does any key added to
the schema later.

The full settings schema (types, defaults, ranges, labels) is served as a JSON document in the `settings:schema` key by settings-service:

```bash
redis-cli -h 192.168.7.1 GET settings:schema
```

See [settings-service documentation](../services/librescoot-settings.md) for details on persistent settings.

<a id="settings-overlay-commands-settingsoverlay---librescoot-only"></a>

#### Settings Overlay Commands `settings:overlay` Librescoot Only

Apply or clear a named settings overlay. Overlays override live `settings` values in memory without ever writing them to `/data/settings.toml`; clearing restores the user's base values.

```bash
# Enable Service mode
redis-cli -h 192.168.7.1 LPUSH settings:overlay apply:service

# Disable Service mode
redis-cli -h 192.168.7.1 LPUSH settings:overlay clear:service
```

**Available commands**: `apply:service`, `clear:service`

**Service mode overrides** (applied in memory only, not persisted):

| Setting | Overlay value |
|---------|---------------|
| `scooter.auto-standby-seconds` | `0` |
| `pm.hibernation-timer` | `0` |
| `pm.default-state` | `run` |
| `alarm.enabled` | `false` |
| `scooter.usb0-policy` | `always-on` |
| `dashboard.mode` | `debug` |
| `scooter.handlebar-unlocked` | `true` |

Service mode persists across reboots until cleared. The base values in `/data/settings.toml` are never modified.

**Status field:** `settings` hash field `dashboard.service-mode-active` = `"true"`/`"false"` (read-only; written by settings-service).

**New setting `scooter.handlebar-unlocked`** (bool, transient - only set via overlay): vehicle-service releases the handlebar latch and suppresses auto re-lock while `"true"`.

**CLI:** `lsc service-mode on|off|status` (alias: `lsc servicemode`)

**Dashboard:** scootui-qt pushes the same commands. `apply:service` from the
System menu, `clear:service` from the top-level `Disable Service Mode` entry or
from a 3 s hold on the left brake while the debug screen is up. See
[settings-service documentation](../services/librescoot-settings.md#service-mode-overlay-service).

### Alarm System (`alarm`) - Librescoot Only

```
hgetall alarm
```

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| status | string | Current alarm status | "armed" |
| trigger:source | string | Input that last set the alarm off | "handlebar_position" |
| trigger:timestamp | RFC3339 (UTC) | When that trigger fired | "2026-08-25T14:13:56Z" |

**Possible trigger sources:**

`motion`, `seatbox`, `handlebar_position`, `handlebar_lock`, `brake_left`,
`brake_right`, `horn_button`, `seatbox_button`

Only a trigger that actually moved the state machine is recorded, so a
suppressed edge never claims the field. Neither field is cleared when the alarm
disarms: they describe the most recent trigger, not the current state.

**Possible status values:**

- `disabled` - Alarm system is disabled
- `disarmed` - Alarm enabled but not armed (vehicle not in stand-by)
- `armed` - Alarm is armed and monitoring for motion
- `level-1-triggered` - Level 1 alarm (notification only)
- `level-2-triggered` - Level 2 alarm (horn + hazards)

See [alarm-service documentation](../services/librescoot-alarm.md) for details.

<a id="motion--imu-motion---librescoot-only"></a>

### Motion IMU `motion` Librescoot Only

```
hgetall motion
```

motion-service owns the BMX055 9-axis IMU and publishes its state here. The legacy `bmx` hash and `scooter:bmx` command list are gone.

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| initialized | "true"/"false" | Sensors are up | "true" |
| streaming | "enabled"/"disabled" | Telemetry streaming state | "enabled" |
| polling-rate-hz | integer | Sensor poll rate | "10" |
| current-profile | string | Chip profile (idle/armed-awake/armed-hibernation/level1/waiting) | "idle" |
| interrupt / pin / mode / bandwidth / threshold / duration | string | Motion-engine config as programmed, written by the profile controller on every apply | "enabled" / "both" / "any-motion" / "0x0A" / "0x06" / "0x03" |
| last-interrupt-timestamp | integer (unix-ms) | Last motion interrupt | "1777996408778" |
| error-count / last-error | string | Diagnostic counters | "0" |
| wake-cause | integer (unix-ms) | Written once at startup if the chip woke the system from hibernation; alarm-service reads + deletes it | "1777996408778" |
| heading | integer (0-359°) | Magnetic heading | "192" |
| heading-deg / heading-accuracy / heading-tilt / heading-tilt-comp | string | Smoothed heading, 1-σ accuracy, tilt, tilt-compensation flag | "192.50" |

**Pub/sub channels:**

- `motion:sensors` (5 Hz while parked or ready-to-drive, 1 Hz otherwise) - JSON sensor reading: `timestamp`, `accel`, `gyro`, optional `mag`, each axis as `{x, y, z, magnitude, unit}`
- `motion:heading` (same cadence as `motion:sensors`) - JSON heading payload (`heading_deg`, `accuracy_deg`, `tilt_deg`, ...)
- `motion:interrupt` - JSON motion event: `{"type": "edge"|"wake-hibernation", "timestamp": ..., "engine": "any-motion"|"slow-motion"}`
- `motion:ready` - fired once at startup after the first profile-apply; payload is a unix-ms timestamp

**RPC channel `motion:rpc`** (redis-ipc CallServer): methods `prepare-hibernation`, `get-calibration`, `clear-latch`, `soft-reset`, `set-polling`, `set-streaming`.

`soft-reset` resets accel + gyro and then reprograms the current profile. It does not leave the chip at register defaults, since that would mean no motion detection on an armed scooter.

The `sensitivity` field is gone. Sensitivity is a property of the applied profile, so `current-profile` plus `threshold` describe it. motion-service deletes the stale field at startup on units upgrading from an older build.

Chip configuration is reactive: motion-service derives the profile from the `alarm` and `power-manager` hashes, consumers never write registers. motion-service is not the only publisher on `motion:interrupt`: bluetooth-service publishes there too, in the same JSON shape, when the nRF52 reports an accelerometer wake. A suspend wake is an `edge`; a hibernation wake is a `wake-hibernation`.

See [motion-service documentation](../services/librescoot-motion.md) for profiles, payload schemas, and the hibernation handshake.

### Dashboard Backlight (`dashboard`) - Librescoot Enhancement

Librescoot adds these fields to the dashboard hash:

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| brightness | float (lux) | Ambient light level from the OPT3001 | "42.00" |
| backlight | integer | Current backlight index, 0 to the kernel-reported maximum | "31200" |
| backlight-enabled | string | Override; "false" forces the backlight to 0 | "true" |

`dbc-backlight-service` on the DBC owns all three. It reads the OPT3001 through
IIO itself, publishes the reading to `brightness`, maps it through a
lux-to-brightness curve, and writes the level it applied to `backlight`. Each
write is followed by a `PUBLISH dashboard <field>`.

`backlight` is an index into the interpolated step range the `pwm-backlight`
device tree node exposes, not a raw duty cycle. The service reads the current
`max_brightness` from sysfs at startup, so consumers must not hard-code a range.

`backlight-enabled` is a hard override rather than a mode: false writes 0 and
holds, true releases back to whatever the ambient level calls for. vehicle-service
asserts it on entering parked and ready-to-drive, scootui-qt clears it for the
hop-on lock overlay and the OTA and maintenance screens, and `lsc backlight on|off`
drives it by hand. The mode itself lives in settings, as
`dashboard.backlight-mode` (auto, low, medium, high).

scootui-qt reads `brightness` for its automatic light/dark theme when
`dashboard.theme` is `auto`, which is why the field keeps updating even while
the backlight is overridden off or pinned to a fixed level.

### Modem Management (`modem`) - Librescoot Only

```
hgetall modem
```

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| power-state | string | Modem power state | "on" |
| sim-state | string | SIM card state ("present"/"missing"/"locked"/"inactive"/"unknown"); "locked" excludes PIN2/PUK2 | "present" |
| sim-lock | string | ModemManager `UnlockRequired` type, including non-blocking `sim-pin2`/`sim-puk2`; empty when no code is required | "sim-pin2" |
| registration | string | Network registration state ("home"/"roaming"/"searching"/"denied"/"idle"/"unknown") | "home" |
| sim-operator-name | string | SIM home provider name; empty if unavailable | "Lebara" |
| sim-operator-code | string | SIM home MCC/MNC; empty if unavailable | "26214" |
| network-operator-name | string | Registered network name; empty if unavailable or not registered | "E-Plus" |
| network-operator-code | string | Registered network MCC/MNC; empty if unavailable or not registered | "26203" |
| operator-name | string | Legacy name: SIM provider first, network name as fallback | "Lebara" |
| operator-code | string | Legacy code: SIM MCC/MNC first, network code as fallback | "26214" |
| is-roaming | "true"/"false" | Roaming status | "false" |
| registration-fail | string | Registration failure reason | "" |
| error-state | string | Consolidated error state ("ok"/"powered-off"/"sim-missing"/"sim-inactive"/"sim-locked"/"registration-denied"/"registration-failed"/"disconnected"/"no-modem"/"modem-disappeared") | "ok" |
| pin-action | string | Outcome of the last SIM PIN reconcile ("unconfigured"/"ok"/"unlocked"/"lock-enabled"/"wrong-pin"/"low-retries-bail"/"puk-required"/"error") | "ok" |
| apn-action | string | Outcome of the last APN reconcile ("no-sim"/"unconfigured"/"ok"/"applied"/"iccid-changed-cleared"/"error") | "ok" |

### SMS (`sms` hash, `sms:received` / `sms:sent` streams) - Librescoot Only

The received inbox is persisted by modem-service in `/data/sms/inbox.db` and
projected to the `sms:inbox` hash. The `sms:received` and `sms:sent` streams
and their dedicated pub/sub channels provide a volatile event window. Stream
trimming uses an approximate 100-entry limit. The `sms` hash carries
latest-value convenience state.

#### `sms` hash

```
hgetall sms
```

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| state | string | Send state of the last outbound message ("idle"/"sending"/"error"), published as a `state` notification on the `sms` channel | "idle" |
| last-sent-to | string | Recipient number of the last successfully sent SMS | "+4915112345678" |
| last-sent-at | string | RFC 3339 timestamp the last send completed | "2026-07-15T09:30:00+02:00" |
| last-received-from | string | Sender number of the last inbound SMS | "+4915112345678" |
| last-received-text | string | Body of the last inbound SMS | "Hello" |
| last-received-at | string | RFC 3339 timestamp the last inbound SMS arrived | "2026-07-15T09:30:00+02:00" |
| unread-count | string | Shared unread count from the persistent inbox | "3" |

The `last-received-*` fields are refreshed silently; the per-message
notification is the dedicated `sms:received` channel below.

#### `sms:received` stream + channel

One stream entry per inbound message, fields `from`, `text`, `timestamp`
(RFC 3339). Each entry is also PUBLISHed on the `sms:received` channel as
JSON including its stream `id`:

```
SUBSCRIBE sms:received        # {"id":"1752...-0","from":"+4930...","text":"Hello","timestamp":"..."}
XREAD STREAMS sms:received 0  # catch-up from the beginning of the window
```

Messages are committed to the persistent inbox before event publication and
modem deletion. An inbox write failure leaves modem-stored messages available
for retry. The stream and channel are best-effort notifications; consumers
should read the inbox projection after reconnecting. Messages that arrived while
the service was offline are drained on startup when ModemManager exposes them.

#### `sms:inbox` hash and command queue

`sms:inbox[snapshot]` contains JSON with `version` 1, `unread`, `forward-to`,
and a `messages` array. Each message contains `id`, `from`, `text`, `timestamp`,
`received-at` in Unix milliseconds, `read`, and optional `forward-status`.
The inbox retains at most 100 messages for 30 days. The hash channel publishes
`snapshot` when the projection changes and on periodic refresh.

Push `{"action":"read","id":"<id>"}` or `{"action":"delete","id":"<id>"}`
to `sms:inbox:commands`; observe the resulting snapshot to confirm the change.
`sms.forward-to` is `off` by default or an international destination in `+`
and 8 to 15 digit format, starting with a nonzero digit. The number's assignment
and type are not checked.
Forwarding applies only to new text SMS, is paused outside home registration,
and is limited to 10 segments per UTC day with a 24-hour queue expiry. Messages
without a usable network timestamp are stored but not forwarded. Ambiguous send
outcomes are not retried automatically.
See [modem-service](../services/librescoot-modem.md#sms-hash-sms-streams-smsreceived-smssent).

#### `sms:sent` stream + channel

One stream entry per terminal send outcome, fields `request-id` (the caller's
`id` token from the `scooter:sms` payload, empty if none), `to`, `text`,
`outcome` (`sent`/`error`), `error` (empty on success), `timestamp`. Each
entry is also PUBLISHed on the `sms:sent` channel as JSON including its
stream `id`.

### Internet Connectivity (`internet`) - Librescoot Enhancement

Librescoot adds modem health tracking:

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| modem-health | string | Modem recovery state | "normal" |
| sim-imsi | string | SIM IMSI | "262010123456789" |
| reachability | string | Probe verdict: `ok`, `unreachable` (nothing answered but the local stack is healthy, the normal steady state on a restricted APN), `no-path` (local stack broken) | "ok" |
| link-layer | string | Local stack assessment: `ok`, or `<failed-layer>` / `<failed-layer>: <reason>` | "ok" |

**Modem health states:**

- `normal` - Modem operating normally
- `recovering` - Attempting recovery
- `recovery-failed-waiting-reboot` - Recovery failed, waiting for reboot
- `permanent-failure-needs-replacement` - Hardware failure

**Connectivity classification (`connectivity`):**

modem-service folds modem state, SIM state, registration, the enable flag and
health into a single debounced verdict. Consumers (e.g. the dashboard internet
icon) use it to decide whether being offline is worth surfacing:

- `connected` - modem connected, data path up
- `disconnected` - enabled with a SIM present, but searching/registering/no signal (provisioned, currently down)
- `disabled` - modem intentionally powered off by command
- `no-sim` - SIM missing or inactive
- `denied` - registration denied/failed, e.g. a carrier-deactivated SIM (debounced ~60s)
- `failed` - modem broken/absent (health terminal)

Hysteresis: `connected`->`disconnected` waits 3 min (ride out tunnels), `denied`
waits 60 s before committing; `disabled`/`no-sim`/`failed` commit immediately.

### Cellular Data Usage (`internet-usage`) - Librescoot Only

Written by modem-service from the ModemManager bearer's byte counters. There is
no channel notification: the totals move on every poll while data is flowing, so
consumers poll the hash.

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| rx-bytes | integer | Bytes received over the cellular bearer since `since` | "1843729104" |
| tx-bytes | integer | Bytes transmitted over the cellular bearer since `since` | "204118392" |
| rx-bytes-roaming | integer | Part of `rx-bytes` that moved while roaming | "8110422" |
| tx-bytes-roaming | integer | Part of `tx-bytes` that moved while roaming | "991200" |
| since | string | RFC 3339 timestamp of when counting started | "2026-08-08T21:00:00Z" |
| updated | string | RFC 3339 timestamp of the last write | "2026-08-09T07:31:04Z" |

The totals are monotonic and survive both a bearer teardown and a reboot, so
usage over a window is the difference between two readings; the vehicle does not
model billing periods. The roaming fields are a subset of the totals rather than
a separate pot, so home traffic is `rx-bytes - rx-bytes-roaming`.

The counters are device-reported and not billing-grade, and are persisted at
power transitions rather than on a timer, so a hard power cut can lose several
hours of counted traffic. A `since` that has moved forward means the vehicle lost
its stored total and restarted the baseline.

### OTA Updates (`ota`) - Librescoot Enhancement

Librescoot adds per-component update tracking:

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| status:mdb | string | MDB update status | "downloading" |
| status:dbc | string | DBC update status | "idle" |
| update-version:mdb | string | MDB target version | "20251009t162327" |
| update-version:dbc | string | DBC target version | "20251008t143210" |
| update-method:{mdb,dbc} | string | Method the running operation uses (`full` or `delta`) | "delta" |
| install-progress:{mdb,dbc} | integer (0-100) | Install progress | "0" |
| download-progress:mdb | integer (0-100) | MDB download progress | "45" |
| download-progress:dbc | integer (0-100) | DBC download progress | "0" |
| download-bytes:mdb | integer | MDB bytes downloaded | "47185920" |
| download-bytes:dbc | integer | DBC bytes downloaded | "0" |
| download-total:mdb | integer | MDB total download size | "104857600" |
| download-total:dbc | integer | DBC total download size | "0" |
| error:mdb | string | MDB error type | "" |
| error:dbc | string | DBC error type | "" |
| error-message:mdb | string | Latest MDB error message | "" |
| error-message:dbc | string | Latest DBC error message | "" |
| error-event:{mdb,dbc} | string | Opaque token changed whenever `ota:errors` advances for the component | "1789938112345678900" |
| download-abort-reason:{mdb,dbc} | string | Why a download was abandoned as too slow | "stalled" |
| download-skip-checks:{mdb,dbc} | integer | Update checks still to be skipped before retrying | "4" |
| heartbeat:{mdb,dbc} | integer (unix seconds) | Refreshed every 30s while an operation runs | "1786298400" |
| preview-channel:{mdb,dbc} | string | Channel the last channel preview asked about | "stable" |
| preview-status:{mdb,dbc} | string | Outcome of the last channel preview | "ready" |
| preview-version:{mdb,dbc} | string | Release tag the preview resolved to (`ready` only) | "v1.4.2" |
| preview-size:{mdb,dbc} | integer | Size of that release's full `.mender` artifact (`ready` only) | "401234432" |
| preview-method:{mdb,dbc} | string | Planned method: `none`, `full`, or `delta`; empty when no estimate is available | "delta" |
| preview-download-size:{mdb,dbc} | integer or empty | Planned transfer bytes (`0` when up to date); a runtime fallback can change this amount | "14000000" |
| status | string | Flat status, not namespaced, stock convention | "downloading-updates" |
| update-type | string | Whether the flat status blocks use of the vehicle | "blocking" |

The `ota:errors` Redis Stream is the authoritative update-error history and is
approximately trimmed to 200 entries. Error entries contain `event=error`,
`component`, `code`, and `message`. Lifecycle boundaries contain `event=reset`
and `component`; read newest-first through the latest reset for the component
to reconstruct its current operation. uplink-service consumes new entries and
forwards `event=error` ones to the cloud as events.

**Update status values:** `idle`, `downloading`, `preparing`, `installing`, `pending-reboot`, `staged-noop`, `error`

`staged-noop` is terminal and not an error: an `apply-staged-updates` push found nothing applicable (the staged image is already the running version, or only unusable artifacts are staged), so nothing was installed and nothing needs rebooting. ums-service finishes the cycle on it without triggering a reboot.

`status` and `update-type` are the non-namespaced pair from the stock convention,
describing the vehicle rather than one board. Both components feed them and the least
advanced one wins, so the pair only clears once neither board is busy. The MDB's
update-service is the sole writer. They carry nothing the namespaced fields lack; read
`status:{component}` instead. See
[services/librescoot-update.md](../services/librescoot-update.md) for the full mapping.

A download abandoned for being too slow returns the component to `idle`, not `error`,
and records `download-abort-reason` plus `download-skip-checks`. `download-bytes` and
`download-total` are preserved across such an abort so the partial's progress stays
visible; the next attempt resumes from it.

`heartbeat:{component}` proves an operation is still alive during stretches that write
nothing else, such as the delta path's multi-minute waits between download attempts.
A heartbeat that has stopped advancing while `status` is `downloading`, `preparing` or
`installing` means the reporter is gone rather than merely quiet. `pending-reboot` is
excluded: a DBC install ends there and the heartbeat legitimately stops until the next
power cycle. An absent heartbeat is not a stale one either, since older images never
wrote the field. See [services/librescoot-update.md](../services/librescoot-update.md)
for the full caveats and for what vehicle-service actually does, which is not an age
test.

The `preview-*` fields answer a `preview-channel:<channel>` command and are unrelated
to any update in flight: they say what a switch to that channel *would* fetch, and the
update status fields are never touched by a preview. `preview-status` is `checking`,
`ready`, `unavailable` (that channel carries nothing for this board's `variant_id`) or
`error` (bad channel, or the release index could not be reached inside 20 seconds).
`preview-channel` is echoed on every write so a reader can tell the answer it asked for
from a stale one. All four are cleared at service start. Each component answers only for
itself; a reader wanting the cost of a scooter-wide switch asks both and sums the sizes.
The size is always the full artifact, because a channel switch has no delta base to
patch against and so forces a full update regardless of
`updates.{component}.method`.

See [update-service documentation](../services/librescoot-update.md) for details.

<a id="ble-ota-transfer-status-otable---librescoot-only"></a>

### BLE OTA Transfer Status `ota:ble` Librescoot Only

Written by bluetooth-service's OTA receiver while a phone pushes a firmware bundle over BLE (see [BLE OTA Firmware Transfer](../bluetooth/ota-transfer.md)):

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| state | string | Receiver state: `idle`, `receiving`, `installing` | "receiving" |
| bundle-id | string | Bundle ID of the active session | "librescoot-nightly-20260701" |
| component | string | Target board: `mdb`, `dbc` | "mdb" |
| received-bytes | integer | In-order bytes received so far | "3145728" |
| total-bytes | integer | Declared bundle size | "104857600" |
| rate-bps | integer | Rolling transfer rate in bytes/second | "9200" |
| updated-at | integer | Unix timestamp of last update | "1780000000" |

Session fields (all but `state`/`updated-at`) are only present while a session is active.

### Version Information - Librescoot Only

#### MDB Version (`version:mdb`)

```
hgetall version:mdb
```

Contains all fields from `/etc/os-release` with lowercase keys (e.g., `version_id`, `build_id`), plus the board serial:

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| serial_number_real | string | Full i.MX6 OCOTP UID, `CFG1` concatenated with `CFG0`, lowercase hex | "3a1d59d4d1e145d2" |
| serial_number | string | Decimal sum of `CFG0` and `CFG1`. Lossy, since the sum discards which fuse contributed what; prefer `serial_number_real` | "4496203686" |

#### DBC Version (`version:dbc`)

```
hgetall version:dbc
```

Contains all fields from `/etc/os-release` with lowercase keys, plus `serial_number_real` and `serial_number` as above.

version-service populates these hashes on startup, as a oneshot unit per board
(`version-service-mdb.service` passing `-hash version:mdb`,
`version-service-dbc.service` passing `-hash version:dbc`; the MDB unit also
orders itself after `valkey.service`, the DBC unit restarts on failure). The
binary itself has no board-specific logic: the hash name is the only difference.
It reads the serial from `/sys/bus/nvmem/devices/imx-ocotp0/nvmem`
(offsets 4 and 8 for CFG0 and CFG1), falling back to `/sys/fsl_otp/HW_OCOTP_CFG*`
where that exists. A missing serial source is logged and skipped; the OS release
fields are still published.

These are the authoritative board serials. Read them here.

### Physical Inputs (`buttons`, `input-events`)

vehicle-service exposes the handlebar controls on two pub/sub channels. Neither
is a state store: read `vehicle` for the current level of `brake:left`,
`brake:right`, `blinker:switch` and friends.

#### `buttons` channel - raw edges

One message per input edge, payload `<source>:<edge>` or
`<source>:<position>:<edge>`:

```
SUBSCRIBE buttons
horn:on
horn:off
seatbox:on
seatbox:off
brake:left:on
brake:left:off
brake:right:on
brake:right:off
blinker:left:on
blinker:left:off
blinker:right:on
blinker:right:off
```

The payload always reflects the triggering input's own edge, independently of
any combined state. Releasing one side of a hazard pair emits
`blinker:right:off` even though the combined `blinker:switch` moves to `left`
rather than `off`. Consumers that want the combined switch position read
`vehicle[blinker:switch]`.

Nothing on this channel carries a timestamp or duration. For press duration
semantics use `input-events`; for the current level of an input read the
`vehicle` hash (`horn:button`, `seatbox:button`, `brake:left`, `brake:right`,
`blinker:switch`).

There is no `buttons` hash. Between Librescoot 1.x (2025-12) and this release a
`buttons` hash existed with fields `horn:on` / `horn:off` / `seatbox:on` /
`seatbox:off` set to the literal `"1"` and never cleared; it had no readers and
was removed. Over the same period `vehicle[horn:button]` and
`vehicle[seatbox:button]` were not written and read back empty. Both are fixed:
the level fields are in the `vehicle` hash again, and each edge is published on
`buttons` exactly once.

#### `input-events` channel - synthesized gestures

vehicle-service runs a gesture detector over the same inputs and publishes
higher-level events, payload `<source>:<gesture>`:

```
SUBSCRIBE input-events
horn:press
horn:release
horn:tap
brake:left:long-tap
brake:right:hold
seatbox:double-tap
```

| Source | Meaning |
|--------|---------|
| `horn` | Horn button |
| `seatbox` | Seatbox button |
| `brake:left` | Left brake lever |
| `brake:right` | Right brake lever |

| Gesture | Fires when |
|---------|-----------|
| `press` | Input goes active |
| `release` | Input goes inactive |
| `long-tap` | Still held after 800 ms |
| `hold` | Still held after 3 s |
| `tap` | Released before the long-tap threshold |
| `double-tap` | Second `tap` within 800 ms of the previous one |

`press` and `release` fire on every edge. `long-tap` and `hold` fire while the
input is still down, so a 4-second press emits `press`, `long-tap`, `hold`,
`release` in that order and no `tap`. A long-tap or hold clears the pending tap,
so a long press between two taps does not glue them into a `double-tap`.

Unlike `buttons`, each gesture is emitted exactly once, which makes this the
channel to use for anything that counts or reacts to discrete user actions.

### Extension Event Interfaces - Librescoot Only

[event-service](../services/librescoot-events.md) is packaged for the MDB. It observes existing state
traffic without writing those source hashes. Its event and runtime interfaces are:

| Name | Type | Contents |
|---|---|---|
| `events` | Stream | Approximately 2000 entries (`MAXLEN ~`), each with `topic` and `e` (JSON envelope) fields |
| `ev:<topic>` | Pub/Sub channel | JSON envelope: `id`, `ts`, `topic`, `src`, optional `from`, `to`, `data` |
| `extensions` | Hash | Rule-engine counts: `rules`, `dispatched`, `dropped`, `refused`, `failed`, `pending`, `runs-active`, `can-sent`, `can-errors`, plus build `version` |
| `extensions:pending` | Hash | Internal run ID → JSON durable pending-step record; not a command interface |

```bash
redis-cli XREVRANGE events + - COUNT 10
redis-cli PSUBSCRIBE 'ev:*'
redis-cli HGETALL extensions
redis-cli HGETALL extensions:pending
```

The channel envelope contains the ID returned by the stream append. The
stream's `e` JSON is encoded before that assignment, so stream readers use
the outer entry ID. Adapter events use `src = "adapter"`.

Counters reset on service restart. They are written asynchronously, field by
field at startup, then only on change at the statistics interval (default
10s), without Pub/Sub notifications. Early reads may be partial.

Rules listen to live `ev:*` patterns selected by their configuration; they do
not catch up from the stream after downtime. `extensions:pending` supports
only service-restart recovery while Valkey retains its data, not guaranteed
recovery across a datastore restart or vehicle reboot. Records cover positive
`after` delays and remain through worker queuing until the action starts or
the pending tail is cancelled. Execution is not exactly once. See the service
reference for the topic catalogue, counter meanings and recovery limitations.

### Extension Management RPC - Librescoot Only

`extensions:rpc` is a bounded list-backed request queue for event-service
management (`v1.list`, `v1.show`, `v1.add`, `v1.set-enabled`, `v1.test`,
`v1.status`). Replies are published on `extensions:rpc:reply:<request-id>`.
`lsc ext` uses this interface, so configuration always belongs to the remote
MDB, not the CLI host. Mutations report pending restart; they never restart
the service or dispatch actions. Dry-run events are not published to `ev:*`.
See [rule management](../services/librescoot-events.md#rule-management) for
request limits, revision checks, disabled-tail behavior and timeout handling.

### Event Streams

#### Fault Events (`events:faults`)

Stream of system fault events using XADD:

```
XREAD STREAMS events:faults 0
```

A raise entry carries `group`, `code` and `description`. A clear entry carries
only `group` and `code`, with the code negated (`"-<code>"`) and no description.

Writers: vehicle-service, bluetooth-service, modem-service, and
keycard-service through redis-ipc's `FaultReporter` (which also maintains the
`<group>:fault` set); battery-service and ecu-service append directly. New
entries are tailed by scootui-qt (fault history), read by `lsc logs faults`
and `lsc diag events`, and forwarded to the cloud by uplink-service as `fault`
events. Use stream commands (`XRANGE`/`XREAD`), not `HGETALL`.

## Command Channels

The scooter accepts control commands via Redis list-based channels using `LPUSH`. Commands are queued and processed by the vehicle service.

### Scooter State Control (`scooter:state`)

Controls the lock/unlock state of the scooter.

```bash
# Lock the scooter
redis-cli -h 192.168.7.1 LPUSH scooter:state lock

# Unlock the scooter
redis-cli -h 192.168.7.1 LPUSH scooter:state unlock

# Lock and request hibernation
redis-cli -h 192.168.7.1 LPUSH scooter:state lock-hibernate
```

**Available commands**: `lock`, `unlock`, `lock-hibernate`, `force-lock`

### Seatbox Control (`scooter:seatbox`)

Controls the seatbox lock mechanism.

```bash
# Open the seatbox
redis-cli -h 192.168.7.1 LPUSH scooter:seatbox open
```

**Available commands**: `open`

### Horn Control (`scooter:horn`)

Controls the horn/buzzer.

```bash
# Turn horn on
redis-cli -h 192.168.7.1 LPUSH scooter:horn on

# Turn horn off
redis-cli -h 192.168.7.1 LPUSH scooter:horn off
```

**Available commands**: `on`, `off`, `chirp:<boot-id>:<expires-unix-seconds>`

`chirp` produces two 50 ms pulses separated by a 75 ms gap, timed and lowered
by vehicle-service. It is accepted only in `stand-by` with `scooter.enable-horn`
set to `true`, when `<boot-id>` matches the `v1:<boot-id>` value published in
`vehicle[horn:chirp-capability]`, and when the expiry lies within the next five
seconds. It does not change vehicle state.

### Blinker Control (`scooter:blinker`)

Controls the turn signals/blinkers.

```bash
# Left blinker
redis-cli -h 192.168.7.1 LPUSH scooter:blinker left

# Right blinker
redis-cli -h 192.168.7.1 LPUSH scooter:blinker right

# Hazard mode (both blinkers)
redis-cli -h 192.168.7.1 LPUSH scooter:blinker both

# Turn off blinkers
redis-cli -h 192.168.7.1 LPUSH scooter:blinker off
```

**Available commands**: `left`, `right`, `both`, `off`

### Alarm Control (`scooter:alarm`) - Librescoot Only

Controls the motion-based alarm system.

```bash
# Enable alarm system (persists settings.alarm.enabled=true)
redis-cli -h 192.168.7.1 LPUSH scooter:alarm enable

# Disable alarm system (persists settings.alarm.enabled=false)
redis-cli -h 192.168.7.1 LPUSH scooter:alarm disable

# Runtime arm/disarm (does not change settings.alarm.enabled)
redis-cli -h 192.168.7.1 LPUSH scooter:alarm arm
redis-cli -h 192.168.7.1 LPUSH scooter:alarm disarm

# Manual alarm trigger (30 seconds)
redis-cli -h 192.168.7.1 LPUSH scooter:alarm start:30

# Stop alarm immediately
redis-cli -h 192.168.7.1 LPUSH scooter:alarm stop
```

**Available commands**: `enable`, `disable`, `arm`, `disarm`, `start:<seconds>`, `stop`

### Motion Sensor Control - Librescoot Only

The `scooter:motion` command queue has been removed, as was `scooter:bmx` before it. Chip configuration is reactive: motion-service derives the profile from the `alarm` and `power-manager` hashes, so there is nothing to configure by hand.

The manual `sensitivity`, `pin` and `interrupt` commands wrote registers that the profile controller overwrote on the next alarm or power-manager transition, which made them look like they worked and then silently revert. `reset` duplicated the `soft-reset` RPC.

The remaining manual controls are RPC methods on `motion:rpc`. See [Motion / IMU (`motion`)](#motion-imu-motion-librescoot-only).

### Power Control (`scooter:power`) - Librescoot Enhanced

Librescoot adds more power control commands:

```bash
# Request running state (highest priority)
redis-cli -h 192.168.7.1 LPUSH scooter:power run

# Request suspend
redis-cli -h 192.168.7.1 LPUSH scooter:power suspend

# Request hibernation
redis-cli -h 192.168.7.1 LPUSH scooter:power hibernate

# Manual hibernation (user-initiated)
redis-cli -h 192.168.7.1 LPUSH scooter:power hibernate-manual

# Timer-based hibernation
redis-cli -h 192.168.7.1 LPUSH scooter:power hibernate-timer

# Hibernate for a specific duration; nRF52 wakes the iMX6 after N seconds
redis-cli -h 192.168.7.1 LPUSH scooter:power "hibernate-for:300"

# Cancel a pending hibernate-for and disarm the wake timer
redis-cli -h 192.168.7.1 LPUSH scooter:power hibernate-cancel

# Reboot system
redis-cli -h 192.168.7.1 LPUSH scooter:power reboot
```

**Available commands**: `run`, `suspend`, `hibernate`, `hibernate-manual`, `hibernate-auto`, `hibernate-timer`, `hibernate-for:<seconds>`, `hibernate-cancel`, `reboot`

Explicit `hibernate`, `hibernate-manual`, and `hibernate-for:<seconds>` accept only `parked` or `stand-by`. From `parked`, PM requests graceful vehicle preparation; actual power-off requires `stand-by`. Timed requests preserve the duration and require the matching nRF echo. Relative durations do not require GPS or wall-clock synchronization. `hibernate-auto`, idle timers, and scheduled hibernation do not initiate vehicle locking.

Internal preparation uses `scooter:state prepare-hibernate:<request-id>`, validated against `power-manager[hibernate-request-id]`. Vehicle rejection returns `scooter:power hibernate-preparation-failed:<request-id>`. Preparation expires after 30 seconds; cancellation invalidates the ID, disarms the timer, and does not unlock the vehicle.

### Modem Control (`scooter:modem`) - Librescoot Only

Controls modem power state.

```bash
# Enable modem
redis-cli -h 192.168.7.1 LPUSH scooter:modem enable

# Disable modem
redis-cli -h 192.168.7.1 LPUSH scooter:modem disable
```

**Available commands**: `enable`, `disable`

There are no GPS commands; modem-service manages GPS automatically based on connectivity state. The `modem.gps` setting toggles GPS overall.

### SMS Send (`scooter:sms`) - Librescoot Only

Sends an SMS through the modem. Unlike the other command queues (plain-string
commands), the payload is JSON, because a send needs both a recipient and a
body. The optional `id` token is echoed back as `request-id` on the `sms:sent`
stream so concurrent senders can correlate outcomes:

```bash
redis-cli -h 192.168.7.1 LPUSH scooter:sms '{"to":"+4915112345678","text":"Hello from the scooter"}'
redis-cli -h 192.168.7.1 LPUSH scooter:sms '{"id":"trip-42","to":"+4915112345678","text":"Hello"}'
```

The terminal outcome lands on the `sms:sent` stream/channel; send progress is
also reflected in the `sms` hash (`state` goes `sending`, then `idle` or
`error`).

### Update Control (`scooter:update`, `scooter:update:mdb`, `scooter:update:dbc`) - Librescoot Only

Controls the OTA update system. Per-component lists target one updater instance.

```bash
# Force immediate update check on one component
redis-cli -h 192.168.7.1 LPUSH scooter:update:mdb check-now

# Install from a local file (optional checksum)
redis-cli -h 192.168.7.1 LPUSH scooter:update:dbc "update-from-file:/data/ota/image.mender#sha256=<hex>"

# Install from a URL
redis-cli -h 192.168.7.1 LPUSH scooter:update:mdb "update-from-url:https://example.com/update.mender"

# Ask what a switch to another channel would download (changes nothing)
redis-cli -h 192.168.7.1 LPUSH scooter:update:mdb preview-channel:stable
redis-cli -h 192.168.7.1 HMGET ota preview-status:mdb preview-version:mdb preview-size:mdb

# Install whatever update files are staged for this component
redis-cli -h 192.168.7.1 LPUSH scooter:update:mdb apply-staged-updates
```

**Per-component commands** (`scooter:update:mdb` / `scooter:update:dbc`): `check-now`, `preview-channel:<channel>`, `update-from-file:<path>[#sha256=<hex>]`, `update-from-url:<url>[#sha256=<hex>]`, `apply-staged-updates`, `probe-hdelta:<nonce>`

For `probe-hdelta`, the nonce is 32 lowercase hexadecimal characters. The running
component's update-service writes `1` when its `hpatchz` decoder is available,
otherwise `0`, to `ota:hdelta-probe:<component>:<nonce>` with a one-minute expiry.

`check-now` is queued by `lsc ota check` and by uplink-service's cloud
`update_check` command. A both-board request from uplink-service collapses to
`scooter:update:mdb` when `settings[updates.mdb.orchestrate-dbc]` is on, so the
MDB's preflight decides whether to wake the DBC for its check.

`preview-channel:<channel>` reports the latest release on `<channel>` for this
component's `variant_id` and the size of its `.mender` artifact, into the `ota` hash's
`preview-*` fields. It sets nothing and downloads nothing; the dashboard uses it to
price a channel switch before asking the rider to confirm.

`apply-staged-updates` installs update files already present in the component's own
download directory (`/data/ota/mdb` or `/data/ota/dbc`), which is how ums-service hands
over files imported from the USB drive. Staged `.delta` files are applied as one
contiguous chain from the running version and installed once, so a drop containing
several deltas for one board needs a single install and a single reboot.

A staged `.mender` that is **not newer** than the running version is the base image a
delta is applied against, and is ignored rather than treated as an update. A newer
`.mender` staged alongside any `.delta` that parses as a newer artifact on the running
version's channel is refused as ambiguous, as are two or more newer `.mender` files, or
deltas that do not resolve into one chain from the running version. A `.delta` the
version test cannot judge (a cross-channel orphan, an unparsable name, a partial
transfer) is ignored rather than counted, so it neither joins a chain nor blocks a
legitimately staged image. A refused set installs nothing and is reported through
`error:{component}` (`staged-updates-refused`, `staged-read-failed`,
`no-running-version`). ums-service
additionally reports its own refusals in `usb.last-result` and as an `error` event on
`scootui:notification`.

The shared `scooter:update` list is consumed by **vehicle-service**, not the updaters: update-service pushes the DBC lifecycle commands `start-dbc` and `complete-dbc` there to drive the vehicle's `updating` state. vehicle-service also accepts the legacy `start` and `complete`.

See [update-service documentation](../services/librescoot-update.md).

### Settings Overlay Control (`settings:overlay`) - Librescoot Only

Apply or clear a named settings overlay. See [Settings Overlay Commands](#settings-overlay-commands-settingsoverlay-librescoot-only) above for full details.

```bash
# Enable Service mode
redis-cli -h 192.168.7.1 LPUSH settings:overlay apply:service

# Disable Service mode
redis-cli -h 192.168.7.1 LPUSH settings:overlay clear:service
```

**Available commands**: `apply:service`, `clear:service`

### CPU Governor Control (`scooter:governor`) - Librescoot Only

Consumed by pm-service; switches the CPU frequency governor. vehicle-service and update-service push `ondemand` here (when leaving stand-by, and at download start, respectively).

```bash
redis-cli -h 192.168.7.1 LPUSH scooter:governor performance
```

**Available commands**: `ondemand`, `powersave`, `performance`

### Hop-On Control (`scooter:hop-on`) - Librescoot Only

Consumed by vehicle-service; the dashboard pushes these when the rider steps off briefly and again when they return.

```bash
redis-cli -h 192.168.7.1 LPUSH scooter:hop-on engage
```

**Available commands**: `engage`, `engage-learning`, `release`

### Hardware Control (`scooter:hardware`) - Librescoot Only

Consumed by vehicle-service for direct power and lock control without a state transition.

```bash
redis-cli -h 192.168.7.1 LPUSH scooter:hardware dashboard:off
```

**Available commands**: `dashboard:on`, `dashboard:off`, `engine:on`, `engine:off`, `handlebar:lock`, `handlebar:unlock` (with `:force` variants)

### DBC Power Hold (`scooter:dbc-hold`) - Librescoot Only

Consumed by vehicle-service; the dashboard asks it to keep the DBC powered while it downloads maps or tiles, then releases the hold.

```bash
redis-cli -h 192.168.7.1 LPUSH scooter:dbc-hold map-download
```

**Available commands**: `map-download`, `map-install`, `release`

`map-download` defers a DBC power-off for up to 3 minutes. `map-install` is sent when the dashboard has finished downloading and is applying the update (decompressing routing tiles, patching and rebuilding a map from a delta); it restarts the deferral with a 10 minute cap. The dashboard repeats the command about once a minute while it installs, and each repeat restarts the cap, so a rebuild that takes longer still finishes while a dashboard that stops responding loses power 10 minutes after its last request. A delta rebuild keeps the DBC busy for minutes, and an interrupted rebuild restarts from the beginning. `release` ends either hold.

### LED Cue Playback (`scooter:led:cue`) - Librescoot Only

Consumed by vehicle-service; plays a named cue from `/usr/share/led-curves/cues/`.

```bash
redis-cli -h 192.168.7.1 LPUSH scooter:led:cue 9
```

**Available commands**: an integer cue index

### LED Fade Playback (`scooter:led:fade`) - Librescoot Only

Consumed by vehicle-service; plays a fade on one PWM channel.

```bash
redis-cli -h 192.168.7.1 LPUSH scooter:led:fade 3:4
```

**Available commands**: `channel:fadeIndex`

### Command Channel Notes

- Commands use the `LPUSH` operation to queue requests
- Services subscribe to these channels using `BRPOP` and process commands sequentially
- State changes resulting from commands are published to the corresponding hash fields and pub/sub channels
- Command results can be monitored by subscribing to the relevant state hashes (e.g., `vehicle` hash for lock/unlock state)
- Librescoot adds several new command channels for alarm, motion, modem, keycard, governor, and update control
