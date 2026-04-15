# Group Project Instruction

## Project Title
> Design and Development of a Physical 2‑Wheeled Differential Drive Mobile Robot with Autonomous Navigation

**Weightage:** 25% of Total Course Grade  
**Team Structure:** 9 Students (divided into 4 specialized units)  
**Mapped CLOs:** CLO1 (C4), CLO2 (C6), CLO3 (P4), CLO4 (A3)

---

## 🎯 Project Synopsis
In this capstone project, your group will operate as a complete robotics engineering team to build a physical 2‑wheeled differential drive mobile robot. You will leverage the open‑source **[Linorobot2](https://github.com/linorobot/linorobot2)** framework, adapting its software and micro‑ROS firmware to work with custom hardware: the **Durian ESP32 microcontroller**, a **LiDAR**, and an **IMU**. The team is divided into four specialized units. Success requires not only individual unit excellence but also seamless communication to integrate all components into a robot capable of autonomous **Nav2 navigation**.

![Cartoon Schematic of Capstone Project Robot](https://github.com/mfauziuthm/ros-fkee/blob/main/Figure/cartoon%20of%20capstone%20project%20robot.jpg)

## 🛠️ Project Outline & Unit Responsibilities

### ⚙️ Unit 1: Base Controller & Power (3 Students – Groups 1 & 5)
**Focus:** Durian ESP32, Motor Control, Encoders, Battery Monitoring  
**Hardware:** Wire DC motors and encoders to Durian ESP32. Ensure proper power and battery monitoring.  
**Firmware (micro‑ROS):** Clone and adapt `linorobot2_hardware` firmware for Durian ESP32.  

**Tasks:**
- Implement PID controller for smooth motor actuation based on `/cmd_vel`.  
- Read wheel encoders to calculate odometry.  
- Read built‑in battery voltage monitor.  
- Publish `/odom` and battery state data via micro‑ROS.

---

### 👁️ Unit 2: Perception (2 Students – Groups 2 & 6)
**Focus:** YDLidar Integration and 2D Scanning  
**Hardware:** Mount YDLidar to chassis for unobstructed field of view. Connect to host PC.  
**Software:**  
- Install and configure `ydlidar_ros2_driver`.  
- Modify Linorobot2 launch files to integrate this driver.  
- Verify `/scan` publishes clean, accurate point cloud data.

---

### 🧭 Unit 3: State Estimation (2 Students – Groups 3 & 7)
**Focus:** MPU6050 IMU or M5StickCPlus IMU, Sensor Fusion  
**Hardware:** Wire IMU to ESP32 I2C pins or create IMU Node. Mount at robot’s center of rotation.  
**Firmware & Software:**  
- Adapt ESP32 micro‑ROS firmware to publish `/imu`.  
- Configure `robot_localization` EKF in Linorobot2 workspace.  
- Fuse wheel odometry (Unit 1) with IMU data to publish stable, drift‑free odometry/TF frame (`odom → base_link`).

---

### 💻 Unit 4: Simulation & Navigation (2 Students – Groups 4 & 8)
**Focus:** URDF Adaptation, Gazebo Simulation, Nav2 Tuning  
**Simulation:** Adapt `linorobot2_description` URDF to match physical robot dimensions and sensor placements. Test in Gazebo Harmonic.  
**Navigation (Nav2 & SLAM):**  
- Use `slam_toolbox` to generate 2D map.  
- Modify `linorobot2_navigation` parameters (costmap footprint, inflation radius, velocity limits).  
- Command robot via RViz for autonomous waypoint navigation.

---

## 🤝 Integration Phase
Final phase, must be spent together:  
- Unit 4 cannot tune Nav2 if Unit 1’s motors are jittery.  
- Unit 3 cannot fuse data if Unit 2’s LiDAR is misaligned.  
**Grading depends on unified robot performance.**

---

## 📋 Deliverables
- **Unified Code Repository:** GitHub repo with adapted Linorobot2 ROS 2 workspace and Durian ESP32 firmware.  
- **Live Demonstration:** Robot maps area and navigates autonomously while avoiding obstacles.  
- **Comprehensive Technical Report:** Unified team report with chapters per unit (hardware, software, integration challenges, parameter tuning).

---

## 📊 Grading Rubric (25 Marks Total)

| Assessment Criteria | Max Marks | Mapped CLO | Excellent Execution Standard |
|---------------------|-----------|------------|------------------------------|
| 1. Base Control & Perception (Unit 1 & 2) | 6 | CLO2 (C6) | Robust ESP32 firmware, smooth PID control, clean `/scan` data, accurate `/odom` & battery topics |
| 2. State Estimation & Simulation (Unit 3 & 4) | 6 | CLO3 (P4) | Accurate URDF, successful sensor fusion, Gazebo simulation without TF errors |
| 3. Full System Autonomous Navigation (Integration) | 6 | CLO1 (C4) | Seamless integration, clean map generation, smooth collision‑free Nav2 navigation |
| 4. Technical Report & Repository Quality | 4 | CLO2 (C6) | Thorough explanation of challenges/solutions, modular and well‑documented code |
| 5. Professional Ethics & Collaboration | 3 | CLO4 (A3) | Excellent teamwork, safe hardware practices, academic integrity in open‑source attribution |
| **TOTAL MARKS** | **25** | – | – |
