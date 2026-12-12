# Why EAGLE is built this way

← [README](../README.md)

This page is the reasoning behind every design decision in EAGLE, in the order the decisions depend on
each other. Each section states what was decided, then why, and what was given up for it. Numbers are
marked as *derived* (the math is shown), *cited* (see Sources), *target* or *assumption*. An assumption
stays one until the reference flight in [sim/](../sim/README.md) replaces it.

## 1. A flight computer that never flies

**Decided:** EAGLE is built and verified as a FlatSat: the flight computer's boards laid out on a bench,
wired as they would be in a rocket, and driven by a hardware-in-the-loop (HIL) host that replays simulated
flights. No rocket is launched.

**Why:** a fin-stabilised rocket flies the same way whether or not its computer survives a fault, so a
flight shows almost nothing about failover. Nobody injects a fault into a live recovery chain either. To
show that a failover path works with probability R at confidence C, with no failure allowed, takes
n ≥ ln(1 − C) / ln(R) consecutive successes (*derived*):

```text
R = 0.99, C = 0.95  →  n ≥ 298.1  →  299 clean trials per failover path
```

That is a bench campaign, never a flight test. So every flight-only part is out: no motor, no GNSS
receiver, no radio link, no airbrakes, no backup altimeter to buy. The backup altimeter still exists on
paper, as the independent unit that real rocketry would fly to cover the flight computer's own firing
hardware.

## 2. The reference rocket

**Decided:** the simulated vehicle is Calisto, the example rocket in RocketPy's documentation, rebuilt in
OpenRocket [1][2]: a 127 mm airframe on a Cesaroni Pro75 M1670 motor, with dual deploy (a drogue at apogee,
the main at 800 m above ground, as in the example). OpenRocket exports each simulated flight as CSV (time,
altitude, velocity, acceleration, events), and those files are the flight profiles the test bench replays.

**Why Calisto:** the flight computer is the project, and the rocket only has to supply realistic flight
profiles. Calisto is fully documented (geometry, masses, motor, parachutes), so it can be rebuilt exactly,
and its published RocketPy flight (an apogee of about 3.3 km above ground) checks the rebuild.

**Why OpenRocket:** a hobby-scale rocket is well inside what it models (Barrowman aerodynamics, a motor
catalogue, parachute events), and the design and every simulation are files in the repo, so anyone can
rerun them. RocketPy stays an option for a cross-check. A rocket of EAGLE's own, derived from Calisto,
comes later.

**Why dual deploy:** it gives the computer two fire decisions with different rules. The drogue must fire
inside a window around apogee; the main must not fire above its altitude and must fire before the rocket
falls much further. Most of the fault-tolerance logic is about keeping both rules through a fault.

## 3. What a fault may cost, per flight phase

The same fault is harmless in one phase and expensive in another. Two questions per phase: may a charge
fire, and how long may the computer go without sensor data?

| Phase | Charges | Budget | Basis |
|---|---|---|---|
| pad | must not fire; a fault holds the launch | unbounded | procedure |
| boost | must not fire | 8 ms without inertial data, or apogee confirmed by the barometer | *derived* for an *assumed* 10 g boost |
| coast | must not fire | 0.5 s without inertial data | *derived*, same assumptions |
| apogee | the drogue must fire within ±1.0 s | 100 ms for the fire path to fail over | *target*: a tenth of the half-window |
| drogue descent | the main must fire near its altitude | 4 s for the main's fire path | *derived* for an *assumed* 25 m/s descent |
| main, landed | no further fire | unbounded | |

The boost figure comes from dead reckoning: a gap in accelerometer data across burnout leaves a velocity
error that moves the predicted apogee time. All these numbers are recomputed from the Calisto simulations; the
structure stays.

## 4. Three microcontrollers, voted 2-out-of-3

**Decided:** three ordinary microcontrollers (MCUs) run the same flight software on the same input. An FPGA
compares their outputs every frame; two matching answers win, and the outvoted MCU is power-cycled and
brought back.

**Why not Ingenuity's pair:** NASA's Mars helicopter used two TI Hercules TMS570LC43x MCUs, each a lockstep
pair of cores that detects its own errors, with an FPGA switching to the hot spare [3]. That design was
the first choice. Hercules boards cost about $60 to $80 each from distributors [4] and are hard to get
outside the US, so it was dropped on cost and availability.

**Why three:** an ordinary MCU has no lockstep, so it cannot tell that it computed something wrong. With
two, a disagreement shows that something is wrong but not which one. With three, the FPGA can name the odd
one out. Interviews describe three computer units on SpaceX's Dragon, each two computers checking each
other, and three computers per engine on Falcon 9 [5]; how SpaceX combines their outputs is not public.

