# Interfaces

← [README](../README.md)

What crosses each boundary of the flight computer: the links, what each frame has to carry, and the
supervisor and pyro lines with their safe levels. Fields, not layouts: the bit layout of each frame is
part of the implementation. The reasons are in the [rationale](rationale.md#8-the-links-between-the-chips).

## Links

| Between | Link | Rate |
|---|---|---|
| FPGA and each MCU | SPI, FPGA master, point to point, plus a frame-trigger line | one frame each way per 10 ms |
| FPGA and each sensor | SPI, one bus per sensor (3 IMUs, 1 high-g accelerometer, 2 barometers) | every frame; the IMUs on the FPGA's external clock |
| MCUs and the ground | serial cable to the F´ GDS on the HIL host | telemetry and read-back commands |

## Frame fields

**Downlink, FPGA to all three MCUs, every frame**

| Field | Purpose |
|---|---|
| sync word | find the frame start again after a slip |
| type and interface version | refuse a mismatched build at boot |
| sequence number | the frame counter that replies are matched against |
| timestamp | FPGA time of the sample trigger; the pressure carries its own, one frame older |
| sensor data | raw readings of all six sensors and the IMU medians |
| sensor status | per-sensor flags, which IMU the median band flagged |
| supervisor state | mode, the vote result per MCU |
| interlock state | liftoff latched, time since liftoff, electronic arm, per-channel permissive, fire pulse in progress |
| pyro monitors | continuity and switch states as the FPGA reads them |
| CRC | over the whole frame |

**Uplink, each MCU to the FPGA, every frame**

| Field | Purpose |
|---|---|
| sync word, type | as above |
| echo of the input sequence number and CRC | proves which input the reply was computed from |
| flight phase | the MCU's phase; two agreeing MCUs re-arm the interlock after an FPGA reload |
| fire request, per pyro channel | two matching requests are needed to close a high side |
| channel status | self-test, F´ health, rate-group slips, the MCU's own continuity readings |
| CRC | over the whole frame |

Counters (sequence number, timestamp) are wide enough not to wrap during a powered session.

## Supervisor and pyro lines

"High" is the level every line has while the FPGA configures or reloads, so it is the safe one. Each line
has an external resistor that sets that level on its own.

| Line | Direction | Count | High means |
|---|---|---|---|
| HB, heartbeat | MCU to FPGA | 3 | (input; no toggling is a fault) |
| FPGA_OK_N | FPGA to MCUs | 1 | FPGA not ready; arming waits for it |
| MCU_RST_N | FPGA to MCU | 3 | not in reset |
| PWR_EN | FPGA to the MCU's regulator | 3 | powered |
| ARM_N | FPGA to the electronic arm | 1 | open |
| HS_N | FPGA to the high side, per pyro channel | 2 | off |
| LS | MCU to its low-side switch, per pyro channel | 6 (MCU pins) | (a pull-down at the switch: off when the MCU is unpowered) |
| pyro monitors | arm, switch and continuity circuits to FPGA | 8 | (inputs) |
| CRC_ERROR | FPGA to the external one-shot that pulses nCONFIG | 1 | upset detected; the one-shot makes one pulse |

Before cutting an MCU's power, the FPGA drives that MCU's lines low; series resistors limit back-powering.

## FPGA pin budget

| Group | Pins |
|---|---|
| Sensor SPI, 6 buses | 24 |
| Sensor interrupts and the IMU clock | 5 |
| MCU links, 3 × (SPI and frame trigger) | 15 |
| Supervisor lines | 10 |
| Pyro outputs and monitors | 11 |
| CRC_ERROR, debug UART | 2 |
| **Total** | **67** |

The board (EP2C5T144_V1.2) has 4 × 28 header positions, some of them power, ground and on-board parts; the
pin-by-pin check is in the [checklist](checklist.md).

---
*powered by logic, coffee, and many sleepless nights*
