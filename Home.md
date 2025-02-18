# Laboratory Report for Lab 3 of BAE305 Spring 2025
# Lab 3 – Let's Switch: Transistors as Switches
* By: Abbie Davidson and Natalie Willett

# Summary
Lab goal; summary of work performed; summary of outcome The goal of this lab is to learn ... and ... . We measured ..., ..., using ..., ..., and .... Finally, we created a repository in github to store the lab reports. This report is stored in this repository as a wiki.

# Materials
List materials used in the lab (not the testing equipment, but that used to build the lab project) 4 Resistors, 4 Capacitors

# Assembly Procedures
1. , we confirmed the values of our resistors were within tolerance using a Fluke DMM - a 270 &Omega;, a 1 k&Omega;. and a 2.2 &Omega; resistor. 

2. We analyzed a simple series circuit that included an LED, a switch, and a 270 &Omega; resistor. To construct our circuit, we used the circuit diagram in Figure 1. The LED placement is important to get correct. LEDs are polarized; thus, the anode (the longer lead) must be placed where current enters and the cathode (the shorter lead) must be placed where current exits. The completed circuit on a breadboard is shown in Figure 2.
 
3. After constructing this circuit, we connected it to a 5 Volt voltage source and measured the voltage drop across four test points: one before the 270 &Omega; resistor (T1), one between the 270 &Omega; resistor and the LED (T2), one between the LED and the switch (T3), and one after the switch (T4). The voltage drop values were measured using the Fluke DMM (digital multimeter) with the switch on and the switch off. 

4. Next, we used the Fluke DMM to measure the voltage across each component: the resistor, the LED, and the switch. We measured these voltages when the switch was in the on and off position.

5. We then used the Fluke DMM to measure the current flowing through the LED.

Figure 1: Diagram of Circuit 1

Figure 2: Circuit 1 constructed on a breadboard

6. The second circuit in this lab implemented a transistor, LED, switch, a 270 &Omega; resistor, and 1 k&Omega; resistor. The first pin on the transistor is the emitter, the second is the base, and the third is the collector. We constructed our circuit based on the diagram in Figure 3. The completed circuit on a breadboard is shown in Figure 4.

7. After building this circuit, we measured the voltage drops at seven test points using the Fluke DMM: one before the 270 &Omega; resistor (T1), one between the resistor and the LED (T2), one between the LED and the transistor (T3), one between the transistor and ground (T4), one before the switch (T7), one between the switch and the 1 k&Omega; resistor (T6), and one between the 1 k&Omega; resistor and transistor (T5). We measured voltage drops at these points twice, once with the switch on and one where the switch was off. 

8. Then, we used the Fluke DMM to measure the voltages across the resistors, the LED, and the switch. The voltages were measured with the switch on and with the switch off.

9. We then used the Fluke DMM to measure the current flowing through the LED and resistor 2 (labeled in Figure 3).

Figure 3: Diagram of Circuit 2

Figure 4: Circuit 2 constructed on a breadboard

10. The third circuit we constructed in this lab required us to replace the switch in our previous circuit with a potentiometer, which is simply a variable resistor. To do this, we simply removed the wire we were using as our switch from the bread board and inserted the variable resistor. The circuit diagram we used to build our circuit is shown in Figure 5 and the completed circuit is shown in Figure 6.

11. Then, we measured the voltage drops at six points using the Fluke DMM: one before the 270 &Omega; resistor (T1), one between the 270 &Omega; resistor and the LED (T2), one between the LED and transistor (T3), one between the transistor and ground (T4), one between the potentiometer and the 1 k&Omega; resistor (T6), and one between the 1 k&Omega; resistor and transistor (T5). We took four sets of measurements; during each set the potentiometer was set to different resistance values that resulted in a different level of brightness in the LED. We used a voltage measurement as a reference for our potentiometer since the voltage had a range of 0 Volts to 5 V while the resistance had a much smaller range. T6 was the reference point for measuring this voltage drop, and we used 0 Volts (dim LED), 1.6 Volts (midpoint 1), 2.51 Volts (midpoint 2), and 4.99 Volts (bright LED). 

12. Next, we measured the voltage across individual components using the Fluke DMM. We took voltage measurements for both resistors (one being the potentiometer) and the LED. We measured the voltages with the switch on and off. We took four sets of measurements at the potentiometer voltages listed in the previous step: 0 Volts (dim LED), 1.6 Volts (midpoint 1), 2.51 Volts (midpoint 2), and 4.99 Volts (bright LED).

13. We then measured the current through the LED and the 1 k&Omega resistor. This allowed us to calculate the gain.

Figure 5: Diagram of Circuit 3

Figure 6: Shows the configuration of Circuit 3

14. The final circuit in this lab required us to build a circuit with a motor. To construct this circuit we used the diagram in Figure 7. The completed circuit is shown in Figure 8. 

