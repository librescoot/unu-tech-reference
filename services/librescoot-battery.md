# librescoot-battery (battery-service)

## Description

The battery service monitors the two main battery slots (battery:0 and battery:1) via NFC readers. Each battery has an NFC tag that provides battery management data including state, charge level, cycle count, and fault codes. The service communicates with batteries through NFC when they are inserted and active.

## Command-Line Options

```
Usage of battery-service:
  -battery1-active
        Enable battery 1 as active in addition to battery 0 (default: inactive)
  -keep-active-on-seatbox-open
        Keep a running battery active across seatbox open, but let seatbox events flow normally so asleep batteries go through the wake-up cycle and newly inserted batteries are detected without delay
  -debug
        Enable debug logging for detailed NCI/DATA messages
  -device0 string
        Battery 0 NFC device (default "/dev/pn5xx_i2c0")
  -device1 string
        Battery 1 NFC device (default "/dev/pn5xx_i2c1")
  -disable-battery1
        Disable battery 1 reader entirely
  -heartbeat-timeout uint
        Heartbeat timeout for standby mode in seconds (default 40)
  -log int
        Service log level (0=NONE, 1=ERROR, 2=WARN, 3=INFO, 4=DEBUG) (default 3)
  -log0 int
        Battery 0 log level (0=NONE, 1=ERROR, 2=WARN, 3=INFO, 4=DEBUG) (default 3)
  -log1 int
        Battery 1 log level (0=NONE, 1=ERROR, 2=WARN, 3=INFO, 4=DEBUG) (default 3)
  -off-update-time uint
        Update time when disabled in seconds (30 minutes) (default 1800)
  -redis-port uint
        Redis server port (default 6379)
  -redis-server string
        Redis server address (default "127.0.0.1")
  -version
        Show version information
```

## Redis Operations

### Hash: `battery:0` and `battery:1`

**Fields written:**

- `state` - Battery state ("unknown", "asleep", "idle", "active")
- `present` - Battery presence ("true" or "false")
- `charge` - State of charge percentage (0-100)
- `cycle-count` - Battery cycle count
- `temperature:0` - Battery temperature sensor 0 (°C)
- `temperature:1` - Battery temperature sensor 1 (°C)
- `temperature:2` - Battery temperature sensor 2 (°C)
- `temperature:3` - Battery temperature sensor 3 (°C)
- `temperature-state` - Temperature status ("unknown", "cold", "hot", "ideal")
- `current` - Battery current (mA)
- `voltage` - Battery voltage (mV)
- `state-of-health` - Battery health percentage (0-100)
- `serial-number` - Battery serial number
- `manufacturing-date` - Manufacturing date
- `fw-version` - Firmware version
- `sample:timestamp` - Unix milliseconds at the start of the STATUS0 NFC acquisition; `0` without an acquisition
- `sample:valid` - Complete, non-artifact acquisition from a present pack after tag confirmation (`true`/`false`)

Acquisition metadata is included in the same atomic hash update as the pack
values. State-only publications retain its timestamp. This is the NFC read time,
not the BMS's internal measurement time; consumers must check age and identity.
The metadata does not change activation or polling.

**Published channels and messages:**

- `battery:0`, `battery:1` - the name of any field in the corresponding hash whose value changed, published once per changed field on every status update (`present`, `state`, `charge`, `voltage`, `current`, `temperature:0`-`temperature:3`, `temperature-state`, `cycle-count`, `state-of-health`, `serial-number`, `manufacturing-date`, `fw-version`)
  - `fault` - Fault status changed

### Hash: `settings`

**Fields read:**

