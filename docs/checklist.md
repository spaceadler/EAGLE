# Checklist

← [README](../README.md)

What has to happen before and while EAGLE is built, in order. The design itself is settled in the
[rationale](rationale.md).

## Before the first block

- [ ] Toolchains installed and run once each: Quartus II 13.0sp1, Verilator, cocotb, Icarus Verilog,
      Yosys and SymbiYosys with a solver, the Zephyr SDK and `west`, F´ with `fprime-util` and the GDS,
      OpenRocket
- [ ] Checks on every pull request: Verilator lint, the cocotb tests, the SymbiYosys proofs, the firmware
      builds, the static analysis
- [ ] Rebuild Calisto in OpenRocket, check its apogee against RocketPy's published flight, export its flights as CSV; replace the assumed numbers of
      [rationale §3](rationale.md#3-what-a-fault-may-cost-per-flight-phase) and recompute the budgets
- [ ] Map the EP2C5T144_V1.2 header pin by pin against the 67 signals of [interfaces](interfaces.md)
- [ ] Synthesize a small test file in Quartus II 13.0sp1 for each SystemVerilog construct to be used
      (`logic`, `always_ff`, `typedef enum`)
- [ ] Port spike: F´ on Zephyr on an STM32 board and on the Raspberry Pi Pico 2; the first that runs is the MCU
- [ ] Prototype the Pico sensor emulator: an ICM-42688-P burst read answered at the bench SPI clock

## Measurements that settle open numbers

- [ ] The EP2C5's CRC check time at the chosen check clock (decides whether a reload fits the apogee budget)
- [ ] The spread of the three IMUs' sampling instants on the shared external clock
- [ ] The chosen MCU's input thresholds, reset behaviour and absolute maximum ratings (resistor sizes,
      back-powering)
- [ ] The barometer's conversion schedule against the 10 ms frame
- [ ] Fitter reports for every FPGA block (logic, registers, Fmax at speed grade C8)
- [ ] Execution time of the commanded path on the target, as a distribution and a measured maximum
- [ ] Determinism: three MCUs fed the same recorded frames for 10⁶ frames, replies compared bit for bit
- [ ] MISRA findings in F´'s generated code against hand-written code

## Build order

- [ ] `fpga/`: blocks with cocotb tests, then the formal proofs
- [ ] `firmware/`: the commanded path in SITL
- [ ] `sim/`: SITL against the reference profiles, then the emulated FlatSat
- [ ] `flatsat/`: the hardware bench, then one failover path for 299 trials, then the full campaign

---
*powered by logic, coffee, and many sleepless nights*
