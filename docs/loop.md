# Loop and wiring notes

## Loop requirements

| Item | Value |
|---|---|
| Signalling | Bell 202 FSK, 1200 bps, superimposed on 4–20 mA |
| Loop | Loop 1 only |
| Loop resistance | 230–1100 Ω |
| HART revision | 5 |
| Polling address | 0 by default (point-to-point) |
| Preamble | 5 bytes in responses |

The FSK carrier is AC-coupled onto the loop and does not shift the DC level,
so the analogue reading stays valid while HART traffic is present.

## Loop resistance is the usual first problem

If a handheld communicator cannot see the device, check the loop resistance
before anything else. Below roughly 230 Ω the FSK signal cannot develop enough
voltage to be demodulated; many DCS analogue input cards present 100–250 Ω, so
a loop that works perfectly for 4–20 mA can be silent on HART.

Adding a 250 Ω resistor in series is the standard fix.

## Point-to-point versus multidrop

At polling address **0** the loop current follows the process value — normal
point-to-point operation, and the mode to use when the 4–20 mA reading matters.

Setting a non-zero polling address with command 6 puts the device in multidrop,
where the loop current is parked and only the digital value is meaningful. Do
not do this on a loop whose analogue signal is wired into a control system:
the current will stop tracking and the control system will not be told.

## Working alongside Modbus

The instrument answers HART on loop 1 and Modbus RTU on RS485 at the same time;
they are independent interfaces onto the same measurement snapshot, so the two
cannot disagree.

Where a plant runs both, the usual split is HART for the loop-integrated value
and configuration identity, Modbus for diagnostics and history — the latter
carries considerably more:
[ps7000-modbus](https://github.com/Pisonics/ps7000-modbus).

## Commissioning order that avoids most trouble

1. Confirm 4–20 mA works and reads sensibly first. HART on a loop that is not
   yet right just adds a variable.
2. Check loop resistance is inside 230–1100 Ω.
3. Command 0 at address 0. If there is no answer, it is nearly always
   resistance or polarity, not the instrument.
4. Command 3 for a live reading, then command 48 to confirm status is clean.
5. Only then set tag and descriptor (commands 18, 17).
