# librescoot-update (update-service)

## Description

Manages over-the-air (OTA) updates for MDB and DBC components. Runs as two separate instances (one per component), each checking a release index for available updates, downloading them via Mender, and orchestrating installation with safe reboot scheduling. Uses a power inhibitor client to prevent updates during critical vehicle operations.

## Command-Line Options

```
  --component string         Component to update: mdb or dbc (required)
  --redis-addr string        Redis server address (default: localhost:6379)
  --channel string           Update channel: stable, testing, nightly (inferred from the installed version if unset; explicit installs still work without a channel)
  --releases-url string      Release index base URL (default: https://downloads.librescoot.org/releases)
  --check-interval duration  Interval between update checks; 0 or "never" to disable (default: 6h)
  --download-dir string      OTA file download directory (default: /data/ota/{component})
  --download-max-duration duration   Wall-clock cap on a single download attempt (default: 1h; 0 to disable)
  --download-stall-window duration   Rolling window for the download throughput floor (default: 2m; 0 to disable)
  --download-stall-min-bytes int64   Bytes that must arrive within each stall window (default: 65536)
  --dry-run                  Log reboot actions instead of executing them
  --version                  Print version and exit
  --boot-update              Enable boot partition updates
  --boot-mount string        Boot partition mount point (default: /uboot)
  --boot-device string       eMMC boot0 device /dev/mmcblkNboot0 (auto-detected if empty)
  --boot-uboot-seek int64    512-byte blocks to seek before writing U-Boot (only 2 is supported)
  --commit-gate              Require a health verdict before committing a pending rootfs (on for nightly MDB, off elsewhere)
  --commit-gate-floor        Uptime before evaluating health probes (MDB 3m, DBC 1m)
  --commit-gate-deadline     Maximum health window before rollback (default 20m)
  --commit-gate-required-units  Comma-separated required systemd units
```

CLI flags override Redis settings. `--component` and `--redis-addr` are CLI-only.

## Systemd Units

Both boards run the same unit name, `librescoot-update.service`. There is no
`-mdb` or `-dbc` suffix on the installed unit; the component comes from the
arguments, and each board's image ships its own version of the file:

| Board | ExecStart |
|-------|-----------|
| MDB | `/usr/bin/update-service --component=mdb --boot-update` |
| DBC | `/usr/bin/update-service --component=dbc --redis-addr=192.168.7.1:6379 --boot-update` |

The DBC points at the MDB's datastore, since there is only one and it lives on the
MDB. `systemctl status librescoot-update` is the same command on either board.

Binary: `/usr/bin/update-service`

### Boot assets

The boot updater consumes `u-boot-dtb.imx` from `/usr/share/boot-assets` and
compares it with the boot region before deciding whether to write it. Kernel
and device-tree updates arrive in `/boot` inside the Mender rootfs artifact;
the boot updater does not copy them to the FAT boot partition.

MDB nightly packaging includes only U-Boot, `manifest.sha256`, and `version`
in `/usr/share/boot-assets`. It omits redundant kernel/DTB copies there while
retaining the kernel and DTB packages under `/boot`.

Before target access, both comparison and installation require the exact U-Boot
SHA-256 entry in `manifest.sha256` and validate the IMX v2 IVT and BootData extent.
Image reads are limited to 32 MiB and manifests to 64 KiB. The target must be an
identified eMMC boot0 block device with enough capacity; the source IVT at byte
zero is placed at byte 1024. User-area targets and other offsets are refused.
Comparison errors do not trigger a write. Short writes, sync failures, readback
mismatches, and read-only restoration errors fail the operation without requesting
a reboot. Cancellation before writing aborts; an already-started write completes
sync/readback/cleanup instead of deliberately stopping halfway.

Local boot maintenance waits while a rootfs update is pending. When the optional commit gate verifies and commits the rootfs, it automatically checks and applies the local boot assets. Waiting for the commit is not a boot-update failure; a failed commit or rollback does not start boot maintenance.

