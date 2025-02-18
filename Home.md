# Laboratory Report for Lab 3 of BAE305 Spring 2025
# Lab 3 – Let's Switch: Transistors as Switches
* By: Abbie Davidson and Natalie Willett

# Summary
The goal of this lab was to learn how to use diodes, LEDs, and transistors in basic circuits while developing a deeper understanding of transistor operation. We conducted measurements at multiple test points across various circuits incorporating LEDs, switches, diodes, transistors, and a motor. We also recorded measurements for voltage and current readings for several components under different circuit conditions, such as switch on/off and dim versus bright LED states. All measurements were taken using the Fluke 87 V DMM. Finally, we created a repository in github to store the lab reports. This report is stored in this repository as a wiki.

# Materials
3 Resistors (2.2&Omega;, 270&Omega;, and 1k&Omega;), 1 LED (any type), a long wire to simulate a switch (shown in Figure X in assembly procedures), an electric motor, a NTE 125 diode, a 1k&Omega; trimmer potentiometer, and a TIP31C transistor.

# Assembly Procedures
1. First, we confirmed the values of our resistors were within tolerance using a Fluke DMM - a 270 &Omega;, a 1 k&Omega;. and a 2.2 &Omega; resistor. 

2. We analyzed a simple series circuit that included an LED, a switch, and a 270 &Omega; resistor. To construct our circuit, we used the circuit diagram in Figure 1. The LED placement is important to get correct. LEDs are polarized; thus, the anode (the longer lead) must be placed where current enters and the cathode (the shorter lead) must be placed where current exits. The completed circuit on a breadboard is shown in Figure 2.
 
3. After constructing this circuit, we connected it to a 5 Volt voltage source and measured the voltage drop across four test points: one before the 270 &Omega; resistor (T1), one between the 270 &Omega; resistor and the LED (T2), one between the LED and the switch (T3), and one after the switch (T4). The voltage drop values were measured using the Fluke DMM (digital multimeter) with the switch on and the switch off. 

4. Next, we used the Fluke DMM to measure the voltage across each component: the resistor, the LED, and the switch. We measured these voltages when the switch was in the on and off position.

5. We then used the Fluke DMM to measure the current flowing through the LED.
<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab3/blob/main/Figure%201.png">
</p>
<p align="center">
  <em>Figure 1: Diagram of Circuit 1</em>
</p>

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab3/blob/main/Figure%202.png">
</p>
<p align="center">
  <em>Figure 2: Circuit 1 constructed on a breadboard</em>
</p>

6. The second circuit in this lab implemented a transistor, LED, switch, a 270 &Omega; resistor, and 1 k&Omega; resistor. The first pin on the transistor is the emitter, the second is the base, and the third is the collector. We constructed our circuit based on the diagram in Figure 3. The completed circuit on a breadboard is shown in Figure 4.

7. After building this circuit, we measured the voltage drops at seven test points using the Fluke DMM: one before the 270 &Omega; resistor (T1), one between the resistor and the LED (T2), one between the LED and the transistor (T3), one between the transistor and ground (T4), one before the switch (T7), one between the switch and the 1 k&Omega; resistor (T6), and one between the 1 k&Omega; resistor and transistor (T5). We measured voltage drops at these points twice, once with the switch on and one where the switch was off. 

8. Then, we used the Fluke DMM to measure the voltages across the resistors, the LED, and the switch. The voltages were measured with the switch on and with the switch off.

9. We then used the Fluke DMM to measure the current flowing through the LED and resistor 2 (labeled in Figure 3).

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab3/blob/main/Figure%203.png">
</p>
<p align="center">
  <em>Figure 3: Diagram of Circuit 2</em>
</p>

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab3/blob/main/Figure%204.png">
</p>
<p align="center">
  <em>Figure 4: Circuit 2 constructed on a breadboard</em>
</p>

