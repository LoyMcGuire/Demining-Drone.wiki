Welcome to the Demining-Drone wiki!
![Design Poster](https://github.com/LoyMcGuire/Demining-Drone/blob/master/Capture.PNG)

## Introduction

This is the Wiki for our group’s ECE 387 group project. Our project was to develop a drone that will be able to fly over a field and locate magnets dispersed above and below the surface. Magnets will represent landmines in the ground and will be located using a magnetometer. Once the location is found using the magnetometer, the GPS coordinates of the mine will be saved onto the drone’s local memory and sent to a connected Bluetooth device if such a device is connected. This drone was built in-house and at its core it is the amalgamation of 4 midterm projects, gyroscopic stabilization, GPS, Bluetooth, and a magnetometer. 


## Planning Stages
During the initial planning phase there were many design aspects taken into consideration. Below are some of the decision matrices used as well as concept sketches for coming up with the final design. 

#### Concept Sketch

![Design Figures](https://github.com/LoyMcGuire/Demining-Drone/blob/master/Design%20Figures.jpg)

#### Control Mechanism

![Control Matrix](https://github.com/LoyMcGuire/Demining-Drone/blob/master/Control%20Matrices.jpg)

#### Number of Rotors

![Rotor Matrix](https://github.com/LoyMcGuire/Demining-Drone/blob/master/Rotors%20Matrices.jpg)

#### Mine Sensor

![Sensor Matrix](https://github.com/LoyMcGuire/Demining-Drone/blob/master/Sensor%20Matrix.jpg)

#### Timeline

![Gantt Chart](https://github.com/LoyMcGuire/Demining-Drone/blob/master/Gantt%20Chart.jpg)



## How it Works

Our code is commented with specifics on how each method works, but this section should help explain how all of this comes together into our finished product. We will briefly explain how each of our segments works and what it does for our drone. 

#### Motors, ESCs, and Orientation
The sensor used for detecting the orientation of the drone was the MPU 6050 6 axis gyroscope and accelerometer. Using the gyroscope to measure the rate at which the drone was turning and the accelerometer to adjust for the drifting of the gyroscope an accurate measurement of the angles the drone is oriented can be obtained. There are 4 YKS MX2212 920KV Brushless Motors mounted on the arms each with a Hobbywing Pentium 30A ESC. A PID controller takes the input gained from the MPU 6050 and adjusts the motors to spin in a way that will self level itself. The flight controller will send a value from 1000 - 2000 to the ESCs, telling them often the motors need to pulse to set their speeds. 

#### Transmitter, Receiver, and Interrupts

The drone in its current state is controlled by a transmitter. This means that a user controls the flight path of the drone, and whenever the drone’s magnetometer is triggered it saves that location and sends it to a BLE connected device. The receiver tells the flight controller what to do using interrupts, which made this challenging because the YMFC-AL code was made for the Arduino Uno board, which maps it's on board interrupts to different pins than the Mega. In order to modify the code to work with the Mega, the code was changed so that where it was originally using port B 0, 1, 2, 3, and 4, where there are internal interrupts on the Uno but not the Mega, needed to be changed to port K 0, 1, 2, 3. The ESC signal pins also had to be changed from port D 4, 5, 6, and 7 to port B 4, 5, 6, and 7. Below are the pinout maps to show the differences between the boards.

![Arduino Uno V3 Pinout](https://github.com/LoyMcGuire/Demining-Drone/blob/master/unov3pdf.jpg)

![Arduino Mega Pinout](https://github.com/LoyMcGuire/Demining-Drone/blob/master/megapdf.jpg)


#### Video of Motor Control Test

<https://www.youtube.com/watch?v=n2biRAxhQKg>

(One of the ESCs we bought was faulty, so we had to use a different brand for one of them. Due too this and the PID controller needing tuning we did not put propellers on to fly the quadcopter)

#### Magnetometer

The next step in the setup is the magnetometer. This is a sensor which detects the magnetic fields surrounding it, and after calibrating to the earth’s natural magnetic field this sensor can detect a magnetic abnormality, which in our case would be detecting a mine. The MAG3110 chip works by measuring the local magnetic field around the magnetometer. If there are no magnetic fields with magnitudes great enough for the sensor to pick-up, the magnetometer solely reads the magnetic field of the earth. This sensor also holds the key to our interrupt. Our code has an interrupt which says if a magnet is detected, log the current GPS position and send it over Bluetooth. 

#### GPS Sensor
The GPS sensor we use is continuously collecting data. Every 2 seconds the chip collects a new packet of data from as many satellites as it can to gather as much positional information as it can to triangulate its position, and from this data it constantly updates a latitude and longitude variable after tests have been done to conclude that that new position is in fact valid. Once the magnetometer triggers the interrupt, the GPS sends the latest valid Latitude and Longitude position to the ICU for Bluetooth transmission. The video attached below demonstrates its functionality. 

#### Video of GPS & Magnetometer

<https://www.youtube.com/watch?v=LlDqKXOZDTs&feature=youtu.be>


#### Bluetooth
The last phase in our setup is the Bluetooth. What this is doing is it takes in the Bluetooth coordinate given from the GPS, containing what should be the coordinates of a detected mine, and sending those coordinates to a Uart capable device using Bluetooth.




#### Our Final Product

Our final product was just shy of reaching our fully autonomous goal, however given the time we had as well as the additional work required by the design competition the team is very pleased with our final product. We have a radio controlled drone which still can detect and store the location of a mine and transmit that data through Bluetooth. The next stages would be to further delve into the autonomous realm and adapt our radio control scheme into a fully autonomous control scheme and implement our search algorithm back into our code as the algorithm was a large part of our development which can only be utilized when the drone is autonomous. 


