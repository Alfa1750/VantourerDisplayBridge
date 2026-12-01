# Decisions and constraints

This log records decisions and constraints reconstructed from the development conversation. Items marked **reported** still need confirmation against the live files/system.

## D-001 — Pi is BLE Peripheral, ESP32 is BLE Central
**Status:** Reported tested  
The Raspberry Pi runs the GATT server and advertises `VantourerBridge`. The ESP32 connects as a central/client.

## D-002 — Keep the existing Python BLE GATT server
**Status:** Reported tested  
The existing Python/D-Bus/BlueZ/GLib implementation is the proven BLE foundation. Do not replace it with an alternative Node-RED BLE package without a compelling, tested reason.

## D-003 — Node-RED communicates with Python over TCP
**Status:** Chosen; TCP test proven, bridge integration pending  
A TCP server on Node-RED port 5005 was tested bidirectionally. The Python bridge must become a persistent TCP client or the roles must be deliberately redesigned and documented. Avoid adding MQTT as a second transport.

## D-004 — MQTT is not the display transport
**Status:** Chosen  
MQTT was investigated but is not the intended path for display communication. Node-RED uses Victron nodes to collect Venus OS data; it forwards the required payloads over TCP.

## D-005 — JK-BMS values are read directly by ESP32
**Status:** Chosen  
The ESP32 reads both JK-BMS devices directly over BLE.

## D-006 — Battery selection must be explicit
**Status:** Chosen  
Node-RED must allow manual choice of both batteries, only 187 Ah, or only 314 Ah. BLE disconnection must never be treated as proof of physical absence.

## D-007 — Do not require camper Wi-Fi
**Status:** Constraint  
The camper communication path must not rely on Wi-Fi.

## D-008 — vesmart-server interfered with BLE discovery
**Status:** Reported finding; persistent fix unverified  
Stopping `vesmart-server` allowed the ESP32 to find/connect to the Pi BLE server. VictronConnect remained usable according to the test. Whether the service was disabled permanently and whether this is required on all target systems remain open questions.

## D-009 — SetupHelper is the final installer
**Status:** Required project goal  
The final result must install from a clean Venus OS Raspberry Pi through SetupHelper. A manually configured development Pi alone is not an acceptable deliverable.

## D-010 — GitHub is the source of truth
**Status:** Adopted  
Source code, installer files, documentation, decisions, and test evidence are to be maintained in this private repository. Changes must be committed and tested; the reference Pi is not to be changed destructively during initial capture.

## D-011 — Keep version namespaces separate
**Status:** Required  
ESP32 project v0.3.6 is not the Python bridge version. Python bridge's observed local version marker is v0.1d. Do not rename Python files using the ESP32 version.

## D-012 — Test helpers are not production behavior
**Status:** Required  
Fake telemetry, fixed greeting messages, TCP echo, and manual test clients must be classified as test-only and not shipped as active production behavior.


## D-013 — Separate JK-BMS monitor-only D-Bus service (new project)
**Status:** Chosen design; implementation not started

Create a new, separate GitHub repository for a JK-BMS battery-monitor-only package for Venus OS. The implementation will be derived by studying and selectively reusing the relevant communication, protocol, parsing, and data-acquisition methods/scripts/programming from the upstream `dbus-serialbattery` GitHub repository (including its JK-BMS serial support). The upstream project is a source/reference for necessary methods, not a package to install unchanged.

**Strict scope:** provide battery-monitor telemetry only, through a minimal D-Bus battery-monitor service. The new package must not act as a BMS charging/discharging controller and must not publish or implement charge/discharge control limits or control requests that could cause Venus OS systemcalc or chargers to enter BMS-controlled operation.

- Retain only necessary JK-BMS communication, protocol handling, parsing, and telemetry/data processing.
- Publish monitoring data only (for example voltage, current, SOC, cell voltages, temperatures and other supported read-only measurements).
- Exclude CVL/CCL/DCL control functionality, charge/discharge regulation and control-oriented D-Bus properties/flags. Exact D-Bus surface must be reviewed before implementation.
- The objective is to avoid this monitor service influencing charger/MPPT control or setting BMS-controlled mode; this must be demonstrated by tests, not assumed.
- Create and populate the new repository through the direct GitHub connection. The repository name is to be selected before creation.
- Do not install or change anything on the camper/reference Pi during development without explicit approval. Builds, installs, service changes and live tests require the user's explicit approval.

**Planned work:** inspect the upstream source and license; map the JK-BMS communication/data paths; design the monitor-only D-Bus interface; implement a minimal independent package; review statically for control-related properties; test data reporting and connection-loss behavior on a separate test system; verify that charger/MPPT BMS-control flags do not become enabled due to the monitor service; then document results and installation procedure.


## D-014 — Initial ESP32-to-Node-RED command path via BLE RX and TCP
**Status:** Implemented in Python bridge v0.1e; test pending
Use the existing ESP32 BLE RX write characteristic and the existing Python GATT server. Queue BLE RX payloads and forward them from a separate TCP worker to the existing Node-RED TCP server on localhost port 5005, newline framed. Do not create another BLE service, UUID, protocol, or transport. This first milestone is receive-only forwarding; MQTT control and inverter switching are explicitly out of scope until the path is tested.
