# Laboratory Report for Lab 4 of BAE305 Spring 2025
# Lab 4 – Go Big: Operational Amplifiers
* By: Leah Moylan and Makenna Hull
* Date Submitted: February __, 2025

# Summary
Lab goal; summary of work performed; summary of outcome
The goal of this lab is to build operational amplifiers (Op Amps). These Op Amp circuits are used to look at the performance limitations of the LM741 operational amplifier. Using an oscilloscope, we looked at the signals generated from the circuit.

# Materials
List materials used in the lab (not the testing equipment, but that used to build the lab project)
-A bread board
-LM741 Op Amp
-Resistors: 1kΩ, 4.7kΩ, 8.2kΩ, 22kΩ, 68kΩ(2), 220kΩ, and 1.5 MΩ
-Capacitors: 1nF and 100nF
-10 kΩ trimmer potentiometer



# Assembly Procedures
Provide basic summary of steps performed in lab (**Do not copy and paste from lab assignment.**) The important part here is to provide detail that you had to develop in the lab which will be more important in later labs.
You must include Schematics, Engineering Drawings, and Programming if appropriate in this section.

1. What *YOU* did. How *YOU* did it.
2. We solder the resistors to a solder bread board.
- We set the temperature of the soldering iron to 700 &deg;C.
- We tinned the soldering iron.
- We made contact of the soldering iron, the component to be soldered, and some solder. Below is a picture.

![A test image](https://github.com/cjarro-uky/BAE305-SP24-Lab1/blob/main/Cable.jpg)
*Caption goes here*

Or perhaps a nicer smaller, centered image like this (using html):
<p align="center">
<img width=50% src="https://github.com/cjarro-uky/BAE305-Lab-Template/blob/main/LED.jpg">
</p>
<p align="center">
  <em>Caption goes here too</em>
</p>


# Test Equipment
1. Fluke 87 V DMM
2. Oscilloscope Tektronix TS2012
3. Function Generator
4. Two DC Power Supplies
5. Digital Multimeter

# Test Procedures
This section deals with the method for obtaining your results. Make sure to be clear and concise such that a student next year can replicate the laboratory. How did you test the system to get your results.
* To measure the equivalent resistance we placed the DMM in terminal X of R1 and terminal X on R3.
* To measure the capacitance of the capacitor we used the DMM in mode X.

If your lab requires code then this sections should be the one that describes the code. Like this:
```c++
void recvWithEndMarker() {
    static byte ndx = 0;
    char endMarker = '\n';
    char rc;

    while (mySerial.available() > 0 && newData == false) {
        rc = mySerial.read();

        if (rc != endMarker) {
            receivedChars[ndx] = rc;
            ndx++;
            if (ndx >= numChars) {
                ndx = numChars - 1;
            }
        }
        else {
            receivedChars[ndx] = '\0'; // terminate the string
            ndx = 0;
            newData = true;
        }
    }
}
```
# Test Results
The results obtained for step 1.1 of this lab are shown in the table below.

**Resistor Values Table**
|Expected Value (&Omega;)|Measured Value (&Omega;)|
|----------|----------|
red,purple,yellow gold|270k|267.8K|
gray,red,red,gold|8.2k|8.12k|
brown,green,green,gold|1.5M|1.48M|
*one used in circuit*brown,black,red,gold|1k|.989kohm|
red,red,yellow,gold|220k|218.4kohm
blue,grey,orange,gold|68k|66.9 kohm
red,red,orange,gold|22k|21.86kohm| 
purple,black,red,gold|1k|.985kohm|
blue,grey,red,gold|68K|67.1kohm
red,red,yellow,gold|330k|332.7kohm
red,red,orange,gold|22k|21.96kohm
yellow,purple,red,gold|4.7k|4.66kohm


capacitors
1nF|1.32nF
100nF|109.5nF

2. The results obtained for step 1.2 of this lab are shown in the table below.

**Capacitor Values Table**
|Expected Value (&mu;F)|Measured Value (&mu;F)|Within Tolerance|
|----------|----------|----------|
|1|1.05|Yes|
|0.0002|0.032|No|

3. The code we wrote had several bugs but with some help we made it work. The values displayed for the sensor measurement were XX.XX for a physical distance of XX.XX

# Discussion
Answer every the lab questions in this section. You should do it within a written paragraph like the next one.

We were able to measure all the resistors and found out that only R5's value was not within the tolerance as shown in table X

Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?

Think about the lab exercises and make any interesting observation or analysis in this section too. Show that you learned something in this lab.

# Conclusion
Summarize what your aim was, what you did and what were the most important results. If you have any ideas or feedback about the lab you can propose them here (no complaints).

In summary, we measured the resistance using the DMM we found out that most of the resistors fell within the tolerance.
We also used a sensor and an Arduino controller to read a physical value. The error was acceptable/ too large. I think the resistance and capacitance measurements were long and repetitive, a better use of this time would have been to use the mathematical options of the oscilloscope.
