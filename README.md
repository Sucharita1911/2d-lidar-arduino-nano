# Low-Cost 2D LiDAR System using Arduino Nano

A servo-based scanning system that uses a Time-of-Flight (ToF) distance sensor to map its surroundings and display them as a 2D polar plot.

## Components
- Arduino Nano
- ToF distance sensor
- Servo motor
- USB cable and jumper wires

## How It Works
1. The servo rotates the ToF sensor in small angle steps.
2. The sensor measures the distance at each angle.
3. The distance data is processed in Python.
4. Matplotlib draws a real-time 2D polar plot of the surroundings.

## Software
- Arduino (C/C++)
- Python with Matplotlib

## Circuit Diagram
![Circuit diagram](circuit.png)

## Project Photo
![Project setup](setup.jpg)

## Further Exploration
Explored ROS2-based 3D LiDAR for robotic perception and visualization.
