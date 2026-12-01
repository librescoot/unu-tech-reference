# librescoot-bluetooth (bluetooth-service)

## Description

The Bluetooth service provides the BLE (Bluetooth Low Energy) interface for the scooter and manages communication with the nRF52840 chip via UART. It acts as a communication bridge between the nRF52 BLE chip and Redis-based backend system, handling bidirectional translation of messages. The service exposes BLE GATT characteristics for remote control and monitoring (via nRF firmware), processes UART messages from the nRF chip, and publishes battery/vehicle state updates to Redis.

## Cloud account pairing

`cap:ext` advertises `cloud-pairing=1`. Bonded phones with extended-command access can send `cloud-pairing:start`, `cloud-pairing:status` and `cloud-pairing:stop`. Replies are `cloud-pairing:status:<JSON>` or `cloud-pairing:error:<reason>`. The JSON contains only state, running flag, and when available the short code, fixed Connect URL and expiry. The polling token, QR capability and provider credentials are not returned or logged. Start launches the explicitly requested local Connect worker; stop requests a cooperative pause between configuration steps. Opening the account page or checking status does not start a session.

## SMS inbox

`cap:ext` advertises `sms=1` when the inbox projection is available. Bonded
phones with extended-command access can read the shared inbox and queue read
or delete actions. `sms:start` freezes a snapshot; `sms:get` pulls individual
messages in MTU-budgeted base64url chunks. Sessions expire after five minutes
of inactivity and are cleared on disconnect. See the [protocol](https://github.com/librescoot/bluetooth-service/blob/5ffa7c64cc028f83cb899efcf5945964c7387cb7/README.md#operation-and-interfaces).

## Read-only hash queries

`cap:ext` advertises `hash=1`; `cap:hash` lists the request forms. Bonded
phones with extended-command access can read only `present` and
`serial-number` from `battery:0` and `battery:1`. This is not general Redis
access: other hashes and fields are denied, and writes, key discovery and
hash-wide reads are not provided. Values are returned as unchanged strings or
`null` for missing fields, not interpreted battery data.

A `hash:read` request freezes up to two distinct fields in request order.
`hash:get` pulls the resulting JSON array in base64url-encoded byte chunks;
the client supplies a notification budget no larger than the negotiated ATT
MTU minus three. Requests use fresh eight-digit lowercase hexadecimal IDs.
Each field is limited to 256 UTF-8 bytes and the encoded snapshot to 4096 bytes.
Four snapshots are allowed globally, each expiring after five minutes;
disconnection clears snapshots and invalidates pending reads and responses.
At most four handlers run concurrently, and excess requests can be dropped.
Clients need timeouts and a manual retry path with a fresh ID for a new read.
The compatible [app reader](https://github.com/librescoot/mobile-app/blob/567d3e36c4a95bec0efd6ad05fa45b0dd78d367a/docs/ble-hash-reads.md) requires `hash=1`, has no legacy fallback or automatic retries, and treats reported values as potentially cached, not fresh measurements.
Values and request payloads are not logged. The full framing and error contract
is documented in the [Bluetooth service protocol](https://github.com/librescoot/bluetooth-service/blob/5ffa7c64cc028f83cb899efcf5945964c7387cb7/README.md#read-only-hash-queries).

## File transfer

`files=1` in `cap:ext` identifies support for the separate bidirectional binary
[file service](../bluetooth/file-transfer.md). The service exposes read-only
saved log archives and a writable staging inbox, with SHA-256 verification,
bounded transfer windows and cancellation/resume. Uploads do not install or
activate artifacts. Active transfers hold the `ble-files` block inhibitor in
`power:inhibits`; file and firmware OTA transfers are mutually exclusive.

The protocol-v2 browser is rooted at `/data` and disabled by default. In
`v0.20.0`, the local `--enable-data-browser` flag grants bonded clients
administrative access. The current development version uses the local-only
`bluetooth.data-browser` setting and limits access to selected destinations.
Both advertise `data=1` when enabled and the nRF file tunnel is supported; see
the [file service policy](../bluetooth/file-transfer.md) for the differences.
Symlinks and special files are not transferable. Uploads do not themselves
install firmware or execute commands. Read-only version-1 Logs access stays
available independently of this opt-in.

## Logging

Extended BLE command and response logs record a recognized category, not the payload. Raw UART debug logging records frame ID and payload length rather than bytes; malformed CBOR is logged without the raw message. Other diagnostic logs and log archives can still contain sensitive data and should be handled accordingly.

## Command-Line Options

```
--serial string        Serial device path (default "/dev/ttymxc1")
--baud int            Serial baud rate (default 115200)
--redis-addr string   Redis server address (default "localhost:6379")
--log-level int       Log level (0=none, 1=error, 2=warning, 3=info, 4=debug) (default 3)
--version             Print version and exit
--firmware-dir string  Directory containing nRF firmware files (default "/usr/share/nrf-fw")
--auto-update          Automatically update nRF firmware on startup if newer version available (default true)
--ota-staging-dir string  Staging directory for BLE OTA bundle transfers (default "/data/ota")
--enable-data-browser    v0.20.0: enable administrative /data browser; deprecated and ignored in current development
```

## Redis Operations

### Hash: `ble`

**Fields written:**

- `mac-address` - Bluetooth MAC address (received from nRF52)
- `status` - BLE connection status string
- `pin-code` - Temporary pairing PIN code (when pairing is active)

**Published channel:** `ble` (when pin-code field changes)

### Hash: `cb-battery`

**Fields written:**

- `charge` - Charge level (0-100%)
- `current` - Current in μA
- `remaining-capacity` - Remaining capacity in μWh
- `full-capacity` - Full capacity in μWh
- `cell-voltage` - Cell voltage in μV
- `temperature` - Temperature in °C
- `cycle-count` - Battery cycle count
- `time-to-empty` - Time until battery is empty in seconds
- `time-to-full` - Time until battery is full in seconds
- `state-of-health` - Battery health percentage (0-100)
- `part-number` - Part identification string
- `serial-number` - Serial number
- `unique-id` - Unique identifier
- `present` - Battery presence ("true", "false")
- `charge-status` - Charging status ("not-charging", "charging")

**Published channel:** None (fields are written but not published by this service)

### Hash: `aux-battery`

**Fields written:**

- `voltage` - Voltage in mV
- `charge` - Charge level in 25% steps (0, 25, 50, 75, 100)
- `charge-status` - Charging status ("absorption-charge", "not-charging", "float-charge", "bulk-charge")
- `data-stream-enable` - Data streaming enable flag ("0", "1")

**Published channel:** None (fields are written but not published by this service)

### Hash: `power-manager`

**Fields written:**

- `nrf-reset-count` - Reset count from nRF52
- `nrf-reset-reason` - Nordic RESETREAS register value (integer)
- `wake-timer-armed` - "true"/"false". Non-zero nRF duration echo means armed; zero means disarmed.
- `wake-timer-ack-seconds` - Exact nRF duration echo. PM requires this positive value to match its timed request before permitting power-off.
- `power-state-sent` - "suspending". Written when the nRF ACKs the suspending power-management state (state ACK value 0). pm-service gates the actual suspend-to-RAM on this confirmation, because the ACK reply has to fully drain off the UART before the iMX6 suspends.

**Published channel:** `power-manager` (when nrf-reset-reason changes)

### Hash: `power-mux`

**Fields written:**

- `selected-input` - Selected power input source ("cb", "aux")

**Published channel:** `power-mux`

### Hash: `system`

**Fields written:**

- `nrf-fw-version` - nRF52 firmware version string (received from nRF52 during initialization)

- `mdb-version` - MDB firmware version string. Read and forwarded to the nRF52 when it changes, and re-written when the nRF52 echoes it back in a Scooter Info (0xA040) message.

### Hash: `engine-ecu`

**Fields written:**

- `odometer` - Odometer/mileage value in meters (received from nRF52)

### Hash: `navigation`

**Fields written:**

- `latitude` - Navigation destination latitude (from extended command `nav:dest`)
- `longitude` - Navigation destination longitude (from extended command `nav:dest`)
- `destination` - Legacy combined coordinates "lat,lon" (from extended command `nav:dest` or BLE event `navi:start`)
- `address` - Destination name/address (from extended command `nav:dest lat,lon,name`)

**Fields cleared:** `nav:clear` sets all navigation fields (latitude, longitude, destination, address, timestamp) to empty strings (does not HDEL).

**Published channel:** `navigation` (when fields change)

### Hash: `settings`

**Fields written:**

- `cellular.apn` - Cellular APN (from extended command `config:apn` or legacy BLE event `apn <value>`)
- `pm.hibernation-timer` - Hibernation timeout in seconds (from extended command `config:hibernate-timer`)
- `updates.mdb.channel` - MDB OTA update channel (from extended command `config:update-channel`)
- `updates.dbc.channel` - DBC OTA update channel (from extended command `config:update-channel`)
- `dashboard.saved-locations.<id>.latitude` - Saved location lat (from `nav:fav:add`)
- `dashboard.saved-locations.<id>.longitude` - Saved location lon (from `nav:fav:add`)
- `dashboard.saved-locations.<id>.label` - Saved location name (from `nav:fav:add`)

**Published channel:** `settings` (when fields change)

### Hash: `usb`

**Fields written:**

- `mode` - USB mode ("ums" or "normal", from extended command `usb:ums`/`usb:normal` or legacy BLE events)

**Published channel:** `usb` (when mode field changes)

### Hash: `scooter` (written)

**Fields written:**

- `temperature` - Ambient temperature in °C to one decimal place (the nRF sends tenths; bluetooth-service divides before writing)

**Published channel:** `scooter`

### Hash: `dashboard`

**Fields read (not written):**

- `maps-available` - Offline display maps installed (set by scootui-qt, queried via `status:maps-available`)
- `navigation-available` - Routing engine available (set by scootui-qt, queried via `status:navigation-available`)

### Hash: `ota:ble`

Transfer status of the BLE OTA receiver (see [BLE OTA Firmware Transfer](../bluetooth/ota-transfer.md) and the [field reference](../redis/README.md#ble-ota-transfer-status-otable-librescoot-only)):

**Fields written:**

- `state` - `idle`, `receiving`, or `installing`
- `bundle-id`, `component`, `received-bytes`, `total-bytes`, `rate-bps` - Active session details
- `updated-at` - Unix timestamp of the last update

### Hash: `power:inhibits`

**Fields written:**

- `ble-ota` - Block-type power inhibitor held during BLE OTA transfers and installs, so pm-service does not suspend mid-transfer. Removed when the OTA session ends (or after safety timeouts: 10 min transfer idle, 30 min without install feedback).

### Hashes read (not written)

The service reads but does not write to these hashes:

- `battery:0` - Reads battery state and charge
- `battery:1` - Reads battery state and charge
- `vehicle` - Reads vehicle state for nRF synchronization
- `power-manager` - Reads power state
- `ota` - Watched during a BLE-initiated install; `status:<component>`, `install-progress:<component>`, and `error-message:<component>` (written by update-service) are relayed to the phone as INSTALL_PROGRESS notifications

### Lists consumed (BRPOP)

The service consumes commands from:

- `scooter:bluetooth` - BLE management commands with indefinite blocking

**Commands recognized:**

- `advertising-start-with-whitelisting` - Start advertising with whitelist
- `advertising-restart-no-whitelisting` - Restart advertising without whitelist
- `advertising-stop` - Stop BLE advertising
- `delete-bond` - Forget the phone that is connected right now, leaving other bonds alone. Does nothing when nothing is connected: there is no way to name a bond other than the one in front of the scooter. Requires nRF firmware v2.8.0-ls or later; earlier firmware accepted the command and silently did nothing.
- `delete-all-bonds` - Forget every paired phone. Disconnects whatever is connected in order to do it.
- `remove` - Remove pairing PIN from display
- `ltc-enable` - Enable LTC4020 aux charger (safe mode)
- `ltc-disable` - Disable LTC4020 aux charger
- `ltc-force-enable` - Force-enable LTC4020 aux charger (bypasses safety check)
- `ltc-force-disable` - Force-disable LTC4020 aux charger
- `ltc-status` - Query LTC4020 charger status
- `firmware-update` - Flash the newest matching `-bl-`/`-app-` zip pair in the firmware directory immediately, without comparing it to the running version, so it can also reflash or downgrade. Ignored while another nRF update is running.
- `data-stream-sync` - Sync the nRF data stream (internal; not used by the phone app)

### Clearing paired phones

A scooter keeps a bond for every phone that has ever paired with it, and the
radio whitelist holds far fewer entries than flash holds bonds. Past the
whitelist size the extra phones still pair and still work while the scooter is
parked, but are not answered in states that advertise whitelist-only, so a
phone can appear to work at the scooter and be ignored everywhere else.
Firmware v2.8.0-ls onwards gives the slots to the peers that connected most
recently rather than the first ones created.

Ways to clear bonds, most convenient first:

| Route | Effect |
|---|---|
| `lsc bluetooth forget` | Forgets the phone connected right now |
| `lsc bluetooth forget-all` | Forgets every paired phone, after a confirmation |
| Dashboard: Settings > System > Clear Paired Phones | Forgets every paired phone. Parked only |
| Phone app: forget this scooter | Forgets the phone doing the forgetting, both halves at once, over `ble:forget` |
| `redis-cli lpush scooter:bluetooth delete-bond` / `delete-all-bonds` | The underlying commands |

Clearing every bond needs nRF firmware v2.7.2-ls or v2.9.0-ls and later. The
builds in between reset the chip when the last bond goes while the vehicle is
parked, which is the state both of the routes above run in: the per-peer handler
re-arms advertising and the all-peers whitelist reload then trips over it. No
released image carried those builds, so this only matters on a board flashed by
hand.

Every phone has to pair again afterwards, including the one that issued the
command. Pairing needs the dashboard to display the six digit passkey, which is
why the dashboard entry is offered only while parked: clearing bonds somewhere
the rider cannot immediately re-pair would strand them.

A phone's own "forget this device", at the operating-system level, clears only
the phone's half; the scooter keeps its bond until one of the routes above is
used. An app that sends `ble:forget` before dropping its own bond clears both.

### Lists produced (LPUSH)

The service writes requests to:

- `scooter:state` - State change requests ("lock", "unlock", "lock-hibernate")
- `scooter:power` - Power requests ("hibernate", "hibernate-manual", "reboot", "hibernate-for:<seconds>", "hibernate-cancel")
- `scooter:seatbox` - Seatbox commands ("open")
- `scooter:blinker` - Blinker commands ("left", "right", "both", "off")
- `scooter:keycard` - Physical-card commands (`list`, `count`, `add:<uid>`, `remove:<uid>`), phone management, master listing and alias commands
- `scooter:alarm` - Alarm commands ("enable", "disable", "arm", "disarm", "start:<seconds>", "stop")
- `scooter:update:mdb` - `update-from-file:<path>` after a verified BLE OTA transfer of an MDB bundle
- `scooter:update` - `start-dbc` (lock claim + heartbeats) / `complete-dbc` during the BLE OTA DBC handoff
- `scooter:update:dbc` - `update-from-file:<path>` after delivering a DBC bundle to the dashboard

These are triggered by BLE characteristic writes received from the nRF52 (BLE events or extended commands).

### Pub/Sub published

- `motion:interrupt` - Accelerometer wake-up events from the nRF, in motion-service's JSON event shape

## Hardware Interfaces

### UART Interface

- **Device:** Configurable via `--serial` option (default: `/dev/ttymxc1`)
- **Baud rate:** Configurable via `--baud` option (default: 115200)
- **Protocol:** Custom "USOCK" protocol with CBOR payloads
- **Connected to:** nRF52840 BLE chip

#### USOCK Protocol Details

The USOCK protocol is a frame-based protocol for reliable serial communication:

**Frame Structure:**

- Sync Byte 1: `0xF6`
- Sync Byte 2: `0xD9`
- Frame ID: 1 byte (lower byte of message type)
- Payload Length: 2 bytes (little-endian, max 1024 bytes)
- Header CRC: 2 bytes (CRC-16/ARC over sync+frameID+length)
- Payload: Variable length CBOR-encoded data
- Payload CRC: 2 bytes (CRC-16/ARC over payload)

**CBOR Message Format:**
Messages are CBOR-encoded maps with structure:
```
{messageType: {absoluteSubtype: value}}
```

Where:

- `messageType` is a 16-bit message category (e.g., 0xA000 for BLE version)
- `absoluteSubtype` is `messageType + relativeSubtype`
- `value` can be integer, string, or array

**CRC Calculation:**

- Algorithm: CRC-16/ARC (also known as CRC-16/IBM)
- Polynomial: 0x8005
- Initial value: 0x0000
- Reflected input/output

See [nRF UART Protocol](../nrf/UART.md) for message types and protocol details.

### BLE Interface (via nRF52840)

The service does not directly manage BLE - this is handled by the nRF52840 firmware. The bluetooth-service only communicates with the nRF52 via UART to:

- Receive BLE connection events and characteristic writes
- Send state updates to be exposed via BLE characteristics
- Control advertising and bonding

BLE services and characteristics are defined in the nRF52 firmware.

## Configuration

### Systemd Unit

- **Unit file:** `/usr/lib/systemd/system/librescoot-bluetooth.service`
- **Type:** simple
- **Requires:** `valkey.service` (`redis.service` before Librescoot 1.2)
- **After:** `valkey.service`
- **Started by:** systemd at boot
- **Restart policy:** Always

## Observable Behavior

### Startup Sequence

1. Parses command-line flags
2. Connects to Redis server
3. Opens UART connection to nRF52840 (USOCK protocol initialization)
4. Starts Redis command watcher goroutine (BRPOP on `scooter:bluetooth`)
5. Subscribes to Redis pub/sub channels for state updates
6. Sends nRF52 initialization sequence:
   - Disable data streaming
   - Request BLE firmware version
   - Request BLE MAC address
   - Enable data streaming
   - Sync data stream
   - Start advertising (no whitelist)
7. Sends initial state updates to nRF52:
   - Vehicle state (locked/unlocked)
   - Seatbox lock state
   - Handlebar lock state
   - Mileage (odometer)
   - Firmware version
   - Battery states (both slots: present, active, cycle count, charge)
   - Power management state
8. Enters main loop handling UART messages and Redis updates

### Runtime Behavior

- **UART message processing:** Continuous reception of USOCK frames with CBOR-encoded payloads from nRF52. OTA and file-transfer frames are handled inline by the reader; all other frames are handled one at a time in arrival order. When 256 frames are waiting, further frames are dropped until the queue drains, with one log warning per burst. Extended commands run in arrival order on a separate worker so that slow commands do not delay state or link frames; when 32 commands are waiting, further commands are dropped without a response.
- **Battery updates:** Writes CB battery and auxiliary battery data to Redis hashes
- **Vehicle state synchronization:** Monitors Redis pub/sub channels and forwards state changes to nRF52
- **BLE events:** Receives BLE characteristic writes from nRF52 as event strings and converts to Redis LPUSH commands
- **Command watching:** Blocks on `scooter:bluetooth` list waiting for BLE management commands
- **Bidirectional translation:** Redis → USOCK/CBOR for state updates; USOCK/CBOR → Redis for sensor data and events

### Message Flow

```
BLE App → nRF52840 → UART/USOCK/CBOR → bluetooth-service → Redis → other services
other services → Redis (pub/sub) → bluetooth-service → UART/USOCK/CBOR → nRF52840 → BLE App
```

**Inbound (from BLE to system):**

1. User interacts with BLE app
2. nRF52 receives BLE characteristic write
3. nRF52 sends USOCK frame with CBOR-encoded event string to bluetooth-service
4. bluetooth-service parses event and performs LPUSH to appropriate Redis list
5. Other services consume from Redis lists and perform actions

**Outbound (from system to BLE):**

1. Services update Redis hash fields
2. Redis publishes change notification on pub/sub channel
3. bluetooth-service receives pub/sub message
4. bluetooth-service reads updated value from Redis
5. bluetooth-service encodes as CBOR and sends USOCK frame to nRF52
6. nRF52 updates BLE characteristic value
7. BLE app receives notification of characteristic change

### UART Message Types Processed

The service handles various USOCK message types from the nRF52. See [nRF UART Protocol](../nrf/UART.md) for complete list.

**Key message types received:**

- `0x0000` - Generic events (BLE characteristic writes as event strings)
- `0x0020` - Vehicle state updates (acknowledgments)
- `0x0040` - Auxiliary battery data
- `0x0060` - CB battery detailed information (MAX1730X fuel gauge data)
- `0x0100` - Power mux status
- `0x0120` - LTC4020 aux charger control (bidirectional)
- `0x0200` - Accelerometer wake-up events (suspend/hibernation)
- `0x0400` - Extended commands (string commands from phone app)
- `0x0800` - Power management (hibernation requests from nRF)
- `0x00C0` - Data stream control acknowledgments
- `0x00E0` - Battery slot status (slot 1 and 2)
- `0xA000` - BLE firmware version
- `0xA020` - BLE reset information (reason and count)
- `0xA040` - Scooter info (mileage, firmware version, system time from nRF)
- `0xA080` - BLE parameters (MAC address, PIN code, connection status)
- `0xAA00` - BLE command acknowledgments

**Key message types sent:**

- `0x0020` - Vehicle state (locked/unlocked, seatbox, handlebar)
- `0x0400` - Extended response (response string to phone app, up to 512 bytes)
- `0x0800` - Power management state updates
- `0x00C0` - Data stream enable/disable/sync
- `0x00E0` - Battery status (presence, charge, cycle count for both slots)
- `0x0120` - LTC4020 aux charger control (bidirectional)
- `0xA000` - Request BLE firmware version
- `0xA040` - Scooter info (firmware version, mileage, navigation active, UMS status)
- `0xA080` - Request BLE MAC address, remove PIN
- `0xAA00` - BLE commands (advertising control, bond management)

### BLE Event Strings Processed

Event strings received from nRF52 (message type 0x0000) are parsed and converted to Redis operations:

**Vehicle control:**

- `"scooter:state lock"` → `LPUSH scooter:state lock`
- `"scooter:state unlock"` → `LPUSH scooter:state unlock`

**Seatbox:**

- `"scooter:seatbox open"` → `LPUSH scooter:seatbox open`

**Blinker control:**

- `"scooter:blinker left"` → `LPUSH scooter:blinker left`
- `"scooter:blinker right"` → `LPUSH scooter:blinker right`
- `"scooter:blinker both"` → `LPUSH scooter:blinker both`
- `"scooter:blinker off"` → `LPUSH scooter:blinker off`

**Navigation:**

- `"navi:start <coords>"` → `HSET navigation destination <coords>` + publish

**Settings:**

- `"apn <value>"` → `HSET settings cellular.apn <value>` + publish

**USB mode:**

- `"usb:ums"` → `HSET usb mode ums` + publish
- `"usb:normal"` → `HSET usb mode normal` + publish

### Extended Commands (message type 0x0400)

Extended commands arrive as string payloads via the EXTENDED_COMMAND BLE characteristic (0x0401). The bluetooth-service routes them by prefix:

**Navigation:**

- `nav:dest lat,lon[,name]` → sets `navigation` hash fields (latitude, longitude, destination, address)
- `nav:clear` → sets all `navigation` hash fields (latitude, longitude, destination, address, timestamp) to empty strings (does not HDEL)
- `nav:fav:add lat,lon,name` → adds to `settings:dashboard.saved-locations.<id>.*`
- `nav:fav:delete <id>` → removes saved location
- `nav:fav:navigate <id>` → sets navigation destination from saved location
- `nav:fav:list` → responds with count + one notification per saved location

**USB mode:**

- `usb:ums` → `HSET usb mode ums`
- `usb:normal` → `HSET usb mode normal`

**Keycard management:**

- `keycard:list`, `keycard:count`, `keycard:add:<uid>`, `keycard:remove:<uid>` → forwarded to `scooter:keycard` Redis list, including without a v2 backend.
- `keycard=2` commands: `keycard:phone:list`, `keycard:phone:remove:<fingerprint>`, `keycard:master:list`, `keycard:alias:list`, `keycard:alias:set:<kind>:<id>:<base64url-name>`, `keycard:alias:clear:<kind>:<id>` → forwarded to the same list. The bundled keycard-service handles forwarded requests. `<kind>` is `card` or `phone`; names are unpadded base64url-encoded UTF-8 (up to 32 decoded bytes) so the request stays within the 100-byte BLE extended-command limit.
- Results arrive asynchronously from `keycard[command-result]` as `keycard:<result>`, including `count:<n>` followed by exactly `n` entries for list commands. The backend also writes machine-readable `command-error` to Redis for local consumers. Serialize requests; these replies have no request IDs. `cap:ext` advertises `keycard=2` for physical-card, phone, master-list and name management.

**Time:**

- `time:set <unix_timestamp>` submits an explicit-user time sample to `/run/clock-coordinator/control.sock`. `time:ok` confirms acceptance, not chronyd selection or convergence. A new accepted user sample opens a bounded correction episode, including after the startup window or a historical unknown command outcome. An active step and duplicate samples do not trigger another correction. The service does not directly set the Linux clock.
- nRF RTC recovery uses the same coordinator, with boot/generation tokens, CLOCK_BOOTTIME receipt/deadline checks and eligibility gating. It remains available offline after hibernation. Established external time fences nRF recovery until a new detected lost-time episode.
- Selected NTP/GPS time is periodically written back to the nRF when residual plus uncertainty fits the source's error budget: one second for NTP, five seconds for GPS. NTP reference age may be up to 2048 seconds; GPS samples remain limited to 30 seconds. Local and nRF references do not seed themselves; suspend preparation fences seeding.
- After an accepted explicit-user sample, the service checks selected user quality during its 30-second lifetime. It seeds the nRF only when the actual system clock also matches the requested UTC advanced by elapsed BOOTTIME within five seconds. A superseded request cannot seed. User time remains a separate, non-external source and is usable for calendar scheduling.

**Configuration:**

- `config:apn <value>` → `HSET settings cellular.apn <value>`
- `config:hibernate-timer <seconds>` → `HSET settings pm.hibernation-timer <value>`
- `config:update-channel <stable|testing|nightly>` → sets `settings:updates.mdb.channel` and `settings:updates.dbc.channel`
- `config:auto-standby-seconds <seconds>` → `HSET settings scooter.auto-standby-seconds <value>` (auto-lock idle timeout when parked, 0=disabled, 0-3600; last 60s shown as a cancellable countdown on the dashboard)

**Alarm:**

- `alarm:enable` → `LPUSH scooter:alarm enable`
- `alarm:disable` → `LPUSH scooter:alarm disable`
- `alarm:arm` → `LPUSH scooter:alarm arm`
- `alarm:disarm` → `LPUSH scooter:alarm disarm`
- `alarm:start` → `LPUSH scooter:alarm start` (duration default from settings)
- `alarm:start:<N>` → `LPUSH scooter:alarm start:<N>`
- `alarm:stop` → `LPUSH scooter:alarm stop`

The command is LPUSHed to `scooter:alarm` for alarm-service; bluetooth-service itself acknowledges the queueing with `alarm:ok` via EXTENDED_RESPONSE (0x0402), so the response does not mean alarm-service has acted.

**Power management:**

- `pm:hibernate-for <duration>` -> arms a one-shot hibernation that wakes after the given duration. Duration uses Go `time.ParseDuration` syntax (e.g. "8h", "30m", "120s"); it is converted to whole seconds and forwarded as `LPUSH scooter:power hibernate-for:<seconds>`.
- `pm:hibernate-cancel` -> cancels a pending wake timer and returns the system to run, forwarded as `LPUSH scooter:power hibernate-cancel`.

Responses via EXTENDED_RESPONSE (0x0402):

- `pm:ok` on success
- `pm:error:invalid duration` if the duration cannot be parsed
- `pm:error:duration must be positive` if the parsed duration is <= 0 seconds
- `pm:error:redis` if forwarding to `scooter:power` fails
- `pm:error:unknown command` for any other `pm:` payload

**LTC4020 aux charger control:**

- `ltc:enable` — safe-enable LTC4020 charger (rejected if unsafe)
- `ltc:disable` — disable LTC4020 charger
- `ltc:force-enable` — force-enable LTC4020 charger (bypasses safety check)
- `ltc:force-disable` — force-disable LTC4020 charger
- `ltc:status` — query charger state; responds with `ltc:status:on` or `ltc:status:off`

Response codes: `ltc:ok` (success), `ltc:error:unsafe` (rejected as unsafe), `ltc:error:invalid` (invalid state).

**Bond management:**

- `ble:forget` - the connected phone asks the scooter to forget it, so that a
  "forget this scooter" in the app clears both halves of the bond instead of
  only the phone's. The nRF resolves the peer from the live connection, so no
  identity is sent and no phone can name anyone else's bond.

Only the caller's own bond is reachable over BLE. `delete-all-bonds` is
deliberately not exposed: one phone would unpair every other phone on the
scooter, with no way to see who it is throwing off. That one stays with `lsc`
and the dashboard.

This command ends the connection it arrives on. The delete runs from the nRF's
disconnect handler, since `pm_peer_delete` is undefined while the peer is
connected, so the reply is sent first and the command follows 300 ms later,
long enough for the notification to leave at the 75 ms connection interval.
Afterwards the firmware rebuilds the whitelist and re-arms advertising.

One case is worth knowing about: if that was the scooter's last bond and the
vehicle is in any state that advertises whitelist-only (everything except
parked), the rebuilt whitelist is empty and advertising stops altogether. The
scooter is then invisible until it reaches parked, which advertises openly. This
is the same rule a scooter with no bonds has always followed rather than
something the delete breaks, and re-pairing needs the dashboard awake to show
the passkey anyway, but a phone that forgets a scooter in stand-by will not see
it again until someone wakes it.

Nothing exposes the scooter's peer list, so `ble:forget:ok` cannot be checked
against anything: it says the command was accepted, not that the bond is gone.
The scooter dropping the link is the observable part, and a phone that pairs
again and is asked for the passkey is the confirmation. A caller that tears the
connection down itself instead of waiting has no way to tell the two apart, and
worse, races the delete: the firmware resolves the peer from the live
connection, so a disconnect landing first leaves the bond exactly where it was.

Response codes: `ble:forget:ok` (accepted, link about to drop),
`ble:error:unsupported` (nRF firmware predates v2.8.0-ls, where the single-bond
delete was a silent no-op, or its version cannot be read),
`ble:error:unknown command`.

Because the answer depends on the nRF rather than on bluetooth-service, `cap:ble`
tracks the attached firmware: it lists `forget` on v2.8.0-ls and later and
answers `cap:ble:count:0` otherwise. An app should probe it rather than assume.

**Status queries (read-only):**

- `status:maps-available` → reads `dashboard:maps-available` (set by scootui-qt)
- `status:navigation-available` → reads `dashboard:navigation-available` (set by scootui-qt)
- `status:hdelta:mdb` / `status:hdelta:dbc` → probes the respective running update-service for `.hdelta` and decoder availability, returning `status:hdelta:<component>:true` or `false`. A timeout or unavailable board returns `false`; the query does not wake the DBC.

Responses are sent back via EXTENDED_RESPONSE (0x0402) as string notifications to the phone app.

### BLE OTA Firmware Transfer

The service hosts the scooter side of the BLE OTA transfer (`pkg/ota`): a windowed, resumable receiver for firmware bundles pushed by the phone app through the nRF's transparent OTA tunnel (raw USOCK frames `0xB0` data / `0xB1` control in, `0xB2` status out — no CBOR).

- Bundles are staged under `/data/ota/<mdb|dbc>/` with JSON sidecars so interrupted transfers resume across disconnects and reboots.
- After SHA-256 verification, MDB bundles are queued with the local update-service (`scooter:update:mdb`); DBC bundles are delivered to the dashboard (HTTP PUT to librescoot-data-server, scp fallback) and queued on `scooter:update:dbc` under the vehicle-service DBC update lock.
- Install progress from the `ota` hash is relayed to the phone as notifications; a `ble-ota` power inhibitor blocks suspend during transfer and install.

See [BLE OTA Firmware Transfer](../bluetooth/ota-transfer.md) for the protocol and lifecycle.

### Accelerometer Wake-up Events

The service handles accelerometer wake-up messages from the nRF (message type 0x0200):

Both are republished on Redis `motion:interrupt` using motion-service's event JSON, `{"type": ..., "timestamp": ...}` with a millisecond timestamp, since that is the channel and contract alarm-service consumes.

- **Suspend wake-up (0x0201):** published as type `edge`. The nRF sends this immediately when movement is detected during iMX suspend. This is the only route by which a suspend wake reaches alarm-service, because motion-service runs straight through a suspend and so records no wake cause of its own.
- **Hibernation wake-up (0x0202):** published as type `wake-hibernation`. The nRF sends this after the VERSION handshake on the next boot, if the wake-up from hibernation was caused by movement.

The hibernation event is deliberately redundant: motion-service reads the same latched interrupt at startup and publishes its own `wake-hibernation`. Both routes report the one accelerometer, whose interrupt is wired to the iMX and to the nRF in parallel. alarm-service handles the duplicate without escalating, so the second event costs nothing but a log line.

### Power Management

The advanced `settings[alarm.armed-led-hibernate]` boolean defaults to `true`.
Indicator supply retention in L1 requires this setting, `alarm.armed-led=true`,
and `alarm[status]=armed`. The effective boolean is sent over USOCK parameter
`0x0806` only when link capability `0x08` is advertised. It is refreshed on
settings/alarm changes, subscription restart, link negotiation, and before power
transitions. Missing general LED settings or unavailable state disable retention;
a missing hibernation-specific setting uses its default. The nRF starts with
retention disabled after reset. L2 and hard-reboot power cuts remain unchanged.

The service handles hibernation requests from the nRF52:

**Automatic hibernation:**

- nRF sends hibernation request (type=automatic)
- Service forwards: `LPUSH scooter:power hibernate-auto`
- PM does not initiate vehicle locking for automatic requests.

**Manual hibernation:**

- nRF sends hibernation request (type=manual)
- Service forwards: `LPUSH scooter:power hibernate-manual`, regardless of vehicle state.
- PM admits `parked` or `stand-by` and owns the graceful vehicle preparation sequence, as it does for timed requests.

**Soft reboot:**

- nRF receives "reboot" from the BLE power control characteristic
- Service forwards: `LPUSH scooter:power reboot`
- pm-service triggers a Linux-only reboot (same path as post-OTA reboots)

**Hard reboot:**

- nRF receives "hard-reboot" from the BLE power control characteristic
- nRF notifies iMX that a power cycle is imminent, then controls the power rails directly
- iMX reboots automatically when power is restored

When power-manager enters hibernation state, the service:

1. Disables data streaming to nRF52
2. Sends hibernation level request (L1 or L2)
3. Sends power management state update to nRF52

## Log Output

The service logs to journald. Common log patterns include:

- UART frame parsing errors
- CBOR decoding errors
- Redis connection status
- BLE command processing

Use `journalctl -u librescoot-bluetooth` to view logs.

## Dependencies

- **nRF52840 firmware** - Must be running compatible firmware with USOCK/CBOR protocol support
- **Redis server** - Must be accessible at configured address (default: localhost:6379)
- **UART device** - nRF52840 must be accessible via serial device (default: /dev/ttymxc1)
- **Go runtime** - Compiled as static binary, no runtime dependencies

## CB Battery Monitoring

The service receives detailed battery information from the nRF52 (which reads from MAX1730X fuel gauge) and processes alerts and faults:

### CB Battery Alert Conditions (Status Register)

Written to `cb-battery:alert` hash field `alert`:

- Minimum Current Alert Threshold Exceeded
- Maximum Current Alert Threshold Exceeded
- Minimum Voltage Alert Threshold Exceeded
- Maximum Voltage Alert Threshold Exceeded
- Minimum Temperature Alert Threshold Exceeded
- Maximum Temperature Alert Threshold Exceeded
- Minimum SOC Alert Threshold Exceeded
- Maximum SOC Alert Threshold Exceeded

### CB Battery Fault Conditions

Written to `cb-battery:fault` hash field `fault`:

**From Protection Status Register:**

- Discharging fault (ODCP, UVP, TOOHOTD, DIEHOT)
- Charging fault (TOOCOLDC, OVP, OCCP, QOVFLW, TOOHOTC, FULL, DIEHOT)

**From Battery Status Register:**

- ChargeFET Failure-Short Detected
- DischargeFET Failure-Short Detected
- FET Failure open

Alerts and faults are cleared automatically when the condition is resolved (all relevant bits clear).

## Redis Pub/Sub Subscriptions

The service subscribes to these Redis channels to monitor for state changes:

- `vehicle` - Monitors for vehicle state, seatbox lock, and handlebar lock changes
- `battery:0` - Monitors for battery slot 1 state, presence, charge, and cycle count changes
- `battery:1` - Monitors for battery slot 2 state, presence, charge, and cycle count changes
- `power-manager` - Monitors for power management state changes
- `engine-ecu` - Monitors for odometer/mileage changes
- `system` - Monitors for MDB firmware version changes
- `ble` - Monitors for pin-code removal notifications
- `navigation` - Monitors for destination changes → sends navigation active status (0/1) to nRF
- `usb` - Monitors for USB mode changes → sends UMS status (0/1) to nRF
- `keycard` - Monitors for `command-result` field → relays response to phone via extended response

When a subscribed field changes, the service:

1. Receives the field name via pub/sub
2. Reads the updated value from the Redis hash
3. Encodes and sends the update to nRF52 via USOCK

## Related Documentation

- [Bluetooth Protocol](../bluetooth/README.md)
- [BLE OTA Firmware Transfer](../bluetooth/ota-transfer.md)
- [nRF UART Protocol](../nrf/UART.md)
- [nRF Power Management](../nrf/power-management.md)
- [Redis Operations](../redis/README.md)