10. The third circuit we constructed in this lab required us to replace the switch in our previous circuit with a potentiometer, which is simply a variable resistor. To do this, we simply removed the wire we were using as our switch from the bread board and inserted the variable resistor. The circuit diagram we used to build our circuit is shown in Figure 5 and the completed circuit is shown in Figure 6.

11. Then, we measured the voltage drops at six points using the Fluke DMM: one before the 270 &Omega; resistor (T1), one between the 270 &Omega; resistor and the LED (T2), one between the LED and transistor (T3), one between the transistor and ground (T4), one between the potentiometer and the 1 k&Omega; resistor (T6), and one between the 1 k&Omega; resistor and transistor (T5). We took four sets of measurements; during each set the potentiometer was set to different resistance values that resulted in a different level of brightness in the LED. We used a voltage measurement as a reference for our potentiometer since the voltage had a range of 0 Volts to 5 V while the resistance had a much smaller range. T6 was the reference point for measuring this voltage drop, and we used 0 Volts (dim LED), 1.6 Volts (midpoint 1), 2.51 Volts (midpoint 2), and 4.99 Volts (bright LED). 

12. Next, we measured the voltage across individual components using the Fluke DMM. We took voltage measurements for both resistors (one being the potentiometer) and the LED. We measured the voltages with the switch on and off. We took four sets of measurements at the potentiometer voltages listed in the previous step: 0 Volts (dim LED), 1.6 Volts (midpoint 1), 2.51 Volts (midpoint 2), and 4.99 Volts (bright LED).

13. We then measured the current through the LED and the 1 k&Omega resistor. This allowed us to calculate the gain.

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab3/blob/main/Figure%205.png">
</p>
<p align="center">
  <em>Figure 5: Diagram of Circuit 3</em>
</p>

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab3/blob/main/Figure%206.png">
</p>
<p align="center">
  <em>Figure 6: Shows the configuration of Circuit 3</em>
</p>

14. The final circuit in this lab required us to build a circuit with a motor. To construct this circuit we used the diagram in Figure 7. The completed circuit is shown in Figure 8. 

15. After building the circuit, we measured the voltage drop at six points using the Fluke DMM: one before the 2.2 &Omega; resistor (T1), one between the 2.2 &Omega; resistor and the motor in series with the diode (T2), one between the motor in parallel with the diode and the transistor (T3), one between the transistor and ground (T4), one between the transistor and the 1 k&Omega (T5); resistor, and one between the potentiometer and the 1 k&Omega; resistor (T6). We took four sets of measurements; during each set the potentiometer was set to different resistance values that resulted in a different level of speed of the motor. We used a voltage measurement as a reference for our potentiometer since the voltage had a range of 0 Volts to 5 V while the resistance had a much smaller range. T6 was the reference point for measuring this voltage drop, and we used 0 Volts (slow motor), 1.75 Volts (midpoint 1), 3.691 Volts (midpoint 2), and 4.99 Volts (fast motor). 

16. Next, we measured the voltage across individual components in the circuit. We measured the voltages of the resistors (one being the transistor) and the motor. We then took four sets of measurements based on the potentiometer voltage: 0 Volts (slow motor), 1.75 Volts (midpoint 1), 3.691 Volts (midpoint 2), and 4.99 Volts (fast motor). 

17. We then measured the current through the LED and the 1 k&Omega resistor. This allowed us to calculate the gain. Gain is a measure of the amplification capability in a transistor.

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab3/blob/main/Figure%207.png">
</p>
<p align="center">
  <em>Figure 7: Diagram of Circuit 4</em>
</p>

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab3/blob/main/Figure%208.png">
</p>
<p align="center">
  <em>Figure 8: Circuit 4 constructed on a breadboard</em>
</p>

# Test Equipment
1. Fluke 87 V DMM
2. DC Power Supply

