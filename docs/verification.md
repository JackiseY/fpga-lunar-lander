# Verification notes

[Overview](../README.md) · [Descent data](../data/descent.csv) · [Timing samples](../data/contact.csv)

## Flight computer

The [simulation waveforms](../README.md#simulation-waveforms) were drawn from recorded VCD signals. Decimal values in the flight plots are decoded from the packed registers. These plots show logic simulation results, not measurements of hardware timing.

The datapath represents altitude, vertical velocity, remaining fuel and thrust in packed binary-coded decimal (BCD). Each decimal digit occupies four bits. The panel can select any of the four quantities. A separate controller classifies first contact from the incoming velocity, while the display reports zero altitude and velocity after contact.

![Altitude, velocity and fuel plotted against model updates for each run](../figures/descent.png)

The two input histories produce very different outcomes. In the controlled run the vehicle is 21 ft above the surface at update 88. In the second run it is 195 ft above the surface at update 202. In both cases the next step crosses the surface, and a zero velocity read *after* the step would lose the distinction between the two impacts.

### Evidence and limits

| Stage | Check | Observation |
| --- | --- | --- |
| Original archive | Compare log against recorded waveform | All 11 observations agree across seven display bytes and two status bits each |
| Extended replay | Apply the archived input history to the saved netlist and to revised RTL | Both agree at all 11 checkpoints. The archived netlist changes the outcome after impact |
| Display review | Simulate the original RTL directly | The original sign signal became unknown in direct RTL simulation. The revised display matched all 11 observations |
| Boundary tests | Exercise contact at −29, −30 and −31 ft/s | The first two cases land safely. The third crashes |
| Arithmetic | Compare 10,000 selected decimal operand pairs against integer arithmetic | All 10,000 additions and 10,000 subtractions passed, including carry or borrow checks |
| Resource limits | Test a partially fueled step and the next empty step | Fuel saturates at zero. The final fueled step applies the commanded thrust in full |
| Reset | Continue clocking after contact, then reset | Both terminal outcomes persist until reset in the directed tests |

The archived netlist and the archived RTL were tested separately. With the Icarus version used for review, an unknown display digit prevented a full panel match at every checkpoint in direct simulation of the original RTL. The 11 matching checkpoints for the original design refer to its saved netlist. The 99 values form 11 groups of related observations. They do not represent 99 independent flights. The archived log and waveform were cross-checked without rerunning the course grader. A later, independent testbench generated the extended traces. The revision also uses a single clock domain with timed enables. Input synchronization and held-key handling have been simulated. Mechanical switch bounce has not been characterized.

## Sequence recognition

| Phase | Observable behavior |
| --- | --- |
| Programming | The board shows the stored eight-bit sequence |
| Entry | A cursor marks the next position to compare |
| Open | The green indicator turns on after eight correct bits. Rearming restarts entry |
| Alarm | The red indicator flashes. Further input and rearming leave the alarm active until reset |

The original lock used separate states for the eight input positions. An independent replay after Yosys translation checked all 256 correct entries and one mismatch per code. This check covered the decision logic only. The revised lock uses a position counter and tracks programming, entry, open and alarm states.

In the revised design, each of 256 stored codes was checked with its exact entry and eight entries differing by one bit. After each mismatch, the test continued entering the remaining bits and attempted to rearm. All 2,048 altered entries retained the alarm. An additional targeted test covered the cursor, alarm flashing, rearming and held inputs. Repeated cases across tests are counted once in the summary.

## Reading the measurements

- [descent.csv](../data/descent.csv) contains 300 sampled states across two runs. Update zero is the starting state. The first non-flight row marks contact. The preceding row contains the incoming velocity in ft/s. Fuel is in model units. Repeated terminal rows are retained when present.
- [frames.csv](../data/frames.csv) lists the model update, displayed quantities and phase for each of 73 frames in both panels. The last frame uses the incoming velocity and the remaining fuel at contact. The first negative velocity after fuel exhaustion occurs while the altitude register still reads 4,500 ft.
- [lock.csv](../data/lock.csv) records a baseline at 112 ns and every subsequent change in the selected outputs and reset through 286 ns. The changed entry differs at the fourth bit. The alarm column tracks the displayed alarm message.
- [contact.csv](../data/contact.csv) contains 381 samples from the extended replay, one per completed clock cycle from 14,620 through 15,000. Each pair of binary columns reports crash and land on the archived netlist or revised RTL. A value of 1 means asserted. The figure enlarges the interval around impact.
- A model update and a clock cycle are different units. The animation scales each sequence independently. The plots label their actual sample indices.

## Toolchain

The post-course checks used Icarus Verilog for simulation and Yosys for iCE40 synthesis and structural checks. Both configurations passed with ABC optimization disabled in the WebAssembly toolchain. No area comparison, placement, routing, hardware timing result or new physical demonstration is claimed. The derived data support inspection of the published results. Rebuilding the designs requires the private source files.
