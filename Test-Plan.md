# 1. TEST INTRODUCTION
## 1.1 Overview
All of the hardware and its connections, mechanical parts and electrical components will be tested.
## 1.2 Scope
This document includes all the necessary tests and calibrations for the drone hardware.
## 1.3 Terminology
![terminologytable](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/test_terminology.PNG)

# 2. COMPONENTS TO BE TESTED
## 2.1 Flight Control Card ( Ardupilot )
This is our microprocessor responsible for taking inputs from sensors and remote control and produce outputs for ESC to control motors.
## 2.2 	Power Distribution Board Module ( PDB )
The power module is responsible for taking power from the battery and distributing it to the whole system
## 2.3 	Battery ( BAT )
The battery is responsible for supplying all the power necessary for the system.
## 2.4 	ESC ( ESC ) 
ESC is responsible for taking inputs from the autopilot control card and giving motors to the corresponding electrical output for that digital input.
## 2.5 	Motors (MTR)
Motors are responsible for producing enough moments to produce wanted action such as take-off or turning right or landing etc.
## 2.6 	Telemetry ( TLM )
The telemetry module is responsible for communication between ground control and the drone. All the information about the drone can be seen from ground control.
## 2.7 	GPS ( GPS )
The GPS module is responsible for generating GPS outputs for the flight control card.
## 2.8 	Receiver ( RCVR )
The receiver is responsible for taking inputs from the remote control and inputting that information to the flight control card to change pre-defined autonomous actions.
## 2.9 	Communication ( COMM )
Drone’s related parts of communication i.e., telemetry, receiver, radio control
## 2.10 Current and Voltage ( CRNT )
Drone’s electronic parts are tested in aspects regarding to their voltage outputs, current ratings, short circuit test,
## 2.11 Fatigue Behavior (FTG)
For a single time load the mechanism can be strong. However, if the load is applied on a cycle or repeatedly, it can be dangerous
## 2.12 Main Frames Surface Quality ( MFSQ ) 
Although this property is easily inspected, it has great importance. Any crack or deformation on the surface after manufacturing can be dangerous. A crack can propagate and fail the mechanism. 
## 2.13 Mass ( MFM )
Importance of mass in our case is that a drone needs to be light as much as possible. Hence, their designs are made under a mass budget condition. 
## 2.14 Main Frame Shock Absorption ( MFSA )
This is the capacity of energy absorption when an impact force takes place. Dampers are generally used to have this feature. According to the material type or geometry of the damper shock absorption can be different. For our situation this property is important in case of a fall or vibration. 
## 2.15 Main Frame Strength ( MFS )
This property is the most general parameter for the mechanism to protect integrity. It is the resistance to a break or deformation situation.
# 3. FEATURES NOT TO BE TESTED
Further autopilot tests with the image processing will not be tested due to lack of equipment.
# 4. ITEM PASS/FAIL CRITERIA
Describe the general rule to use to decide when a test case passes and when it fails.
## 4.1  Condition of the Hardware

Overall condition is comprising of physical condition of the part.  
 
**Pass:** Parts are in a good condition. 

**Fail:**  Parts are damaged, injured,  burned, broken, falsely soldered. 

## 4.2 State of the Hardware

State of a part is operating state.  
 
**Pass:** There are no restrictions to work properly. 

**Fail:** There are restrictions to work properly.

## 4.3 	Voltage Output

Voltage values in which the electronic part is specified in their data sheet.  
 
**Pass:** Measured voltage is ± 0.5V than specified voltage in the data sheet. 

**Fail:** Measured voltage is greater than ± 0.5V than specified voltage in the data sheet. 

## 4.4 	Current Ratings

Current values between the connections among each part. 
 
**Pass:** There is current flowing through, and it is not considered as harmful for other parts. 

**Fail:** There is current flowing through, but it is considered as not to be harmful for other parts or there is no current whatsoever.



## 4.5 	Short Circuit Test

Short circuit test between positive and negative terminals of each part after the soldering and assembling process over.  
 
**Pass:** There is no short circuit between positive and negative terminals of electronic parts. 

