# BUG-1042 — Z-Wave sensor shows stale state after hub reboot

**Reported by:** Bharath Kumbarkar
**Date:** 2026-05-18

| Field | Value |
|-------|-------|
| **Severity** | High |
| **Priority** | P1 |
| **Environment** | IQ Panel build 4.7.2 · Linux (Ubuntu) hub · Z-Wave 700 series |
| **Component** | Z-Wave device state sync |
| **Related Test Case** | TC-IOT-05 |
| **Status** | Open |

### Steps to Reproduce
1. Pair a Z-Wave door/window sensor and confirm it reports **Open/Closed** correctly.
2. Open the door so the sensor reads **Open**.
3. Reboot the hub from Settings → System → Restart.
4. After reboot, observe the sensor tile while the door is still physically **Open**.

### Expected Result
After reboot, the hub re-queries device state and the tile shows **Open**, matching the physical
door position.

### Actual Result
The tile shows the **last cached "Closed" state**. It only corrects itself after the door is
manually toggled, leaving a window where the security state is wrong.

### Reproducibility
Always (5 of 5 attempts).

### Attachments / Evidence
- `zniffer-2026-05-18.log` — no state-refresh frame sent post-reboot.
- Screen recording `BUG-1042.mp4`.

### Notes
Suspected root cause: hub does not issue a `GET` for device state on startup; relies on cached
value. Recommend forcing a state poll for security sensors during boot sequence.
Workaround: manually toggle the device after reboot.
