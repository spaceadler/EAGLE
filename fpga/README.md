# fpga

← [README](../README.md)

The supervisor for the EP2C5T144C8, in Verilog (the subset of SystemVerilog that Quartus II 13.0sp1 and the
open tools both accept; [rationale §11](../docs/rationale.md#11-hdl-and-verification)). It reads the six
sensors over their own SPI buses, takes the median of the three IMUs, broadcasts one frame per 10 ms to the
three MCUs, votes 2-out-of-3 on their replies, watches their heartbeats and power-cycles an outvoted one,
and holds the electronic arm and the high side of both pyro channels behind the fire interlock
([rationale §5, §6](../docs/rationale.md#5-the-fpga-as-the-referee)). Its pin levels follow "high means
safe" ([rationale §9](../docs/rationale.md#9-high-means-safe)); the signals are listed in
[interfaces](../docs/interfaces.md). Blocks are tested with cocotb on Verilator, and the fire chain's
properties are proved with SymbiYosys. Nothing is written yet.

---
*powered by logic, coffee, and many sleepless nights*
