# Lab 4 - Op Amps

# By: Olivia Lohre and Chrissy Witt
# Summary
The goal of this lab was to learn the basic functions and limitations of various op amps. The work preformed in this lab included building circuits with different passive element arrangements to create an unity gain inverting op amp, moderate gain inverting op amp, high gain inverting op amp, voltage follower integrating op amp and differentiating op amp. Overall, though there were a few problems with getting the equipment to work, the gain op amps produced data that is consistent with their expected value outcomes. 

# Materials
- Breadboard
- Potentiometer
- 8 pin DIP op amp
- Voltage divider
- Resistors: 68kΩ (2), 10kΩ, 150kΩ, 8.2kΩ, 4.7kΩ, 330kΩ, 270kΩ, 1kΩ (2) and 1.5MΩ
- Circuit wires
- .1 μF capacitor

# Assembly Procedures
1. Construct the unity gain circuit

![lab 4- unity gain pic](https://user-images.githubusercontent.com/46691734/52987550-8687ca80-33c9-11e9-9d2d-5cbb53d9578f.png)

2. Construct the moderate gain circuit

![lab 4- moderate gain pic](https://user-images.githubusercontent.com/46691734/52987561-943d5000-33c9-11e9-837f-556e98d2a52c.png)

3. Construct the high gain circuit

![lab 4- high gain pic](https://user-images.githubusercontent.com/46691734/52987574-a3bc9900-33c9-11e9-869c-0857a5ef0903.png)

4. Construct a voltage follower
5. Construct an integrating op amp using a .1 μF capacitor and 4.7kΩ resistor


# Test Equipment
- Function generator
- Oscilloscope
- DMM Multimeter
- DC Power Supply

# Test Procedures
1. After building the unity gain inverting op amp, adjust the potentiometer to change the input voltage.
2. Collect the Vo and Vi for 8 points where each one is in between 0V and the saturation point.
3. Repeat steps 1 and 2 for both the moderate and high gain inverting op amps.
4. After constructing the voltage follower, connect the funtion generator to the input and determine the frequency limits for the 741 op amp.
5. Once the integrating op amp is built, observe the input and output waves for the sine, square and triangle waves.
6. Preform step 5 again with a differentiating op amp.

# Test Results

Unity Gain-
![lab 4- unity gain](https://user-images.githubusercontent.com/46691734/52987124-eed5ac80-33c7-11e9-8fb3-c7a2fe1271d8.png)

Moderate Gain-
![lab 4- moderate gain](https://user-images.githubusercontent.com/46691734/52987142-02811300-33c8-11e9-8fa9-786c7c8974d8.png)

High Gain- 
![lab 4- high gain](https://user-images.githubusercontent.com/46691734/52987156-0dd43e80-33c8-11e9-8300-06fa20944891.png)

# Discussion
1.  Compare the performance of each amplifier circuit to its expected theoretical performance with regard to gain.
-For the unity gain amplifier, the Vout was opposite of the Vin. For the moderate gain, the Vout was approximately 30-40 times larger than the Vin. For the high gain circuit, we experienced an even higher gain than experienced in the moderate gain. All of these were values that we were expected to obtain.
2.  Comment on the limits of op amp circuits with respect to maximum constructable closed loop gain.
-We saw a continuous increase in the limit of the maximum gain as we progressed from the Unity gain to the Moderate gain and finally to the High gain.
3.  Are the LM741 op amps symmetric i.e. does the positive voltage performance equal the negative voltage performance?
-Yes. We experimented by increasing the frequency to 20,000 Hz until the Vout could no longer keep up, therefore decreasing instead. 
4.  Did the integrating and differentiating circuits perform the mathematical operations expected?  Explain.
-Throughout our lab we experienced a great deal of issues being able to calculate the operations expected. However, after several attempts and help from our TA I believe we were able to complete most of the tasks as directed and get expected outputs.