# Laboratory Report for Lab 4 of BAE305 Spring 2025
# Lab 4 – Go Big: Operational Amplifiers
* By: Leah Moylan and Makenna Hull
* Date Submitted: February 24, 2025

# Summary
The goal of this lab was to build operational amplifiers (Op Amps). These Op Amp circuits are used to look at the applications and performance limitations of the LM741 operational amplifier. We built basic amplifier and signal conducting circuits including inverting amplifying, low moderate, high gain, voltage follower, integrating, and differentiating circuits. Using an oscilloscope, we looked at the signals generated from the circuit.

# Materials
- A bread board
- 2 DC Power Supplies (DCPS)
- LM741 Op Amp
- Resistors: 1kΩ, 4.7kΩ, 8.2kΩ, 22kΩ, 68kΩ(2), 220kΩ, 330kΩ, and 1.5 MΩ
- Capacitors: 1nF and 100nF
- 10 kΩ trimmer potentiometer

# Assembly Procedures
1. We measured and recorded the actual values of all resistors and capacitors using the DMM. Results in Table 1.

### Part 1 - Limits of Op Amps
1. We built the below unity gain inverting Op Amp circuit on our breadboard.
<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab4/blob/main/Circuit 2.png">
</p>
<p align="center">
  <em>Figure 1. Unity Gain Inverting Op Amp Circuit Schematic (Picture from Lab 4 Manual, Canvas)</em>
</p>

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab4/blob/main/Circuit1.jpeg">
</p>
<p align="center">
  <em>Figure 2. Unity Gain Inverting Op Amp Circuit on Breadboard</em>
</p>

2. We collected Vo vs. Vi data.
- We adjusted the potentiometer until Vi = -15, -14, -12, -5, 0, 5, 12, 14, and 15V.
- For each Vi, we measured Vo. Results in Table 3.
- We graphed our results against the expected gain. Results in Figure 12 in Results section.

3. We built the below moderate gain inverting Op Amp circuit on our breadboard.
<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab4/blob/main/Circuit 3.png">
</p>
<p align="center">
  <em>Figure 3. Moderate Gain Inverting Op Amp Circuit Schematic (Picture from Lab 4 Manual, Canvas)</em>
</p>

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab4/blob/main/Circuit2.jpeg">
</p>
<p align="center">
  <em>Figure 4. Moderate Gain Inverting Op Amp Circuit on Breadboard</em>
</p>

4. We set the function generator to 100mV and 2kHz and connected it to node Vi in the above circuit.

5. We connected the oscilloscope to the circuit and plotted Vi in channel 1 and Vo in channel 2.

6. We measured amplitude of Vo and Vi and calculated the gain of the circuit.

7. We built the below high-gain inverting Op Amp circuit on our breadboard.
<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab4/blob/main/Circuit 4.png">
</p>
<p align="center">
  <em>Figure 5. High-Gain Inverting Op Amp Circuit Schematic (Picture from Lab 4 Manual, Canvas)</em>
</p>

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab4/blob/main/circuit #3.jpeg">
</p>
<p align="center">
  <em>Figure 6. High-Gain Inverting Op Amp Circuit on Breadboard</em>
</p>

8. We set the function generator to 10mV and 2kHz and connected it to node Vi in the above circuit.

9. We repeated steps 5 & 6 for this circuit.

### Part 2 - Op Amps and Frequency Response
1. We built the below Voltage Follower Op Amp circuit on our breadboard.
<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab4/blob/main/Circuit 5.png">
</p>
<p align="center">
  <em>Figure 7. Voltage Follower Op Amp Circuit Schematic (Picture from Lab 4 Manual, Canvas)</em>
</p>

(We forgot to take a picture of the Voltage Follower Op Amp circuit built on our breadboard).

2. We connected the function generator to node Vi in the circuit and set the amplitude to 1V and the frequency to 2 kHz.

3. We connected the oscilloscope to node Vi and Vo on the circuit and collected Vo vs. Vi data.

