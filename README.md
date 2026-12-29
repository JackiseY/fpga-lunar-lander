# Lunar Lander and Sequence Lock

**Purdue University · ECE 270 · Introduction to Digital System Design · Spring–Summer 2025**

A SystemVerilog flight computer and an eight-bit sequence lock illustrate two ways a digital controller uses state. The lander classifies touchdown using the last velocity sampled in flight. The lock retains an alarm after the first incorrect bit, even if all remaining bits match.

[Waveform gallery](#simulation-waveforms) · [Flight data](data/descent.csv) · [Timing study](#what-happens-after-impact) · [Verification notes](docs/verification.md) · [Project page](https://jingboyue.com/projects/#ece-270)

## Two descents from 4,500 ft

![Two simulations with altitude, velocity and remaining fuel. Controlled thrust leads to a safe landing. A constant command exhausts the fuel and leads to a crash.](figures/descent.gif)

Both runs begin at rest with 800 fuel units. In the first, a period of low thrust allows the vehicle to descend. Braking then reduces the descent rate from 130 to 22 ft/s. In the second, a constant command holds altitude until the fuel runs out at update 160. The vehicle then accelerates downward.

| Simulation | Contact update | Incoming velocity | Fuel remaining | Result |
| --- | ---: | ---: | ---: | --- |
| Controlled thrust | 89 | −22 ft/s | 377 | Landed |
| Constant command | 203 | −210 ft/s | 0 | Crash |

The [73 animation frames](data/frames.csv) sample two revised RTL simulations. Each panel has its own time scale. Horizontal position shows progress through the run, and vertical position represents simulated altitude. The final velocity readout shows the last value before contact. [Still image](figures/touchdown.png) · [Full trajectories](figures/descent.png)

## Simulation waveforms

These plots show selected signals from Icarus Verilog value change dumps (VCDs) of the revised designs. The flight panels use model updates. The lock panel uses simulation time in nanoseconds. Each figure opens at full resolution.

### 1 · Braking

![The thrust setting changes at update 27. Velocity rises from −130 to −126 ft/s at update 28.](figures/braking.png)

### 2 · Fuel depletion

![Fuel reaches zero at update 160. Velocity becomes negative at 161, and altitude first falls at 162.](figures/depletion.png)

### 3 · Touchdown

![The controlled run asserts Land at update 89. The constant-command run asserts Crash at update 203.](figures/contact-pair.png)

The plots align both flights at first contact. The upper group shows the controlled descent and the lower group shows the constant command. The final sample represents the state immediately after contact.

### 4 · Correct entry and a one-bit error

![The lock with a fourth-bit mismatch shows an alarm at 153 ns. A correct entry opens at 201 ns.](figures/lock.png)

The traces compare two locks programmed identically. Alarm denotes the persistent display message, while the red LED flashes. [Lock output transitions](data/lock.csv)

## What happens after impact?

An archived simulation checked the display and status indicators at 11 points. A longer replay reproduced all 99 observed values on the original synthesized design, then exposed a failure after the final observation. The crash indicator cleared and the landing indicator turned on, although no reset had occurred.

![The archived netlist switches from crash to land at cycle 14,712. The revised RTL holds the crash indicator.](figures/contact.png)

The original controller evaluated contact again after the velocity register had cleared to zero. The revised controller retains the first outcome until reset. Both designs signaled a crash at cycle 14,662. Their outputs diverged 50 cycles later. The replay continued through cycle 15,000. [Compare both signals by cycle](data/contact.csv).

## Sequence lock

The second design checks an eight-bit entry in order. A position indicator advances with each correct bit. A mismatch activates an alarm that persists until reset. A successful entry opens the lock and allows it to be armed again. The teaching display intentionally exposes the programmed bits.

| Test on revised RTL | Cases | Observed behavior |
| --- | ---: | --- |
| Each possible code entered correctly | 256 | All opened after the eighth bit |
| One bit inverted at each position of each code | 2,048 | All entered the alarm state at the mismatch |
| Held button and simultaneous inputs | Directed tests | One event for a held key, no entry for the tested two-key press |

The single-bit sweep covers all eight error positions for every code. Multi-bit errors were outside this sweep.

## Scope and availability

The original coursework is distinguished from the later refactor and independent verification in the [test notes](docs/verification.md). The revised designs passed Icarus Verilog simulations and Yosys structural checks for iCE40. These results do not establish physical timing or board performance.

**Course policy.** ECE 270 restricts sharing solution code. The RTL, testbenches and course files are therefore kept private. This repository provides original figures, derived simulation data and verification findings.