Boot installation requires settled Mender state. On the DBC it holds the
update-operation lock through its deferred reboot waiter so the reboot cannot
interrupt a rootfs install; the MDB reboot waiter takes that lock itself only to
queue the reboot.
It acquires `power:inhibits[install:{component}-boot]` as a non-expiring `block`
for `power-state-change`. Before writing, it waits for pm-service's processed
acknowledgement in `power-manager:busy-services`, using the field
`update-service installing boot update for {component} ({requestID}) power-state-change`
with value `block`, and requires `power-manager[state]=running`. The request ID
is fresh per acquisition to reject stale acknowledgements; both observations
are rechecked immediately before calling the writer. DBC writes additionally
send `start-dbc`, await `vehicle[dbc-updating]=true`, and maintain an OTA heartbeat.
Missing acknowledgements, Redis errors, and transition states prevent the write.
Cleanup releases the boot hold after the writer returns; startup removes orphaned
boot holds. DBC boot-only reboot uses the vehicle safety gate without creating or
requiring a Mender activation marker.

Checksums detect corruption, not image authenticity. Structural checks and
readback do not prove board compatibility or bootability. Boot0 selection is
unchanged and does not identify the ROM's active boot source. There is no
boot-region migration or bootloader A/B/fallback; forced power loss during an
in-place write remains unsafe.

## Redis Operations

### Hash: `ota` (written)

All fields are namespaced by component (`mdb` or `dbc`):

