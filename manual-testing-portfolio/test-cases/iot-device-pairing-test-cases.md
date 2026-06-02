# Test Cases — IoT Smart-Home Device Pairing

Suite ID: **TC-IOT** · Domain: Smart-home hub (IQ Panel-style) · Author: Bharath Kumbarkar

Covers onboarding of devices across **Z-Wave, Zigbee, Wi-Fi, and Bluetooth** to a central hub —
the kind of end-to-end IoT testing I do day to day.

| ID | Title | Protocol | Priority | Steps | Expected Result |
|----|-------|----------|----------|-------|-----------------|
| TC-IOT-01 | Pair Z-Wave door/window sensor | Z-Wave | P1 | 1. Hub → Add Device 2. Trigger sensor inclusion 3. Wait for handshake | Sensor pairs; state (open/close) reflected live on hub |
| TC-IOT-02 | Pair Zigbee smart bulb | Zigbee | P1 | 1. Hub → Add Device 2. Power-cycle bulb to pairing mode 3. Confirm | Bulb appears; on/off and dimming controllable |
| TC-IOT-03 | Connect Wi-Fi camera | Wi-Fi | P1 | 1. Hub → Add Camera 2. Provide Wi-Fi creds 3. Confirm stream | Camera online; live video within 5s |
| TC-IOT-04 | Pair Bluetooth lock | Bluetooth | P2 | 1. Hub → Add Lock 2. Put lock in pairing mode 3. Confirm | Lock/unlock commands succeed within range |
| TC-IOT-05 | Re-pair after hub reboot | Mixed | P1 | 1. Reboot hub 2. Verify all paired devices | All devices reconnect automatically; no manual re-pair |
| TC-IOT-06 | Pairing timeout handling | Z-Wave | P2 | 1. Start inclusion 2. Do NOT trigger device | Graceful timeout with retry guidance; no hung state |
| TC-IOT-07 | Range / weak-signal behavior | Zigbee | P2 | 1. Move device near max range 2. Operate | Degraded but stable; low-signal warning shown |
| TC-IOT-08 | Remove (exclude) a device | Z-Wave | P2 | 1. Hub → Remove Device 2. Confirm exclusion | Device removed cleanly; no orphaned entry |
| TC-IOT-09 | Concurrent multi-protocol pairing | Mixed | P3 | 1. Pair Zigbee + Wi-Fi devices in parallel | Both succeed; no interference or state corruption |
| TC-IOT-10 | Log analysis on failed pair (Zniffer) | Z-Wave | P2 | 1. Force a failed inclusion 2. Capture Zniffer log | Failure root cause identifiable from protocol-level logs |

## Notes
Failed-pairing cases are analyzed with **Zniffer** / system logs to isolate connectivity, latency,
and protocol-level issues before raising a defect in JIRA.
