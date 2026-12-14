# Circuit simulation with LTspice and CircuitJS

Build the same RC low-pass circuit in both tools. Plot the input and the capacitor voltage, then check the result against the time constant you calculate by hand.

## 1. Build the circuit

Use a **1 kΩ resistor**, a **1 µF capacitor**, and a voltage source that switches between **0 V and 5 V** at **100 Hz** with a **50% duty cycle**. Each period lasts 10 ms, with 5 ms high and 5 ms low.

| Part | Connect between |
| --- | --- |
| Voltage source | `in` (+) and ground (−) |
| Resistor | `in` and `out` |
| Capacitor | `out` and ground |

The source's negative terminal and the capacitor's lower terminal share the same ground. The output $v_{\mathrm{out}}$ is the voltage across the capacitor.

## 2. Run a transient simulation in LTspice

1. Create a new schematic. Place a voltage source, resistor, capacitor, and ground. Set the resistor to `1k` and the capacitor to `1u`. Wire the circuit using the table above and use **Label Net** to name the input `in` and output `out`.
2. Right-click the source, select **Advanced**, and choose **PULSE**. Use the settings below.
3. Select **Simulate → Configure Analysis → Transient**. Older releases use **Edit Simulation Cmd**. Enter `20m` as the stop time, click **OK**, and place the `.tran 20m` directive on the schematic.
4. Click **Run**, then click the `in` and `out` wires to plot `V(in)` and `V(out)`. Click a trace name to attach a measurement cursor.

| PULSE field | Enter | Meaning |
| --- | --- | --- |
| Initial voltage | `0` | 0 V |
| Pulsed voltage | `5` | 5 V |
| Delay | `1m` | 1 ms |
| Rise time | `1u` | 1 µs |
| Fall time | `1u` | 1 µs |
| On time | `5m` | 5 ms |
| Period | `10m` | 10 ms |
| Number of cycles | Leave blank | Repeat for the duration of the simulation |

The source should read `PULSE(0 5 1m 1u 1u 5m 10m)`. LTspice interprets a period of `10` as 10 seconds, which produces just one pulse in a 20 ms run.

On Windows, press **Ctrl+R** while holding a component to rotate it. In current versions, **M** picks up an existing component and **S** stretches its wires as you move it. Older versions use **F7** for Move and **F8** for Drag.

![LTspice RC circuit with the schematic below and input and capacitor voltages plotted above](images/circuit-simulation/ltspice-rc.webp)

*LTspice example showing one charging and discharging cycle. This screenshot uses a period of `10` seconds. Enter `10m` as shown in the steps above to see a second rising edge near 11 ms.*

## 3. Build and run it in CircuitJS

