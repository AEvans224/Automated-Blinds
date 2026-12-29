# Automated-Blinds
Co-developed automated blind control system. Alexis Evans developed the sensing and control subsystem for a closed-loop automated blind system using an Arduino Uno, photoresistor, H-bridge motor driver, and DC motor. The Arduino Uno was programed in MATLAB/Simulink to process sensor feedback and control motor direction and speed. 

Co-developed with Kolby Richardson and Trey Raymond in 2023 for academic course final project.

## Mechanical Design
It is important to understand how rotating blinds work in order to understand the design for our project. Typical blinds have a shaft which, when rotated, pulls a string up or down and can rotate the blinds. The shaft is connected to a system of gears and ultimately a rod which users can rotate to open or close the blinds (see Figure 1). For this project we determined we will design our assembly to match a specific blind system that is accessible to our group so it will take 12 rotations to get the blinds from fully closed in one direction to fully closed in another direction. It takes 6 rotations to open the blinds halfway to allow maximum light into the room.

 <img width="510" height="655" alt="image" src="https://github.com/user-attachments/assets/2cc92b24-072f-43cf-b9de-2fb57ccfa402" />
 
Figure 1 Diagram of a blind rod and gear system to rotate the blinds of a typical blind system. 

To connect the motor to the shaft on the blinds we designed and built a coupler piece which can hang onto the existing rod tilter, in place of the standard rod, and is secured to the motor shaft with a zip tie. The motor rests in a 3D printed housing and is secured with adhesive tape. A 3D printed arm attaches to the motor body which extends out to the corner of the wall next to the window (see Figure 2). This modularity allows users to make a new arm based on the exact sizing of the window. This arm is then secured to the wall using adhesive foam tape.

 <img width="391" height="416" alt="image" src="https://github.com/user-attachments/assets/b575aaa6-b164-431c-8143-a1c88c02e497" />
 
Figure 2 Image of the CAD design for the motor housing.

All other components will be stored at the bottom of the window with wires running up to the motor and the light sensor mounted to the window. Figure 3 below shows the motor carrier installed on the rod tilter with wires running up to the motor.

 <img width="436" height="505" alt="image" src="https://github.com/user-attachments/assets/df1276ff-ca2b-45d8-ba14-db9f39f85ddc" />
 
Figure 3 Image of motor and motor carrier mounted on the rod tilter.

## Electrical Design
The electrical design of the mechatronics system is based on the use of a microcontroller, a light sensor, a DC motor, an H-bridge motor driver, and a battery. The microcontroller is used to control the operation of the system, the light sensor is used to detect the amount of light, the DC motor is used to move the blinds, the H-bridge motor driver is used to control the direction of rotation of the DC motor, and the battery provides power to the system.
The microcontroller is a small embedded system that is used to control the closed-loop control system. The microcontroller receives input from the light sensor and the H-bridge motor driver, and outputs signals to control the DC motor rotation and speed. The microcontroller is programmed using MATLAB Simulink.
The DC motor is a type of electric motor that is used to move the system. The DC motor is powered by the battery and rotates when a current is applied to the motor. The direction of rotation of the DC motor is controlled by the H-bridge motor driver.
The H-bridge motor driver is an integrated circuit that is used to control the direction of rotation of a DC motor. The H-bridge motor driver receives input from the microcontroller and it outputs signals to control the direction of rotation and speed of the DC motor.
The battery is a source of power for the system. The battery provides power to the microcontroller, the light sensor, the DC motor, and the H-bridge motor driver. The battery is typically a 9-volt battery.
The electrical design of the mechatronics system is based on the use of a microcontroller, a light sensor, a DC motor, an H-bridge motor driver, and a battery. The microcontroller is used to control the operation of the system, the light sensor r is used to detect the amount of light, the DC motor is used to move the system, the H-bridge motor driver is used to control the direction of rotation and speed of the DC motor, and the battery provides power to the system.

<img width="900" height="1000" alt="IMG_1964" src="https://github.com/user-attachments/assets/23b56b53-da1d-4e82-9ab6-82d78a7040a8" />

<img width="941" height="354" alt="image" src="https://github.com/user-attachments/assets/6b24dc2b-1c0f-453f-a645-8924eee83905" />
<img width="3024" height="4032" alt="IMG_2058" src="https://github.com/user-attachments/assets/25492a89-565a-4852-97b0-31c1ca792aee" />
