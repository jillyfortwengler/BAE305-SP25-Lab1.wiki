Welcome to the BAE305-SP25-Lab1 wiki!
# Lab 1: Knowing Your Instruments
Lauren Kargas and Jillian Fortwengler

2/3/2025
##  Introduction
The purpose of this lab is to become familiar with the procedures of the digital multimeter (DMM), oscilloscope, function generator, and Direct Current Power Supply (DCPS). Three of the four resistors measured using the DMM recorded within the expected resistance range and three of the four capacitors were measured within the expected capacitance range. Errors were found due to sensitivity and error within the DMM. The readings of the D.C. voltage were close to expected with small variation. The oscilloscope observed the signal from the function generator and measured amplitude and frequency. This lab also introduced GitHub so the report could be posted to the site for collaboration.

## Methods
In this section, we will detail the procedures and equipment required to successfully replicate this experiment and the results accompanying it. 
### Equipment
To properly execute this lab exercise, the following equipment is required.
* A Digital Multimeter
* A Function Generator
* An Oscilloscope
* A computer with access to the internet
* Four different resistors (any value)
* Four different capacitors (any value, at least one electrolytic)
* A DC Power supply
* A 10KΩ resistor

### Procedure
Procedure for this lab is split into four tests - Test 1, in which the student will determine the resistance of four resistors, Test 2, in which the student will determine the capacitance of four capacitors, Test 3, where the student is asked to verify the voltage output of the DCPS, and Test 4, in which the student is required to measure and verify the function generator output.

The following charts were utilized in this lab: Resistor and Capacitor Identification 

<img width="633" alt="Screenshot 2025-02-02 at 10 05 38 PM" src="https://github.com/user-attachments/assets/4a8827e6-21e9-49b2-a737-de7712c88a00" />
<img width="550" alt="Screenshot 2025-02-02 at 10 05 53 PM" src="https://github.com/user-attachments/assets/86b31f8c-d780-4b8f-99e9-1788a1c619bb" />

> 
**Test 1**
1. Gather the four resistors and use the resistance chart given above to calculate the expected resistance and the maximum/minimum resistance within tolerance. 
2. Use the Fluke DMM provided to determine the measured resistance of each. Turn the resistor dial to the VΩ setting, and read the measured resistance. 
3. Organize your data in a table (shown below in our Results section). 

**Test 2**
1. Gather the four capacitors (be sure to differentiate between the electrolytic and the three non-electrolytic capacitors) and use the capacitance chart given above to calculate the expected capacitance and the maximum/minimum capacitance within tolerance. 
2. Use the Fluke DMM provided to determine the measured capacitance of each. You will do this by changing the dial to the Capacitance Measurement mode. 
3. Organize your data in a table (shown below in our Results section). 

**Test 3**
1. This test is to evaluate whether the reading on the DCPS accurately reflects the voltage output. Plug in the DC Power Source (DCPS) and set it at the minimum voltage, then use the Fluke DMM to measure the actual voltage. Put the values in a table for comparison. 
2. Change the voltage to +1.5, +7.0, and +12.0V, and record the respective values with the Fluke DMM in comparison in the table. 
3. Use the switch on the back of the DCPS to turn on the 3.3/5V setting and measure the respective voltages.

**Test 4**
1. h

## Results

**Test 1**

Each resistor was measured using the DMM. These values were compared to the color code and referenced to the chart in Procedures. Resistor 1 was found to be out of its expected range. The DMM resistance error was tested by touching each probe to one another to measure a value of +0.2 Ohms. With this error subtracted from Resistor 1 the resistor's readings were still skewed, so it was thrown away by Dr. Jarro. Resistors two through four were measured within their specified range and verified by their color coding.

![image](https://github.com/user-attachments/assets/4d850fac-f2e0-4763-9978-52327509457d)


**Test 2**

Each capacitor was measured using the DMM in Farads. The measured values were compared to the labels printed on the capacitor. All capacitors except capacitor three were measured in their specified range. It was found the multimeter used was not able to measure such small capacitance of 22pF and produced an error shown in the table. 

![image](https://github.com/user-attachments/assets/96782f5d-0d42-4ad7-a09f-2d29c56241e1)


**Test 3**

After identifying the settings and controls of the D.C. power supply the voltages were checked using the DMM. The results of this test conclude the voltage supply does not provide the exact specified voltage. There is some error in the output of the machine. 

![image](https://github.com/user-attachments/assets/fafc6e82-e0c2-40fe-946a-e8829e801715)


**Test 4**

The amplitude and frequency of 2kHz sine wave produced by the function generator with a 10kOhm resistor was measured using the oscilloscope. We measured the amplitude and frequency in four different methods. We measured the voltage with a 10x multiplier which skewed our results by a factor of 10. 

![image](https://github.com/user-attachments/assets/6b1b39d5-348e-44db-a19b-72d5f848f3cc)

# Discussion

Overall, with a few exceptions, the instruments agreed with the expected values of resistors and capacitors. When using the DMM 3/4 resistors agreed with the instrument. The DMM measured +0.2 Ohm error which was accounted for in the measurements. The third resistor was found out of range and noted to be incorrect (even with the error subtracted). 3/4 capacitors were measured that matched the reading of the DMM. The multimeter was not sensitive enough to measure our smallest capacitor so the reading was skewed. 

Polarity does not affect the measurement of the electrolytic capacitor, but can affect a circuit when the terminals are placed out of order. There is a positive and negative terminal of the capacitor which makes it polarized. 

When testing the D.C. Power Supply, the measurements matched the readings of the DMM. We noted some error in the readings which concludes the power supply does not emit the exact specified quantity but the readings were close. The most error observed in the D.C. power supply was +0.227V from the 5V output. 

While measuring the amplitude and frequency of the sine wave on the oscilloscope the instruments did not agree. After analyzing the results and consulting with Dr. Jarro, we concluded an error made on our part. We measured withe voltage set to 10V instead of 1V which multiplied our values by 10. The frequencies measured were all in a close range except the DMM. We noted earlier we found error in the DMM measurements. The oscilloscope agreed with each method of measuring squares, cursors, and measure feature. The DMM was close to the oscilloscope value but differed by +0.817kHz. 

# Conclusion
In conclusion, the objective of this lab was for the student to form a strong foundation of knowledge for multiple important pieces of electronic testing equipment, including a digital multimeter (DMM), an oscilloscope, a function generator, and a DC power supply. The lab is separated into multiple tests involving using the DMM to measure different readings via the other three devices. By the end of the lab, the student should be proficient in the operation of the respective devices, and will now possess the required background knowledge to successfully complete subsequent labs throughout the semester. The final component of this lab was learning about the collaborative platform GitHub, in which this and all following lab assignments will be completed in. This lab was a vital introductory component to the rest of the semester, and will ensure the success of the student. 