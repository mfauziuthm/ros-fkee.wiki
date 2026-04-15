<!-- 📌 Floating Menu -->
<div style="position:fixed; top:100px; right:20px; width:220px; background:#f9f9f9; border:1px solid #ccc; padding:12px; border-radius:8px; box-shadow:2px 2px 6px rgba(0,0,0,0.2); font-size:14px;">

  <h3 style="margin-top:0; text-align:center;">📂 Menu</h3>
  <ul style="list-style:none; padding-left:0; line-height:1.6;">
    <li><a href="#introduction">📖 Introduction / Pengenalan</a></li>
    <li><a href="#lecture-notes">📚 Lecture Notes / Nota Kuliah</a></li>
    <li><a href="#lab-activities">💻 Lab Activities / Aktiviti Makmal</a></li>
    <li><a href="#capstone-project">🎓 Capstone Project / Projek Akhir</a></li>
    <li><a href="#linorobot2">🤖 Linorobot2 Link</a></li>
  </ul>
</div>


# Group Project Instruction

## Project Title
> Design and Development of a Physical 2‑Wheeled Differential Drive Mobile Robot with Autonomous Navigation

**Weightage:** 25% of Total Course Grade  
**Team Structure:** 9 Students (divided into 4 specialized units)  
**Mapped CLOs:** CLO1 (C4), CLO2 (C6), CLO3 (P4), CLO4 (A3)

---

## 📌 What is the Capstone Project?
A capstone project for a Robot Operating System (ROS) course is a culminating, hands-on engineering challenge in which you apply the entire ROS framework to build a functioning, semi-autonomous or autonomous robotic system.

Instead of writing isolated scripts or completing step-by-step tutorials, a ROS capstone requires you to design an entire system architecture from scratch. You will act as a full-stack robotics software engineer, integrating sensors, actuators, and logic to solve a specific physical or simulated problem.

