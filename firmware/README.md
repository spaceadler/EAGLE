# firmware

← [README](../README.md)

The flight software: F´ on Zephyr, one binary for all three MCUs ([rationale §10](../docs/rationale.md#10-flight-software)).
The commanded path is one chain of passive components on one rate group, started by the FPGA's frame:
frame in, estimator, flight-phase machine, fire decision, reply out. It has to give the same reply bit
for bit on all three MCUs, because the FPGA compares the replies exactly. Logging and telemetry run at
lower priority. Ground commands read state back and control logging; none reaches the fire chain. The
flight-critical components follow MISRA C++:2023 and the Power of 10, with deviations recorded. The MCU is
whichever board runs F´ on Zephyr first, an STM32 board or the Raspberry Pi Pico 2
([rationale §4](../docs/rationale.md#4-three-microcontrollers-voted-2-out-of-3)). Nothing is written yet.

---
*powered by logic, coffee, and many sleepless nights*