# Test Procedures
1. To measure the resistance of each of the resistors, we used the Fluke DMM (digital multimeter). You first ensure that the ends of the DMM wires are connected to the Voltage/Resistance port that is denoted with a V and &Omega;. Then you turn the knob to the one labeled with a &Omega;. Next, you connect the leads of the Fluke DMM to the leads of the resistor. Finally, you read the output on the Fluke DMM screen.

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab3/blob/main/Figure%209.jpg">
</p>
<p align="center">
  <em>Figure 9: Measuring resistance. Note that the resistor does not need to be placed in the breadboard for measurement.</em>
</p>

2. To measure the voltage drop at testing points with respect to ground, you first connected the Fluke DMM’s wires to the Voltage/Resistance port. Then you turn the knob to measure DC Voltage. Then, you connect one end of a Fluke DMM wire to the ground wire in the circuit. Next, you place the other Fluke DMM wire on the testing location. Finally, you read the output on the Fluke DMM screen.

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab3/blob/main/Figure%2010.jpg">
</p>
<p align="center">
  <em>Figure 10: Measuring voltage at a testing point.</em>
</p>

3. To measure the voltage across individual components, you simply ensure that the Fluke DMM is connected to the Voltage/Resistance port. Next, you turn the knob to measure DC Voltage. Then, you connect the ends of the Fluke DMM wires to each side of the component you are measuring. Finally, you read the output on the Fluke DMM screen.

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab3/blob/main/Figure%2011.jpg">
</p>
<p align="center">
  <em>Figure 11: Measuring the voltage across a resistor</em>
</p>

4. To measure the current using a Fluke DMM, you first ensure that the Fluke DMM wires are connected to the current port, denoted with milliamps and microamps. Then you turn the knob to the position labeled “mA”. Then, you click the yellow button to measure direct current instead of alternating current. Next, you must interrupt the current in the circuit by removing the end of a component and the end of the element next to it. Then, you connect one end of a Fluke DMM wire to a removed component end and connect the other wire to the other removed end. Finally, you read the output on the Fluke DMM screen.

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab3/blob/main/Figure%2012.jpg">
</p>
<p align="center">
  <em>Figure 12: Measuring the current in the LED.</em>
</p>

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
|**T1**|4.999|5.000|
|**T2**|1.848|4.998|
|**T3**|0.001|3.707|
|**T4**|0.000|0.000|
|**Component**|**Voltage Across (Switch On)**|**Voltage Across (Switch Off)**|
|**R1**|3.141|0.000|
|**LED1**|1.848|0.035|
|**S1**|0.000|0.000|
| |**Current through (Switch On)**|**Current through (Switch Off)**|
|**LED1**|11.6mA|0.01mA|

3. The results obtained for Part 1, Step 3 of this lab are shown in the table below.

**Table 3: Measurements on a circuit with an LED connected through a transistor**
|Test Point|Voltage (Switch On)|Voltage (Switch Off)|
|----------|----------|----------|
|**T2**|1.867|4.999|
|**T3 (V<sub>CE</sub>)**|0.022|3.693|
|**T5 (V<sub>BE</sub>)**|0.700|0.008**|
|**T6**|4.998|0.000|
|**Component**|**Voltage Across (Switch On)**|**Voltage Across (Switch Off)**|
|**R1**|3.123|0.000|
|**LED1**|1.847|0.004**|
|**R2**|4.298|0.000|
|**S1**|0.000|0.000|
| |**Current through (Switch On)**|**Current through (Switch Off)**|
|**LED1 (I<sub>C</sub>)**|11.58mA|0.01mA|
|**R2 (I<sub>B</sub>)**|4.35mA|0.01mA|

4. The results obtained for Part 1, Step 4 of this lab are shown in the table below.