---
## 🎯 Project Synopsis
In this capstone project, your group will operate as a complete robotics engineering team to build a physical 2‑wheeled differential drive mobile robot. You will leverage the open‑source **[Linorobot2](https://github.com/linorobot/linorobot2)** framework, adapting its software and micro‑ROS firmware to work with custom hardware: the **Durian ESP32 microcontroller**, a **LiDAR**, and an **IMU**. The team is divided into four specialized units. Success requires not only individual unit excellence but also seamless communication to integrate all components into a robot capable of autonomous **Nav2 navigation**.

![Cartoon Schematic of Capstone Project Robot](https://github.com/mfauziuthm/ros-fkee/blob/main/Figure/cartoon%20of%20capstone%20project%20robot.jpg)

---
## 🌟 Benefits of the Capstone Project
- **Practical Application of Skills**  
  Students apply theoretical knowledge (ROS 2, micro‑ROS, Nav2, SLAM, sensor fusion) in a real-world robotics system.  

- **Teamwork & Collaboration**  
  Each Unit specializes in a subsystem, but overall success depends on seamless integration — mirroring industry practice.  

- **System-Level Thinking**  
  Students learn how subsystems interact and how failures in one affect the entire robot.  

- **Professional Preparation**  
  Builds confidence in handling hardware, firmware, and simulation tools, preparing students for research or industry roles.  

- **Ethics & Integrity**  
  Reinforces safe hardware practices and proper attribution of open-source resources, aligning with professional standards.  

- **Innovation & Creativity**  
  Encourages adaptation of existing frameworks (Linorobot2, micro‑ROS) to custom hardware, fostering engineering creativity.  
---
## 🛠️ Project Outline & Unit Responsibilities

### ⚙️ Unit 1: Base Controller & Power System (3 Students – Groups 1 & 5)
**Focus:** Durian ESP32, Motor Control, Encoders, Battery Monitoring  
**Hardware:** Wire DC motors and encoders to the Durian ESP32. Ensure proper power and battery monitoring.  
**Firmware (micro‑ROS):** Clone and adapt `linorobot2_hardware` firmware for Durian ESP32.  

**Tasks:**
- Implement PID controller for smooth motor actuation based on `/cmd_vel`.  
- Read wheel encoders to calculate odometry.  
- Read built‑in battery voltage monitor.  
- Publish `/odom` and battery state data via micro‑ROS.

---

### 👁️ Unit 2: Perception & LiDAR Integration(2 Students – Groups 3 & 7)
**Focus:** Lidar Integration and 2D Scanning  
**Hardware:** Mount Lidar to the chassis for an unobstructed field of view. Connect to the host PC.  
**Software:**  
- Install and configure `ydlidar_ros2_driver`.  
- Modify Linorobot2 launch files to integrate this driver.  
- Verify `/scan` publishes clean, accurate point cloud data.

---

### 🧭 Unit 3: State Estimation & Sensor Fusion (2 Students – Groups 2 & 6)
**Focus:** MPU6050 IMU or M5StickCPlus IMU, Sensor Fusion  
**Hardware:** Wire IMU to ESP32 I2C pins or create IMU Node. Mount the robot’s center of rotation.  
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

## 📊 Detailed Grading Rubric (25 Marks Total)

| Assessment Criteria | Max Marks | Mapped CLOs | Excellent Execution Standard | Detailed Breakdown |
|----------------------|-----------|-------------|------------------------------|--------------------|
| **1. Unit 1 (Base Control & Power) + Unit 2 (Perception)** | 6 | CLO2 (C6) | Robust Durian ESP32 firmware, smooth PID motor control, clean LiDAR /scan data, accurate odometry & battery publishing. | - **Hardware Wiring (1 mark):** Correct wiring of motors, encoders, battery, and LiDAR.<br>- **Firmware Development (2 marks):** Stable micro‑ROS firmware, reliable transport (USB preferred over Wi‑Fi).<br>- **Motor Control (1 mark):** PID constants tuned to eliminate jitter.<br>- **Data Publishing (1 mark):** Accurate /odom and battery state.<br>- **LiDAR Integration (1 mark):** Clean /scan topic with correct frame alignment. |
| **2. Unit 3 (State Estimation) + Unit 4 (Simulation & Navigation)** | 6 | CLO3 (P4) | Accurate URDF, stable EKF fusion of odometry + IMU, Gazebo simulation without TF errors. | - **IMU Integration (1 mark):** Correct wiring and publishing of /imu topic.<br>- **EKF Configuration (2 marks):** Proper fusion of wheel odometry + IMU, minimal drift.<br>- **URDF Modeling (1 mark):** Physical dimensions and sensor placement correctly reflected.<br>- **Simulation (2 marks):** Gazebo runs smoothly, no TF tree errors, robot behaves realistically. |
| **3. Full System Autonomous Navigation (Integration Phase)** | 6 | CLO1 (C4) | Robot generates clean maps and executes collision‑free Nav2 navigation. | - **System Integration (2 marks):** All Units’ outputs merged seamlessly.<br>- **Mapping (2 marks):** slam_toolbox produces accurate 2D maps.<br>- **Navigation (2 marks):** Smooth waypoint execution, dynamic obstacle avoidance, positional accuracy within ±5 cm. |
| **4. Technical Report & Repository Quality** | 4 | CLO2 (C6) | Unified, well‑structured report with modular, documented code. | - **Report Structure (1 mark):** Follows template, clear division of Unit chapters.<br>- **Technical Depth (1 mark):** Detailed explanations of wiring, firmware, EKF, Nav2 tuning.<br>- **Repository Quality (1 mark):** Modular, well‑documented GitHub repo.<br>- **Professional Presentation (1 mark):** Proper formatting, citations, appendices with demo links. |
| **5. Professional Ethics & Collaboration** | 3 | CLO4 (A3) | Excellent teamwork, safe practices, academic integrity. | - **Collaboration (1 mark):** Evidence of cross‑Unit communication.<br>- **Hardware Safety (1 mark):** Neat wiring, safe battery handling.<br>- **Ethics (1 mark):** Proper attribution of open‑source code, no plagiarism in report. |