15. After building the circuit, we measured the voltage drop at six points using the Fluke DMM: one before the 2.2 &Omega; resistor (T1), one between the 2.2 &Omega; resistor and the motor in series with the diode (T2), one between the motor in parallel with the diode and the transistor (T3), one between the transistor and ground (T4), one between the transistor and the 1 k&Omega (T5); resistor, and one between the potentiometer and the 1 k&Omega; resistor (T6). We took four sets of measurements; during each set the potentiometer was set to different resistance values that resulted in a different level of speed of the motor. We used a voltage measurement as a reference for our potentiometer since the voltage had a range of 0 Volts to 5 V while the resistance had a much smaller range. T6 was the reference point for measuring this voltage drop, and we used 0 Volts (slow motor), 1.75 Volts (midpoint 1), 3.691 Volts (midpoint 2), and 4.99 Volts (fast motor). 

16. Next, we measured the voltage across individual components in the circuit. We measured the voltages of the resistors (one being the transistor) and the motor. We then took four sets of measurements based on the potentiometer voltage: 0 Volts (slow motor), 1.75 Volts (midpoint 1), 3.691 Volts (midpoint 2), and 4.99 Volts (fast motor). 

17. We then measured the current through the LED and the 1 k&Omega resistor. This allowed us to calculate the gain. Gain is a measure of the amplification capability in a transistor.


Figure 7: Diagram of Circuit 4

Figure 8: Circuit 4 constructed on a breadboard

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab-2/blob/main/Circuit%201.png">
</p>
<p align="center">
  <em>Figure 1: Circuit Diagram for Objective 1 Circuit</em>
</p>

# Test Equipment
1. Fluke 87 V DMM
2. DC Power Supply
3. Soldering station
4. Power Supply

# Test Procedures
1. To measure the resistance of each of the resistors, we used the Fluke DMM (digital multimeter). You first ensure that the ends of the DMM wires are connected to the Voltage/Resistance port that is denoted with a V and &Omega;. Then you turn the knob to the one labeled with a &Omega;. Next, you connect the leads of the Fluke DMM to the leads of the resistor. Finally, you read the output on the Fluke DMM screen.

Figure 9: Measuring resistance. Note that the resistor does not need to be placed in the breadboard for measurement.

2. To measure the voltage drop at testing points with respect to ground, you first connected the Fluke DMM’s wires to the Voltage/Resistance port. Then you turn the knob to measure DC Voltage. Then, you connect one end of a Fluke DMM wire to the ground wire in the circuit. Next, you place the other Fluke DMM wire on the testing location. Finally, you read the output on the Fluke DMM screen.

Figure 10: Measuring voltage at a testing point.

3. To measure the voltage across individual components, you simply ensure that the Fluke DMM is connected to the Voltage/Resistance port. Next, you turn the knob to measure DC Voltage. Then, you connect the ends of the Fluke DMM wires to each side of the component you are measuring. Finally, you read the output on the Fluke DMM screen.

Figure 11: Measuring the voltage across a resistor

4. To measure the current using a Fluke DMM, you first ensure that the Fluke DMM wires are connected to the current port, denoted with milliamps and microamps. Then you turn the knob to the position labeled “mA”. Then, you click the yellow button to measure direct current instead of alternating current. Next, you must interrupt the current in the circuit by removing the end of a component and the end of the element next to it. Then, you connect one end of a Fluke DMM wire to a removed component end and connect the other wire to the other removed end. Finally, you read the output on the Fluke DMM screen.

Figure 12: Measuring the current in the LED.

5. Current gain refers to the ability of the transistor to amplify current. To calculate the gain, we divided the current through the collector of the transistor by the current flowing through the base of the transistor.


# Test Results
1. The results obtained for Part 1, Step 1 of this lab are shown in the table below.

**Table 1: Real values of the resistors**
|Resistor (nominal value, &Omega;)|Actual Value (&Omega;)|
|----------|----------|
|270|270.1|
|1k|0.991k|
|2.2|2.9|

2. The results obtained for Part 1, Step 2 of this lab are shown in the table below.

**Table 2: Measurements in a circuit with an LED directly connected to a switch**
|Test Point|Voltage (Switch On)|Voltage (Switch Off)
|----------|----------|----------|
|T1|1.848|4.998|
|T2|0.001|3.707|
| | | |
|**Component**|**Voltage Across (Switch On)**|**Voltage Across (Switch Off)**|
|R1|3.141|0.000|
|LED1|1.848|0.035|
|S1|0.000|0.000|
| |Current through (Switch On)|Current through (Switch Off)|
|LED1|11.6mA|0.01mA|

# Discussion
Answer every lab question in this section. You should do it within a written paragraph like the next one.

We were able to measure all the resistors and found out that only R5's value was not within the tolerance as shown in Table X

Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?

Think about the lab exercises and make any interesting observations or analyses in this section too. Show that you learned something in this lab.
**Discussion Question 1: Are the measured currents in agreement with Kirchhoff’s Current Law?**

# Conclusion
Summarize what your aim was, what you did and what were the most important results. If you have any ideas or feedback about the lab you can propose them here (no complaints).