**Table 4: Controlling LED Current using a transistor**
|Test Point|Voltage (Dim LED)|Voltage (Midpoint 1)|Voltage (Midpoint 2)|Voltage (Bright LED)|
|----------|----------|----------|----------|----------|
|**T2**|5.000|1.885|1.875|1.872|
|**T3 (V<sub>CE</sub>)**|3.697|0.038|0.028|0.022|
|**T5 (V<sub>BE</sub>)**|0.000|0.655|0.672|0.700|
|**T6**|0.000|1.600|2.510|4.999|
|**Component**|**Voltage Across (Dim LED)**|**Voltage Across (Midpoint 1)**|**Voltage Across (Midpoint 2)**|**Voltage Across (Bright LED)**|
|**R1**|0.000|3.116|3.128|3.136|
|**LED1**|0.002**|1.845|1.845|1.845|
|**R2**|0.000|0.963|1.867|4.293|
| |**Current Through (Dim LED)**|**Current Through (Midpoint 1)**|**Current Through (Midpoint 2)**|**Current Through (Bright LED)**|
|**LED1 (I<sub>C</sub>)**|0.01 mA|11.51 mA|11.54 mA|11.56 mA|
|**R2 (I<sub>B</sub>)**|0.01 mA|0.98 mA|1.90 mA|4.34 mA|
|**Gain (I<sub>C</sub>/I<sub>B</sub>)**|1|11.745|6.074|2.664|

5. The results obtained for Part 2, Step 5 of this lab are shown in the table below.

**Table 5: Controlling Motor Current and Speed using a transistor**
|Test Point|Voltage (Slow Motor)|Voltage (Midpoint 1)|Voltage (Midpoint 2)|Voltage (Fast Motor)|
|----------|----------|----------|----------|----------|
|**T2**|5.000|4.728|4.704|4.691|
|**T3 (V<sub>CE</sub>)**|5.000|0.269|0.143|0.134|
|**T5 (V<sub>BE</sub>)**|0.000|0.702|0.720|0.730|
|**T6**|0.000|1.750|3.691|4.999|
|**Component**|**Voltage Across (Slow Motor)**|**Voltage Across (Midpoint 1)**|**Voltage Across (Midpoint 2)**|**Voltage Across (Fast Motor)**|
|**R1**|0.000|0.265|0.268|0.274|
|**LED1**|0.001**|4.450|4.575**|4.568|
|**R2**|0.000|1.032|2.965|4.267|
| |**Current Through (Slow Motor)**|**Current Through (Midpoint 1)**|**Current Through (Midpoint 2)**|**Current Through (Fast Motor)**|
|**LED1 (I<sub>C</sub>)**|0.01 mA|116.9 mA|118.4 mA|122.3 mA|
|**R2 (I<sub>B</sub>)**|0.01 mA|1.05 mA|3.00 mA|4.30 mA|
|**Gain (I<sub>C</sub>/I<sub>B</sub>)**|1|111.33|39.47|28.442|

# Discussion
We were able to measure all the resistors and found out that only the resistance of the 2.2&Omega; resistor was outside tolerance. This resistor was replaced with one within tolerance, which was measured and recorded in Table 1.

We found that the current through the LED was almost the exact same in circuits 1 and 2. When the switch was on, the current through the LED in circuit 1 was 11.6 mA, and in circuit 2 it was measured as 11.58 mA. When the switch was off, the current through the LED was measured as 0.001 mA in both circuits. So the current through circuit 2 was slightly lower than in circuit 1. This is due to the additional voltage drop across the transistor in circuit 2. 

In circuit 2, the voltage drop (V<sub>CE</sub>) across the transistor when the LED is on was 1.847 V. Since this voltage is higher than the maximum voltage mentioned, this would mean we are operating not fully in the saturated region, but likely in a transition state or active region. Therefore, the transistor is not acting as a full switch, like it’s partially on. A graph of these regions is shown below. When a transistor fully enters saturation, it should fully turn on, meaning V<sub>CE</sub> drops to a small value and large current flows. Before 1.8 V, no current flows, and after you have enormous current. For diodes, if you don’t overcome that voltage then you will have no current. A graph showing these regions is shown below. 

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab3/blob/main/Figure%2013.png">
</p>
<p align="center">
  <em>Figure 13: Graph showing saturation versus active region</em>
</p>

