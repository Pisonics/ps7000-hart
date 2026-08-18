# HART command set

The PS7000 implements the HART 5 universal commands plus a common-practice
subset. Anything not listed answers *command not implemented* (response
code 64).

## Universal

| Cmd | Name | Response payload |
|---:|---|---|
| 0 | Read unique identifier | 12 bytes: `254`, manufacturer ID, device type, preamble count, HART major revision, device revision, software revision, hardware revision (`<<3`), flags, device ID (3 bytes) |
| 1 | Read primary variable | PV unit code, PV (float) |
| 2 | Read loop current and percent of range | current mA (float), percent (float) |
| 3 | Read current and dynamic variables | current mA (float), PV unit, PV (float), SV unit, SV (float) |
| 6 | Write polling address | echoes the address written |
| 11 | Read unique identifier by tag | same payload as command 0 if the tag matches; **silent** if it does not |
| 12 | Read message | 24 bytes packed ASCII (32 characters) |
| 13 | Read tag, descriptor, date | 6 + 12 + 3 bytes |
| 14 | Read PV transducer information | serial (3 B), unit code, upper limit, lower limit, minimum span (floats) |
| 15 | Read output information | alarm select, transfer function, range unit, URV, LRV, damping, write protect, private-label distributor code |
| 16 | Read final assembly number | 3 bytes |
| 17 | Write message | echoes |
| 18 | Write tag, descriptor, date | echoes |
| 19 | Write final assembly number | echoes |

## Common practice

| Cmd | Name | Response payload |
|---:|---|---|
| 48 | Read additional device status | 6 device-specific status bytes — see [status.md](status.md) |

## Preamble and framing

- Response preamble: **5 bytes**
- Polling address default **0** (point-to-point; the loop current tracks PV)
- Command 11 deliberately does not answer on a tag mismatch, per specification

## Values reported by commands 14 and 15

These are derived from the instrument's own configuration rather than being
fixed constants, so they follow whatever the meter is actually set to:

| Field | Where it comes from |
|---|---|
| URV / LRV | The 20 mA and 4 mA endpoints of whichever loop is mapped to the main value. If neither loop carries the main value, the configured measuring range is reported instead. |
| Upper / lower transducer limit | The configured measuring range |
| Minimum span | 5 % of the configured range |
| Damping | The configured damping time, seconds |
| Alarm select | Follows the configured fault-current direction — **it is not fixed**. A host that assumes "high" will misread a 3.5 mA fault as a low reading. |
| Transfer function | 0 (linear) |
| Write protect | 0 (writes allowed) |

## Writes are persisted immediately

Commands 6, 17, 18 and 19 write to flash before answering. The flash write
takes tens of milliseconds, well inside the FSK response window, so no host
timeout should occur — but these are configuration operations, not something
to issue in a polling loop.