**Given up:** a lockstep core catches its own error within cycles; here an error is caught at the next
frame comparison. A bug common to all three MCUs (the same code, the same wrong apogee condition) passes
the vote unchanged. The fire interlock (section 6) exists for that case.

**Which MCU:** any part that runs F´ (section 9). The first board on which F´ runs on Zephyr takes the
slot: an STM32 board, or the Raspberry Pi Pico 2, which F´ already builds in its own CI [6]. An STM32F103
has too little RAM.

## 5. The FPGA as the referee

**Decided:** the FPGA (an Altera Cyclone II EP2C5T144C8) reads every sensor, takes the median of the three
IMUs, broadcasts one identical frame to all three MCUs, votes on their replies, watches their heartbeats,
power-cycles a faulty one, and holds the fire interlock and the high-side switch of each pyro channel.

**Why an FPGA:** it runs no software, so the bugs that hit all three MCUs cannot reach it, and its logic
stays small enough to prove properties of with a formal tool (section 11). Because it reads the sensors
and sends the same bits to every MCU, the three MCUs see exactly the same input, which is what makes an
exact comparison of their outputs fair.

**Why this FPGA:** it is the board already on the bench. A first-order estimate (not synthesized, ±50%) puts
the design at about 2,200 of the chip's 4,608 logic elements, about 48%, and at about 72% if the estimate
is 50% low.

**Its weaknesses, accepted:**

- **SRAM configuration.** The design lives in SRAM cells that a single-event upset can flip. The chip's CRC
  check reports it; the fix is a full reload from flash, which takes 47 to 61 ms (*cited* [7]) and clears
  every register, including "liftoff happened". Ingenuity's FPGA was flash-based and had no such reload [3].
  The design lives with it through three rules: apogee is confirmed by the barometer, the MCUs are never
  reset by an FPGA reload, and the interlock re-arms only when at least two MCUs agree on the flight phase
  (coast or later) for two frames in a row. A fire pulse cut short by a reload is fired again if the
  e-match still reads intact.
- **Who triggers the reload.** The corrupted logic cannot be trusted to reset itself, so a small external
  one-shot turns the CRC_ERROR pin into one pulse on nCONFIG. A plain wire would loop, because CRC_ERROR
  floats high while the chip reloads.
- **A frozen toolchain.** Quartus II 13.0sp1 is the last release that supports the Cyclone II, and it runs
  on x86 only.

## 6. Who may fire a charge

**Decided:** a charge sits between two switches, and current flows only when both close. The FPGA drives
the high side; the MCUs drive the low side, one switch each, in parallel. Arming is staged: a physical
switch connects the pyro battery on the pad, and the FPGA's electronic arm closes in coast, once liftoff is
latched, a minimum time has passed and the high-g accelerometer shows no thrust. This follows NASA's
practice for pyro firing circuits [8].

**The split:** the MCUs decide *when* to fire, from their filtered estimate of the flight. The FPGA decides
*whether* firing is allowed at all, from a few simple checks on raw data: liftoff latched, time since
liftoff, no thrust, pressure rising for N frames (for the drogue) or pressure at or above that of the main
altitude (for the main). The FPGA closes a high side only on two matching fire requests and its own
condition.

**Why:** no single fault can fire a charge early: it takes the FPGA and an MCU failing together
(one-fault tolerance, the usual standard in rocketry; NASA asks two for crewed systems [8]). The interlock
reads raw sensor data, never the MCUs' estimate, so a bug in the estimator cannot fire through it.

**The rule for its thresholds:** the interlock's conditions must be looser than the MCUs' at the right
moment, so they never block a correct fire, and impossible to meet at the wrong moment, so they always
block an early one. The margin is tested against many simulated flights.

**No ground command reaches the fire chain.** Commands read state back and control logging. A corrupted or
spoofed command cannot fire anything, and the fire chain is tested by flying simulated profiles instead.

## 7. Sensors

| Sensor | Count | Why |
|---|---|---|
| IMU, ICM-42688-P | 3 | the median of three ignores one wrong reading without having to decide which one is wrong |
| High-g accelerometer, ADXL375 | 1 | the IMUs saturate at ±16 g, which a boost can exceed; the ADXL375 reads ±200 g [9] |
| Barometer, MS5611 | 2 | apogee confirmation rests on pressure, so it gets a second source |

**Why the median and not the mean:** with at most one bad value among three, the median always lies
between the two good ones. One wildly wrong value pulls the mean off; it ends up at the top or bottom of
the sorted three and never in the middle. A tolerance band beside the median flags a sensor that keeps
drifting away, so a bad sensor is also reported. The band is set in physical units from the datasheet
noise, because a percentage breaks down near zero. Two bad sensors at once outvote the good one; that is
the one-fault limit of the whole design.

**One SPI bus per sensor:** on a shared bus, one sensor holding the data line takes out every sensor on
it, and the median assumes the three IMUs fail independently.

