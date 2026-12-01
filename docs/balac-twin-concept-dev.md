# Balac Twin

## 1. System Context & Boundary
### 1.1 System-of-Interest (SoI)

**System Name:** Balac Twin

#### 1.1.1 Physical Elements

Description: The physical system is M5Stack BALA-C PLUS ESP32 Self-Balancing Robot Kit with the physical elements stated below.

- Microcontroller Unit: ESP32-PICO-D4
- Actuators: 2x 360° servo motors
- Motor Slave: STM32F030F4P6 (motor sub-controller on I2C 0x38 driving the L9110S)
- Battery Sensing: AXP192
- Battery: Rechargeable/replaceable 16340 cell
- IMU Sensor: MPU6886
- Mechanical:
  - Chassis (rigid body)
  - 2x wheels
  - 2x wheel connectors
  - 2x screws

#### 1.1.2 Software Elements

- Embedded Firmware: 
    - C++ FreeRTOS firmware on the ESP32 for sensor sampling
    - wireless telemetry streaming, and I2C motor control
- Host Middleware Bridge: 
    - ingests wireless telemetry from the ESP32
    - publishes ROS 2 topics and state transforms to the visualization tool
- Control Algorithm: 
    - PID closed-loop control
    - MPC
    - Reinforcement Learning
- Pendulum Dynamics: State-space model
- 3D Geometry: 
    - Parametric URDF
    - meshes representing the M5Stack BALA-C PLUS ESP32 self-balancing robot

### 1.2. External and Boundary Interactions

#### 1.2.1 Human Operators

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

#### 1.2.2 Enabling Infrastructure

- Linux OS: 
    - Provides computational resources
    - runs the visualization tools
- Local Wi-Fi Network: Provides runtime telemetry communication
- USB: Provides the wired data link used to flash firmware
- External Power Supply: Charges the battery

#### 1.2.3 External Tools

- RViz2 or Foxglove: 
    - consumes the ROS 2 topics and URDF of the SoI
    - renders 3D graphics that move based on the subscribed ROS 2 topics
    - displays battery state

#### 1.2.4 Physical Environment

- Room Environment: 
    - Obstacles
    - floor surface
    - physical disturbances

### 1.3. Phase Split

| Phase                   | Included Capabilities | Explicitly Deferred |
| ----------------------- | --------------------- | ------------------- |
| Phase 1: Digital Shadow | Embedded IMU (MPU6886) and battery (AXP192) sampling on the ESP32, wireless telemetry streaming to the Linux host, C++ ROS2 bridge publishing topics and transform, and 3D visualization of the robot state/movement, I2C motor actuation, PID control execution on physical hardware | the state-space pendulum dynamics model, bidirectional host-to-robot commands, MPC, and Reinforcement Learning |
| Phase 2: Digital Master | Physics simulation of the robot state and movement using state-space pendulum dynamics model, PID, MPC, and reinforcement learning deployment on the simulation, switching between and evaluating control algorithms in simulation, publishing simulated ROS 2 state topics and transforms for 3D visualization | bidirectional host-to-robot commands, real-time model-vs-sensor residual comparison, and closed-loop control execution on physical hardware |
| Phase 3: Digital Twin | Bidirectional host-to-robot communication, real time model-vs-sensor comparison, switching between control algorithms in robot and simulation, closed-loop control execution on physical hardware | autonomous navigation, obstacle avoidance, cloud telemetry storage |  

### 1.4. Terminology Definitions

- **Digital Shadow**: The unidirectional, live stream of measured IMU sensor and battery state data reflecting the real physical state of this specific hardware unit.

- **Digital Master**: The underlying version-controlled artifacts of the SoI (SysML v2 architecture, parametric URDF geometry, and state-space dynamics model) that drive the simulation of the physical system defining how the balancing robot is expected to behave under a given closed-loop control algorithm.

- **Digital Twin**: The bidirectional integration of the Digital Master and Digital Shadow. It compares expected model behavior against measured sensor data in real time to evaluate the control algorithm effectiveness and also switch the control algorithms in the physical system and the simulation.

## 2. Stakeholder Needs & Hard Constrains

### 2.1. Stakeholder Register
| ID    | Stakeholder             | Primary Interest    |
| ----- | ----------------------- | ------------------- |
| SH-01 | Project Owner (Me)      | Learn and implement MBSE, embedded C++ and ROS2 within home environtment, budget constraints, and time limit. |
| SH-02 | Technical Reviewer      | Evaluates engineering methodology, tracability from architecture to code, and verifiable test proof in Git. |
| SH-03 | Human Operator (Me)     | Runs and tests the hardware safely on the desk or floor without electrical hazard and complex setup. |

### 2.2. Stakeholder Needs

| ID     | Source      | Stakeholder Need Statement    |
| ------ | ----------- | ----------------------------- |
| STK-01 |

### 2.3. Hard Constraints