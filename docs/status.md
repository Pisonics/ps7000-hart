# Status bytes and command 48

## Device status byte (every response)

Present in the second status byte of every HART response.

| Bit | Mask | Meaning on the PS7000 |
|---:|---|---|
| 7 | 0x80 | **Device malfunction** — a system or measurement error is active. Read command 48 for which. |
| 4 | 0x10 | **More status available** — the probe temperature is invalid. Read command 48. |
| 3 | 0x08 | **Loop current fixed** — the instrument is in current-loop calibration mode. The 4–20 mA output is pinned to a test value and is **not** following the process. A historian should mark this period rather than record it as data. |

Bit 3 deserves attention: without it, a host trending the analogue signal will
faithfully record a flat line during a loop calibration and treat it as a real
process condition.

## Command 48 — additional device status

Six device-specific bytes. Bytes 0–3 are the same two error words that Modbus
exposes at registers 1005 and 1004, split into bytes:

| Byte | Contents |
|---:|---|
| 0 | System error code, low byte |
| 1 | System error code, high byte |
| 2 | Measurement error code, low byte |
| 3 | Measurement error code, high byte |
| 4 | `0x01` = probe temperature invalid, `0x00` = valid |
| 5 | Reserved, reads 0 |

### Measurement error bits (bytes 2–3)

| Bit | Name | Means |
|---:|---|---|
| 0 | NOT_ENOUGH_MEMORY | Buffer allocation failed. **Value stale.** |
| 1 | NOT_ENOUGH_DATA | Too few valid frames to average. **Value stale.** |
| 2 | SENSOR_TEMPERATURE_INVALID | Probe PT1000 fault. Value still published; temperature compensation degraded. |
| 3 | CALIBRATION_DATA_INVALID | Active calibration set unusable. **Value stale.** |
| 4 | CALIBRATION_FAILURE | Lookup failed, usually because the process moved outside the calibrated range. **Value stale.** |
| 5 | FLUCTUATION | Reading noisy beyond the configured limit. Value is live — a quality hint, not a fault. |
| 6 | FAILED | Measurement cycle failed. **Value stale.** |
| 7 | SOLUBILITY_CALIBRATION_DATA_INVALID | Solubility table unusable. |

**"Value stale" means the instrument returned early this cycle** and the PV
still holds the previous frame. When any of bits 0, 1, 3, 4 or 6 is set, the
loop current has also dropped to its NAMUR NE43 alarm level, so the analogue
and digital paths agree.

Bit 5 is the one to be careful with in the other direction: FLUCTUATION means
noisy, not frozen. Treating it as a fault will suppress alarms on live but
turbulent slurry.

### System error bits (bytes 0–1)

| Bit | Name | Means |
|---:|---|---|
| 0 | AD5420_WRITE_FAIL | Could not write the current-loop DAC |
| 1 | AD5420_WRITE_NOT_CORRECT | DAC readback did not match what was written |

Either bit means the 4–20 mA output cannot be trusted. The digital PV is
unaffected — worth remembering when deciding whether to fail over to the HART
reading or to shut down.

## Alarm direction is configured, not fixed

Command 15 reports the alarm selection code, and it reflects the instrument's
own configured fault-current direction:

| Code | Meaning |
|---:|---|
| 0 | High — the loop drives to about 21 mA on fault |
| 1 | Low — the loop drives to about 3.5 mA on fault |
| 2 | Hold last output value |

Read it rather than assuming. A host configured for high alarm that meets an
instrument set to low will read a fault as a legitimate bottom-of-range value —
which on a density loop looks like clear water, and is exactly the reading an
operator is least likely to question.