## 8. The links between the chips

**Decided:** SPI, one point-to-point link from the FPGA to each MCU, the FPGA as master, 100 frames per
second. The FPGA is the time master and drives the IMUs' external clock, so all sensors sample on one time
base.

**Why SPI:** three separate links keep a fault on its own wires, and the vote needs the three channels to
fail independently. SPI is a shift register and a counter in the FPGA. A checksum (CRC) and a sequence
number go inside the frame.

**Why not CAN:** on one shared bus, a node stuck transmitting blocks every other node, so one fault would
silence the whole vote unless each node gets a bus guardian [10]. Three separate CAN links avoid that and
save FPGA pins, but need three CAN controllers in the FPGA's logic, which may not fit. Kept for a later
trade study.

**Why not SpaceWire:** it is a spacecraft standard, but no candidate MCU has a SpaceWire interface.

**Why 100 Hz:** Altus Metrum's flown rocket computers run "everything at 100 samples/second" [11], and the
barometer needs up to 9.04 ms per conversion at its highest resolution [12]. Sampling the inertial sensors
4 times per frame is a later step. The time master has to be one chip: two free-running crystals that each
differ by ±50 ppm drift a whole 10 ms frame apart after about 100 s (*derived*), shorter than a pad wait.
Counters are sized so they don't wrap during a powered session; a 32-bit microsecond counter wraps after
71.6 minutes.

**Fire requests travel only inside the frames,** protected by the CRC and the sequence number, so a
corrupted or stale request cannot fire. The vote compares frames anyway.

**Timing budget at 100 Hz (*target*):** sensor reads, the broadcast, up to 5 ms of MCU computation and the
replies come to about 5.1 ms of the 10 ms frame. A fire happens about 15 ms after its condition comes
true, small against a ±1 s apogee window.

## 9. High means safe

Before and during every configuration, the Cyclone II lets go of all its pins and weak pull-ups make them
read high [7]. So every line is chosen so that "high", or "nobody driving it", is the safe state:

| Line | High means | So it is |
|---|---|---|
| electronic arm, high-side switch | off | active-low |
| MCU power enable | stay powered | active-high |
| MCU reset | not in reset | active-high |

Otherwise every FPGA reload would arm or fire a charge, or switch off all three MCUs and lose the flight
state, possibly at apogee. Each line also gets an external resistor that holds its safe level on its own,
because the internal 10 to 50 kΩ pull-ups are weak against noise. Before cutting an MCU's power, the FPGA
drives that MCU's lines low, and series resistors limit the current that could otherwise keep an
unpowered MCU half alive.

The design uses 67 FPGA pins: 24 sensor SPI, 5 interrupts and IMU clock, 15 MCU link, 10 supervisor,
11 pyro outputs and monitors, 2 other.

## 10. Flight software

