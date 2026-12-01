# v0.1.4 Recovery Investigation

**Purpose:** Preserve the research needed to recover/restore the historically implemented Pi bridge v0.1.4 behavior without restarting the investigation after a chat change.

**Status:** Read-only investigation recorded; no source recovery changes, Pi actions, builds, installations, or runtime tests performed as part of this investigation.

## Scope and goal

Investigate the historical BLE-fragmentation work around Pi bridge v0.1.4, compare it with the ESP32 receiver firmware v0.3.9, and identify a source-grounded path to restoring a working v0.1.4. The goal is not redesign or speculative rewriting. Treat v0.1.4 as a historical implementation whose cause of any observed failure remains unproven.

## Verified repository and refs

Repository: `Alfa1750/VantourerDisplayBridge`

- v0.1.3 version-bump commit: `88db9ffe22bb48b27c29fd2be772011d81b308a6` — `Set PackageManager version to v0.1.3`.
- v0.1.4 version-bump commit: `72f60c2c1585a644ba7eed61186dc1d65b47c88e` — `Bump Pi bridge package to v0.1.4 for BLE fragmentation`.
- The compare between v0.1.3 and v0.1.4 showed v0.1.4 as 25 commits ahead and 0 behind, with v0.1.3 as merge base.
- The branch `rebuild-v0.1.4-from-v0.1.3` currently points to the historical v0.1.4 commit `72f60c2c...`. It was fast-forwarded to that historical commit; **it is not an independent reconstruction**.
- A `recovery-v0.1.4` branch was also created during earlier work and points to the historical v0.1.4 commit. Do not imply that these branch refs were the original historical refs.
- Current main and other branch refs are not the target of this recovery investigation unless explicitly selected.

## Documents and source reviewed

On the target branch, the investigation has reviewed:
- `AGENTS.md`
- `docs/PROJECT_STATUS.md`
- `CHANGELOG.md`
- `docs/BLE_DISPLAY_PROTOCOL.md`
- `docs/TCP_PROTOCOL.md`
- `docs/TEST_LOG.md`
- `src/ble_framing.py`
- `src/gatt_server.py`
- `tests/test_ble_framing.py`
- `src/tcp_client.py`
- relevant commit history and diffs
- v0.1.3 versions of `src/gatt_server.py`, `src/tcp_client.py`, and `docs/TCP_PROTOCOL.md`
- ESP32 `main/user/ble_bridge/ble_bridge.c` from repository `Alfa1750/VictronDisplay7`, ref `v0.3.9-battery-display`.

## Historical v0.1.4 Pi fragmentation implementation — source facts

- BLE notification value is designed to fit the default ATT MTU 23: 20 bytes total.
- Framing header is 6 bytes; fragment payload is up to 14 bytes.
- Header fields: magic `VD` (2 bytes), framing version (1), message ID (1), fragment index (1), fragment count (1).
- Fragmentation interval constant: 10 ms.
- Theoretical maximum message size: 3570 bytes (255 fragments × 14 bytes).
- Fragments are queued in a FIFO deque and emitted one at a time through a GLib timer.
- `StopNotify` disables notifications and clears the queue.
- Sending is queued only when notifications are active; empty and oversized payloads are rejected.
- The GATT UUIDs/service are retained from the previous transport.
- The shared helper `src/ble_framing.py` is used by the GATT server.
- Queue capacity/backpressure is not explicitly bounded.
- There is no application-level acknowledgement or retransmission.

## Commit history already examined

Relevant fragmentation work includes:
- `031d34664e5f395cb0be2be0e4817b9ccadac321` — `Fragment BLE notifications for minimum ATT MTU`: introduces the queue/framing/timer path.
- Helper commit introducing the shared BLE framing helper (full SHA reviewed in prior investigation).
- Commit using the shared helper in GATT server (full SHA reviewed in prior investigation).
- Documentation commit describing the current notification-fragmentation protocol (full SHA reviewed in prior investigation).
- `c321f0be910977e1ba304b2a7a1b35fcf545d1bc` — message-ID/logging correction. The code captures the message ID, fragments with that ID, increments afterward, and logs the captured ID.
- `72f60c2c...` — final v0.1.4 PackageManager version bump; BLE-fragmentation implementation already exists in its parent history.

