# Balac Twin

## 1. System-of-Interest (SoI)

**System Name:** Balac Twin

### 1.1 Physical Elements

- Microcontroller Unit: ESP32-PICO-D4
- Actuators: Two 360° servo motors
- Motor Slave: STM32F030F4P6 (motor sub-controller on I2C 0x38 driving the L9110S)
- Battery Sensing: AXP192
- Battery: Rechargeable/replaceable 16340 cell
- IMU Sensor: MPU6886
- Mechanical:
  - Chassis (rigid body)
  - 2 wheels
  - 2 wheel connectors
  - 2 screws

### 1.2 Software Elements

- Embedded Firmware: C++ FreeRTOS firmware on the ESP32 for sensor sampling, wireless telemetry streaming, and I2C motor control
- Host Middleware Bridge: Ingests wireless telemetry from the ESP32, publishes ROS 2 topics and state transforms to the visualization tool
- Control Algorithm: PID closed-loop control, MPC, Reinforcement Learning
- Pendulum Dynamics: State-space model
- 3D Geometry: Parametric URDF or meshes representing the M5Stack BALA-C PLUS ESP32 self-balancing robot

## 2. External and Boundary Interactions

### 2.1 Human Operators

- Runtime Operator:
  - Powers the system on/off
  - Observes the 3D visualization
  - Performs manual testing
  - Monitors the battery state
- Developer:
  - Assembles the robot
  - Authors SysML v2 models
  - Flashes C++ firmware via USB
  - Deploys C++ ROS 2 updates
  - Updates and deploys the control logic

### 2.2 Enabling Infrastructure

- Linux OS: Provides computational resources, runs the visualization tools
- Local Wi-Fi Network: Provides runtime telemetry communication
- USB: Provides the wired data link used to flash firmware
- External Power Supply: Charges the battery

### 2.3 External Tools

- RViz2 or Foxglove: Consumes the ROS 2 topics and URDF of the SoI, renders 3D graphics that move based on the subscribed ROS 2 topics, displays battery state

### 2.4 Physical Environment

- Room Environment: Obstacles, floor surface, physical disturbances