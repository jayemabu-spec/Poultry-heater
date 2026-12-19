# ATtiny85 poultry incubator controller: project knowledge
Temperature sensing with a DHT11 and an ATtiny85-controlled heater relay.

## Status
- Phase: Checking the design
- Last working on: The low-voltage board is routed; checking warnings and controller behavior requirements.
- Controller power: decided (External regulated 5 V, separate 12 V heater power.)
- ATtiny85 controller: decided
- DHT11 sensor: decided
- Heater relay and protection: decided

## Parts chosen (settled; do not search again)
- MCU: ATTINY85-20SU (C31540447), SOIC-8 - Requested MCU, 5 V compatible.
- Temperature and humidity sensor: DHT11 (C117051), SIP-4 - User specified; note ±2 °C typical accuracy.
- Relay: G5LE-14-DC5 (C116963), THT - Catalog rates 8 A at 30 V DC; pinout requires manufacturer datasheet verification and current stock is low.

## Decisions (settled)
- Heater load: 12 V DC, up to 2 A; separate regulated 5 V controller supply - Selected for a low-voltage controller; not for direct mains switching.

## Still open
- 5 V SPDT relay: SRD-05VDC-SL-C (C35449)

## Worked out
- Sensor accuracy and sample interval: DHT11 datasheet pp. 2-3: temperature ±2 °C typical; minimum sampling period 2 s. Insufficient alone for precision incubation; independent overtemperature cutout required.
- ATtiny85 pin assignments: Datasheet p. 2: PB0/1/2 are ISP MOSI/MISO/SCK, PB5 RESET. Keep ISP separate from heater and sensor pins.
- Unverified relay: G5LE-14-DC5 manufacturer datasheet could not be retrieved; CAD symbol indicates pins 2/5 coil, 1 common, 3 NO, 4 NC, but do not energize until confirmed. Live stock was 2.
- Sensor caveat: Sensor is mounted on board at edge, must sample chamber air away from heat; independent overtemperature cutoff in series with heater is mandatory.

## Next steps
1. Inspect routing and resolve silkscreen issues
2. Develop controller firmware and fail-off behavior
3. Document relay verification and independent cutoff requirements