- `scooter.battery-keep-active-on-seatbox-open` - Bool (`true`/`false`); runtime equivalent of the `-keep-active-on-seatbox-open` CLI flag. Keeps a running battery active across a seatbox open, automatic NFC heartbeat recovery, and close/open sensor changes while still letting seatbox events flow. Hot-reloaded via `settings` pub/sub; the reader loop reapplies the effective manual/AUX-low policy before restarting readers whose enabled state changes. An unchanged enabled state does not restart the command cycle. Inactive-role readers do not use keep-active, and empty-pack and activation-admission checks still apply.
- `experimental.battery.dual-pack-admission` - Bool, default `false`. Enables coordinated pack selection, paired sampling and activation checks. Read at startup; changes require a battery-service restart. Does not enable reader 1.
- `experimental.battery.dual-pack-admission-while-stopped` - Obsolete and ignored. Neither value permits adding another supply in `ready-to-drive` or bypasses stationary qualification.
- `scooter.dual-battery` - Bool (`true`/`false`); `true` makes reader 1 eligible for activation, subject to the shared admission checks. `false` sets the inactive role: the reader still monitors the pack but does not authorize ON. Read on startup and hot-reloaded via `settings` pub/sub; only takes effect when a slot 1 reader exists.
- `scooter.max-voltage-delta` - Max voltage difference between batteries in mV before battery 1 activation is refused (default: 1000; 0 to disable). Updated live via `settings` pub/sub.
- `scooter.battery-aux-low-keep-active-enter-mv` - Aux battery voltage in mV below which the keep-active-on-seatbox-open override engages automatically (default: 11500). Hot-reloaded via `settings` pub/sub.
- `scooter.battery-aux-low-keep-active-exit-mv` - Aux battery voltage in mV at or above which the aux-low keep-active override disengages (default: 12000). Must be greater than the enter threshold. Hot-reloaded via `settings` pub/sub.

### Hash: `aux-battery`

**Fields read:**

- `voltage` - Auxiliary (12 V) battery voltage in mV; consumed to drive the aux-low keep-active override.

**Subscribed channels:**

- `aux-battery` - Aux battery field change notifications
  - `voltage` - Recomputes the keep-active-on-seatbox-open override using Schmitt-trigger hysteresis (engages when below the enter threshold, disengages when at or above the exit threshold). On a transition, active readers reapply the effective manual/AUX-low policy on their reader loops. Only a changed enabled state requests a restart, so an engaged manual setting keeps its command cycle when the AUX-low override changes.

### Hash: `vehicle`

**Fields read:**

- `state` - Vehicle state (monitored to adjust battery behavior)
- `seatbox:lock` - Seatbox lock state ("closed" or "open")

**Subscribed channels:**

- `vehicle` - Vehicle state change notifications
  - `state` - Vehicle state changed
  - `seatbox:lock` - Seatbox lock state changed

### Sets: `battery:0:fault` and `battery:1:fault`

**Fault codes stored as set members:**

- Hardware faults (1-16): Temperature, voltage, current protection faults
- Software faults (32+): Communication errors, NFC reader errors
- **36 (B36): Battery switched off unexpectedly.** A complete, artifact-free NFC
  acquisition observes the same pack changing from `active` to `idle` or `asleep`
  while its active-role reader still requests ON. The BMS fault code may be zero.
  Successful OFF writes and tag changes reset transition tracking; disabled or
  inactive-role readers and empty-pack shutdowns do not trigger B36. Recovery to
  a valid `active` reading or confirmed departure clears the active fault. B36
  records the observation without identifying a protection cause, marking the
  pack absent, or changing activation policy.

### Stream: `events:faults`

**Fault events written:**

- `group` - Source (e.g., "battery:0")
- `code` - Fault code (positive for set, negative for cleared)
- `description` - Human-readable fault description

B36 activation events additionally include `state`, `voltage-mv`, `current-ma`,
`charge`, `bms-fault-code`, `serial-number` and `vehicle-state`. The current is the
signed reported value, not an inferred or corrected current. Repeated inactive
readings do not append duplicate B36 events. Clearing the active set member does
not remove history from the bounded stream.

## Hardware Interfaces

### NFC Readers

