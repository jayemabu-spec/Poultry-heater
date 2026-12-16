# Low-cost automatic water tank pump controller: project knowledge
12 V float-switch controller with dry-run and overflow protection, manual override, and a protected pump control output.

## Status
- Phase: Done
- Last working on: Schematic and PCB are saved, fully routed and pass their electrical and design-rule checks.
- Board: 90 × 55 mm · 2 layers; Rounded corners, mains motor switching external; through-hole terminals and relay with SMD passives.
- 12 V power and protection: decided
- Tank and source float switches: planned
- Automatic and manual control: decided
- Pump control output: decided

## Parts chosen (settled; do not search again)
- Resettable input fuse: JK-mSMD075-33 (C369169) - 33 V rated 0.75 A hold PTC; input protection, not precision short-circuit protection
- Reverse polarity diode: SS14 (C2480)
- Input TVS: SMAJ18A (C19077538)
- Pilot latch relay: SRD-12VDC-SL-C (C30431) - Widely used inexpensive 12 V 30 mA relay
- Contactor coil switch: HL2310A (C7420347) - 60 V MOSFET; 12 V coil only, capped at 0.4 A design target

## Decisions (settled)
- Pump power interface: External motor-rated contactor with 12 V DC coil - Pump rating is unspecified; keeping mains and motor current off the PCB limits the board to low-voltage control.
- Manual override protection: ON/OFF/AUTO; ON still obeys both high-level and source-water interlocks - Manual operation must not defeat overflow and dry-run protection.

## Worked out
- Latch logic: Source-water and tank-high contacts are in series ahead of the selector; low-level float and pilot relay NO contact are parallel only in AUTO. Manual ON is still interlocked.
- Design boundaries: Isolated regulated 12 V supply; 12 V DC external contactor coil up to 0.4 A nominal, not a mains or pump-current output. External motor protection essential.
- Relay footprint courtyard: Closed the incomplete project-local K1 courtyard without altering pad numbers or the existing 3D model.
- PCB routing: 90 x 55 mm, two layers; all connections routed, GND pours on both sides; selected 0.45 A supply and 0.4 A coil currents are design assumptions.
- Connector markings: J1 +/− input; J5 −/+ coil; J6 left-to-right ON / COM / AUTO. External source and high floats close when safe; low float closes when low.
- Supply track widths: Power routing widened where possible to 0.5 mm; part of +12V remains 0.127 mm near C1 clearance. Current check uses 1 oz copper.

## Next steps
1. Confirm float wiring and test protection behavior with low-voltage equipment before connecting an external motor contactor
