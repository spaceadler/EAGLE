# sim

← [README](../README.md)

Everything that runs without hardware ([rationale §11](../docs/rationale.md#11-hdl-and-verification)).
First the reference flight: RocketPy's Calisto example on a Cesaroni Pro75 M1670, dual deploy
([rationale §2](../docs/rationale.md#2-the-reference-rocket)). Its run replaces the assumed numbers of
[rationale §3](../docs/rationale.md#3-what-a-fault-may-cost-per-flight-phase), and its profiles, varied with
noise, wind and sensor faults, drive the rest. Then SITL: the F´ flight software on Linux against those
profiles, stepped at 10 ms per frame. Then the emulated FlatSat: the Verilator model of the FPGA exchanging
frames with three F´ channels, for the vote, failover and fire-chain tests. Nothing is written yet.

---
*powered by logic, coffee, and many sleepless nights*
