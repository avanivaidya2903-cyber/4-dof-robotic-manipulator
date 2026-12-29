# 4-dof-robotic-manipulator

## Project Overview

This project involves the design and development of a 4-Degree-of-Freedom (4-DOF) robotic manipulator using Arduino and servo motors. The manipulator is designed to demonstrate robotic arm movement, joint control, and basic kinematic analysis.

The project focuses on understanding the relationship between joint angles and the end-effector position through forward kinematics.

## Hardware Components

- Arduino Uno
- 4 Servo Motors
- External Battery Supply (4 × AA cells)
- Mechanical links and supporting structure
- Breadboard and connecting wires

## Mechanical Specifications

Approximate link lengths:

- Link 1: 13–13.5 cm
- Link 2: 12 cm
- Link 3: 5 cm

## Kinematics

**Forward Kinematics (Implemented)**

Forward kinematics was implemented to calculate the end-effector position from the given joint angles and link dimensions.

**Inverse Kinematics (Under Development)**

Inverse kinematics was explored to determine the required joint angles for a desired end-effector position. Further work is required to improve the accuracy and reliability of the implementation.

## Control System

- Arduino-based servo motor control.
- Individual control of the base, shoulder, elbow and gripper.
- Servo angle constraints to maintain the mechanical operating range.

## Technologies Used

- Arduino IDE
- Embedded C++
- Robotics
- Forward Kinematics
- Servo Motor Control

## Project Status

Physical manipulator constructed and forward kinematics implemented. Inverse kinematics remains under development.

## Future Improvements

- Improve inverse kinematics implementation.
- Implement reliable position-based movement.
- Develop a graphical user interface for controlling the manipulator.
- Improve movement accuracy and repeatability.

## Prototype Gallery

\<table>   \<tr>     \<td align="center">       \<img src="manipulator-view-1.jpeg" width="220">       \<br>Front View     \</td>     \<td align="center">       \<img src="manipulator-view-2.jpeg" width="220">       \<br>Rear View     \</td>     \<td align="center">       \<img src="manipulator-view-3.jpeg" width="220">       \<br>Side View     \</td>   \</tr> \</table>
