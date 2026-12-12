# flatsat

← [README](../README.md)

The bench where the flight computer is integrated and every failover path is measured
([rationale §1](../docs/rationale.md#1-a-flight-computer-that-never-flies)): the FPGA board and the three
MCU boards wired as in a rocket, a Raspberry Pi Pico emulating the sensors on the flight SPI buses (fed one
frame ahead over USB by the HIL host), e-match simulators on both pyro channels, and the host that replays
flights, injects faults and judges each trial. Faults come from outside the flight binaries: a relay on an
MCU's power, a bit flipped in an MCU's RAM through its debug probe, a link wire cut or shorted, bad values
from the emulator, an FPGA reload over JTAG, an e-match simulator open or shorted. Each failover path must
pass 299 trials in a row; about 8 paths make about 20 hours, unattended
([rationale §11](../docs/rationale.md#11-hdl-and-verification)). Nothing is built yet.

---
*powered by logic, coffee, and many sleepless nights*