4. We built the below integrating Op Amp circuit on our breadboard.
<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab4/blob/main/Circuit 6.png">
</p>
<p align="center">
  <em>Figure 8. Integrating Op Amp Circuit Schematic (Picture from Lab 4 Manual, Canvas)</em>
</p>

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab4/blob/main/circuit 5.jpg">
</p>
<p align="center">
  <em>Figure 9. Integrating Op Amp Circuit on Breadboard</em>
</p>

5. We connected the function generator to node Vi on the circuit and set it to 4 kHz and 1V and connected the oscilloscope to nodes Vi and Vo on the circuit.

6. We set the function generator to sine, square, and triangle waves and took pictures of the input and output waveforms of the oscilloscope for each wave type.

7. We changed the voltage and frequency of the function generator and noted differences.

8. We built the below differentiating Op Amp circuit on our breadboard.
<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab4/blob/main/Circuit 7.png">
</p>
<p align="center">
  <em>Figure 10. Differentiating Op Amp Circuit Schematic (Picture from Lab 4 Manual, Canvas)</em>
</p>

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab4/blob/main/circuit 6.jpg">
</p>
<p align="center">
  <em>Figure 11. Differentiating Op Amp Circuit on Breadboard</em>
</p>

9. We connected the function generator to node Vi on the circuit and set it to 1 kHz and 2V and connected the oscilloscope to nodes Vi and Vo on the circuit.

10. We set the function generator to sine, square, and triangle waves and took pictures of the input and output waveforms of the oscilloscope for each wave type.

11. We changed the voltage and frequency of the function generator and noted differences.

# Test Equipment
- Fluke 87 V DMM
- Oscilloscope Tektronix TS2012
- Function Generator

# Test Procedures
Numbering corresponds to Assembly Procedures.
1. Measuring actual resistance of resistors
    - We set the DMM to resistance
    - We placed on lead of the DMM on either side of the resistor
    - We repeated this for each resistor
1. Measuring actual capacitance of capacitors
    - We set the DMM to capacitance
    - We placed on lead of the DMM on either side of the capacitor
    - We repeated this for each capacitor
### Part 1 - Limits of Op Amps
2. We set the DMM to voltage and placed one lead of the DMM at node Vi on Figure 1 and the other lead at node Vo on Figure 1.

6. We used the oscilloscope cursors to measure the Amplitude of Vo and Vin. We calculated gain using the formula Gain = Vo/Vi.


# Test Results
The following two tables show the results of measuring our given resistors and capacitors.

**Table One: Resistor Values**
|Expected Value (&Omega;)|Measured Value (&Omega;)|
|----------|----------|
|270k|267.8k|
|8.2k|8.12k|
|1.5M|1.48M|
|1k|.989k|
|220k|218.4k|
|68k|66.9 k|
|22k|21.86k| 
|1k|.985k|
|68k|67.1k|
|330k|332.7k|
|22k|21.96k|
|4.7k|4.66k|


**Table Two: Measured Capacitance**
|Expected Value (nF)|Measured Value (nF)| 
|----------|----------|
|1|1.32|
|100|109.5|

**Table Three: Vin and Vout in an inverting op-amp**
|Input Voltage (volts)|Output Voltage (volts)|
|----------|----------|
|-15|14.24|
|-14|14.1|
|-12|12.08|
|-5|5.06|
|0|0.001|
|5|-5.08|
|12|-12.04|
|14|-12.91|
|15|-12.92|

<p align="center">
<img width=85% src="https://github.com/makennahull/BAE305-SP25-Lab4/blob/main/Screenshot 2025-02-24 223204.png">
</p>
<p align="center">
  <em>Figure 12. Graph of Part 1 Lab Data vs. Expected Gain</em>
</p>

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab4/blob/main/Circuit1.jpeg">
</p>
<p align="center">
  <em>Figure 13. Input and Output Waveforms for Sine Wave of Integrating Op Amp Circuit</em>
