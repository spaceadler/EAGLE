# EAGLE

> **E**mbedded **A**erospace **G**uidance & **L**ogic **E**ngine: a fault-tolerant sounding-rocket flight computer, a Cyclone II FPGA (EP2C5T144C8) voting three F´ microcontrollers 2-out-of-3, verified on a FlatSat.

![HDL](https://img.shields.io/badge/HDL-Verilog-blue)
![Software](https://img.shields.io/badge/Software-F%C2%B4%20on%20Zephyr-purple)
![Status](https://img.shields.io/badge/Status-Design_Study-yellow)

## Overview

EAGLE is a flight computer that has to survive its own faults and still fire a rocket's parachute charges at the right time and never at the wrong one. Three microcontrollers run the same flight software on the same sensor frames; an FPGA reads the sensors, votes on the three answers, power-cycles the one that disagrees, and holds the last safety lock on every charge. It never flies: it is built and tested as a FlatSat, its boards on a bench driven by simulated flights of a reference rocket, because a stable rocket shows nothing about failover in flight. The design is settled and written up in [docs/rationale.md](docs/rationale.md); there is no code yet.

## Architecture

```mermaid
flowchart TB
    sens["3 IMUs, high-g accelerometer,<br/>2 barometers"] -->|"6 SPI buses"| fpga["FPGA supervisor<br/>median, vote, fire interlock"]
    fpga -->|"same frame, 100 Hz"| a["MCU A<br/>F´ on Zephyr"]
    fpga -->|"same frame"| b["MCU B"]
    fpga -->|"same frame"| c["MCU C"]
```

```mermaid
flowchart TB
    a["MCU A, B, C"] -->|"replies, fire requests"| vote["FPGA: 2-out-of-3 vote<br/>and interlock"]
    vote -->|"arm, high side"| pyro["pyro channels<br/>drogue, main"]
    a -->|"low side"| pyro
```

A charge fires only when the FPGA's high side and an MCU's low side both close. The MCUs decide *when* to fire from their estimate of the flight; the FPGA decides *whether* firing is allowed at all, from simple checks on raw sensor data, and only on two matching requests. No single fault can fire a charge early.

## How it is verified

```mermaid
flowchart TB
    unit["cocotb on Verilator,<br/>SymbiYosys proofs"] --> sitl["SITL: F´ on Linux,<br/>OpenRocket profiles"]
    sitl --> emu["emulated FlatSat<br/>FPGA model, three F´ channels"]
    emu --> hw["hardware FlatSat<br/>Pico sensor emulators, fault injection"]
```

| | |
|---|---|
| **Reference rocket** | Calisto (RocketPy's documented example: 127 mm, Cesaroni Pro75 M1670, dual deploy) rebuilt in OpenRocket; its simulations exported as CSV flight profiles |
| **Failover evidence** | each failover path passes 299 consecutive trials on the bench (0.99 at 95% confidence); about 8 paths, about 20 hours unattended |
| **Fire chain** | its safety properties proved formally with SymbiYosys |

## Layout

| Folder | What goes there |
|---|---|
| [fpga/](fpga/README.md) | The Verilog supervisor: sensor reads, median, vote, interlock, with cocotb tests and formal proofs |
| [firmware/](firmware/README.md) | F´ on Zephyr for the three MCUs |
| [sim/](sim/README.md) | The reference flight, SITL and the emulated FlatSat |
| [flatsat/](flatsat/README.md) | The bench: sensor emulators, e-match simulators, fault injection, campaigns |
| [docs/](docs/README.md) | Rationale, interfaces, checklist |

## Reading list

| Source | Why |
|---|---|
| J. Balaram et al., "Mars Helicopter Technology Demonstrator," AIAA 2018, [DOI 10.2514/6.2018-0023](https://doi.org/10.2514/6.2018-0023) | Ingenuity's fault management: a hot-spare pair of lockstep MCUs switched and power-cycled by an FPGA |
| NASA Engineering and Safety Center, [Technical Bulletin 23-01](https://ntrs.nasa.gov/api/citations/20230001889/downloads/TB_23-01_Pyro%20Best%20Practices_031523.pdf), 2023 | Pyro firing circuits: staged arming, separate high-side and low-side inhibits, inhibit monitors |
| Altus Metrum, [AltOS documentation](https://altusmetrum.org/AltOS/doc/altusmetrum.html) | A flown rocket flight computer: sensors, pyro channels, apogee detection |
| [OpenRocket](https://openrocket.info/) | The simulator the reference rocket is designed in |
| R. Bocchino, T. Canham et al., "F Prime: An Open-Source Framework for Small-Scale Flight Software Systems," SmallSat 2018, [paper](https://digitalcommons.usu.edu/smallsat/2018/all2018/328) | F´ |
| G. J. Holzmann, "The Power of 10: Rules for Developing Safety-Critical Code," IEEE Computer 39(6), 2006, [DOI 10.1109/MC.2006.212](https://doi.org/10.1109/MC.2006.212) | The coding rules for the flight-critical C++ |
| L. Sha, "Using Simplicity to Control Complexity," IEEE Software 18(4), 2001, [DOI 10.1109/MS.2001.936213](https://doi.org/10.1109/MS.2001.936213) | The Simplex architecture, the idea behind the fire interlock |
| M. Cols Margenet, H. Schaub, S. Piggott, "Avionics Hardware Modeling and Embedded Flight Software Testing in an Emulated Flat-Sat," AAS 20-103, 2020, [paper](https://hanspeterschaub.info/Papers/ColsMargenet2020.pdf) | What an emulated FlatSat can and cannot replace |

---
*powered by logic, coffee, and many sleepless nights*