For circuit 3, we created graphs to show the relationships between I<sub>B</sub>, I<sub>C</sub>, Gain, and V<sub>CE</sub> versus the various input voltages. For some graphs the Dim LED point was omitted from the graph so the trendline could be better represented. These omitted values are still reported in Table 4. 

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab3/blob/main/Figure%2014.png">
</p>
<p align="center">
  <em>Figure 14: I<sub>B</sub> vs. Input Voltage</em>
</p>

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab3/blob/main/Figure%2015.png">
</p>
<p align="center">
  <em>Figure 15: I<sub>C</sub> vs. Input Voltage</em>
</p>

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab3/blob/main/Figure%2016.png">
</p>
<p align="center">
  <em>Figure 16: Gain vs. Input Voltage</em>
</p>

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab3/blob/main/Figure%2017.png">
</p>
<p align="center">
  <em>Figure 17: V<sub>CE</sub> vs. Input Voltage</em>
</p>

For circuit 4, we created graphs to show the relationships between I<sub>B</sub>, I<sub>C</sub>, Gain, and V<sub>CE</sub> versus the various input voltages. For some graphs the Slow Motor point was omitted from the graph so the trendline could be better represented. These omitted values are still reported in Table 5.

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab3/blob/main/Figure%2018.png">
</p>
<p align="center">
  <em>Figure 18: I<sub>B</sub> vs. Input Voltage</em>
</p>

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab3/blob/main/Figure%2019.png">
</p>
<p align="center">
  <em>Figure 19: I<sub>C</sub> vs. Input Voltage</em>
</p>

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab3/blob/main/Figure%2020.png">
</p>
<p align="center">
  <em>Figure 20: Gain vs. Input Voltage</em>
</p>

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab3/blob/main/Figure%2021.png">
</p>
<p align="center">
  <em>Figure 21: V<sub>CE</sub> vs. Input Voltage</em>
</p>

The voltage drop across the transistor when the motor is in the fast setting was measured to be 0.134 V. This is greater than circuit 3 that drove the LED, where V<sub>CE</sub> was measured to be 0.022 V. This is due to the differences in load current and saturation characteristics of the transistor. In both, the transistor is operating in the saturation region, but the LED circuit draws very little current, while the motor draws much more. In the LED circuit, since the transistor is only conducting a small current, the saturation voltage is minimal (0.022 V). With the motor's higher collector current, the transistor’ saturation voltage increases, resulting in a higher V<sub>CE</sub> (0.134 V).

In the fast setting there is 122.3 mA of current going through the motor. This is much greater than the previous circuit, where the LED used 11.56 mA. If the switch was only just barely able to meet the current requirements of the LED, it would not be able to support the 122.3 mA required by the motor. The transistor switch would be required so the normal switch wouldn’t overload and fail when the motor was connected directly to the switch. 

# Conclusion
The aim of this lab was to learn how to use diodes, LEDs, and transistors in basic circuits while developing a deeper understanding of transistor operation. We conducted measurements at multiple test points across various circuits incorporating LEDs, switches, diodes, transistors, and a motor. We also recorded measurements for voltage and current readings for several components under different circuit conditions, such as switch on/off and dim versus bright LED states. All measurements were taken using the Fluke 87 V DMM. We found that transistors decrease the current going through the circuit due to the additional voltage drop. In circuit 2, we found that the voltage drop (V<sub>CE</sub>) across the transistor when the LED is on was 1.847 V, meaning we were operating not fully in the saturated region, but likely in a transition state or active region. We found that before 1.8 V, no current flows, and after you have enormous current; for diodes, if you don’t overcome that voltage then you will have no current. We created graphs to show the trends in V<sub>CE</sub>, I<sub>C</sub>, I<sub>B</sub>, and Gain, and found for both that I<sub>C</sub> and I<sub>B</sub> had positive relation with input voltage, and Gain and V<sub>CE</sub> had a negative relationship. We also found that the circuit with the motor (Circuit 4) had a greater voltage drop across the transistor than Circuit 3 due to the different current requirements of an LED and a motor. With these current requirements, we found that a transistor switch is required to support the current required by the motor. 