- **Device 0:** `/dev/pn5xx_i2c0` (default, configurable via `--device0`)
- **Device 1:** `/dev/pn5xx_i2c1` (default, configurable via `--device1`)
- **Chip:** PN7150 NFC controller (I2C interface)

Each battery slot has a dedicated NFC reader to communicate with the battery's NFC tag.

### Battery Communication Protocol

The service uses NFC Type 4 Tag operations to communicate with battery NFC tags:

**Read Operations:**

- `0x0300` - STATUS0: Voltage, current, firmware version, remaining/full capacity, fault code, temperatures 0-1, state of health, low SOC flag
- `0x0310` - STATUS1: Battery state (4 bytes), serial number (12 bytes)
- `0x0320` - STATUS2: Serial number continuation (4 bytes), manufacturing date (8 bytes), cycle count (2 bytes), temperatures 2-3

**Write Operations:**

- `0x0330` - COMMAND: 4-byte command code to control battery state

**Battery Commands:**

- `BMSCmdOn` (0x50505050) - Enable high-current path
- `BMSCmdOff` (0xCAFEF00D) - Disable high-current path
- `BMSCmdInsertedInScooter` (0x44414E41) - Battery inserted notification
- `BMSCmdSeatboxOpened` (0x48525259) - Seatbox opened notification
- `BMSCmdSeatboxClosed` (0x4D4B4D4B) - Seatbox closed notification
- `BMSCmdHeartbeatScooter` (0x534E4A41) - Keep-alive heartbeat

**Battery States:**

- `BMSStateUnknown` (0x00000000) - Cannot determine state
- `BMSStateAsleep` (0xA4983474) - Lowest power mode
- `BMSStateIdle` (0xB9164828) - Systems on, high-current path disabled
- `BMSStateActive` (0xC6583518) - High-current path enabled

## Configuration

### Systemd Unit

- **Unit file:** `/usr/lib/systemd/system/librescoot-battery.service`
- **Started by:** systemd at boot
- **Restart policy:** Always

### Ride-start demand and wake-up

A newly selected tag must report one changed payload before stored data is
trusted. An unconfirmed inactive tag continues through the insertion wake-up
sequence, but cannot bypass ON admission. After confirmation, unchanged values
remain valid when complete NFC acquisition succeeds. While a tag is unconfirmed,
the reader requests an early heartbeat cycle every 3 seconds for up to 9 seconds.
The request waits until a running cycle reaches `StateWaitUpdate`, so it keeps the
400 ms command spacing and the status read between ON and the next
SEATBOX_CLOSED.

`vehicle[drive-start-status]=waiting-battery` requests a status sampling round
immediately. Requests coalesce with an existing round and remain pending through
BMS command settling. Newly confirmed tag data and completed paired readings
prompt admission rechecks. Foreground demand ends when the status changes or
a 30-second budget expires; ordinary periodic sampling continues. Sampling
never relaxes the voltage, freshness, supply and motion admission protections.

### Experimental dual-pack admission

