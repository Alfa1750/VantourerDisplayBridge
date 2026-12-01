# Project status and reconstruction

**Status:** Initial reconstruction from the conversation and command output. Not a verified system backup.

## Target outcome

## Agreed development order (Nov 20, 2026)

SetupHelper is the immediate priority. Complete and validate the SetupHelper package for the current BLE-only bridge before beginning Node-RED/TCP development. During this phase, do not implement Python TCP integration or modify/import Node-RED flows. Node-RED flow files remain independently version-controlled and outside SetupHelper. Once the SetupHelper phase is accepted, proceed with Node-RED/TCP integration and update the package later if the bridge gains new runtime components.

A clean Raspberry Pi running Venus OS must be installable through SetupHelper. Phase 1 is to install/configure dependencies, Bluetooth prerequisites, the current Python BLE bridge, runit service, logging, and required system settings through SetupHelper. Node-RED/TCP integration is deliberately deferred until this SetupHelper package has passed its own clean-install, update, uninstall, and reboot acceptance tests. Node-RED flows remain separate from the installer.

## Confirmed repository/account facts

- GitHub repository: `Alfa1750/VantourerDisplayBridge`
- Visibility: private.
- Default branch: `main`.
- ChatGPT Codex Connector has been installed and granted access to this selected repository.
- Repository was empty when first inspected.

## Raspberry Pi paths observed

The following paths were returned by a BusyBox `find` command on the reference Pi:

- `/data/setupOptions/VantourerDisplayBridge`
- `/data/VantourerDisplayBridge`
- `/data/VantourerDisplayBridge/services/VantourerDisplayBridge`
- `/data/log/VantourerDisplayBridge`
- `/service/VantourerDisplayBridge`

The directory `/service/VantourerDisplayBridge` contained:
- `run` (81 bytes, executable)
- `log/`
- `supervise/`

The file `/data/VantourerDisplayBridge/setup` was shown as:

```bash
#!/bin/bash

standardPromptAndActions='yes'

source "/data/SetupHelper/HelperResources/IncludeHelpers"
```

This confirms a SetupHelper-related setup entry point exists, but does not prove the full installation is complete.

The file `/data/VantourerDisplayBridge/version` was reported to contain `v0.1d`. This is the Python bridge's local version marker as observed in the conversation; do not conflate it with the ESP32 version.

## BLE implementation — reported tested

- Pi role: BLE Peripheral / GATT Server.
- ESP32 role: BLE Central / GATT Client.
- Service UUID: `8f7a0001-6d5b-4c3a-9e2f-1a0b2c3d4e5f`
- TX Pi → ESP32: `8f7a0002-6d5b-4c3a-9e2f-1a0b2c3d4e5f`
- RX ESP32 → Pi: `8f7a0003-6d5b-4c3a-9e2f-1a0b2c3d4e5f`
- BLE advertised local name: `VantourerBridge`.
- Python implementation uses D-Bus, BlueZ, and GLib.
- GATT discovery, notification subscription, and ESP32 writes were tested.
- ESP32 MTU exchange was added using `ble_gattc_exchange_mtu()`. A notification longer than the original 20-byte payload was subsequently received. The exact negotiated MTU value is not confirmed by the log evidence currently available.

The active Python source was pasted in the conversation, but the live file has not yet been captured into this repository. The pasted version includes a periodic test notification. Before treating it as production source, compare it against the actual active file and classify/remove test-only behavior deliberately.

## Service — reported running

The runit service `/service/VantourerDisplayBridge` was previously checked with `svstat` and reported `up`.

The exact package service scripts have been captured in GitHub. The active and persistent service directories were subsequently inspected and compared:
- Both paths are separate ordinary directories, not symlinks.
- Active and persistent `run` files are byte-for-byte identical (`cmp` exit code 0).
- Active and persistent `log/run` files are byte-for-byte identical (`cmp` exit code 0).
- The active directory contains `supervise/`; the persistent directory does not.

The SetupHelper v9.7 service-management implementation has now been inspected. Its documented behavior explains this layout: `/opt/victronenergy/service` is persistent storage; Venus OS copies service definitions into the temporary `/service` filesystem at boot. SetupHelper copies package service definitions into both locations during installation and updates the active `run` and `log/run` scripts when an existing service is reinstalled. See `docs/SETUPHELPER_V9.7_REFERENCE.md` for the source-level details.

The earlier log-directory naming issue is resolved on the reference Pi. The old directory was renamed, all three log scripts were updated, and the logger was restarted and verified. The `/var/log` path is valid here because `/var/log` is a symlink to `/data/log`. See “Log directory rename completed on reference Pi” below.

## SetupHelper — partially observed

The setup option and project paths exist as listed above. The directory `/data/setupOptions/VantourerDisplayBridge` was listed and contained only an empty `optionsSet` file (observed Nov 20, 2026).