</p>

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab4/blob/main/Circuit1.jpeg">
</p>
<p align="center">
  <em>Figure 14. Input and Output Waveforms for Square Wave of Integrating Op Amp Circuit</em>
</p>

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab4/blob/main/Circuit1.jpeg">
</p>
<p align="center">
  <em>Figure 15. Input and Output Waveforms for Triangle Wave of Integrating Op Amp Circuit</em>
</p>

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab4/blob/main/Circuit1.jpeg">
</p>
<p align="center">
  <em>Figure 16. Input and Output Waveforms for Sine Wave of Differentiating Op Amp Circuit</em>
</p>

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab4/blob/main/Circuit1.jpeg">
</p>
<p align="center">
  <em>Figure 17. Input and Output Waveforms for Sine Wave of Differentiating Op Amp Circuit</em>
</p>

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab4/blob/main/Circuit1.jpeg">
</p>
<p align="center">
  <em>Figure 18. Input and Output Waveforms for Square Wave of Differentiating Op Amp Circuit</em>
</p>

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab4/blob/main/Circuit1.jpeg">
</p>
<p align="center">
  <em>Figure 19. Input and Output Waveforms for Triangle Wave of Differentiating Op Amp Circuit</em>
</p>

# Discussion

To find the theoretical gain in op-amp circuits, you can divide R2 by R1. In the moderate-gain op-amp circuit, this theoretical gain would be 40.24. We found our gain to be 37.27. In the high-gain op-amp circuit, the theoretical gain would be 1500. We found our gain to be 1239.58. It makes sense that the measured gain is less than the theoretical, as the op-amp gain decreases at higher frequencies. 

Ideally, the output voltage of op-amp circuits would be equivalent to the supply voltage. However, this is not the case in real-world applications. Op-amps reach somewhere between 1 and 2 volts lower than the max, which was 15 volts in this lab. As we see with the potentiometer in circuit one, when the input voltage is 14 volts, the output voltage is only -12.91 volts. When the input voltage moves up to 15 volts, the output voltage is -12.92 volts. This shows us that the maximum output voltage is approximately -12.92 volts. The change from positive to negative voltage is due to the fact that circuit one is an inverting op-amp. 

No, the LM741 op-amps are not perfectly symmetric. When the input voltage was negative, the output voltage was closer to the rails. For example, with an input voltage of -15 volts, the output voltage was 14.24 volts. Comparatively, with an input voltage of positive 15 volts, the output voltage was only -12.92 volts. In the middle range of voltages, from -12 to 12 volts, the positive and negative voltages performed more symmetrically. 

When looking at integrating and differentiating op-amps, you should expect the input and output waveforms to be the integral/derivative of each other. For the sine wave with the integrating circuit, the output was a negative cosine wave. Similarly, the sine wave in the differentiating circuit produced an output of a cosine wave. With the triangle waves, the output for the differentiating circuit was a square wave. The integrating circuit produces a "rounded" sine wave. The square wave of the integrating circuit has an output of a triangular wave. In the differentiating circuit, the square wave produces a series of spikes, which end up looking somewhat like rounded triangles. So, the output was the derivative of the input in the differentiating op-amp, while the output was the integral of the input in the integrating op-amp. 

# Conclusion

In summary, we built a variety of operational amplifiers in this lab, with the goal of understanding them and their limitations. We found that the actual gain cannot reach the theoretical gain, the maximum output voltage cannot reach the input voltage, and LM741 op amps are not entirely symmetric. The oscilloscope was also used to look at the input and output waveforms for integrating and differentiating op-amps, which showed the output of differentiating op-amps to be the derivative of the input. With the integrating op-amp, the output was the integral of the input. For this lab, building so many different op-amps took lots of time, making it difficult to complete the entire lab during class time. While each op-amp displayed an important feature of its characteristics, having one or two less would avoid people rushing to finish at the end of the lab. 