**Fail:** There is short circuit between positive and negative terminals of electronic parts. 

## 4.6 	Communication

Communication systems of drone and their data transmit over protocol. 
 
**Pass:** Any communication system works properly. Data are both receiving and transmitting over the protocol. 

**Fail:** All or any communication system does not work properly. Data are neither receiving nor transmitting or there are any missing info.

## 4.7 	Drop Test

Durability test of the main frame simulated by free fall.

**Pass:** No visible damage or cracks on main frame or any hardware. 

**Fail:** Any damage on main frame or on any hardware. 

## 4.8 	Mass Measurement

Total weight of the drone.

**Pass:** Mass is measured under the budget. 

**Fail:** Mass is measured on the budget. 

## 4.9 	Static Load Test

**Pass:** No break on any parts. 

**Fail:** Any break on a part. 

## 4.10 Fatigue Test

**Pass:** No visible damage or cracks on main frame or any hardware. 

**Fail:** Any damage on main frame or on any hardware. 

## 4.11 Printing Quality Inspection

**Pass:** Any critical crack or deformation are not inspected. 

**Fail:** Any critical crack or deformation are inspected. 

## 4.12 Calibration Tests

Calibration tests of hardware.

**Pass:** Hardware responds correctly to given fake inputs.

**Fail:** Hardware responds wrongly to given fake inputs. 

 
## 4.13 Acceleration Precision Test 

Motor behavior for different throttle input

**Pass:** Motor responds correctly to given inputs.

**Fail:** Motor responds wrongly to given fake inputs. 


## 4.14 Image Processing Software

Software responsible for recognizing objects.

**Pass:** Software recognize specified circle from video input. 

**Fail:** Software doesn’t recognize specified circle from video input.

# 5. REFERENCES
# 6. TEST DESIGN SPECIFICATIONS
## 6.1 	Condition of the Hardware ( COH )
### 6.1.1 Motors
Each motor is inspected in its physical form and are rotated in both ways (clockwise and counterclockwise).
### 6.1.2 ESC
Each ESC is inspected in its physical form, connectors are checked. 
### 6.1.3 PDB ( Power Distribution Board) 
PDB is inspected in its physical form. Mounted micro components are checked.
### 6.1.4 FC ( Flight Control )
Control card is inspected in its physical form. Connection pins are checked. 
### 6.1.5 Receiver
Receiver is inspected in its physical form. Antenna is checked for any deformation. 
### 6.1.6 GPS
GPS is inspected in its physical form.
### 6.1.7 Telemetry
Telemetry is inspected in its physical form. Jumper connectors are checked. 
### 6.1.8 Battery
Battery is inspected in its physical form. Connectors are checked.  
### 6.1.9 Radio Control
Radio control is inspected in its physical form. Power supply is set for 11V to activate. 
### 6.1.10 Test Cases
Here list all the related test cases for this feature.
![cohtable](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/coh_test_table.PNG)
## 6.2 	State of the Parts and Voltage Current Measurements ( SPVCM )
### 6.2.1 Subfeatures to be tested
### 6.2.1.1 Motor
Each motor is supplied with 5-12-22V. Inspected the synchronization buzzer noise as expected.
### 6.2.1.2 ESC
Each ESC is supplied with 5-12-22V. Inspected any unexpected current
### 6.2.1.3 PDB 
PDB is supplied with 5-12-22V. Inspected the red LED which means PDB is working properly. PDB is short circuited to see if the fuse is working properly.  
### 6.2.1.4 Flight Control
Control card is connected to the PC. Inspected the LEDs are blinking, and software recognized the device. Device is moved to see if accelerometer and gyro is working properly.
### 6.2.1.5 Receiver	
Receiver is connected to the FC. Inspected to see if PC reads the data received by the radio link. 
### 6.2.1.6 GPS
GPS is connected to the FC. Inspected to see if PC reads the data and exact location of the drone.  
### 6.2.1.7 Telemetry
Telemetry is connected to the FC. Inspected to see if PC reads the data 
### 6.2.1.8 Battery
Battery is connected to the PDB. Inspected to see if it feeds the board and the electronic parts.
### 6.2.1.9 Radio Control
Radio control is supplied with 11V. Inspected to see if it is working properly.  
### 6.2.2 Test Cases
Here list all the related test cases for this feature
![svpcmtst](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/spvcmtest1.PNG)
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/spvccmtest2.PNG)
## 6.3 	Flight Control Calibration (FCC)