The recursive listing of `/data/VantourerDisplayBridge/services` (provided Nov 20, 2026) confirms:
- `/data/VantourerDisplayBridge/services/VantourerDisplayBridge/run` — executable, 81 bytes.
- `/data/VantourerDisplayBridge/services/VantourerDisplayBridge/log/run` — executable, 56 bytes.
- `/data/VantourerDisplayBridge/services/VantourerDisplayBridge/log/` — directory.

The exact contents were subsequently read from the Pi and copied into the repository under `pi-snapshot/services/VantourerDisplayBridge/`:

- `run` executes `python3 /data/VantourerDisplayBridge/src/gatt_server.py` and redirects stderr to stdout.
- `log/run` executes `multilog t s25000 n4 /var/log/VantourerDisplayBridge`.

The original Pi listing showed both scripts as executable. GitHub's file snapshots preserve their text, but the executable permission must be set explicitly when installing/restoring them. The log-directory rename on the reference Pi is complete: the former `/data/log/VictronBLE` directory is now `/data/log/VantourerDisplayBridge`, and all three log scripts use `/var/log/VantourerDisplayBridge`. On this system, `/var/log` is a symlink to `/data/log`, so both paths address the same directory. The project root `/data/VantourerDisplayBridge` was listed and contained `ReadMe.md` (222 bytes), `services/`, `setup` (103 bytes), `src/`, and `version` (6 bytes). The recursive listing of `/data/VantourerDisplayBridge/src` (provided Nov 20, 2026) confirms:
- `gatt_server.py` — 7,367 bytes, modified Nov 20 at 11:05; this is the active source path referenced by the runit `run` script.
- `gatt_server_backup.py` — 6,912 bytes, modified Nov 20 at 10:54.
- `gatt_server_v0.3.6.py` — 7,367 bytes, modified Nov 20 at 11:05. Likely a naming/version-control mistake that reused the ESP32 firmware version `v0.3.6`; this is a user-suggested explanation, not yet verified by comparing file contents.
- `__pycache__/gatt_server.cpython-312.pyc` — compiled Python cache, 14,256 bytes.

The two 7,367-byte Python files have matching sizes and timestamps, but their contents have not yet been compared; do not assume they are identical. The backup is also not yet inspected. The active source `/data/VantourerDisplayBridge/src/gatt_server.py` was read in full from the Pi on Nov 20, 2026 and copied verbatim to `pi-snapshot/src/gatt_server.py` in GitHub. It implements the BLE GATT service/advertisement and currently sends the test notification `Hallo vanaf Raspberry Pi` every two seconds after `StartNotify`; received ESP32 writes are only printed to stdout. There is no TCP/Node-RED integration in this captured active source. The backup and `gatt_server_v0.3.6.py` have not yet been read or compared. No claim is made that a clean installation currently works.

## Node-RED / TCP — test completed, integration pending

Reported test environment:
- Raspberry Pi 3B+ with Venus OS 3.85.
- Test Pi IP: `192.168.1.26`.
- Node-RED accessed at `https://192.168.1.26:1881`.
- `node-red-contrib-tcp-client2` installed.
- Node-RED TCP server tested on port `5005`.
- A persistent TCP connection was tested in both directions using PuTTY / `nc` and a Node-RED Function node.

This proves the Node-RED TCP test path works. It does **not** prove that the Python BLE bridge is connected to Node-RED yet.

## Bluetooth system interaction — important reported finding

During development, `vesmart-server` was stopped because it interfered with the ESP32 BLE scan/discovery. After it was stopped, the ESP32 could find and connect to the Pi GATT server. VictronConnect was reported to remain usable while `vesmart-server` was stopped.

**Clarification from the user (Nov 20, 2026):**
- On the reference Pi, `vesmart-server` was **stopped only**; it was not disabled persistently.
- Because it was not disabled, it starts again after a reboot. The BLE conflict therefore returns after reboot unless the service is stopped again.
- A persistent disable/handling mechanism still needs to be implemented and version-controlled in this project's GitHub repository, then tested. It has not yet been implemented.
- Whether this is also necessary on other Venus OS versions is unknown. The user expects that to be established only after a Venus OS update and subsequent testing.

Implementation and validation still required:
- Determine the safest supported way to keep `vesmart-server` from interfering after reboot, and implement that behavior in the project (not as an undocumented manual step).
- Verify side effects, including VictronConnect and other Venus OS functionality, before making persistent changes.
- Re-test after reboot.
- Re-evaluate behavior after a Venus OS update; do not assume the same workaround is needed on every version.

Do not silently omit this finding from the SetupHelper analysis. Do not blindly disable the service in an installer before the required behavior and side effects are validated.

