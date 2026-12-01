# System States Documentation

## Vehicle States

The scooter's operational mode is tracked via the `vehicle:state` Redis key and BLE characteristic 9a590021.

### Canonical Vehicle States

These are the exact string values that appear in Redis and BLE:

- (no "unknown" state) - vehicle-service starts the FSM in `stand-by`; a persisted `vehicle:state` is re-applied on boot, so no initial or uninitialized string is ever published
- **"stand-by"** - Systems powered but motor disabled, ready for authentication
- **"parked"** - Vehicle unlocked with kickstand down or not ready to drive
- **"hop-on"** - Locked hop-on / hop-off mode: rider briefly off, motor disabled, optional steering lock; dashboard renders a lock overlay
- **"hop-on-learning"** - Combo-learning sibling of hop-on: same input gating but no user-facing LED cue, no steering-lock attempt, no lock screen
- **"ready-to-drive"** - Full system power, motor enabled, kickstand up, all conditions met
- **"waiting-seatbox"** - Transitional state waiting for seatbox to close
- **"shutting-down"** - Transitional state before powering down (~5s)
- **"updating"** - OTA firmware update in progress
- **"waiting-hibernation"** - Manual hibernation sequence initiated (30s timeout back to `parked`; 15s of continuously held brakes auto-confirms instead)
- **"waiting-hibernation-advanced"** - Legacy value. vehicle-service never publishes it in this release: the advanced/confirmation phase is published as `waiting-hibernation`. The string is still accepted when restoring a persisted state.
- **"waiting-hibernation-seatbox"** - Hibernation wait with seatbox open notification
- **"waiting-hibernation-confirm"** - Hibernation confirmation screen (3s)

**At-rest grouping.** Internally, `parked`, `hop-on`, and `hop-on-learning` are children of an `at-rest` parent state in the FSM. The parent owns the auto-standby timer, so the timer keeps running across hop-on detours without manual handoff. The parent is never published as `vehicle:state` — only its leaves are.

**External representation of the hop-on family.** vehicle-service publishes the leaf states as-is. Downstream consumers collapse them when their audience does not need to distinguish:

| Leaf state          | Cloud (uplink, radio-gaga) | nRF wire value | BLE characteristic 9a590021 string |
|---------------------|----------------------------|----------------|-----------------------------------|
| `hop-on`            | `stand-by` (locked)        | 6 (`HOP_ON`)   | `stand-by` (cloaked by firmware)  |
| `hop-on-learning`   | `parked`                   | 1 (`PARKED`)   | `parked`                          |

The wire value 6 is dedicated so the firmware picks `POWER_MODE_ACTIVE` (parked-equivalent rails: PMIC_EN2 on, AUX battery) while still surfacing the BLE state-string as `stand-by` to mobile apps that have no concept of hop-on. See [nRF UART Protocol](../nrf/UART.md) and [BLE Services](../bluetooth/README.md).

**Note**: Vehicle states are separate from power manager states (tracked in `power-manager:state`). Vehicle states represent the operational mode of the scooter, while power manager states represent the system's power/suspend state.

### Vehicle State Transitions

```mermaid
stateDiagram-v2
    state "stand-by" as stand_by
    state "ready-to-drive" as ready_to_drive
    state "waiting-seatbox" as waiting_seatbox
    state "shutting-down" as shutting_down
    state "waiting-hibernation" as waiting_hibernation
    state "hop-on" as hop_on
    state "hop-on-learning" as hop_on_learning
    state "waiting-hibernation-seatbox" as waiting_hibernation_seatbox
    state "waiting-hibernation-confirm" as waiting_hibernation_confirm
    [*] --> stand_by
    %% stand-by is the FSM's initial state. A persisted vehicle:state is
    %% re-applied on boot with SetState, which is not an FSM transition.

    stand_by --> parked: keycard auth / unlock request

    ready_to_drive --> parked: kickstand down (after 1s timer)
    ready_to_drive --> ready_to_drive: conditions still met

    parked --> ready_to_drive: kickstand up + all conditions met
    parked --> waiting_seatbox: keycard auth (when not activating)
    parked --> shutting_down: lock request
    parked --> shutting_down: lock-hibernate request
    parked --> waiting_hibernation: hibernation timer (manual)

    parked --> hop_on: scooter:hop-on engage
    parked --> hop_on_learning: scooter:hop-on engage-learning
    hop_on --> parked: scooter:hop-on release / unlock request
    hop_on_learning --> parked: scooter:hop-on release / unlock request
    hop_on --> shutting_down: lock / keycard / auto-standby
    hop_on_learning --> shutting_down: lock / keycard / auto-standby

    waiting_seatbox --> shutting_down: seatbox closed / keycard auth / lock request / timeout (30s)
    waiting_seatbox --> parked: unlock request
    waiting_seatbox --> stand_by: force-lock request

    shutting_down --> stand_by: timeout (~5s)

    %% updating has no FSM transitions in this release: the state is declared
    %% but nothing enters or leaves it by event, it is only restored from a
    %% saved vehicle:state. The DBC update watchdog (15 min) clears the
    %% dbc-updating flag; it does not drive a state transition.

    waiting_hibernation --> waiting_hibernation_seatbox: keycard tap (seatbox open)
    waiting_hibernation --> waiting_hibernation_confirm: keycard tap (seatbox closed)
    waiting_hibernation --> waiting_hibernation_confirm: brakes still held (15s force timer)
    waiting_hibernation --> parked: timeout (30s) / unlock / seatbox button / kickstand raised (not ready)
    waiting_hibernation --> ready_to_drive: kickstand raised (dashboard ready + handlebar unlocked)

    %% waiting-hibernation-advanced is never published in this release

    waiting_hibernation_seatbox --> waiting_hibernation_confirm: seatbox closed
    waiting_hibernation_seatbox --> parked: seatbox button / unlock / kickstand raised (not ready)
    waiting_hibernation_seatbox --> ready_to_drive: kickstand raised (dashboard ready + handlebar unlocked)

    waiting_hibernation_confirm --> shutting_down: timeout (3s, then hibernate)
```