| Field | Description | Values |
|-------|-------------|--------|
| `status:{component}` | Current update status | `idle`, `downloading`, `preparing`, `installing`, `pending-reboot`, `staged-noop`, `error` |
| `update-version:{component}` | Target version being installed | e.g. `20251009t162327` |
| `update-method:{component}` | Update method in use | `full`, `delta` |
| `preflight-result:dbc` | MDB's advisory DBC availability assessment | `available`, `up-to-date`, `no-release`, `unknown` |
| `preflight-version:dbc` | DBC release tag considered by the MDB preflight | Release tag or empty |
| `preflight-time:dbc` | When the MDB published that DBC preflight | RFC3339 with fractional seconds |
| `download-progress:{component}` | Download progress (0–100) | Integer or empty |
| `download-bytes:{component}` | Bytes downloaded | Integer or empty |
| `download-total:{component}` | Total download size in bytes | Integer or empty |
| `install-progress:{component}` | Install/delta application progress (0–100) | Integer or empty |
| `error:{component}` | Latest error type when status is `error` | See [Error types](#error-types) |
| `error-message:{component}` | Latest human-readable error detail | String or empty |
| `error-event:{component}` | Opaque token changed whenever an error is appended to `ota:errors` | Integer string, or empty |
| `download-abort-reason:{component}` | Why a download was abandoned for being too slow | `stalled`, `budget-exceeded`, or empty |
| `download-skip-checks:{component}` | Update checks still to be skipped before another download is attempted | Integer, or empty when no backoff applies |
| `heartbeat:{component}` | Unix seconds, refreshed while an update operation is running | Integer or empty |

Error history is the `ota:errors` Redis Stream. Each failure is appended with
`event=error`, `component`, `code`, and `message`. Returning a component to a
fresh lifecycle appends `event=reset` with its `component`. Consumers read the
stream newest-first and collect error entries for a component until its latest
reset. The stream is approximately trimmed to 200 entries.

Two fields on the same hash are **not** namespaced, and describe the vehicle
rather than one board:

| Field | Description | Values |
|-------|-------------|--------|
| `status` | Flat update status, stock convention | `downloading-updates`, `installing-updates`, `installation-complete-waiting-reboot`, or empty |
| `update-type` | Whether the flat status blocks use of the vehicle | `blocking`, or empty |

**Published channel:** `ota`

- All field updates are published atomically on state transitions

#### Flat status

`status` and `update-type` mirror the per-component state into the non-namespaced
convention used by stock, for consumers that do not know about `status:mdb` and
`status:dbc`. They carry no information the namespaced fields lack; anything written
against Librescoot should read those instead.

The mapping from a component's status:

| Component status | `status` | `update-type` |
|---|---|---|
| `downloading` | `downloading-updates` | `blocking` |
| `preparing`, `installing` | `installing-updates` | `blocking` |
| `pending-reboot` | `installation-complete-waiting-reboot` | `blocking` |
| `staged-noop` | empty | empty |
| `idle`, `error`, absent, unrecognised | empty | empty |

Both components feed the same pair, and when they disagree **the least advanced one
wins**. If the MDB is still downloading while the DBC is staged and waiting for its
power cycle, the pair reads `downloading-updates`. The pair only clears once neither
board is busy, so a consumer asking "is this scooter mid-update" never sees it clear
while one board is still pulling bytes.

The MDB's update-service is the sole writer. It watches `status:mdb` and `status:dbc`
and recomputes on either change, including once at startup, so a service restart in
the middle of an update cannot leave a stale `blocking` behind. The DBC never writes
these fields; a second writer would race the first on the same two keys.

An `error` on either component maps to the empty pair, not to a distinct flat value.
A consumer that needs to distinguish a failed update from no update has to read
`error:{component}`.

#### MDB DBC preflight

On every MDB check that successfully retrieves the release index, with
`updates.mdb.orchestrate-dbc=true`, the MDB uses the cached DBC variant, version,
and channel to publish the
three `preflight-*` fields above. They are advisory and must not be treated as
a DBC installation plan: while the dashboard is off, its Redis facts can be
missing or stale. `available` means the cached facts identify a newer matching
release; `up-to-date` means they identify the latest matching release;
`no-release` means the selected release index is empty; and `unknown` means the
MDB cannot safely decide. The DBC's own update-service always makes the final
decision after it boots.

The MDB wakes the DBC only for `available` or `unknown`, and only while the
vehicle is in `stand-by`; it queues the DBC's `check-now` after wake. The fields
are written atomically with `preflight-time:dbc`, which lets a caller correlate
them to the MDB check it started. They are deliberately separate from
`status:dbc` and `update-version:dbc`: those fields describe only a real DBC
update lifecycle.

`lsc ota check` without a board argument is orchestration-aware when that
setting is enabled. It sends `check-now` to MDB only, waits for this fresh
preflight result, and reports `available`, `up-to-date`, or `no-release` before
the DBC has booted. An `unknown` result stays pending while the DBC performs its
own check. `lsc ota check dbc` remains a direct DBC request and does not power
the dashboard on.

#### Error types

Values `error:{component}` takes, with `error-message:{component}` carrying the latest detail. The `ota:errors` stream preserves every occurrence so a later fallback failure does not hide the original cause.

| Value | Meaning |
|-------|---------|
| `download-failed` | The artifact could not be fetched |
| `checksum-mismatch` | A downloaded or staged file did not match its expected checksum |
| `file-not-found` | A path given to `update-from-file:`, or a staged update file, does not exist |
| `invalid-file` | A file given to `update-from-file:`, or staged for update, is not a `.mender`, `.delta`, or `.hdelta` |
| `already-installed` | A full `.mender` given to `update-from-file:` carries the version that is already running. Checked before installation starts, so nothing is written |
| `image-too-large` | The artifact's rootfs payload is larger than the rootfs slot it would be written to. Checked before installation starts, so nothing is written |
| `install-failed` | `mender-update install` failed |
| `no-base-image` | A delta arrived with no local `.mender` for the running version to apply it against |
| `delta-base-mismatch` | A delta was built against a different base image than the one installed, so it cannot be applied |
| `delta-rejected` | A delta does not apply to the installed version (wrong channel, or not newer) |
| `delta-apply-failed` | Applying a locally delivered delta failed |
| `insufficient-space` | A locally delivered or staged delta chain needs more free space under `/data/ota/tmp` than is available. Checked before the base is unpacked |
| `delta-base-mismatch` | A delta was built for a base image other than the staged one it was applied against |
| `staged-read-failed` | The component's download directory could not be read while resolving `apply-staged-updates` |
| `no-running-version` | The running version could not be determined, so staged update files cannot be resolved |
| `staged-updates-refused` | The staged set is ambiguous: a newer `.mender` alongside a `.delta` that parses as a newer artifact on the running version's channel, two or more newer `.mender` files, or deltas that do not form one contiguous chain from the running version. Checked before installation starts, so nothing is written |
| `delta-failed` | A delta update failed and a full update is being started instead. Transient: cleared to `idle` after two seconds, then the full update proceeds |
| `reboot-failed` | The update installed but the reboot could not be triggered |

#### HDiffPatch Nightly and Testing deltas

Normal Nightly and Testing releases contain both `.delta` (xdelta3) and `.hdelta`
(HDiffPatch) assets for each board. The update service chooses the smaller asset
for each Nightly or Testing chain step when `hpatchz` is available; otherwise it
uses the standard `.delta`. Older update services ignore `.hdelta` and use `.delta`.
Stable and custom Nightly releases do not produce `.hdelta` assets.
The delta metadata identifies the patch algorithm; an unknown algorithm fails
rather than being interpreted as xdelta. Both formats use the same base and
reconstructed payload checksum checks and the same full-update fallback.

#### Payload capabilities

Each v2 OTA asset lists the capabilities it requires, and the updater installs
it only if the running board has every one. `artifact.mender-v3` is always
present. `payload.gzip`, `delta.xdelta3-v1` and `delta.hdiffpatch-v1` are present
when `gzip`, `xdelta3` and `hpatchz` are on `PATH`. `payload.zstd` additionally
needs the image to declare it: `/usr/share/librescoot/ota-supported-capabilities`
must contain the line `payload.zstd`, and `zstd` must be on `PATH`. A board
without the declaration ignores zstd full images and deltas whose base or target
payload is zstd. Images built from meta-librescoot v1.11.0 on (stable: Librescoot
1.4.4) ship the declaration.

#### Free space for delta assembly

Before unpacking the base, the applier compares the chain's peak disk use with
the free space under `/data/ota/tmp`. The peak is the largest of two decompressed
payloads plus the largest delta, one payload plus the base artifact, and two
copies of the base artifact, using the largest decompressed rootfs size recorded
in the delta metadata. A chain that does not fit is refused at once: a local or
staged apply reports `insufficient-space`, and a downloaded chain falls back to
the full image with a `delta-failed` reason naming the needed and free space. A
delta whose metadata records no decompressed size skips the check.

#### Staged updates

`apply-staged-updates` installs whatever update files are present in the
component's download directory (default `/data/ota/<component>`). A `.mender`
that is not newer than the running version is treated as the delta base image and
ignored, so the base file that lives in that directory is never a conflict. A
newer `.mender` staged together with any `.delta` or `.hdelta` that parses as a newer artifact on
the running version's channel, two or more newer `.mender` files, and deltas that
cannot be resolved into one contiguous chain from the running version are all refused
before anything is unpacked, with `staged-updates-refused` and no install. A delta
the version test cannot judge (a cross-channel orphan, an unparsable name, a partial
transfer) is ignored rather than counted, and so cannot block a legitimately staged
image. When nothing in the set applies — the staged image is already the running
version — the command logs it and returns to `idle`; that is a normal post-success
state, not a refusal. Resolved deltas are applied as a single
chain and installed once, so several staged deltas cost one install and one
reboot. This is the path ums-service uses to hand over files imported from the
USB drive.

#### Signed delta artifacts

Delta reconstruction preserves the target `version`, `manifest`, optional
`manifest.sig`, and `header.tar.gz` verbatim. The signature is packed immediately
after the manifest. Empty or non-file signature entries fail repacking without
replacing an existing output; unsigned targets remain supported.

The delta generator must include this metadata as complete new files, not
xdelta patches. Signature enforcement uses Mender's verification-key
configuration; preserving signatures does not enable signing or provision keys.
See the [signed-artifact integration tests](https://github.com/librescoot/update-service#signed-artifact-and-delta-compatibility).

#### Abandoned downloads

A download that is too slow is abandoned rather than left to run indefinitely. Each
attempt is bounded by a wall-clock cap and a rolling throughput floor (see the
`settings` fields below). When either bound is hit, the component returns to `idle`,
not `error`: the attempt was abandoned rather than failed, the partial file is kept,
and the next attempt resumes it.

`download-abort-reason` and `download-skip-checks` record what happened.
`download-bytes` and `download-total` are deliberately preserved across an abort so
the partial's progress stays visible. Both abort fields are cleared when a fresh
attempt starts, and they survive a service restart, because they mirror on-disk state
rather than describing the running process.

Consequently a scooter in a bad coverage area reads as `idle` with a non-empty
`download-abort-reason`, not as a fault. Consumers that only watch `status` will see
nothing wrong, which is intended.

The backoff is counted in update checks, not in elapsed time, and
`download-skip-checks` is the number still to be served. Each check that finds the
component backed off spends one and updates the field. Counting checks rather than
storing a deadline keeps the ladder working on a scooter whose clock is wrong, which
a battery-less RTC or a boot before the modem attaches can easily produce.

The escalation is stored as a rung, not as a fixed count, and the count is recomputed
from the current `check-interval` every time a skip is served. Changing the interval
therefore rescales an outstanding backoff instead of stranding it: 48 skips recorded
while testing at `30m` do not become twelve days when the interval returns to `6h`.

Each component serves its own ladder on its own checks. Note the DBC only checks when
it is powered, so its checks are events rather than a cadence, and several short rides
in a day can spend a backoff that was sized for one.

#### Heartbeat

`heartbeat:{component}` is refreshed every 30 seconds for the whole duration of an
update operation, including the quiet stretches: the delta path waits minutes between
download attempts with `status` still `downloading` and writes nothing else, and the
connect-retry loop can go similarly quiet.

The interval is a stable contract, not an implementation detail, so a consumer may
treat a heartbeat that has stopped advancing as evidence the reporter is gone rather
than merely quiet.

Two cautions for anyone building on that.

`pending-reboot` marks the end of the install phase. A DBC install ends there
and the heartbeat stops legitimately until a stand-by reboot or the next power
cycle applies the update. When the optional commit gate is enabled, the status
remains `pending-reboot` while the new image is evaluated and committed; it is
not proof that the image has already been committed. Only `downloading`, `preparing` and `installing`
are states where a stopped heartbeat means something is wrong. A staleness test that says "non-terminal" without
naming those three will flag every successfully updated DBC.

An absent heartbeat is not a stale one. Images before this field existed never write
it, so a consumer must require that a heartbeat has been observed for the current
operation before applying any age test, or it will condemn healthy devices running
older firmware.

vehicle-service does **not** apply an age test. It runs an inactivity timer reset by
any `ota` field ending in `:dbc`, `download-bytes:dbc` included, and uses the heartbeat
only as a one-way capability flag: once it has seen one, it shortens that timer from
15 minutes to 3. The on-vehicle threshold is therefore 3 minutes of total field
silence, not 90 seconds of heartbeat age.

### Hash: `settings` (read/written)

**Fields read:**

- `updates.{component}.channel` — update channel (`stable`, `testing`, `nightly`)
- `updates.{component}.check-interval` — check interval (e.g. `6h`, `30m`)
- `updates.{component}.releases-url` — release index base URL
- `updates.{component}.dry-run` — dry-run mode (`true`/`false`)
- `updates.{component}.download-max-duration` - wall-clock cap on a single download attempt (default `60m`, `0` disables)
- `updates.{component}.download-stall-window` - rolling window the download throughput floor is measured over (default `2m`, `0` disables)
- `updates.{component}.download-stall-min-bytes` - bytes that must arrive within each stall window (default `65536`)
- `updates.{component}.method` — update method (`full` or `delta`)
- `updates.mdb.orchestrate-dbc` — MDB-only: whether MDB orchestrates DBC updates

**Fields written:**

- `updates.{component}.last-check-time` — RFC3339 timestamp of last update check

**Subscribed channel:** `settings`

Each update check reads the effective channel and method directly from Redis,
without waiting for the settings watcher. An explicit CLI channel remains pinned.
Removing a Redis channel override restores the startup inferred/default channel,
not the last watcher value. Redis read failures abort the check. The selected
channel is retained through delta chains, rechecks, and full-image fallback.
Switching from nightly/testing to stable is eligible for a full update; same-channel
stable checks continue to reject downgrades.

- All `updates.{component}.*` field changes are applied at runtime

### Hash: `version:{component}` (read)

- `version_id` — installed version string (used to detect channel and for delta base)
- `variant_id` — hardware variant identifier

### Lists consumed (BRPOP)

- `scooter:update:{component}` — component-specific commands:
  - `check-now` — trigger immediate update check
  - `preview-channel:<channel>` — report what a switch to `<channel>` would fetch, without changing anything
  - `probe-hdelta:<nonce>` - respond to a 32-character lowercase hexadecimal nonce with `1` if `hpatchz` is available, otherwise `0`, in `ota:hdelta-probe:<component>:<nonce>`. The response expires after one minute.
  - `update-from-file:/path/to/file.mender` — install from local file
  - `update-from-file:/path/to/file.mender#sha256=<hex>` - with checksum
  - `apply-staged-updates` — install the update files staged in this component's download directory, resolving staged `.delta` and `.hdelta` files as one chain
  - `update-from-url:https://...` — install from URL
  - `update-from-url:https://...#sha256=<hex>` - with checksum
  - the legacy checksum form `:sha256:<hex>` is still accepted; `#sha256=` is preferred (keeps the source a valid URL)

Lifecycle commands (`start-dbc`, `complete-dbc`) are **published** to the shared `scooter:update` list, which vehicle-service consumes to drive its `updating` state; vehicle-service also accepts the legacy `start` and `complete`. update-service does not listen there itself.

### Lists published (LPUSH)

- `scooter:power` → `reboot` — triggers system reboot after MDB update installs
- `scooter:governor` → `ondemand` — requested at download start (full and delta paths) so pm-service switches the CPU out of powersave

### Hash: `power:inhibits` (written via inhibitor client)

- `download-transfer:{component}` (`suspend-only`) while a transfer or delta assembly runs, when `download-max-duration` is set
- `install:{component}` (`block`, no expiry) for the duration of every `mender-update` rootfs write, on both boards and from any source; startup removes one left by an unclean exit
- `install:{component}-boot` (`block`, no expiry) around boot-region writes, described above

See [pm-service docs](librescoot-pm.md) for inhibitor details.

## Configuration via Redis

```bash
# Change update channel
redis-cli HSET settings updates.mdb.channel stable
redis-cli PUBLISH settings updates.mdb.channel

# Change check interval
redis-cli HSET settings updates.dbc.check-interval 12h
redis-cli PUBLISH settings updates.dbc.check-interval

# Switch to delta updates
redis-cli HSET settings updates.mdb.method delta
redis-cli PUBLISH settings updates.mdb.method

# Enable dry-run
redis-cli HSET settings updates.dbc.dry-run true
redis-cli PUBLISH settings updates.dbc.dry-run
```

## Commands

```bash
# Force immediate check (per component)
redis-cli LPUSH scooter:update:mdb check-now
redis-cli LPUSH scooter:update:dbc check-now

# Install from local file
redis-cli LPUSH scooter:update:dbc "update-from-file:/data/ota/librescoot-dbc-nightly-20251212T024719.mender"

# Install from URL
redis-cli LPUSH scooter:update:mdb "update-from-url:https://example.com/update.mender#sha256=abc123..."

# Preview a channel switch or the next current-channel update
redis-cli LPUSH scooter:update:mdb preview-channel:stable
redis-cli LPUSH scooter:update:dbc preview-channel:stable
redis-cli HMGET ota preview-status:mdb preview-version:mdb preview-size:mdb preview-method:mdb preview-download-size:mdb
```

## Channel Previews

`preview-channel:<channel>` resolves the latest release and planned download
before anything is committed to. It reads the release index for `<channel>`,
resolves the latest release carrying a `.mender` for this component's
`variant_id`, and publishes the tag and artifact size to the `ota` hash. It also estimates the selected transfer
for the configured channel from the installed version, available base image,
and release delta chain. It sets no configuration, starts no download, and
never writes the update status fields, so it is safe to issue mid-update.

| Field | Meaning |
|-------|---------|
| `preview-channel:{component}` | The channel asked about, echoed so a reader can spot a stale answer |
| `preview-status:{component}` | `checking`, `ready`, `unavailable`, or `error` |
| `preview-version:{component}` | Release tag, on `ready` |
| `preview-size:{component}` | Bytes of the full `.mender` artifact, on `ready` |
| `preview-method:{component}` | Planned `none`, `full`, or `delta`; empty if unavailable |
| `preview-download-size:{component}` | Planned transfer bytes, including `0` when up to date; empty if unavailable |

`unavailable` means the channel carries nothing for this board's variant, which is a
real answer rather than a failure to retry. `error` covers an invalid channel and a
release index that could not be reached: a preview is bounded at 20 seconds end to end
rather than running the full retry ladder a background check uses, because a rider is
waiting on it. All preview fields are cleared at service start.

`preview-size` is always the full artifact size. A channel switch has no delta base
to patch against, so `preview-method` is `full` and `preview-download-size` is that
full size. On the current channel, the plan can be `none` (zero bytes), `delta`
(the sum of the selected chain), or `full` when the method is configured that way
or a usable base or chain is missing. Applying a delta chain can fail and cause
a later full-image fallback, so the planned size is not a transfer guarantee.

Each component answers only for itself. The dashboard's
Settings > System > Updates > Switch Release Channel entry asks both and sums the two sizes
before prompting the rider to confirm.

## Update Method

- **full** — downloads and installs a complete Mender artifact
- **delta** — downloads a delta patch relative to the current version, applies it with xdelta3 or HDiffPatch, and falls back to full if no usable base or chain exists

Configured via `updates.{component}.method` in Redis settings. Default is `delta`.

## Reboot Behavior

- **MDB**: waits until the vehicle is in `stand-by` for 3 minutes on periodic updates; manual updates skip that duration. Both rootfs and boot-update reboots additionally wait for the DBC rootfs and boot updates to reach a terminal outcome, `vehicle[dbc-updating]` false or absent, and `vehicle[dashboard:power]=off`. An absent lifecycle flag is the vehicle service's cold-start default, before any DBC update. The MDB remains available through DBC activation and confirmation, then rechecks vehicle state and standby duration before requesting `scooter:power reboot`. Missing vehicle state or dashboard power, unknown update statuses and read failures defer the request. UMS reboot ownership remains authoritative. See [update-service v0.17.4](https://github.com/librescoot/update-service/tree/v0.17.4).
  The wait runs in the background after the install operation returns, without the transfer suspend hold, the update-operation lock or the heartbeat, so the MDB can suspend and other update commands are accepted meanwhile. It takes the operation lock only to queue the reboot, and defers while another update operation runs. One wait lasts at most two hours, enough for a DBC update still downloading when the MDB install finishes; an expired wait, or one skipped because UMS owns the reboot, leaves the update `pending-reboot` and starts again at the next `stand-by` entry. Stopping the service cancels it.
- **DBC**: sets status to `pending-reboot` and reboots itself once the vehicle is in `stand-by`. The local activation reboot is gated on `stand-by` alone — never `ready-to-drive` or `parked`, where the rider is present — so activation waits out the rider; a pending artifact that never gets its stand-by reboot still applies on the next power cycle. When the dashboard powers off, the MDB clears only a DBC `downloading` or `preparing` status. `pending-reboot` is kept for the DBC's own recovery on the next power-on, and it does not block MDB orchestration of the DBC.
- With `--dry-run`: logs reboot intent only

Startup recovers boot status independently of settled rootfs status. A successful DBC boot flash retains its lifecycle and heartbeat until a standby-gated local reboot. The initiating Linux boot ID is recorded in `ota[boot-reboot-id:dbc]`; recovery publishes `complete-dbc` and clears the pending boot state only after observing a different boot ID. A same-boot service restart resumes the wait, and a legacy pending status without an identity requires a fresh local reboot. An interrupted flash left in `installing` remains unresolved. MDB terminal-status, lifecycle, vehicle-state and dashboard-power checks remain required. See [update-service v0.17.6](https://github.com/librescoot/update-service/tree/v0.17.6).

### Rootfs activation recovery

[update-service v0.18.1](https://github.com/librescoot/update-service/tree/v0.18.1) records each MDB and DBC activation in `/data/ota/<component>-activation-attempt` before invoking Mender. This covers full images, assembled deltas and UMS installs. The record contains an attempt ID, exact pending and committed artifact identities, originating kernel boot ID, original and target slots, and install phase. Completed outcomes are retained in the same path with a `.last` suffix.

Startup compares the mounted rootfs with Mender's configured slots, the bootloader's decimal and hexadecimal partition selection, `upgrade_available`, and the rootfs module's saved identities and original partition. Same-boot staging remains pending; a verified target boot commits immediately or enters the optional health gate. Both components retry an interrupted activation request through their existing reboot policy, including MDB UMS ownership.

A fallback is reconciled only when the original slot is mounted and selected, the upgrade flag is cleared, the committed version is running, the artifact identities and Mender's rollback destination agree, and the system has booted again since the attempt began (unless the originating boot ID is unknown). After invoking rollback, the updater rereads Mender, the running version and boot selection. Failed commands and contradictory evidence retain the active record and report `recovery-failed`, without publishing idle or guessing with another reboot. Pending installs without a record, and historical DBC markers with a pending artifact, are adopted only from the rootfs module's saved identities and original partition. A historical marker whose artifact is already committed and running on a settled boot is cleared. Unknown originating boot IDs are not invented.

An image that booted and failed reports `activation-failed` and uses the existing `/data/ota/commit-gate-quarantine-<component>.json` list to reject reinstalls of that artifact, even with the health gate disabled. This covers a health-gate rollback and a staged artifact the bootloader reverted, seen as a later boot back on the original slot. Every install entry point checks exact artifact identity. Cached-file startup installs and release selection skip quarantined versions. A delta chain may pass through a quarantined release as an intermediate link but never ends on one. Newer releases remain eligible, and an entry is dropped once the running version reaches or passes it. An unresolved record blocks installation and automatic error clearing. An operator retry requires resolving recovery first and removing the exact quarantine entry; there is no force-install bypass.

An install that never booted the new image is closed with phase `not-staged` once the original artifact and slot are verified settled: Mender failed or was interrupted before staging anything (service stop, power loss, a killed `mender-update`, an I/O error), or a staged artifact disappeared before any reboot. It is not quarantined and publishes no activation error, so the next scheduled check can install the same release again. A corrupt image file is deleted and downloaded again at once, but only once per file; an artifact that was published corrupt waits for the next scheduled check.

A failed startup reconciliation does not stop the service. It logs the error, publishes `recovery-failed` and keeps serving status and commands, so `Restart=always` cannot turn a fail-closed check into a crash loop. Until a later startup reconciles the durable state, that process refuses every install, defers release checks and local boot maintenance, and does not clear the error.

While a health-gate window waits, each boot that joins it resets U-Boot's `bootcount`, so a power cycle during the window does not trip `bootlimit`. The gate marker counts these trial boots, and only the first two reset the counter. From the third boot on it keeps counting, so an image that keeps panicking or being reset by the watchdog before the gate can reach a verdict is reverted by the bootloader at its next reboot. A later boot can still commit if its probes hold.

A rollout must first boot and commit an image containing the recovery reader so it is available in the fallback slot. This mechanism does not add a PM boot grace or change the health gate's default enablement.

### Recover a stale DBC boot status

With update-service v0.17.3 or v0.17.4, a completed DBC rootfs update can leave `status:dbc-boot=pending-reboot` while `status:dbc=idle`, preventing the staged MDB update from rebooting. Starting the DBC again does not reliably clear this state because the old recovery code returns early for an idle rootfs.

Affected Testing builds are `testing-20261030T165841` (withdrawn), `testing-20261030T173135`, and `testing-20261101T000855`. The corrected build is `testing-20261101T144850`, with update-service v0.17.6.

A normal MDB reboot can recover this specific state. Valkey persistence is disabled, and the DBC state cache does not restore boot-update status.

For users, no shell is needed:

1. Let the dashboard update finish, then lock the scooter.
2. Connect to the scooter over Bluetooth in the app.
3. Open **Controls** and choose **Reboot** (German: **Steuerung**, **Neu starten**), using the normal reboot option.
4. Reconnect after startup. This completes the staged MDB update; a separate DBC installation is not needed for recovery. Then update to the corrected Testing release if it is not already installed.

The app sends the normal power reboot command, which bluetooth-service forwards to the MDB power manager. A hard reboot is not part of this procedure.

For technical confirmation before recovery, these values identify the specific stuck state:

```sh
redis-cli HMGET vehicle state dashboard:power dbc-updating
# Required: stand-by, off, false
redis-cli HMGET ota status:mdb status:dbc status:dbc-boot
# Required: pending-reboot, idle, pending-reboot
lsc ota status
# The DBC must already report the intended target version.
```

When all conditions match, request a normal reboot:

```sh
lsc power reboot
```

Let the MDB boot and finish its health/commit checks, then verify both running versions and OTA status with `lsc ota status`. Do not use this procedure during `installing`, an active DBC lifecycle, or with different/unknown preconditions.

## File Locations

| Path | Purpose |
|------|---------|
| `/data/ota/mdb/` | MDB OTA download staging |
| `/data/ota/dbc/` | DBC OTA download staging |
| `/uboot` | Boot partition mount point (if `--boot-update`) |

## Building

```bash
make dist          # ARM dist binary → update-service-arm-dist
make host          # Host binary for development
make install       # Install to /usr/bin/update-service
make tidy fmt test # Lint and test
```

## Related Documentation

- [Librescoot Services](README.md)
- [Power Management](librescoot-pm.md) — inhibitor integration
- [UMS Service](librescoot-ums.md) — USB-based update delivery