### Runtime inventory from reference Pi (Nov 20, 2026)

Read-only checks on the reference Pi returned:

- Python: `Python 3.12.15`.
- `dbus`: import succeeds; module path `/usr/lib/python3.12/site-packages/dbus/__init__.py`.
- `dbus.mainloop.glib`: import succeeds.
- `gi`: import succeeds; module path `/usr/lib/python3.12/site-packages/gi/__init__.py`.
- `GLib`: import succeeds; reported GLib major/minor version `2.78`.
- The Bluetooth daemon is running as PID 711: `/usr/libexec/bluetooth/bluetoothd -E -f /etc/bluetoo...` (the process listing truncated the config-file argument).
- Daemon executable exists at `/usr/libexec/bluetooth/bluetoothd` (930,428 bytes; timestamp shown as Oct 22 16:48).
- `bluetoothctl` and `btmgmt` are available at `/usr/bin/bluetoothctl` and `/usr/bin/btmgmt`.
- `command -v bluetoothd` returned no path because the executable is not in the command search path under that name.
- System D-Bus lists `org.bluez`, confirming BlueZ is registered on the system bus.
- `bluetoothctl list` reports one default controller: MAC address `43:45:C0:00:1F:AC`, name `Vantourer`.
- `bluetoothctl show` reports the controller as public, powered/on, discoverable, and not pairable; alias `Vantourer`; controller name `BlueZ 5.72`.
- The controller reports both roles: `central` and `peripheral`.
- The controller's UUID list includes the project's custom service UUID `8f7a0001-6d5b-4c3a-9e2f-1a0b2c3d4e5f`, plus standard Bluetooth profiles. This is an observation from the command output; do not infer from it alone that the ESP32 is currently connected.
- Advertising capabilities: 1 active instance out of 4 supported; supports TX power, appearance, and local-name includes; maximum advertising and scan-response lengths are both 31 bytes.
- Discoverable timeout is 0 (no timeout shown); discovery scan is currently inactive (`Discovering: no`).
- BlueZ daemon version: `5.72`, obtained by running `/usr/libexec/bluetooth/bluetoothd --version`.
- Full daemon command line read from `/proc/711/cmdline`: `/usr/libexec/bluetooth/bluetoothd -E -f /etc/bluetooth/ble.conf`.
- The complete contents of `/etc/bluetooth/ble.conf` were read. Active (uncommented) settings in `[General]`:
  - `ReverseServiceDiscovery = false`
  - `Privacy = device`
  - `ControllerMode = le`
- Other displayed settings in that file are commented examples/default references, including `EnableLE` and `AttributeServer`; they are not active settings in this configuration file.
- `/service/VantourerDisplayBridge`: reported `up`, PID 20694, uptime 27805 seconds at the time of the check.
- `/service/vesmart-server`: reported `down 30099 seconds, normally up`. This confirms it was currently down while its runit configuration says it is normally up. The user has clarified that it was manually stopped, not persistently disabled; it is expected to start again after reboot.

Still to identify: the actual BlueZ daemon executable/package/version and how it is exposed on this Venus OS image. Do not infer its absence from the failed `bluetoothd --version` command.

## Versions and naming

- ESP32 project: `VictronDisplay7`, version `v0.3.6` (VS Code project only).
- Python bridge version marker: `v0.1d`.
- Node-RED test flow: no version recorded.
- SetupHelper package: no release recorded.
- Repository: newly created; initial documentation baseline only.

Naming discrepancy:
- Project and service use `VantourerDisplayBridge`.
- README previously began with `VictronBLE`.
- Log path `/data/log/VantourerDisplayBridge` was found.
- It is not yet known whether the old log name is still referenced by active service/configuration code.

## Temporary tests — do not ship as production behavior by default

- Periodic Pi notification: `Hallo vanaf Raspberry Pi`.
- ESP32 write test: `Hallo vanaf ESP32`.
- Node-RED Inject/Function fake telemetry (test label, counter, 13.4 V, -2.5 A, SOC 85).
- TCP echo response: `Ontvangen door Node-RED`.
- Manual `nc` and PuTTY testing.

These were test aids. They must be removed, gated, or replaced when production data handling is implemented.

## Investigated but not selected

- MQTT as the display transport was not selected.
- Alternative Node-RED BLE packages, including Epi Bluetooth, were investigated but not selected.
- Existing Python BLE GATT server remains the proven BLE foundation.

### External research: `vesmart-server` and newer Venus OS (Nov 20, 2026)