### Key Transition Conditions

#### is_ready_to_drive()
Vehicle can enter "ready-to-drive" when ALL conditions are met:

- Dashboard ready
- Kickstand up
- Handlebar unlocked

#### Hibernation Sequence
Manual hibernation requires:

1. Both brakes pressed
2. Dashboard ready
3. Not activating

Flow: parked (both brakes held 15s, still published as `parked`) -> waiting-hibernation -> waiting-hibernation-confirm (keycard tap, or 15s more of held brakes) -> shutting-down (5s) -> stand-by (with hibernation flag)

#### Park Protection
1-second timer prevents rapid drive → park → drive oscillations

---

## Power Manager States

The power manager (unu-pm) tracks system power states separately from vehicle states. These are exposed via `power-manager:state` Redis key and BLE characteristic 9a5900a1:

### Power States

- **"booting"** - System starting up
- **"running"** - System fully operational
- **"suspending"** - System entering suspend mode
- **"suspending-imminent"** - Suspend about to occur (pre-suspend delay active)
- **"hibernating"** - System in hibernation
- **"hibernating-imminent"** - Hibernation about to occur
- **"hibernating-manual"** - Manual hibernation requested
- **"hibernating-manual-imminent"** - Manual hibernation about to occur
- **"hibernating-timer"** - Timer-based hibernation (configurable via `-hibernation-timer` or the `pm.hibernation-timer` setting, default 3 days)
- **"hibernating-timer-imminent"** - Timer hibernation about to occur
- **"reboot"** - System reboot
- **"reboot-imminent"** - Reboot about to occur

### State Suffixes

The "-imminent" suffix indicates that a power state change is about to occur but the pre-suspend delay is still active. This gives services time to complete operations and prevents data loss.

### Power State Transitions

```mermaid
stateDiagram-v2
    state "suspending-imminent" as suspending_imminent
    state "hibernating-imminent" as hibernating_imminent
    state "reboot-imminent" as reboot_imminent
    [*] --> booting
    booting --> running: boot complete (~5s)
    running --> suspending_imminent: suspend request
    suspending_imminent --> suspending: pre-suspend delay (~60s)
    suspending_imminent --> running: abort suspend
    suspending --> hibernating_imminent: low battery / hibernate request
    suspending --> running: wakeup
    hibernating_imminent --> hibernating: iMX6 power down (~20s)
    hibernating_imminent --> running: abort hibernation
    hibernating --> booting: wakeup (brakes/BLE)
    running --> reboot_imminent: reboot request
    reboot_imminent --> reboot: pre-reboot delay
    reboot --> booting: system restart
```

### nRF Hibernation Levels

When in "hibernating" power state, the nRF firmware distinguishes between two hibernation levels based on CB battery charge:

- **L1 (Level 1)** - Triggered at CB battery ≤25% SoC
  - CB battery continues to power control electronics
  - Periodic wakeup checks for brake lever activation
  - Low battery wakeup at 10% SoC

- **L2 (Level 2)** - Triggered at CB battery ≤5% SoC
  - System switches to AUX battery to preserve CB battery
  - Minimal power consumption
  - Wakeup only via brake levers

See [nRF Power Management](../nrf/power-management.md) for details.

---

## Battery States

### Main Battery

Tracked per battery slot (battery:0, battery:1) via Redis and BLE:

- **"unknown"** - State cannot be determined
- **"asleep"** - Lowest power state, NFC wake detection active
- **"idle"** - Systems powered, high current path disabled
- **"active"** - Full power state, high current path enabled, required for driving/charging

### Connectivity Battery (CB)

- **"not-charging"** - Battery discharging
- **"charging"** - Battery charging (current > ~100mA)
- **"unknown"** - State cannot be determined

### Auxiliary Battery (AUX)

Hardware-controlled charging states:

- **"not-charging"** - Not charging
- **"bulk-charge"** - Maximum current charging for depleted battery
- **"absorption-charge"** - Constant voltage as battery approaches full charge
- **"float-charge"** - Maintenance mode for fully charged battery