**Decided:** F´ (NASA JPL's flight software framework [6]) on Zephyr, the same binary on all three MCUs.
On Linux, F´ runs only in simulation and on the HIL host.

**Why Zephyr:** it is F´'s best-supported RTOS path, with reference boards built in F´'s CI [6]. F´ on bare
metal, as on Ingenuity's flight controllers, is a later step.

**Why the commanded path is one chain:** the exact vote only works if three healthy MCUs given the same
frame always produce the same reply, bit for bit. So the path from frame in to reply out is one chain of
passive components on one rate group, started by the FPGA's frame: estimator, phase machine, fire
decision. No threads and no queues sit in it, the same binary and floating-point settings run everywhere,
and nothing like `-ffast-math` changes results. Logging and telemetry run at lower priority and touch the
chain only at frame boundaries. Execution time is measured on the target; a measured maximum is not a
proven worst case.

**Coding rules:** the flight-critical components follow MISRA C++:2023 and the Power of 10 [13], with
ESA's ECSS software standards (ECSS-E-ST-40C, ECSS-Q-ST-80C) as the process reference. Where a rule has to
be broken, the deviation is recorded. F´ itself and its generated code are one recorded deviation.
No open-source checker covers MISRA C++:2023, so the code is described as "written to follow" it, never
as compliant.

## 11. HDL and verification

**Decided:** the FPGA design is written in Verilog, in the subset of SystemVerilog that both Quartus II
13.0sp1 and the open tools accept. Blocks are tested with cocotb on Verilator, and the fire chain is
proved with SymbiYosys.

**Why Verilog:** the open formal tools (Yosys, SymbiYosys) read Verilog natively, while their VHDL path
goes through a plugin its authors call beta [14]. Verilator turns the design into C++, so the FPGA model
can run in one program with the F´ C++ channels. Verilog's weaker typing is offset by
`` `default_nettype none `` and Verilator's lint.

**Formal properties of the fire chain:**

- the electronic arm never closes before liftoff is latched and the minimum time has passed;
- a high side never closes without two matching fire requests and its own condition, and never for
  longer than the fire pulse;
- after a reset or reload, the arm and both high sides stay open until at least two MCUs report the same
  phase, coast or later, for two frames in a row;
- an outvoted MCU is not counted again until it has proven it is back in step.

**Software first:**

```mermaid
flowchart TB
    unit["unit and fault-injection tests<br/>cocotb on Verilator"] --> formal["formal proofs<br/>SymbiYosys"]
    formal --> sitl["SITL<br/>F´ on Linux, stepped profiles"]
    sitl --> emu["emulated FlatSat<br/>FPGA model and three F´ channels"]
    emu --> hw["hardware FlatSat<br/>boards, emulators, HIL host"]
```

Simulation is stepped at 10 ms per frame, not real time, so runs repeat exactly and go faster than a real
flight. An emulated FlatSat finds integration faults early but does not replace the hardware one [15].

**On the bench:** a Raspberry Pi Pico emulates the sensors on the flight SPI buses, so the FPGA logic is
the same as it would be in flight. The host sends the next frame's values over USB once per frame, one
frame ahead, and the Pico answers the FPGA's reads from memory. Faults are injected from outside the
flight binaries: power cut by a relay, a bit flipped in one MCU's RAM through its debug probe, a link wire
cut or shorted, bad sensor values from the emulators, an FPGA reload over JTAG, e-match simulators open or
shorted. About 8 failover paths at 299 trials each and 30 s per trial come to about 20 hours (*derived*),
run unattended.

## 12. Later

- CAN links, if three controllers fit in the FPGA.
- F´ on bare metal.
- The sensor median in C on the MCUs, measured against the FPGA version: sample-time jitter, latency,
  MCU load.
- Inertial sampling 4 times per frame.
- Airbrakes on the reference rocket.
- A radio ground link.

## Sources

1. OpenRocket, an open-source model rocket simulator. <https://openrocket.info/>
2. RocketPy, "First Simulation" (the Calisto example). <https://docs.rocketpy.org/en/latest/user/first_simulation.html>
3. J. Balaram et al., "Mars Helicopter Technology Demonstrator," AIAA 2018, DOI 10.2514/6.2018-0023.
   <https://rotorcraft.arc.nasa.gov/Publications/files/Balaram_AIAA2018_0023.pdf>
4. DigiKey, LAUNCHXL2-RM57L. <https://www.digikey.com/en/products/detail/texas-instruments/LAUNCHXL2-RM57L/5452016>
5. "Dragon's 'Radiation-Tolerant' Design," Aviation Week, 20 November 2012
   <https://aviationweek.com/dragons-radiation-tolerant-design>, and A. Teitel, "Despite October Mishap,
   SpaceX's Computers Are a Go," AmericaSpace, 2 December 2012.
   <https://www.americaspace.com/2012/12/02/in-spite-of-octobers-mishap-spacexs-computers-are-a-go/>
6. F´ documentation, "Supported Platforms."
   <https://fprime.jpl.nasa.gov/latest/docs/user-manual/framework/supported-platforms/>
7. Altera, Cyclone II Device Handbook, Volume 1, 2007: ch. 3 (SEU detection), ch. 13 (configuration
   times, pins during configuration). <https://www.cs.columbia.edu/~sedwards/classes/2008/4840/cyc2_cii5v1.pdf>
8. NASA Engineering and Safety Center, Technical Bulletin 23-01, "Pyrotechnic Firing Circuit Best
   Practices," 2023.
   <https://ntrs.nasa.gov/api/citations/20230001889/downloads/TB_23-01_Pyro%20Best%20Practices_031523.pdf>
9. Analog Devices, ADXL375 data sheet. <https://www.analog.com/en/products/adxl375.html>
10. I. Broster, A. Burns, "An Analysable Bus-Guardian for Event-Triggered Communication," RTSS 2003.
11. K. Packard, "TeleMega Questions," altusmetrum mailing list, 15 November 2013.
    <https://www.mail-archive.com/altusmetrum@lists.gag.com/msg00401.html>
12. TE Connectivity, MS5611-01BA03 data sheet.
13. G. J. Holzmann, "The Power of 10: Rules for Developing Safety-Critical Code," IEEE Computer 39(6),
    2006, DOI 10.1109/MC.2006.212.
14. T. Meissner, `psl_with_ghdl` (PSL with GHDL and SymbiYosys; status notes).
    <https://github.com/tmeissner/psl_with_ghdl>
15. M. Cols Margenet, H. Schaub, S. Piggott, "Avionics Hardware Modeling and Embedded Flight Software
    Testing in an Emulated Flat-Sat," AAS 20-103, 2020. <https://hanspeterschaub.info/Papers/ColsMargenet2020.pdf>

---
*powered by logic, coffee, and many sleepless nights*