### 6.3.1 Subfeatures to be tested
### 6.3.1.1 Acceleration Calibration (FCC.AC)
Tests flight control card understand the acceleration position.
### 6.3.1.2 Inputs / Outputs ( FCC.IO )
Test input and output stream of FC.
### 6.3.1.3 Compass (FCC.C)
Test if compass module works correctly.
### 6.3.2 Test Cases
Here list all the related test cases for this feature
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/fcctest.PNG)
## 6.4 	Main Frame Tests (MFT)

### 6.4.1 Subfeatures to be tested
### 6.4.1.1	Drop Test (MFT.DT)
Tests main frame strength.
### 6.4.1.2	Mass Measurement ( MFT.MM )
Tests mass of the main frame.
### 6.4.1.3	Fatigue Test ( MFT.FT )
Apply drop test multiple times.
### 6.4.1.4	Static Load Test ( MFT.SLT )
Place weights on the frame.
### 6.4.2 Test Cases
Here list all the related test cases for this feature
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/mftdttest1.PNG)
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/mfttest2.PNG)
## 6.5 	Image Processing (IP)
### 6.5.1 Subfeatures to be tested
### 6.5.1.1	Speed(IP.S)
UAV speed test for image processing
### 6.5.1.2	Ground Clearance(IP.GC)
Required high UAV fly to radius ratio.
### 6.5.1.3	Light (IP.L)
Optimum light test.
### 6.5.1.4	Camera Constancy (IP.CC)
Required camera constancy time in flight for image processing.
### 6.5.2 Test Cases
Here list all the related test cases for this feature
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/ıptest.PNG)
# 7. Detailed Test Cases
## 7.1 IP.S.01
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/ips01test.PNG)
## 7.2 IP.GC.01
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/ipggtable.PNG)
## 7.3 IP.L.01
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/ipltable.PNG)
## 7.4 IP.CC.01
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/ipcctable.PNG)
## 7.5 MFT.DT.01
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/mftdttable.PNG)
## 7.6 MFT.MM.01
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/mftmmtable.PNG)
## 7.7 MFT.FT.01
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/mftfttable.PNG)
## 7.8 MFT.SLT.01
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/mftslttable.PNG)
## 7.9 FCC.AC.01
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/fccactable.PNG)
## 7.10 FCC.AC.02
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/fccac2table.PNG)
## 7.11 FCC.AC.03
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/fccac3table.PNG)
## 7.12 FCC.AC.04
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/fccac4table.PNG)
## 7.13 FCC.IO.01
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/fcciotable.PNG)
## 7.14 FCC.IO.02
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/fccio2table.PNG)
## 7.15 FCC.C.01
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/fccctable.PNG)
## 7.16 FCC.C.02
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/fccc2table.PNG)
## 7.17 FCC.C.03
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/fccc3table.PNG)
## 7.18 FCC.C.04
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/fccc4table.PNG)
## 7.19 SPVCM.09
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/spvcm9table.PNG)
## 7.20 SPVCM.08
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/spvcm8table.PNG)
## 7.21 SPVCM.07
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/spvcm7table.PNG)
## 7.22 SPVCM.06
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/spvcm6table.PNG)
## 7.23 SPVCM.05
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/spvcm5table.PNG)
## 7.24 SPVCM.04
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/spvcm4table.PNG)
## 7.25 SPVCM.03
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/spvcm3table.PNG)
## 7.26 SPVCM.02
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/spvcm2table.PNG)
## 7.27 SPVCM.01
![svpcmtst2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Unmanned-Aerial-Vehicle-UAV-/blob/main/pictures/spvcm1table.PNG)

















