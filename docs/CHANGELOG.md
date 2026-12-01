# Changelog

## 2026-12-01 — Python bridge v0.1e
- Added a TCP forwarding worker that reconnects to Node-RED at 127.0.0.1:5005.
- BLE RX writes are queued and forwarded as newline-delimited payloads; BLE D-Bus method handling does not perform socket I/O directly.
- This is an untested development change. No live Pi, Node-RED deployment, service, or hardware was changed or tested.

## 2026-12-01
- Captured the user-reported working Node-RED BLE telemetry test flow verbatim at `node-red/flows/BLE-echte-data-test-2026-12-01.json`.
- Documented MQTT keepalive-on-start behavior (5-second delay and Function clearing `msg.action`) and reported end-to-end telemetry test success in `docs/PROJECT_STATUS.md`.
- This is a flow snapshot/documentation commit only; no Pi, Node-RED runtime, service, or hardware was modified.