The exact full SHAs of the helper, GATT integration, and protocol-documentation commits should be retrieved from the commit history when continuing, rather than reconstructed from abbreviated identifiers.

## v0.1.3 comparison

- v0.1.3 GATT characteristic send path sets a byte-list value and emits one `PropertiesChanged` notification when notifications are active. It has no fragmentation.
- v0.1.4 adds the fragment queue/timer/framing path around the underlying notification mechanism.
- `src/tcp_client.py` was found identical between v0.1.3 and v0.1.4.
- The GATT service and UUIDs remain unchanged.
- v0.1.3 TCP documentation explicitly assumes payloads fit the negotiated notification; v0.1.4 documentation describes fragmentation.

## ESP32 v0.3.9 comparison

The receiver's framing structure broadly matches the Pi:
- `VD` magic
- framing version 1
- 6-byte header
- up to 14 bytes per fragment
- message ID, zero-based fragment index, fragment count
- JSON processing after complete assembly

Receiver limitations/behavior observed in source:
- assembly buffer maximum: 512 bytes, versus Pi framing's theoretical 3570-byte maximum.
- assembly timeout: 3 seconds.
- malformed, out-of-order, oversized, or incomplete assemblies are rejected.
- a new index-zero fragment starts a new assembly.
- legacy unfragmented JSON is accepted when it fits one notification.
- no application-level acknowledgement/retransmission.

**Potential capacity mismatch, not a proven fault:** a payload larger than 512 bytes could exceed ESP32 receiver capacity even though the Pi framing supports larger payloads. The actual live payload size has not been measured in this investigation.

## Test evidence and limitations

Documentation records reported transport tests:
- BLE discovery, service/characteristic discovery, notifications and BLE writes.
- Earlier ESP32 MTU-exchange work allowed a longer notification than the original 20-byte truncation limitation.
- Pi/Node-RED TCP transport tests and bidirectional test messages.
- In the v0.3.8 test milestone, Node-RED telemetry reached the ESP32 display and an ESP32 JSON write reached Node-RED through the Pi.

However:
- These earlier tests do **not** establish that the new v0.1.4 fragmenter was validated end-to-end on hardware.
- `docs/BLE_DISPLAY_PROTOCOL.md` specifically records hardware validation of application fragmentation as pending.
- Integration/recovery tests remain pending as documented in `docs/TEST_LOG.md`, including fragmentation end-to-end, disconnect/reconnect, TCP reconnect, reboot, clean SetupHelper installation, update/idempotency and clean-install acceptance.
- The test log is a record of reported test results, not a substitute for captured evidence.

## Findings so far — no root cause established

Investigated without identifying a proven fault:
- framing format and helper structure
- queue and timer lifecycle
- StartNotify/StopNotify behavior
- BlueZ notification mechanism
- TCP client comparison with v0.1.3
- ESP32 receiver compatibility (with the 512-byte capacity mismatch noted)

The Pi's `PropertiesChanged` notification mechanism was checked against official BlueZ GATT documentation and its sample server; the mechanism itself is standard. This is not evidence that every aspect of the Pi implementation is correct.

The unbounded queue and lack of ACK/retransmission are possible resilience concerns, but neither has been demonstrated to cause the reported issue.

## Next investigation step

Continue read-only reconstruction of the commit sequence surrounding fragmentation:
1. Retrieve the exact full SHAs and diffs for the helper, GATT-server integration, documentation, and message-ID correction commits.
2. Walk the history from v0.1.3 to v0.1.4 in chronological order, reviewing each commit's full diff and file scope, not only the final source.
3. Identify concurrent changes and intermediate code states, including files outside `ble_framing.py` and `gatt_server.py`.
4. Distinguish required fragmentation changes from incidental, cleanup, logging, or documentation changes.
5. Seek concrete source evidence for a defect; label hypotheses as hypotheses.
6. Only after a source-grounded candidate is identified, present a bounded recovery proposal for user approval. Do not modify code or initiate device tests without explicit authorization.