Every ON command uses the shared guard. The first qualified supply may start in
`ready-to-drive`, in either slot, provided the peer is not a possible live supply.
Uncertain/pending peer ON or OFF still counts as possible power. Adding another
supply requires either a known non-drive state such as `parked` or `stand-by`
for five seconds, or a series of stopped ECU samples spanning five seconds in
`ready-to-drive`. A missing or unreadable `vehicle[state]` is unknown, not
`stand-by`: it blocks a second supply but lets a sole supply start, so the AUX
battery keeps charging. The five seconds start at the first non-drive report.
Unrecognized states block new activation. Running admitted supplies
retain their heartbeats across state changes. A second pack also needs compatible
fresh readings; a fresh movement or throttle report blocks its admission.
`experimental.battery.dual-pack-admission=true` enables voltage-priority selection,
confirmed-OFF handovers and conservative qualification in known non-drive states.
The flag is fixed at startup and cannot disable the common safety guards.
Active packs keep their heartbeats; a deferred ON never becomes OFF.
Missing or stale data from power-tracked slots blocks new admission, not
established supply heartbeats. A slot whose tag reads all zero and which has
neither reported ACTIVE nor been admitted ON since its tag arrived is not a
possible live supply: the other pack is judged as a first supply under the usual
vehicle-state, freshness and fault checks. An empty slot that reported ACTIVE or
received ON in that tag session still blocks. Once its tag carries data again,
the normal dual-pack rules apply. No paired round runs while an empty slot
counts as possible power, or once the other pack runs next to it. A resting
known-bad pack next to a supply (see Polling Intervals) never asks for a paired round, neither
after an invalidated reading such as a frame with the sensor 0/1 temperature
artifact nor for requalification after a seatbox or tag event; drive-start
demand still prompts reads, and the ON gate is unchanged. An inactive-role reader that has never been
eligible or reported ACTIVE only monitors a storage pack; its missing or zero
status data does not block the eligible pack. Once eligible or observed reporting
ACTIVE, even in an unconfirmed frame, a slot remains power-tracked for the service
lifetime across role and identity changes. Storage-pack communication faults remain
visible, and the storage pack cannot receive ON permission. Possible live supplies
and pending ON/OFF commands remain protected.
OFF attempts need later inactive readings before another ON.

Paired sampling is considered every 3 seconds when an admission decision needs
it. One round ID ties both reads together. The union of
both STATUS0 acquisition intervals must be at most 1 second, each full frame
must finish within 2 seconds of its start, and the round deadline is 10 seconds.
This aligns NFC reads, not the BMS's internal measurement times.

`experimental.battery.dual-pack-admission-while-stopped` is obsolete and ignored.
The state restriction is rechecked at every ON write, including retries. In
`ready-to-drive`, a second-supply ON retry requires stationary qualification;
the reservation stays held. A sole supply may retry within the existing
confirmation limits. Once the admitted supply is positively confirmed active,
its heartbeats continue. Conservative second-pack qualification still requires
three stable paired samples over at least 6 seconds, with low load and compatible
voltages. Movement/throttle transitions discard old measurement pairs and histories.

Battery-service reads `engine-ecu[rpm,raw-speed,throttle,updated-at]` when
needed; it opens no CAN socket. A motion sample is usable only while engine
power is on and the ECU receive timestamp is at most two seconds old. Missing,
stale or malformed evidence cannot qualify `ready-to-drive` standstill and
does not stop an established supply. Known non-drive states remain stationary
without an ECU reading.

The shared ON guard remains active with the experimental flag off. It uses
fresh complete NFC acquisitions, not cached Redis voltages; a mismatched second
pack stays off without displacing a confirmed running supply.

A changed tag UID or nonempty serial number invalidates measurement confirmation
and the previous pack's ON permission. An ACTIVE report from a replacement does
not bypass fresh qualification or authorize OFF of the established supply.
Unresolved power reservations survive identity changes. Serial identity is retained
separately from measurement freshness.

Seatbox opening and closing invalidate measurement evidence and paired rounds
before reader events are queued, without revoking an established identity's
heartbeat permission. Reader policy still issues OFF for an open seatbox unless
keep-active (manual/AUX-low) or the drive latch applies. Pending OFF reservations
remain intact; replacements and previously inactive packs cannot inherit ON
permission. Duplicate seatbox reports do not invalidate new measurements.
Identity-bound tag-refresh confirmation survives seatbox changes, so new complete
acquisitions remain usable even with unchanged values.

Tag absence or same-identity rediscovery in a known non-drive state requires
requalification. Power/OFF reservations survive. Known running identities retain
heartbeats across RF loss outside those states; a later state change alone does
not revoke that permission. Changed identities never inherit it. Qualification windows survive changes between known non-drive states. A change
between drive and non-drive states invalidates the previous window. Observed
movement or throttle transitions discard old measurement pairs and histories.

