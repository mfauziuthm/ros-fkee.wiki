# 🔬 Lab Activity 6: Autonomous Navigation (Online Modality)

**Course:** ROS-FKEE

**Total Marks:** 19 Marks

**Software Requirements:** Ubuntu 24.04 (native or WSL2), ROS 2 Jazzy Jalisco, Gazebo Harmonic

---

## 🎯 Objective

To construct, configure, and deploy the ROS 2 autonomous navigation stack (`nav2`), enabling a custom differential drive robot model to perform real-time perception, optimal path planning, and autonomous trajectory execution within a simulated environment. Furthermore, to demonstrate engineering proficiency, theoretical comprehension, and professional digital organization through a combined video and written submission.

---

## 📋 Submission Requirements

This laboratory is executed entirely online. Your final submission to the learning management system must include two distinct artifacts:

1. **A Demonstration Video (MP4 format or unlisted YouTube link):** A continuous, unedited screen recording showing the complete execution of Part A. Your screen topology must be organized so that terminal windows do not obscure Gazebo or RViz2.
2. **A Written Lab Report (PDF format):** Containing answers to the Cognitive Assessment in Part B, clear screenshots of your generated map files (`.yaml` and `.pgm`), and properly formatted snippets of your customized configuration files demonstrating structured code cleanliness.

---

## 🛠️ Part A: Psychomotor Tasks & System Integration (10 Marks Total)

### Step 1: Workspace Setup and Prerequisite Integration

1. Navigate to your ROS 2 workspace source directory:
```bash
cd ~/ros2_ws/src

```


2. Create a new Python-based package named `lab6_navigation` containing the mapping and navigation dependencies:
```bash
ros2 pkg create --build-type ament_python lab6_navigation --dependencies rclpy nav2_bringup slam_toolbox rviz2 nav2_map_server

```


3. Create the required workspace directory structure:
```bash
cd lab6_navigation
mkdir launch maps config

```


4. **Crucial Configuration:** Update your `setup.py` file to ensure the `launch`, `maps`, and `config` directories are properly compiled into the system `share` directory.

### Step 2: Environment Mapping (The SLAM Phase) — [3 Marks]

*Marks are awarded for generating a complete, artifact-free occupancy grid map.*

1. **Launch the Simulation (Terminal 1):** Launch your custom Gazebo simulation environment from Lab 5.
```bash
ros2 launch lab5_simulation gazebo_sim.launch.py

```


2. **Initialize the Communication Bridge (Terminal 2):** Bridge the `/cmd_vel`, `/scan`, and `/odom` topics. Ensure no lidar tracking or transform (TF) errors occur.
3. **Launch SLAM Toolbox (Terminal 3):** Run the asynchronous SLAM node:
```bash
ros2 launch slam_toolbox online_async_launch.py

```


4. **Launch RViz2 Visualization (Terminal 4):** Open `rviz2`. Add a `Map` display (topic: `/map`) and a `LaserScan` display (topic: `/scan`). Set the Global Fixed Frame to `map`.
5. **Teleoperate to Map (Terminal 5):** Run the keyboard teleoperation node:
```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard

```


6. **Action Required for Video Evidence:** Drive the robot systematically around the entire environment. Keep your video recording continuous as the boundaries sharpen. Ensure there are no critical gaps or stray probabilistic noise patterns in your outer walls.
7. **Serialize the Map (Terminal 6):** Save the occupancy grid once completed:
```bash
cd ~/ros2_ws/src/lab6_navigation/maps
ros2 run nav2_map_server map_saver_cli -f my_world_map

```


*Verify that `my_world_map.yaml` and `my_world_map.pgm` are generated.*

### Step 3: Navigation Configuration & Launch Design — [3 Marks]

*Marks are awarded for correct launch inclusions, path mapping, and package compilation structure.*

1. Copy the default navigation parameter profiles into your local config directory to customize them:
```bash
cp /opt/ros/jazzy/share/nav2_bringup/params/nav2_params.yaml ~/ros2_ws/src/lab6_navigation/config/

```


2. Create a new file named `auto_nav.launch.py` inside your `launch` directory. Write a structured Python script that pulls the share directory paths for `nav2_bringup` and `lab6_navigation`, targets your local `my_world_map.yaml` and custom `nav2_params.yaml`, and activates `use_sim_time: 'true'`.
3. Build and source your updated package workspace:
```bash
cd ~/ros2_ws
colcon build --packages-select lab6_navigation
source install/setup.bash

```



### Step 4: Parameter Tuning & Autonomous Path Execution — [4 Marks]

*Marks are awarded for configuring safety bounds and successfully reaching a target destination without structural collisions.*

1. **Tuning for Collision Avoidance:** Open your local `nav2_params.yaml`. Locate the `inflation_radius` parameter declared under both the `global_costmap` and `local_costmap` sections. Change the default parameters to establish a wider protective buffer zone (e.g., set to `0.55` meters or higher) to keep the robot from scraping walls.
2. **Execute Navigation:** Ensure your simulation and bridge are running, then launch your custom script:
```bash
ros2 launch lab6_navigation auto_nav.launch.py

```


3. **Action Required for Video Evidence:** Open RViz2, add the global and local costmap visual layers, and use the **2D Nav Goal** tool to place a target pose on the opposite side of the map.
4. The recording must clearly capture the robot computing its path globally, dynamically generating velocities locally, maintaining its protective mathematical inflation distance from walls, and coming to a smooth, complete halt at its destination.

---

## 🧠 Part B: Cognitive Assessment (6 Marks Total)

*Provide dense, concise, one-paragraph technical explanations for each question in your PDF report.*

1. **(2 Marks) Dual Costmap Architecture:** Explain the distinct operational roles of the *Global Costmap* and the *Local Costmap* during an active navigation loop. Explicitly define what distinct data inputs/sources each map relies on to compute spatial costs.
2. **(2 Marks) Sensor Fusion Dependencies:** Why must the Nav2 framework simultaneously process Odometry data and Laser Scan (LiDAR) data? Detail the mathematical function of each sensor stream. Predict the exact catastrophic navigational failure that will occur if the physical robot experiences significant wheel slip.
3. **(2 Marks) Spatial Risk & Kinematics:** Define what the `inflation_radius` parameter represents conceptually in robot navigation. Explain the specific physical risk to the structural chassis of the robot (both simulated and real-world) if this mathematical value is set at, or dangerously close to, `0.0`.

---

## 🤝 Part C: Affective Assessment & Digital Standards (3 Marks Total)

*Marks are calculated from the professional composition of your digital submission artifacts.*

* **(1 Mark) Workspace Topology & Digital Organization:** Full marks are awarded if your submitted video features a clean, tiled screen arrangement. Terminal overlays must not block or obscure the visual telemetry of your robot inside Gazebo or RViz2.
* **(1 Mark) Systematic Engineering & Troubleshooting:** The video or report must demonstrate an engineering approach to debugging. If errors happen, show a systematic cycle of modifying parameters in `nav2_params.yaml`, re-building, and restarting nodes, rather than random trial-and-error clicks or repetitive full-system reboots.
* **(1 Mark) Code Cleanliness & Report Presentation:** Your final PDF report must look professional. Code snippets (launch script and parameter modifications) must display uniform indentation, meaningful variable names, and clear, legible figure captures of your output `.yaml` and `.pgm` map files.