Upstream Victron issue [#1587](https://github.com/victronenergy/venus/issues/1587) documents an older keep-alive behavior that could disconnect BLE devices indiscriminately. The issue says the per-device behavior was changed for the v3.80 release line. Follow-up [#1666](https://github.com/victronenergy/venus/issues/1666) identified defects in the first 0.5.16 implementation and was closed on Sep 14, 2026. Venus OS 3.85 was released on Oct 22, 2026.

This does not establish which `vesmart-server` package version is installed on the reference Pi, nor prove that the specific BLE discovery/connection issue previously observed by the user is resolved. Do not assume the older mass-disconnect bug explains that observation. Do not automatically stop, disable, patch, or replace `vesmart-server`. First identify the installed version and reproduce the exact issue on a separate test device. Any later compatibility action must be reversible and tested for VictronConnect/VE.Smart side effects.

### Initial SetupHelper package scaffold (Nov 20, 2026)

A first package scaffold has been committed on branch `setuphelper-package` (commit `f9fecd22eabf76bc1057c694ded43b5cec56f7d2`). The `main` branch has not received these package files.

Files added at the repository root:
- `setup` — executable standard SetupHelper v9.7 entry point.
- `version` — `v0.1d`.
- `gitHubInfo` — provisional `Alfa1750:setuphelper-package`.
- `ReadMe.md`.
- `src/gatt_server.py` — based on the captured active BLE GATT source, with the periodic `Hallo vanaf Raspberry Pi` test-notification timer removed.
- `services/VantourerDisplayBridge/run`.
- `services/VantourerDisplayBridge/log/run`.

The three shell entry scripts were assigned executable Git mode `100755`. The service scripts use the observed Python source path and canonical bounded log path.

**Not yet release-ready:** the GATT source has not been runtime-tested after removal of the test timer. On `setuphelper-package`, the setup script now preflights Python 3, D-Bus/GLib bindings, BlueZ D-Bus, adapter interfaces and powered state, and `multilog`; shell syntax checks passed locally. A local harness with a mocked SetupHelper include exercised install success, preflight failure, uninstall, and PackageManager `CHECK` routing; this tests control flow only, not the actual Venus OS helper or a Pi. The log service creates its directory before starting multilog, and a GitHub Actions static-check workflow has been added. The latest run for branch head `4b7efa9d52ed8c77e9b6beba3f5c1d0549d5252f` completed successfully; all seven substantive workflow steps passed, including mocked SetupHelper control-flow scenarios for install success, preflight failure, uninstall, PackageManager `CHECK`, and the interactive prompt. This is static/mocked testing, not a live Venus OS installation. Persistent handling of the `vesmart-server` conflict remains unresolved; install/update/uninstall/reboot behavior has not been tested on a clean test Pi. The repository is private, which prevents the unauthenticated GitHub archive/raw download path used by SetupHelper PackageManager from accessing this branch. The `gitHubInfo` value is therefore provisional.

No Raspberry Pi files, services, settings, or processes were changed. No Node-RED flow or TCP integration was added.

## Remaining implementation work

### Phase 1 — SetupHelper (do this first)

1. Capture the exact active Pi project and SetupHelper package files.
2. Complete and review the package structure, setup script, version, and gitHubInfo.
3. Identify all runtime dependencies and OS/BlueZ assumptions.
4. Verify the `vesmart-server` conflict, safe handling, side effects, and reboot behavior.
5. Implement complete SetupHelper install/update/uninstall behavior for the current BLE bridge.
6. Test upgrade/reinstall, removal/rollback, service startup after reboot, and bounded logging.
7. Validate the package on a separate clean test Pi. Do not use the only working reference Pi as the first installer test.

### Phase 2 — Node-RED/TCP (only after Phase 1 passes)

1. Implement the persistent TCP client in the Python bridge.
2. Define and document the bidirectional message protocol.
3. Connect Node-RED messages to BLE notifications and BLE writes to Node-RED.
4. Export and document the final Node-RED flow separately from SetupHelper.

### Separate work

- Capture ESP32 source/version separately.

## Safety

The current reference Pi is valuable and must remain untouched until a verified backup is made. Do not delete, rename, overwrite, stop, disable, install, or reconfigure anything on it as part of this repository setup.


### Python source comparison (inspected Nov 20, 2026)

The user ran a byte comparison on the reference Pi between the active `src/gatt_server.py` and the two other Python files:

- `gatt_server_v0.3.6.py` is **byte-for-byte identical** to the active `gatt_server.py` (`cmp -s` returned identical). It is not a distinct implementation. Its filename should not be treated as evidence that the Python bridge has version `v0.3.6`; that version belongs to the ESP32 project.
- `gatt_server_backup.py` differs from the active file only in the test-notification additions shown by the user's `diff -u` output:
  - The active file initializes `self.notify_timer_id = None`; the backup does not.
  - The active `StartNotify()` starts a two-second GLib timer; the backup does not.
  - The active file defines `send_test_notification()`, which sends `Hallo vanaf Raspberry Pi`; the backup does not.
- No other differences appeared in the supplied unified diff. This establishes that the backup retains the same BLE structure while omitting the periodic test notification code.
- The `md5sum` command was included in the user's terminal output, but its resulting checksum lines were not included in the pasted output. No checksum values are recorded.

The active `gatt_server.py` remains the file used by the runit service and is already captured as `pi-snapshot/src/gatt_server.py`. The `v0.3.6` duplicate does not need a separate source snapshot. The backup file's complete contents have not yet been captured into GitHub; preserve it as a historical reference only if/when its exact contents are copied from the Pi. Do not substitute it for the active source without an explicit decision.


### Active and persistent runit service locations (checked Nov 20, 2026)

The user ran read-only directory listings and a service status check on the reference Pi:

- Active runit service directory: `/service/VantourerDisplayBridge`.
  - Contains `run` (81 bytes, executable), `log/`, and `supervise/`.
- Persistent service directory: `/opt/victronenergy/service/VantourerDisplayBridge`.
  - Contains `run` (81 bytes, executable) and `log/`.
  - No `supervise/` directory was listed there.
- `svstat /service/VantourerDisplayBridge` reported `up`, PID 20694, uptime 28171 seconds at the time of this check.
- Both active and persistent directories therefore exist, and both list an executable `run` file of the same size. The output did **not** compare the contents or establish whether the active directory is a symlink or a copy of the persistent directory. Do not infer that the two `run` files are identical from equal file sizes.
- The `supervise/` directory is present in the active service directory; this is consistent with runit supervision state being maintained for the active service. Its absence from the persistent directory listing is not itself an error.
- Next verification, if needed: inspect `ls -ld` for both paths and compare the two `run` and `log/run` files with `cmp` or `md5sum`. This can be done read-only; do not modify service files or restart the service.


### BLE client discovery and pairing observations (user-reported, Nov 20, 2026)

- In the LightBlue app, the user could see the custom GATT UUIDs only after connecting to the Pi's BLE device `Vantourer` using a PIN.
- The ESP32, by contrast, was able to connect directly to `VantourerDisplayBridge` without first pairing through LightBlue.
- This records the observed behavior of those two clients. It does not establish that the GATT service or UUIDs are technically hidden until pairing; that may also depend on LightBlue's discovery/display behavior or the security configuration.
- Do not treat PIN pairing as a required prerequisite for the ESP32 connection unless later tests establish that requirement.


### Active versus persistent runit service comparison (checked Nov 20, 2026)

The user inspected both service directory types and compared the service scripts on the reference Pi:

- `ls -ld /service/VantourerDisplayBridge` reports a normal directory (`drwxr-xr-x`), not a symlink.
- `ls -ld /opt/victronenergy/service/VantourerDisplayBridge` also reports a normal directory (`drwxr-xr-x`), not a symlink.
- `cmp /service/VantourerDisplayBridge/run /opt/victronenergy/service/VantourerDisplayBridge/run` returned exit code 0: the two `run` files are byte-for-byte identical.
- `cmp /service/VantourerDisplayBridge/log/run /opt/victronenergy/service/VantourerDisplayBridge/log/run` returned exit code 0: the two `log/run` files are byte-for-byte identical.
- Thus, the active and persistent service directories are separate directories, while their `run` and `log/run` scripts are identical. The active directory also contains `supervise/`, which was not listed in the persistent directory.
- No files or service state were changed by these checks.


### SetupHelper service-copy mechanism verified (Nov 20, 2026)

The upstream SetupHelper v9.7 `ServiceResources` implementation was inspected and documented in `docs/SETUPHELPER_V9.7_REFERENCE.md`. The reference Pi's separate active/persistent service directories and matching `run` and `log/run` files are consistent with that implementation. No changes were made to the reference Pi.


### Project-owned log directory naming (Nov 20, 2026)

The previous log directory basename `VictronBLE` was an unsuitable name because it could imply an official Victron application. The project-owned name is `VantourerDisplayBridge`.

- The canonical service snapshot `pi-snapshot/services/VantourerDisplayBridge/log/run` writes to `/var/log/VantourerDisplayBridge`.
- The reference Pi has now been updated: the old log directory was renamed, and the project source, persistent service, and active service log scripts all use the new name.
- On the reference Pi, `/var/log` is a symlink to `/data/log`; the configured `/var/log/VantourerDisplayBridge` destination therefore resolves to `/data/log/VantourerDisplayBridge`.
- The ESP32 was subsequently started and the user observed new periodic `Pi -> ESP32: Hallo vanaf Raspberry Pi` records appearing in the renamed `current` log. This verifies that the new logger destination receives live records.
- Log retention is bounded by the active `multilog t s25000 n4` configuration: each current log is rotated at approximately 25,000 bytes; when rotation produces four old log files, the oldest is deleted. In steady state this leaves at most three rotated files plus `current` (approximately 100 kB total log data, subject to line-boundary overshoot).


### Log directory rename completed on reference Pi (Nov 20, 2026)

The user completed the legacy log-directory rename on the reference Pi in a controlled sequence. This section supersedes earlier statements in this document that the live Pi had not yet been changed or that the log path was still unresolved.

Verified facts from the user's terminal output:

- `/var/log` is a symbolic link to `/data/log`; both path spellings address the same underlying directory.
- The old directory `/data/log/VictronBLE` was renamed to `/data/log/VantourerDisplayBridge`. The existing multilog files were retained.
- Before editing, backups of all three log scripts were created under `/root/VantourerDisplayBridge-backup/`:
  - `run-project`
  - `run-persistent`
  - `run-active`
- The log service was stopped through its runit control FIFO with `printf d > /service/VantourerDisplayBridge/log/supervise/control`. The `sv` command was not present in the command path.
- The following three `log/run` files were updated and individually checked. All now execute `multilog t s25000 n4 /var/log/VantourerDisplayBridge`:
  - `/data/VantourerDisplayBridge/services/VantourerDisplayBridge/log/run`
  - `/opt/victronenergy/service/VantourerDisplayBridge/log/run`
  - `/service/VantourerDisplayBridge/log/run`
- The log service was restarted through its runit control FIFO with `printf u > /service/VantourerDisplayBridge/log/supervise/control`.
- BusyBox `ps` then showed PID 31388 running `multilog t s25000 n4 /var/log/VantourerDisplayBridge`.
- The renamed log directory contained the previous rotated files, `current`, `lock`, and `state`. The tail of `current` showed historical test notifications `Pi -> ESP32: Hallo vanaf Raspberry Pi` and the message `ESP32 heeft notifications uitgeschakeld`.
- Immediately after the logger restart, the `current` file was still 13,826 bytes. A subsequent ESP32 test produced a continuing stream of new `Pi -> ESP32: Hallo vanaf Raspberry Pi` lines in the renamed log, confirming that new records are appended after restart.
- An earlier process check found no running `gatt_server.py` process. Do not infer that the BLE server is currently running from the presence of old test messages in the log.

The active and persistent service scripts were not changed by this operation; only their respective `log/run` files were changed. The project snapshot in GitHub already contains the new log path. The reference Pi remains a development system; this operation does not establish clean-install or reboot acceptance.


---

## Development update — Node-RED/TCP and BLE test progress (Nov 23, 2026)

This dated update records later test progress and must be read alongside the earlier phase plan above. It does not retroactively change the earlier acceptance criteria for a clean SetupHelper installation.

### Node-RED → Pi → ESP32 test path — verified

- The Pi TCP listener and Node-RED TCP client test use port `5005`.
- The Node-RED flow sends newline-delimited JSON. The JSON object is stringified before the newline delimiter is appended.
- The flow stores the current TCP client connection identifier from the TCP node's `connected` event. This connection-specific identifier is used as `msg.topic` for writes back to that client; it is not a fixed IP address.
- A test payload containing a counter, voltage, current, and SOC was sent from Node-RED through the Pi TCP bridge and BLE notifications to the ESP32.
- The ESP32 received the payload and its counter incremented. The user confirmed the test worked without recurring Node-RED debug errors.
- This test flow correction is recorded as Node-RED flow version `v0.1.3`. Node-RED flow versioning remains independent of the Pi package version and ESP32 firmware version.

### ESP32 → Pi → Node-RED return path — partially verified

- The Pi log has shown the ESP32 BLE write being received by the Pi.
- The Pi log also showed the payload being forwarded toward the Node-RED TCP connection (17 bytes in the observed test).
- This proves the BLE write reached the Pi and the Pi attempted/recorded forwarding over TCP.
- It does **not yet prove** that the message appeared in a Node-RED Debug node. That final observation remains an open test.

### Remaining work from this test step

1. Run a controlled ESP32-to-Node-RED test using a counter or short text message.
2. Confirm the received message in a Node-RED Debug node and record the exact observed payload.
3. Keep the existing BLE GATT service and characteristic UUIDs and the BlueZ/D-Bus/GLib implementation; do not replace the proven BLE foundation without a concrete reason.
4. Continue to keep Node-RED flow exports/versioning separate from the SetupHelper package.
5. Do not treat this communication test as proof that a clean SetupHelper installation, update, uninstall, or reboot acceptance test has passed.

### Development environment and safety

- The test Pi was used for the communication test; the working camper/reference Pi must not be modified unless explicitly authorized.
- The `vesmart-server` was manually stopped for the BLE test only. It was not persistently disabled; do not assume the workaround survives a reboot.
- Venus OS logs use UTC. The user's local time is Netherlands time.
- On the BusyBox Venus OS environment, use `svstat /service/<name>`, `svc -d /service/<name>`, and `svc -u /service/<name>` where appropriate. The `sv` command is not available on the observed system.


## New design decision — JK-BMS monitor-only package (Nov 25, 2026)

**Chosen direction; not implemented yet.** We will create a new GitHub repository, separate from the existing VantourerDisplayBridge repository, for a Venus OS JK-BMS battery-monitor-only service.

The code and methods required for communication with JK-BMS and for protocol handling, parsing, and reading telemetry will be studied and selectively reused/adapted from the upstream GitHub `dbus-serialbattery` repository. We will not simply install or fork the full package unchanged: the new project is to be deliberately reduced to the necessary monitor functionality.

### Scope and exclusions
- Read and expose supported monitoring data (e.g. battery voltage/current, SOC, cell voltages and temperatures).
- Use a minimal D-Bus battery-monitor service.
- No charge/discharge control, regulation, CVL/CCL/DCL implementation, or control-oriented limit/flag publishing that could cause Venus OS/systemcalc or MPPTs to enter BMS-controlled mode.
- The goal is that the JK-BMS monitor is observational only and cannot influence charger operation. This is an explicit design requirement to be verified experimentally and by source review, not a guarantee before testing.

### Planned development sequence
1. Select the name and create the new repository directly via the GitHub connection.
2. Inspect upstream `dbus-serialbattery` source and identify the JK-BMS communication and telemetry portions needed; review license and attribution requirements.
3. Define a minimal read-only D-Bus service/interface for monitor data.
4. Implement the separate monitor package by selectively adapting necessary upstream methods/scripts.
5. Review the code and D-Bus output for control-related properties/flags and remove any not strictly needed for monitoring.
6. Test on a separate test system: telemetry correctness, disconnect/reconnect, service startup/shutdown and failure behavior.
7. Verify specifically that the service does not cause MPPT BMS-controlled mode or otherwise control charging/discharging.
8. Only after review and testing, prepare installation steps. No camper/reference Pi changes, installs, service restarts, builds or live tests without explicit user approval.

This work is separate from VantourerDisplayBridge's BLE display bridge and does not change its current architecture or implementation.


## Venus OS GUI v1 white-screen fix — verified on test Pi (Nov 25, 2026)

**Verified fix on the test Raspberry Pi (raspberrypi2), Venus OS 3.85. The camper Pi has not yet been changed.**

After uninstalling dbus-serialbattery and rebooting the test Pi, GUI v1 displayed a white/blank screen while GUI v2 remained usable. Investigation found six battery-related QML files containing the incompatible QtQuick import `import QtQuick 1.1`. The tested correction was to replace that import with `import QtQuick 2` in all six files and restart the GUI service.

Files changed:
- `/opt/victronenergy/gui/qml/PageBattery.qml`
- `/opt/victronenergy/gui/qml/PageBatteryCellVoltages.qml`
- `/opt/victronenergy/gui/qml/PageBatteryParameters.qml`
- `/opt/victronenergy/gui/qml/PageBatterySettings.qml`
- `/opt/victronenergy/gui/qml/PageBatterySetup.qml`
- `/opt/victronenergy/gui/qml/PageLynxIonIo.qml`

The user ran the following on the test Pi:

```sh
mount -o remount,rw / 2>/dev/null || true
QML=/opt/victronenergy/gui/qml
for f in PageBattery.qml PageBatteryCellVoltages.qml PageBatteryParameters.qml PageBatterySettings.qml PageBatterySetup.qml PageLynxIonIo.qml; do
    if [ -f "$QML/$f" ] && grep -q '^import QtQuick 1\\.1$' "$QML/$f"; then
        cp -a "$QML/$f" "$QML/$f.before-qtquick-fix"
        sed -i 's/^import QtQuick 1\\.1$/import QtQuick 2/' "$QML/$f"
    fi
done
svc -t /service/gui
```

**Observed result:** all six files were reported as changed; the GUI service was restarted without an error shown, and the user confirmed that GUI v1 returned and the screen was working again. This directly verifies the correction on that test Pi. It does not independently prove the root cause beyond the successful correction, nor establish that all Venus OS versions require it.

Each changed file has a same-directory rollback copy named `.before-qtquick-fix`. To apply the same correction to the camper Pi later, first inspect its Venus OS version and the imports in the six files; only apply the replacement where `QtQuick 1.1` is present. Make backups before changing files and restart the GUI service after the replacements. Do not assume the test Pi's files or backups are identical to the camper Pi.


## Clean test-Pi reset procedure after dbus-serialbattery removal (Nov 26, 2026)

This is the documented, repeatable procedure used to establish a clean baseline before testing JK-BMS-Monitor. It contains only the commands used in this procedure; the unsupported `sv` command and other improvised checks are excluded.

### 1. Uninstall dbus-serialbattery

Run:

```sh
bash /data/apps/dbus-serialbattery/uninstall.sh
```

At the prompt to delete installation/configuration/logs, answer `y`. At the prompt to disable `overlay-fs`, answer `n` so the shared overlay-fs is retained.

### 2. Reboot

```sh
reboot
```

### 3. Verify removal after reconnecting

```sh
ls -la /data/apps/
dbus -y
ls -d /service/dbus-serialbattery.* /service/dbus-blebattery.* /service/dbus-canbattery.* 2>/dev/null
ls -l /data/conf/serial-starter.d/dbus-serialbattery.conf
```

Expected: `/data/apps/` contains only the retained `overlay-fs` app; `dbus -y` does not show the removed battery driver; no matching service directories are listed; the serial-starter config file is absent (the final `ls` reports that it cannot find the file).

### 4. Correct the GUI v1 QtQuick imports

After uninstalling dbus-serialbattery, GUI v1 may show a blank screen. On the verified test Pi, the correction was to change `import QtQuick 1.1` to `import QtQuick 2` in the six listed files under `/opt/victronenergy/gui/qml`, creating rollback copies, then restarting the GUI service:

```sh
mount -o remount,rw / 2>/dev/null || true
QML=/opt/victronenergy/gui/qml
for f in PageBattery.qml PageBatteryCellVoltages.qml PageBatteryParameters.qml PageBatterySettings.qml PageBatterySetup.qml PageLynxIonIo.qml; do if [ -f "$QML/$f" ] && grep -q '^import QtQuick 1\\.1$' "$QML/$f"; then cp -a "$QML/$f" "$QML/$f.before-qtquick-fix"; sed -i 's/^import QtQuick 1\\.1$/import QtQuick 2/' "$QML/$f"; echo "Aangepast: $f"; else echo "Geen wijziging nodig: $f"; fi; done
svc -t /service/gui
```

The user confirmed on the test Pi that this command restored GUI v1. This is a verified correction on that Pi, not a universal claim about every Venus OS release. Keep `overlay-fs`; do not uninstall it as part of this cleanup.


## Node-RED live-data flow snapshot — Dec 1, 2026 (reported working)

The user supplied the complete Node-RED export of the working flow `BLE echte data test`. The export is preserved verbatim at `node-red/flows/BLE-echte-data-test-2026-12-01.json` on `main`. This is a snapshot of the flow as supplied, not a reconstruction.

### Confirmed by the supplied flow export and user test report
- MQTT In node `alle accus` subscribes to `N/b827eb14d4ec/system/0/Batteries`, QoS 2, using the broker `192.168.1.113:8883` with TLS config `Victron TLS`.
- The payload is normalized by `Normaliseer SmartShunts + startaccu` for SmartShunt instances 293 and 294 plus starter-battery voltage; USB JK BMS instance 2 is intentionally excluded.
- TCP server `BLE TCP Server` listens on port 5005; the flow uses a remembered active TCP-client topic and newline-delimited payloads.
- The `start server once` Inject node is configured to run once on deployment/start and sends `action=open` to the TCP server.
- Its second branch runs through a 5-second Delay, then a Function node that sets topic `R/b827eb14d4ec/keepalive`, clears payload, and deletes `msg.action`, before MQTT Out. This prevents the TCP-server `open` action from being passed to MQTT Out (which previously produced `Invalid action specified`).
- The user reported the updated flow working, including telemetry reaching the ESP32. This is user-reported live validation; no independent Pi test was performed during this GitHub documentation update.

The snapshot includes broker/TLS configuration fields as exported by Node-RED. Treat the export as a development/test snapshot and review credentials or environment-specific settings before sharing it outside the project.


## Python bridge v0.1e — BLE RX to Node-RED TCP (Dec 1, 2026)

- Direct GitHub change on `main`; Python bridge version marker raised from `v0.1d` to `v0.1e` to preserve the earlier snapshot.
- `pi-snapshot/src/gatt_server.py` now queues received BLE RX writes and forwards them over a separate reconnecting TCP worker to `127.0.0.1:5005`, adding newline framing.
- This uses the existing BLE GATT RX characteristic and the existing Node-RED TCP-server test endpoint. No new protocol or transport was created.
- Live test, deployment, Pi service changes, build/flash and hardware operation have **not** been performed. The user controls these.
- Initial validation target: the existing ESP32 greeting `Hallo vanaf ESP32` should appear in the Node-RED Debug node `TCP inkomend` after the TCP connection is established.
- Scope is strictly BLE RX -> Python -> TCP -> Node-RED. No MQTT writes or inverter control.
