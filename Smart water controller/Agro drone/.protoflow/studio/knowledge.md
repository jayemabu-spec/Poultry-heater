# Agricultural environmental monitor: project knowledge
ESP32-based environmental monitor with temperature and humidity sensing.

## Status
- Phase: Placing parts
- Last working on: Placed the components; resolving an ESP32 footprint drill and grounding defect before routing.
- Power input and 3.3 V supply: decided
- ESP32 wireless controller: decided
- Temperature and humidity sensor: decided
- Programming and controls: decided (Native USB with manual boot and reset buttons.)

## Parts chosen (settled; do not search again)
- 3.3 V LDO: AP2112K-3.3TRG1 (C51118), SOT-25 - 600 mA regulator for USB supply.
- USB-C: TYPE-C-31-M-12 (C165948) - USB-C power and USB 2.0 data.
- Wi-Fi/BLE controller: ESP32-S3-WROOM-1-N8 (C2913198), 18 x 25.5 mm module - Integrated antenna, 8 MB flash and native USB.
- temperature/humidity sensor: SHT40-AD1B-R2 (C2909890), DFN-4 - Documented I²C sensor; use four-pad no-center-pad land pattern per datasheet.

## Decisions (settled)
- Power input: 5 V USB-C, no battery charging - Selected default for a wired monitor.

## Ruled out (do not reconsider without a new reason)
- temperature/humidity sensor: SHT40-AD1F-R2 (C7461846), DFN-4 - Exact variant datasheet unavailable; do not claim its membrane characteristics.

## Worked out
- SHT40 land pattern: Sensirion SHT4x datasheet p.13 says no copper under sensor except pin pads; use NoCentralPad footprint, mark imported EP pin no-connect.
- Sensor exposure: SHT40-AD1B has no membrane per Sensirion SHT4x datasheet p.15; protect from dust and direct wetting with ventilated enclosure.
- Existing PCB: All 21 parts were outside the 95 x 70 mm outline; no traces. Initial placement saved, schematic ERC clean.
- ESP32 footprint issue: Imported footprint models 12 thermal holes as unplated/unnumbered; clearance and drill errors. KiCad alternate has 0.2 mm drills, below current 0.3 mm minimum and cannot be synced without errors.

## Next steps
1. Resolve ESP32 module footprint and sync board
2. Complete placement, antenna and sensor clearances
3. Route and verify board