See [battery-service README](https://github.com/librescoot/battery-service#dual-battery-activation)
for the timing and voltage limits. The experimental path needs bench testing
before vehicle use.

## Observable Behavior

### Startup Sequence

1. Opens NFC device interfaces for both battery slots
2. Connects to Redis
3. Initializes NFC readers (PN7150 chips)
4. Starts periodic battery polling
5. Publishes initial battery state

### Runtime Behavior

#### When Battery Inserted

1. NFC tag detected
2. Battery woken from sleep (if asleep)
3. Battery parameters read via NFC
4. State published to Redis `battery:N` hash
5. Publishes to `battery:N` channel

#### Polling Intervals

- **Active-role reader:** 40 seconds between status updates (configurable via `--heartbeat-timeout`)
- **Inactive-role reader:** 30 minutes between status updates (configurable via `--off-update-time`)
- **Resting known-bad pack (active role):** the inactive-role interval. A pack rests only while the other pack supplies (reported ACTIVE or holding an ON reservation); a sole known-bad pack keeps the active interval and its admission rounds, so it is admitted as soon as its fault clears. A pack rests when it cannot be supplying power (last frame not `active`, no ON or OFF outstanding; for an empty tag also no `active` report or ON since the tag arrived) and is known bad: a latched undervoltage fault (10 or 11), a last complete frame admission refuses as empty or faulted (any BMS fault bit, or low-SOC flag with zero charge), or a tag that has read empty (status blocks all zero or 0 mV) for 5 minutes since it last carried data; within those 5 minutes an empty tag keeps the active interval, since command cycles are what wake a discharged BMS into writing its tag. Its slow cycles still send `SEATBOX_CLOSED`; admission defers ON, so the BMS can sleep. With or without a supplying peer, a known-bad pack reading idle or asleep with no power command outstanding is not expected to be `active`, so the cycle skips the state-correction retry (INSERTED_IN_SCOOTER), also before a frame change has confirmed its tag. The interval is chosen at cycle start and re-timed from that start when the cycle's status read changes the classification, so the first known-bad read moves the next heartbeat out and a recovery read (latch release, fault cleared, data on an empty tag) restores the active interval. When the supply stops, the next admission round restarts the pack's heartbeat at the active interval. Seatbox events and tag changes still start a cycle immediately.
- **Tag discovery (seatbox open):** 100ms polling interval for fast detection
- **Tag discovery (seatbox closed):** 2500ms polling interval for power efficiency

#### Battery States

- **unknown:** Cannot determine battery state
- **asleep:** Battery in lowest power mode
- **idle:** Battery systems on, high-current path disabled
- **active:** High-current path enabled, ready for driving/charging

State transitions are triggered by:

- Vehicle state changes (monitored via `vehicle` hash and channel)
- Seatbox lock state changes (monitored via `vehicle` hash and channel)
- Battery role (active/inactive) and enabled state
- Battery internal conditions (SOC, faults)
- NFC communication status

### Battery Control

Battery behavior is controlled by:

1. **Battery Role:**
   - `active` - Can provide power (battery 0 is always active)
   - `inactive` - Cannot provide power (battery 1 by default, use `--battery1-active` to make active)

   **Voltage delta protection:** Battery 1 activation is refused if the voltage difference between both batteries exceeds `scooter.max-voltage-delta` (default: 1000 mV). Checked on startup, on setting change, and on battery swap; clears when a compatible battery is inserted.

2. **Enabled State (for active batteries):**
   - Automatically controlled based on seatbox lock state
   - When seatbox closed: battery enabled
   - When seatbox open: battery disabled (unless `-keep-active-on-seatbox-open` is set, or it auto-engages when the aux battery is low)

3. **Battery State Machine:**
   - Service sends appropriate commands (on/off) based on enabled state
   - Monitors battery compliance with commands
   - Raises `BMSFaultBMSNotFollowingCmd` if battery doesn't respond correctly

### State Machine

Each battery reader implements a hierarchical state machine:

**Top-level states:**

- `StateInit` - Waiting for initial vehicle/seatbox state from Redis; after 5 seconds the reader starts without the missing values (vehicle state unknown, seatbox closed)
- `StateNFCReaderOff` - NFC reader deinitialized (during recovery)
- `StateNFCReaderOn` - NFC reader initialized and operational

**Discovery states (under NFCReaderOn):**

- `StateDiscoverTag` - Parent state for tag discovery
  - `StateWaitArrival` - Actively polling for tag arrival
  - `StateTagAbsent` - No tag detected, periodic checking

**Tag present states (under NFCReaderOn):**

- `StateTagPresent` - Parent state when battery inserted
  - `StateCheckPresence` - Verifying battery responds to commands
  - `StateWaitLastCmd` - Waiting for minimum time between commands (400ms)
  - Seatbox open path:
    - `StateSendOff` - Sending OFF command
    - `StateSendOpened` - Sending SEATBOX_OPENED command
    - `StateSendInsertedOpen` - Sending INSERTED_IN_SCOOTER command
  - Seatbox closed path (heartbeat):
    - `StateHeartbeat` - Setting up heartbeat timer
    - `StateHeartbeatActions` - Performing heartbeat sequence
    - `StateSendClosed` - Sending SEATBOX_CLOSED command
    - `StateSendOnOff` - Sending ON or OFF command based on enabled state
    - `StateCondStateOK` - Checking if battery state matches expected
    - `StateWaitUpdate` - Waiting for next heartbeat interval
    - `StateSendInsertedClosed` - Sending INSERTED_IN_SCOOTER for recovery

**State machine features:**

- Event-driven transitions (tag events, timeouts, vehicle state changes)
- Hierarchical states with parent-child relationships
- Automatic recovery from communication failures
- Suspend inhibitor management during critical operations
- Discovery polling rate adapts to seatbox state

### Error Recovery

The service implements multiple recovery mechanisms:

1. **NFC Read Verification:**
   - Double-read all battery data
   - Compare reads to detect corruption
   - Retry up to 4 times on mismatch

2. **Arbiter Busy Recovery:**
   - Detect NFC arbiter busy condition
   - Call SelectTag(0) to reset arbiter
   - Retry operation

3. **Communication Failure Recovery:**
   - Notification and credit-response timeouts trigger reader recovery, not pack removal
   - Hardware errors end the current read retry loop immediately
   - Track consecutive communication failures
   - Transition to `StateNFCReaderOff` on a hardware error or response timeout
   - Deinitialize NFC reader
   - Wait 2 seconds
   - Full reinitialization with power cycle
   - Resume normal operation
   - A ten-second watchdog also restarts an absent reader when polling has produced no explicit error
   - Quiet notification waits and RF deactivation retain the cached battery snapshot while discovery continues
   - At watchdog expiry, clear cached presence, identity and measurements only after a quiet search with no errors or ambiguous observations and a final quiet receive check
   - Ten seconds is the host search budget, not a hardware guarantee of physical removal
   - Discovery cleanup sends no battery OFF command and preserves possible supply reservations; RF absence does not establish electrical OFF
   - Critical-fault handling and normal suspend rules remain unchanged
   - `StateTagAbsent` ignores restart and departure events, so they neither start a second poller nor push the watchdog back; `StateCheckPresence` ignores restarts and does not repeat its INSERTED_IN_SCOOTER command; `StateTagPresent` ignores late tag-arrival events

4. **Zero Data Recovery:**
   - Detect when battery returns empty or all-zero data, or a frame with 0 mV pack voltage (left by a BMS that has not written the tag yet)
   - Increment the zero-data counter; a good read resets it to 0
   - An empty read is no data for that read, not a fault: no fault is raised or cleared, and a latched undervoltage fault stays
   - The last frame read from the current tag stays published; with none yet, the slot is published not present with state `unknown` and zero measurements, while the reader keeps polling the pack
   - With no BMS state to compare, the heartbeat cycle skips the state-correction retry (INSERTED_IN_SCOOTER) and reads the pack again at the next heartbeat; while the other pack supplies, a pack that has not been powered in this tag session and has read empty for 5 minutes rests at the inactive-role interval

5. **Heartbeat Timeout Recovery:**
   - Monitor battery state compliance
   - If state incorrect after timeout, force tag rediscovery
   - Prevents endless stuck states
   - A timer fire already queued when the heartbeat timer was stopped or restarted is ignored

6. **Cold Boot Recovery:**
   - Detect PN7150 cold boot semantic errors (status 0x06)
   - Automatically reinitialize reader
   - Resume discovery

### Fault Detection and Reporting

The service monitors for battery faults using a debounced fault management system:

**Hardware Faults (from BMS):**

1. `ChgTempOverHighProt` - High temperature during charging
2. `ChgTempOverLowProt` - Low temperature during charging
3. `DsgTempOverHighProt` - High temperature during discharge
4. `DsgTempOverLowProt` - Low temperature during discharge
5. `SignalWireBrokeProt` - Signal wire disconnected
6. `SecondLvlOverTemp` - Critical temperature level
7. `PackVoltHighProt` - Battery pack overvoltage
8. `MosTempOverHighProt` - Power transistor overheating
9. `CellVoltHighProt` - Cell overvoltage
10. `PackVoltLowProt` - Battery pack undervoltage
11. `CellVoltLowProt` - Cell undervoltage
12. `CrgOverCurrentProt` - Charging overcurrent
13. `DsgOverCurrentProt` - Discharge overcurrent
14. `ShortCircuitProt` - Short circuit detected

Hardware faults follow the BMS `fault-code` bits. A BMS in `asleep` state reports
no fault bits, so asleep frames neither raise nor clear hardware faults; bit
changes are judged against the last frame read while awake. `PackVoltLowProt`
(10) and `CellVoltLowProt` (11) latch: once raised, they clear only when an awake
frame lacks the bit and the pack voltage is at least 250 mV above its value when
the fault was raised. Pack departure or a different serial number resets the
latch.

**Software Faults (detected by service):**

- `BMSNotFollowingCmd` (32) - Battery not responding to commands (5s set debounce, 10s reset debounce)
- `BMSCommsError` (34) - Battery communication failed (critical, 5s set debounce, 10s reset debounce)
- `NFCReaderError` (35) - NFC reader malfunction (critical, 30s set debounce)

**Fault Reporting:**

- Faults stored in Redis sets: `battery:N:fault`
- Fault events logged to Redis stream: `events:faults`
- Fault changes published to `battery:N` channel with message "fault"
- Critical faults cause battery to report as not present

## Log Output

The service logs to journald with leveled logging:

**Log Levels:**

- 0 = NONE - No logs
- 1 = ERROR - Only error messages
- 2 = WARN - Warning messages and errors
- 3 = INFO - Informational messages (default)
- 4 = DEBUG - Detailed debug messages

**Configuration:**

- `--log` - Service-wide log level (default: 3)
- `--log0` - Battery 0 reader log level (default: 3, independent of `--log`)
- `--log1` - Battery 1 reader log level (default: 3, independent of `--log`)
- `--debug` - Enable detailed NCI/DATA messages from NFC HAL

**Common log messages:**

- NFC communication errors and recovery
- Battery state transitions
- Fault activation and clearing
- Tag arrival/departure events
- State machine transitions (debug level)
- NCI protocol messages (debug mode only)

**Viewing logs:**
```bash
journalctl -u librescoot-battery -f           # Follow logs
journalctl -u librescoot-battery --since today # Today's logs
```

## Dependencies

- **Go runtime** - CGO_ENABLED=0 for static binary compilation
- **PN7150 NFC readers** - Must be accessible via I2C at `/dev/pn5xx_i2c0` and `/dev/pn5xx_i2c1`
- **Redis server** - Must be running at specified host:port (default: 127.0.0.1:6379)
- **Battery NFC tags** - Batteries must have functional NFC Type 4 tags
- **pm-service** - Holds a block inhibitor via pm-service's `/tmp/suspend_inhibitor` socket during NFC transactions, so the MDB does not suspend/hibernate mid-write. A heartbeat cycle holds one connection from `StateHeartbeatActions` to `StateWaitUpdate`; a write outside a cycle holds its own. After a failed acquisition the next attempt follows 30 seconds later, and writes in between proceed unprotected.
- **Linux kernel** - I2C support and device nodes

**Go Dependencies:**

- `github.com/redis/go-redis/v9` - Redis client
- `github.com/librescoot/pn7150` - PN7150 NFC controller driver (I2C)
- `github.com/librescoot/librefsm` - state machine library backing the reader FSM

## Librescoot Implementation

The Librescoot **battery-service** is a complete Go reimplementation with architectural improvements:

### Key Features

- **Per-battery log levels:** Separate `--log0` and `--log1` flags for independent log control
- **Service-wide log level:** Global `--log` flag with per-battery override capability
- **Build-time information:** Version string from `git describe` embedded in the binary (`--version`)
- **Enhanced NFC error handling:** Robust recovery from I2C errors and NFC reader failures
- **Temperature state management:** Four-state temperature monitoring (unknown/cold/hot/ideal)
- **Debounced fault management:** Prevents fault flapping with configurable debounce times
- **Suspend inhibitor integration:** Blocks system suspend during critical NFC transactions
- **Dual battery support:** Independent control of two battery slots with configurable roles
- **Seatbox safety:** Automatic battery disable when seatbox opens (unless overridden)

### Architecture Improvements

- **Goroutine-based concurrency:** Each battery reader runs in its own goroutine with independent state machine
- **Event-driven design:** Tag arrival/departure events, vehicle state changes, seatbox updates processed asynchronously
- **Clean NFC HAL:** Hardware abstraction layer for PN7150 with error classification (transient vs. fatal)
- **Read verification:** Double-read verification for critical data to prevent corruption
- **Arbiter busy handling:** Automatic retry with tag reselection on NFC arbiter conflicts
- **Heartbeat monitoring:** Configurable heartbeat timeouts with automatic recovery
- **State machine recovery:** Automatic NFC reader reinitialization on communication failures
- **Redis transactions:** Atomic updates to battery hashes with pipelined operations

### Building

```bash
# Build for ARM target (ARMv7)
make build                  # Output: bin/battery-service

# Build for the host platform (development/testing)
make build-host             # Output: bin/battery-service-host

# Build for current platform
make build-native

# Development build (with debug symbols)
make dev-build

# Clean build artifacts
make clean
```

**Build system:**

- Static linking (`-extldflags '-static'`)
- Version information embedded via linker flags
- Cross-compilation support for ARM (ARMv7)
- Minimal dependencies (CGO_ENABLED=0)

### Compatibility

Librescoot battery-service maintains full Redis compatibility with original firmware:

**Compatible interfaces:**

- Same hash fields in `battery:0` and `battery:1`
- Same channel publication patterns
- Same fault reporting mechanisms
- Same vehicle state monitoring

**Behavioral improvements:**

- More robust error recovery
- Better fault classification
- Enhanced logging
- Configurable timeouts

**Not a drop-in replacement for:**

- Command-line options changed (original used different flag names)
- No `battery:N:power` list consumption (control is internal based on vehicle/seatbox state)

## Related Documentation

- [Electronic Components](../electronic/README.md) - PN7150 NFC reader details
- [Redis Operations](../redis/README.md) - Battery hash fields
- [States](../states/README.md) - Battery state definitions
- [Librescoot Services](README.md) - Service overview
