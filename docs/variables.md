# Device variables

## PV — primary variable

**The main process value**: concentration or density, whichever the instrument
is configured to report. Taken from the filtered main value, the same quantity
as Modbus register 1026.

The HART unit code follows the configured output. Read command 1 or 3 to get
the unit code alongside the value rather than assuming it — the same instrument
can be set to report density in g/cm³, mass or volume concentration in percent,
Baumé, or solids in g/L, and a host that assumes one will be wrong by roughly
100× the day someone changes it on the panel.

## SV — secondary variable

**Probe temperature in °C** (HART unit code 32), measured by the PT1000 in the
sensor assembly.

Check bit 4 of the device status byte, or byte 4 of the command 48 response,
before trusting it: a failed probe RTD is reported there rather than by an
obviously wrong temperature.

## There is no TV or QV

Only two dynamic variables are published. The instrument measures a good deal
more — entrained-gas index, signal quality, energy and filtered energy,
per-loop currents and percentages, averaging counts, board and MCU
temperatures — but those are available over
[Modbus](https://github.com/Pisonics/ps7000-modbus), not HART.

If your control strategy depends on the gas index (to distinguish "more
bubbles" from "more solids"), plan for RS485. That distinction is not
available through the HART variable set.

## Loop current and percent of range

Commands 2 and 3 report:

- **loop current** — always **loop 1**, because that is where the FSK carrier
  is modulated
- **percent of range** — the span position of *whichever loop carries the main
  value*

Those are usually the same loop, but they need not be. If loop 1 is set to
output temperature and loop 2 the concentration, the current you read is the
temperature loop's while the percentage refers to the concentration loop.
Check output assignment before treating the two as consistent.

If neither loop is assigned to the main value, the percent of range reads 0.