## Constraints for continuing work

- Work directly through the GitHub connection.
- Before a change, inspect repository instructions, status, changelog, exact branch/ref and file contents.
- Keep this investigation read-only unless the user explicitly authorizes changes.
- No Pi/device modifications, builds, flashing, installations, service actions, or background processes without explicit approval.
- Never claim test results that were not actually observed.
- Preserve the distinction between historical commits, newly created branches, and an independent reconstruction.

## Handoff prompt

Read this document first, then verify the exact refs and current source state on GitHub. Continue from **Next investigation step** without repeating completed investigation unless verification is needed. The objective remains to restore a historically working v0.1.4, not redesign it.


## Follow-up research — fragmentation commit sequence reviewed (2026-12-01)

The sequence around the Pi-side fragmentation implementation was retrieved from GitHub commit history and reviewed:

1. `031d34664e5f395cb0be2be0e4817b9ccadac321` — initial direct fragmentation implementation in `src/gatt_server.py`. It defined the 20-byte notification cap, 6-byte header, 14-byte payload, 10ms timer, queue and counter. Initially it built frames inline; the first message ID was incremented before use.
2. `e86ea744bf67d71478c1eaa724caf023de2f8779` — extracted `fragment_message()` into a helper.
3. `295c9ba1db500d92855c7e3d23881853cb446e82` — framing helper tests added.
4. `de0fd7092ddcf1cec7e308d41a9c889f730c3353` — GATT server refactored to use helper. This changed the first message-ID value convention: the helper receives the current ID (initially 0), then the counter advances. IDs are arbitrary byte sequence labels, and this source comparison alone does not demonstrate a receiver incompatibility.
5. `c321f0be910977e1ba304b2a7a1b35fcf545d1bc` — captures the message ID before fragment generation and uses that captured value for logging. The prior log printed the incremented counter instead of the ID actually used in frames; this is a logging correction, not an identified transport defect.
6. `06fbf8ff9f7359fe7176c654bdf25df77a95eb16` — fixes the unit-test import path to `src.ble_framing`.
7. `c97958e76d02260fdacdc101dfd0213d1c3ab9e2` — documentation wording clarifies fragment payload size.
8. `4276450ee2fd77f39402f1efea2f2281f133bf99` and `b06da70ac06b8b1794fd4d3a9467eccac41c9a99` — protocol/transport documentation.

### Static review of tests and validation boundary

- The unit tests cover helper-level single/multi-fragment construction, frame size, maximum size, and rejection of empty/oversized payloads. They do not exercise the GLib timer, queue lifecycle, D-Bus `PropertiesChanged` emission, real BlueZ notification delivery, or ESP32 assembly.
- The source-review of the final `src/gatt_server.py`, helper, and test module did not identify a proven defect in framing generation or queue/timer flow.
- The ESP32 receiver source in `VictronDisplay7` ref `v0.3.9-battery-display` checks the same magic/version, sequential index, message ID, count, 14-byte payload ceiling, and assembled-message capacity. It rejects a fragment with no payload, which the Pi helper does not generate.
- ESP32 buffer capacity (512 bytes) remains lower than Pi framing's theoretical maximum (3570 bytes); current documented compact telemetry should be comfortably below that, but an actual production payload size was not captured during this review.
- Hardware validation of fragmentation remains explicitly pending in project protocol documentation.

### Related commits in the v0.1.3 → v0.1.4 window

The full 25-commit comparison contains many commits unrelated to the fragment transport itself, including TCP test-flow newline correction and Node-RED battery-normalization/flow documentation and synthetic tests. The BLE fragmentation-specific source changes are concentrated in the sequence above. The broader v0.1.4 branch also includes the v0.3.9 Node-RED battery-display artifacts and their documentation; these should not be mistaken for changes to the BLE fragmenter.

### Conclusion at this checkpoint

No concrete defect has been established from static source comparison. The first helper refactor and the message-ID logging correction are understood, and no receiver mismatch is demonstrated. The principal evidence gap remains the absence of an end-to-end hardware test specifically for the application-fragmentation implementation and the absence of captured failure logs for the issue being investigated.