1. Open [CircuitJS](https://www.falstad.com/circuit/circuitjs.html) and choose **File → New Blank Circuit**.
2. From the **Draw** menu, add a **two-terminal voltage source**, resistor, capacitor, ground, and wires. Set the resistor to **1 kΩ** and capacitor to **1 µF**. Use the same connections as in LTspice.
3. Right-click the source and choose **Edit**. Select **Pulse** and apply the settings below. The low level is the **DC Offset** (0 V), and the high level is the offset plus **Max Voltage** (5 V). These match the initial and pulsed voltages in LTspice.
4. Right-click the source and choose **View in New Scope** (or **View in Scope**, depending on the version). Do the same for the capacitor. If a scope shows current as well, use its right-click options to display voltage only. You can also use **Add to Existing Scope** to compare the two voltages in one plot.
5. Click **Run / Stop** if the simulator is paused. Compare the waveforms over several cycles. Align the rising edges when comparing the tools because the LTspice example starts with a 1 ms delay.

| Pulse setting | Value |
| --- | --- |
| Waveform | Pulse |
| Specify As, if shown | Frequency/Duty Cycle |
| Max Voltage | 5 V |
| DC Offset | 0 V |
| Frequency | 100 Hz |
| Duty Cycle | 50% |
| Phase Offset | 0° |
| Internal Resistance, if shown | 0 Ω |
| Rise/Fall Time, if shown | 0 s for this example |

To remove a part or wire, right-click it and choose **Delete** if available, or **Cut**. To create a scope that sits next to the circuit drawing, use **View in New Undocked Scope** when available.

![CircuitJS RC circuit, Pulse source settings, and scope traces for the capacitor and input](images/circuit-simulation/circuitjs-pulse.webp)

*CircuitJS with the Pulse settings open. The scope on the left shows the capacitor charging and discharging, and the scope on the right shows the 0–5 V input.*

## 4. Check the plots

- **Input:** A square wave between 0 V and 5 V. In LTspice, the first two rising edges occur near 1 ms and 11 ms. If CircuitJS shows −5 V to +5 V, check that the waveform is set to **Pulse**. The **Square Wave** option uses **Max Voltage** as the amplitude on either side of the offset.
- **Capacitor voltage:** The output rises and falls exponentially. Here $\tau=RC=1\,\mathrm{ms}$. Starting from 0 V, the capacitor should reach about **3.16 V** one time constant after a 5 V rising edge, around **2 ms** on the first LTspice pulse. After repeated cycles, it should swing between roughly **0.033 V and 4.967 V**.
- **Resistor voltage:** A trace with positive and negative spikes that decay toward zero is consistent with measuring $v_{\mathrm{in}}-v_{\mathrm{out}}$ across the resistor. In LTspice, **Add Trace** with `V(in,out)` to see it. In CircuitJS, scope the resistor to compare it with the capacitor.
- **Try changing one value:** Predict what happens when you double the capacitance to $2\,\mu\mathrm{F}$, then rerun. The time constant doubles, so the output gets less time, measured in time constants, to approach 0 V or 5 V during each half-cycle.

## 5. How the simulator calculates voltages and currents

The schematic supplies the circuit topology, component values, and source waveforms. Circuit solvers assign a voltage to each node relative to ground and use **Kirchhoff's current law** and the component equations to solve for those voltages. Modified nodal analysis also introduces extra unknowns when needed, such as the current through an ideal voltage source.

For this circuit, the resistor current flowing into the output node equals the capacitor current flowing to ground:

$$
\frac{v_{\mathrm{in}}-v_{\mathrm{out}}}{R}
= C\frac{dv_{\mathrm{out}}}{dt}.
$$

In a transient simulation, the solver advances through a series of time points. A numerical integration rule turns the capacitor's derivative into an equation using the new voltage and information from previous time points. For example, **backward Euler** approximates the derivative by $(v_{k+1}-v_k)/\Delta t$. With $v_k$ denoting the output at time $t_k$, the resulting update for this circuit is

$$
v_{k+1}=
\frac{RC\,v_k+\Delta t\,v_{\mathrm{in}}(t_{k+1})}
     {RC+\Delta t}.
$$

This example shows why the previous capacitor voltage matters. The solver then uses the node voltages and device equations to report branch currents. Larger circuits require a system of equations at each step. For nonlinear components such as diodes, the solver can refine its estimate iteratively. Actual integration methods and time-step settings can vary by tool. A smaller step can help resolve fast changes and takes more computation.

For EEL 3135, the same current-balance equation gives the zero-initial-condition transfer function $H(s)=1/(1+sRC)$. The pole at $-1/RC$ sets the exponential decay rate. The [frequency-response module](07_frequency_response.md) explains how the same pole shapes the Bode plot.

## Tutorials and references

| Resource | Start here for |
| --- | --- |
| [Analog Devices — LTspice Basics video series](https://www.analog.com/en/resources/media-center/videos/series/ltspice-basics-video-series.html) | Installation, drawing schematics, transient analysis, and AC sweeps |
| [Analog Devices — LTspice transient simulation walkthrough](https://www.analog.com/en/resources/media-center/videos/6368296727112.html) | Setting a pulse, plotting voltage and current, and using cursors |
| [University College Dublin — Falstad circuit simulation](https://physicslabs.ucd.ie/documentation/Falstad_circuit_sim/) | Placing and editing components and using scopes in CircuitJS |
| [University of Illinois — The RC Time Constant in Falstad](https://courses.grainger.illinois.edu/ece110/fa2026/content/labs/Experiments/C_RC_TimeConstant_Falstad.pdf) | An RC lab with hand calculations and measurements |
| [Falstad — Interactive RC low-pass filter](https://circuitjs1.falstad.com/circuit/e-filt-lopass.html) | Connecting the circuit to frequency response |
| [Analog Devices — SPICE Differentiation](https://www.analog.com/en/resources/technical-articles/spice-differentiation.html) | Matrix solving, nonlinear iteration, and implicit integration |
| [Qucs technical documentation — Energy-storage components](https://qucs.sourceforge.net/tech/node26.html) | Worked capacitor models for backward Euler and trapezoidal integration |
