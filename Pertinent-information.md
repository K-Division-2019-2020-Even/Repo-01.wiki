# **Introduction**
#### Changes in social and living environment require supporting works in home and office.Electronics, Mechatronics and Informatics are key technologies to achieve the support system. A robot, which is made by their integration, is expected to be the main equipment. Floor cleaning is usually a tedious, boring and repetitive task and thus a clear candidate for the application of robotics. Researchers in artificial intelligence and robotics have made huge efforts, but it is still an open problem because of unstructured environment of the cleaning operation.Households of today are becoming smarter and more automated. Home automation delivers convenience and creates more time for people. Domestic robots are entering the homes and people’s daily lives, but it is yet a relatively new and immature market. However, a growth is predicted and the adoption of domestic robots is evolving. Several robotic vacuum cleaners are available on the market but only few ones implement wet cleaning of floors. The purpose of this project is to design and implement a Vacuum Robot Autonomous and Manual via Phone Application. Vacuum Cleaner Robot is designed to make cleaning process become easier rather than by using manual vacuum. The main objective of this project is to design and implement a vacuum robot prototype by using Arduino Mega, Arduino Shield, LDR Sensor, Real Time Clock, Motor Shield L293D, Ultrasonic Sensor, and IR Sensor and to achieve the goal of this project. Vacuum Robot will have several criteria that are user-friendly.

## Existing solutions

## MINT
#### Mint is an automatic cleaning robot that sweeps and mops hard-surface floors using dusting and mopping cloths. Thanks to the Northstar navigation technology it systematically cleans and navigates in people's homes. Since it first became commercially available in mid 2010, hundreds of thousands of Mint cleaners are nowadays in use at home. In this paper we investigate the product's social impact with respect to the attitude of customers towards a systematic floor cleaner and how such a robot influences their lifestyle. We first report feedback from users owning the product, and demonstrate how Mint changed their everyday life at home. We then evaluate the results of a survey launched in 2012 that addresses the technical understanding of the product and what impact it has on the social life of their users. Our findings suggest that Mint, on average, saves more than one hour of people's time per week, floors are cleaner leading to healthier homes and lives, systematic cleaning is seen as an important feature, and modifications to the environment to support the navigation of the robot are largely accepted.

## Hom-Bot Robot Vacuum Cleaner 
https://youtu.be/dhIP_1CvrSk

## Automatic Broom 
https://youtu.be/ptgnlgt5k5A


## DIY Smart Vacuum Cleaning Robot using Arduino

####  Required Material and Components:
####  In order to build a robot of our idea we would first need to decide on the following:

#### 1. Microcontroller type
#### 2. Sensors required 
#### 3. Motors required
#### 4. Robot chassis material
#### 5. Battery capacity

### Microcontroller Type:
#### Microcontroller selection totally depends upon the requirements of the product:

#### 1. Firstly technical requirements are identified like number of I/O pins required, flash size, number/type of communication protocols, any special features etc.

#### 2. Then list of controllers are selected as per the technical requirements. This list contains controllers from different manufacturers. Many application specific controllers are available.

#### 3. Then a controller is finalized based upon cost, availability and support from manufacturer.

![](https://circuitdigest.com/sites/default/files/inlineimages/Ultrasonic-Sensor-HC-SR04.jpg)

### Sensors Required:
#### Ultrasonic Sensor consists of two circular eyes out of which one is used to transmit the US signal and the other to receive the US rays. The time taken by the rays to get transmitted and received back is calculated by the microcontroller. Now, since the time and speed of sound is known we can calculate the distance by the following formulae.

#### Distance = Time x Speed of Sound divided by 2
#### The value is divided by two since the ray travels forward and backward covering the same distance.


### Motors required:
#### There are quite a lot a motors used in the field of robotics the most used ones are the Stepper and Servo motor. Since this project does not have any complicated actuators or rotary encoder we will be using a normal PMDC Motor. But our battery is a bit bulky and heavy hence we use four motors to drive our robot all four being the same PMDC motors. But it is advisable to set into stepper and servo motors once you get comfortable with PMDC motors.

### Battery capacity:
#### Selecting the battery capacity should be our last part of work because it purely depends on your chassis and motors. Here our battery should drive a vacuum cleaner which draws about 3-5A and four PMDC motors. Hence we will require a heavy battery. I have chosen 12V 20Ah SLAB (Sealed lead acid battery) and its pretty bulky making our robot get four PMDC motors to pull this bulky guy.
#### Most of the equipment required are explained above, the other required equipment are
#### 1.DC Vacuum Cleaner 
#### 2.Motor driver (L293D)

![](https://circuitdigest.com/sites/default/files/inlineimages/Arduino-vacuum-cleaner-robot-using-IR-and-ultrasonic-sensor.gif)

![](https://circuitdigest.com/sites/default/files/inlineimages/Arduino-based-obstacle-avoiding-robot.jpg)

## Cleaning modes
#### Cleaning types usually include auto mode for general cleaning, scheduled mode, turbo (maximum clean), edge clean for skirting boards and corners, area cleaning mode for cleaning designated areas, spot or spiral mode for spot cleaning a particular zone, and remote mode, allowing the user to steer the robot to a particularly dirty spot.

## Advantages
#### 1. High performance
#### 2. Time saving 
#### 3. Efficient
#### 4. Easy to use
#### 5. Reduce manual work
#### 6. Minimal maintenance
#### 7. Ideal for people with disabilities
#### 8. Able to go under furniture and around corners
#### 9. Systematic cleaning



### reference
https://www.researchgate.net/publication/232724007_The_Social_Impact_of_a_Systematic_Floor_Cleaner
https://creativecommons.org/licenses/by-nc-nd/4.0/
https://circuitdigest.com/microcontroller-projects/diy-arduino-based-smart-vacuum-cleaning-robot

