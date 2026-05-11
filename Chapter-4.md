# Transformations and Simulation in ROS 2

---

## 4.1 Understanding ROS 2 Transformations (TF2)

In robotics, a robot consists of multiple physical parts (e.g., chassis, wheels, sensors, arms). Each part exists in a specific 3D space. **TF2 (Transform version 2)** is the ROS 2 package that lets the user keep track of multiple coordinate frames over time.

- TF2 maintains the relationship between coordinate frames in a **tree structure buffered in time**.  
- This allows users to transform points, vectors, and poses between any two coordinate frames at any desired point in time.

### 🔹 Core Concepts
- **Coordinate Frames**: Every component of a robot has its own local coordinate system (e.g., `base_link`, `lidar_link`).  
- **TF Tree**: Transformations are organized as a tree. Every frame has exactly one parent frame, preventing cycles.  
  - Common hierarchy: `map → odom → base_link → [sensor_links]`  
- **Broadcasters**: Nodes that publish transform data to `/tf` and `/tf_static`.  
- **Listeners**: Nodes that subscribe to `/tf`, storing the history of transforms and providing an API to query transforms.  

> **Note:**  
> - **Static transform (`/tf_static`)** → for components that never move relative to each other (e.g., camera fixed to chassis).  
> - **Dynamic transform (`/tf`)** → for moving parts (e.g., spinning wheel, robot moving relative to map).  

### 🧭 ROS Coordinate Frame Conventions ([REP 103](https://www.ros.org/reps/rep-0103.html))

ROS 2 adopts **SI units** and a **right‑handed coordinate system** for all frames.  
These conventions ensure consistency across TF trees, URDF models, and Gazebo simulations.

| Frame Type       | Axis Orientation                  | Typical Use             | Notes                          |
|------------------|-----------------------------------|-------------------------|--------------------------------|
| **Body‑fixed**   | **X → forward**, **Y → left**, **Z → up** | Mobile robots, manipulators | Standard ROS 2 convention for physical bodies |
| **Geographic (ENU)** | **X → east**, **Y → north**, **Z → up** | Mapping, localization   | Used for short‑range Cartesian coordinates |
| **Optical frames** | **Z → forward**, **X → right**, **Y → down** | Cameras, depth sensors | Marked with `_optical` suffix |
| **NED frames**   | **X → north**, **Y → east**, **Z → down** | Aerial, marine systems  | Marked with `_ned` suffix |

#### 🔄 Rotation Representation
- **Roll** → rotation about X  
- **Pitch** → rotation about Y  
- **Yaw** → rotation about Z  

Yaw increases **counter‑clockwise** when viewed from above; in ENU, zero yaw points **east**.

#### 📐 Units and Chirality
- All measurements use **SI units** (meters, kilograms, seconds, radians).  
- All coordinate systems are **right‑handed** — curl fingers from X to Y, thumb points along Z (up).  
- Hardware drivers must transform data before publishing to standard ROS messages.

---


## 4.2 Unified Robot Description Format (URDF)

Before simulation, ROS 2 needs to know the robot’s structure, joints, and physical properties. The **URDF** is an XML format used to represent a robot model.

### 🔹 Key URDF Tags

| Tag        | Description |
|------------|-------------|
| `<robot>`  | Root element encapsulating the entire robot model. |
| `<link>`   | Defines a rigid body (visual geometry, collision geometry, inertial properties). |
| `<joint>`  | Defines the kinematic/dynamic connection between two links. |
| `<material>` | Defines color and texture of visual elements. |

## Joint Types

In URDF, joints define how two links are connected and how they can move relative to each other.

- **fixed**  
  The child link is rigidly attached to the parent link.  
  *Example: caster wheel permanently attached to chassis.*

- **continuous**  
  A hinge joint that rotates along an axis with no upper or lower limits.  
  *Ideal for wheels.*

- **revolute**  
  A hinge joint that rotates along an axis but has strict limits.  
  *Example: robotic elbow.*

- **prismatic**  
  A sliding joint that moves along an axis with limits.  
  *Example: linear actuator.*

---

## Xacro (XML Macros)

Writing raw URDF can be repetitive and difficult to maintain. **Xacro** is a macro language for URDF that makes robot descriptions more modular and reusable.

### 🔹 Features
- Use **variables** and **constants**  
- Perform **mathematical expressions**  
- Define **reusable macros** (e.g., a generic wheel definition)  
- Simplify large URDF files by reducing duplication  

### 🔹 Example
```xml
<xacro:macro name="wheel" params="prefix y_offset">
  <link name="${prefix}_wheel">
    <visual>
      <geometry>
        <cylinder radius="0.1" length="0.05"/>
      </geometry>
    </visual>
  </link>

  <joint name="${prefix}_wheel_joint" type="continuous">
    <parent link="base_link"/>
    <child link="${prefix}_wheel"/>
    <origin xyz="0.1 ${y_offset} -0.05" rpy="1.5708 0 0"/>
    <axis xyz="0 0 1"/>
  </joint>
</xacro:macro>

<!-- Reuse the macro for left and right wheels -->
<xacro:wheel prefix="left" y_offset="0.175"/>
<xacro:wheel prefix="right" y_offset="-0.175"/>
```

## 4.3 Simulation in Gazebo (Harmonic)

**Gazebo Harmonic** is the latest generation of the Gazebo simulator, offering improved physics, rendering, and ROS 2 integration.  
It calculates **gravity, friction, collisions, and sensor data** (LiDAR, cameras, IMU) in real time.

---

### 🔹 Bridging ROS 2 and Gazebo Harmonic

To make your URDF/Xacro robot move in Gazebo Harmonic, you must bridge the ROS 2 network with the simulator.

- **Spawning the Robot**  
  - Use the `create` node from the `ros_gz_sim` package.  
  - This node takes your URDF/Xacro description and injects the robot model into the Gazebo world.

- **Robot State Publisher**  
  - Reads the URDF and publishes **static transforms** to the TF tree.  
  - Ensures all links are correctly represented in ROS 2.

- **Gazebo Plugins**  
  - XML tags in the URDF load specific Gazebo C++ libraries.  
  - These plugins bridge Gazebo physics to ROS topics.  
  - Example: A laser plugin uses Gazebo’s ray‑casting to generate data and publishes it as `sensor_msgs/LaserScan`.

---

### 🔹 Workflow Summary
1. **Define robot model** in URDF/Xacro.  
2. **Launch Gazebo Harmonic** with an empty world:  
   ```bash
   gz sim empty.sdf
   ```
3. **Robot State Publisher** ensures transforms are published.  
4. **Gazebo plugins** connect simulated sensors/actuators to ROS 2 topics.  
5. **ROS 2 nodes** (e.g., teleop, SLAM, navigation) interact with the simulated robot just like with a physical robot.  

---

## 🤖 4.4 Example: Building a 2WD Differential Drive Robot Step‑by‑Step

In this complete example, we will set up the simulation environment, write the physical blueprint for a 2-Wheel Drive (2WD) robot equipped with a LiDAR sensor, and launch a multi-terminal simulation to manually drive it.

### Prerequisites: Install Required Packages

Ensure **Gazebo Harmonic** and ROS 2 integration tools are installed. Run the following commands:

```bash
# Simulator + ROS integration
sudo apt install ros-jazzy-ros-gz

# Communication bridge (ROS ↔ Gazebo)
sudo apt install ros-jazzy-ros-gz-bridge

# Xacro (compile robot XML macros)
sudo apt install ros-jazzy-xacro
```

## 📦 Part 1: Workspace and Package Setup

First, we need a ROS 2 package to organize our robot's files.

1.  **Create the Workspace and Package:**
      
    ```
    mkdir -p ~/ros2_ws/src
    cd ~/ros2_ws/src
    ros2 pkg create --build-type ament_python my_robot_description
    cd my_robot_description
    mkdir urdf
    ```
    

## 📐 Part 2: The Robot Blueprint (URDF/Xacro)

Create a file named `my_2wd_robot.urdf.xacro` inside the `urdf` folder and paste the code below.

**What makes this work?**

*   **Macros:** We use `<xacro:macro>` to calculate inertia and avoid writing the wheel code twice.
    
*   **Plugins:** The `<gazebo>` tags at the bottom load the `Sensors` engine for the LiDAR, the `DiffDrive` system for movement, and the `JointStatePublisher` to keep track of wheel rotations.
    

```xml
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro" name="my_2wd_robot">

  <xacro:macro name="box_inertia" params="m w h d">
    <inertial>
      <mass value="${m}"/>
      <inertia ixx="${(m/12) * (h*h + d*d)}" ixy="0.0" ixz="0.0"
               iyy="${(m/12) * (w*w + d*d)}" iyz="0.0"
               izz="${(m/12) * (w*w + h*h)}"/>
    </inertial>
  </xacro:macro>

  <xacro:macro name="cylinder_inertia" params="m r h">
    <inertial>
      <mass value="${m}"/>
      <inertia ixx="${(m/12) * (3*r*r + h*h)}" ixy="0" ixz="0"
               iyy="${(m/12) * (3*r*r + h*h)}" iyz="0"
               izz="${(m/2) * (r*r)}"/>
    </inertial>
  </xacro:macro>

  <link name="base_footprint"/>

  <link name="base_link">
    <visual>
      <geometry><box size="0.4 0.3 0.1"/></geometry>
      <material name="blue"><color rgba="0 0 1 1"/></material>
    </visual>
    <collision>
      <geometry><box size="0.4 0.3 0.1"/></geometry>
    </collision>
    <xacro:box_inertia m="5.0" w="0.4" h="0.3" d="0.1"/>
  </link>

  <joint name="base_joint" type="fixed">
    <parent link="base_footprint"/>
    <child link="base_link"/>
    <origin xyz="0 0 0.1" rpy="0 0 0"/>
  </joint>

  <xacro:macro name="wheel" params="prefix y_offset">
    <link name="${prefix}_wheel">
      <visual>
        <geometry><cylinder radius="0.1" length="0.05"/></geometry>
        <material name="black"><color rgba="0 0 0 1"/></material>
      </visual>
      <collision>
        <geometry><cylinder radius="0.1" length="0.05"/></geometry>
      </collision>
      <xacro:cylinder_inertia m="1.0" r="0.1" h="0.05"/>
    </link>
    <joint name="${prefix}_wheel_joint" type="continuous">
      <parent link="base_link"/>
      <child link="${prefix}_wheel"/>
      <origin xyz="0.1 ${y_offset} -0.05" rpy="1.5708 0 0"/>
      <axis xyz="0 0 1"/>
    </joint>
  </xacro:macro>

  <xacro:wheel prefix="left" y_offset="0.175"/>
  <xacro:wheel prefix="right" y_offset="-0.175"/>

  <link name="caster_wheel">
    <visual>
      <geometry><sphere radius="0.05"/></geometry>
    </visual>
    <collision>
      <geometry><sphere radius="0.05"/></geometry>
    </collision>
    <inertial>
        <mass value="0.1"/>
        <inertia ixx="0.0001" ixy="0" ixz="0" iyy="0.0001" iyz="0" izz="0.0001"/>
    </inertial>
  </link>

  <joint name="caster_joint" type="fixed">
    <parent link="base_link"/>
    <child link="caster_wheel"/>
    <origin xyz="-0.15 0 -0.05" rpy="0 0 0"/>
  </joint>

  <link name="laser_frame">
    <visual>
      <geometry><cylinder radius="0.05" length="0.04"/></geometry>
      <material name="red"><color rgba="1 0 0 1"/></material>
    </visual>
    <collision>
      <geometry><cylinder radius="0.05" length="0.04"/></geometry>
    </collision>
    <xacro:cylinder_inertia m="0.1" r="0.05" h="0.04"/>
  </link>

  <joint name="laser_joint" type="fixed">
    <parent link="base_link"/>
    <child link="laser_frame"/>
    <origin xyz="0.1 0 0.05" rpy="0 0 0"/>
  </joint>

  <gazebo>
    <plugin filename="gz-sim-sensors-system" name="gz::sim::systems::Sensors">
      <render_engine>ogre2</render_engine>
    </plugin>
    <plugin filename="gz-sim-diff-drive-system" name="gz::sim::systems::DiffDrive">
      <left_joint>left_wheel_joint</left_joint>
      <right_joint>right_wheel_joint</right_joint>
      <wheel_separation>0.35</wheel_separation>
      <wheel_radius>0.1</wheel_radius>
      <topic>cmd_vel</topic>
      <odom_topic>odom</odom_topic>
      <frame_id>odom</frame_id>
      <child_frame_id>base_footprint</child_frame_id>
    </plugin>
    <plugin filename="gz-sim-joint-state-publisher-system" name="gz::sim::systems::JointStatePublisher">
      <topic>joint_states</topic>
      <joint_name>left_wheel_joint</joint_name>
      <joint_name>right_wheel_joint</joint_name>
    </plugin>
  </gazebo>

  <gazebo reference="laser_frame">
    <sensor name="gpu_lidar" type="gpu_lidar">
      <pose>0 0 0 0 0 0</pose>
      <topic>scan</topic>
      <update_rate>10</update_rate>
      <ray>
        <scan>
          <horizontal>
            <samples>640</samples>
            <resolution>1</resolution>
            <min_angle>-3.14159</min_angle>
            <max_angle>3.14159</max_angle>
          </horizontal>
        </scan>
        <range>
          <min>0.08</min>
          <max>10.0</max>
          <resolution>0.01</resolution>
        </range>
      </ray>
      <always_on>1</always_on>
      <visualize>true</visualize>
    </sensor>
  </gazebo>

</robot>
```

### Robot Description: my_2wd_robot

This robot description code defines a complete two‑wheel differential drive robot with physics, visuals, and sensors for **Gazebo Harmonic** and **ROS 2 integration**. Let’s walk through it step by step:

#### 1. Header and Robot Declaration
- Declares XML version.  
- Sets up the Xacro namespace.  
- Names the robot **my_2wd_robot**.

#### 2. Inertia Macros ⚙️
- **box_inertia**: calculates mass and inertia for rectangular parts.  
- **cylinder_inertia**: calculates mass and inertia for cylindrical parts.  
- Automates physics properties instead of manually entering values.


> Why Inertia Is Important
Inertia is the tendency of a body to resist changes in motion.  
For simulation, each link must include:
- **Mass** → how heavy the component is.  
- **Moment of inertia** → how the mass is distributed relative to rotation axes.  

Without inertia, Gazebo would treat links as massless shells, leading to unrealistic physics (e.g., wheels spinning without resistance or a chassis floating unnaturally).


> Box Inertia Formula
For rectangular components (like the chassis):

$I_{xx} = \frac{m}{12}(h^2 + d^2), \quad$
$I_{yy} = \frac{m}{12}(w^2 + d^2), \quad$
$I_{zz} = \frac{m}{12}(w^2 + h^2)$

- `m` = mass  
- `w` = width  
- `h` = height  
- `d` = depth  

> Cylinder Inertia Formula
For cylindrical components (like wheels or sensors):

$I_{xx} = I_{yy} = \frac{m}{12}(3r^2 + h^2), \quad$
$I_{zz} = \frac{m}{2}r^2$
- `m` = mass  
- `r` = radius  
- `h` = height/length  

![Robot Inertia Coordinate Frames](https://copilot.microsoft.com/th/id/BCO.13ab8ccd-dee4-44a5-8a35-b2550ab4f974.png)

> Worked Examples

* **Chassis (box inertia):**  
  Mass = 5.0 kg, Width = 0.4 m, Height = 0.3 m, Depth = 0.1 m  
  Results:  
  - $I_{xx} = 0.0417 \, \text{kg·m}^2$  
  - $I_{yy} = 0.0708 \, \text{kg·m}^2$  
  - $I_{zz} = 0.1042 \, \text{kg·m}^2$

* **Wheel (cylinder inertia):**  
  Mass = 1.0 kg, Radius = 0.1 m, Height = 0.05 m  
  Results:  
  - $I_{xx} = I_{yy} = 0.00271 \, \text{kg·m}^2$ 
  - $I_{zz} = 0.005 \, \text{kg·m}^2$

---

#### 3. Base Links
- **base_footprint**: ground reference frame.  
- **base_link**: main chassis, modeled as a blue box with collision geometry.  
- **base_joint**: fixed joint connecting the footprint to the chassis.

#### 4. Drive Wheels 🚗
- A `wheel` macro defines geometry, collision, inertia, and a continuous joint.  
- Instantiated twice for **left** and **right** wheels, positioned symmetrically.  
- Continuous joints allow rotation around the Z‑axis, enabling movement.

#### 5. Caster Wheel ⚪
- Small spherical wheel at the rear for stability.  
- Attached with a fixed joint to the chassis.  
- Provides balance but does not drive the robot.

#### 6. Laser Sensor 🔴
- Cylindrical link representing a LiDAR sensor.  
- Mounted on the chassis with a fixed joint.  
- Adds sensing capability for navigation and mapping.

#### 7. Gazebo Plugins 🧩
- **Sensors plugin**: enables rendering and sensor simulation.  
- **DiffDrive plugin**: connects wheel joints to `/cmd_vel`, publishes odometry to `/odom`.  
- **JointStatePublisher plugin**: publishes wheel joint states to `/joint_states`.

#### 8. LiDAR Sensor Configuration 🌐
- GPU‑accelerated LiDAR attached to `laser_frame`.  
- Publishes scans to `/scan`.  
- Configured with:
  - 640 samples across 360°  
  - Range: 0.08 m → 10 m  
  - Update rate: 10 Hz  
- Visualized in Gazebo for debugging and teaching.

#### ✅ Result
This URDF/Xacro file defines a robot with a chassis, two drive wheels, a caster wheel, and a LiDAR sensor.  
It includes physics properties, joints, and Gazebo plugins so the robot can be simulated in **Gazebo Harmonic** and controlled via **ROS 2**.

### TF Tree Diagram

```mermaid
    graph TD
    FOOTPRINT["base_footprint"]
    BASE["base_link"]
    LEFT["left_wheel"]
    RIGHT["right_wheel"]
    CASTER["caster_wheel"]
    LASER["laser_frame"]

    FOOTPRINT --> BASE
    BASE --> LEFT
    BASE --> RIGHT
    BASE --> CASTER
    BASE --> LASER
```
This diagram shows the hierarchy of frames:
- `base_footprint` is the ground‑level reference frame.  
- `base_link` is the chassis.  
- Wheels, caster, and laser sensor are all children of `base_link`.
- The DiffDrive plugin publishes odometry (`/odom`) as a topic, but it does not create an `odom` link in the URDF. Instead, it reports motion relative to `base_footprint`.

---

### Build the package

```
cd ~/ros2_ws
colcon build
source install/setup.bash
```
---

## 🚀 Part 3: Running the Simulation 

Open 5 separate terminals. **Always run `source ~/ros2_ws/install/setup.bash` in any new terminal** before running these commands.


| Terminal   | Purpose                     | Command                                                                 |
|------------|-----------------------------|-------------------------------------------------------------------------|
| Physics 🌍 | Open Gazebo                 | `gz sim empty.sdf` <br>*(Remember to click **Play ⏯️** in Gazebo!)*     |
| Blueprint 📜 | Publish the URDF           | `ros2 run robot_state_publisher robot_state_publisher --ros-args -p robot_description:="$(xacro ~/ros2_ws/src/my_robot_description/urdf/my_2wd_robot.urdf.xacro)"` |
| Bridge 🌉  | Connect ROS 2 to GZ         | `ros2 run ros_gz_bridge parameter_bridge /cmd_vel@geometry_msgs/msg/Twist@gz.msgs.Twist` |
| Spawner 👷 | Inject robot into world     | `ros2 run ros_gz_sim create -topic robot_description -name my_2wd_robot` |
| Teleop ⌨️ | Manual control              | `ros2 run teleop_twist_keyboard teleop_twist_keyboard`                  |

## 🎮 Part 4: Teleoperation Guide

Once Terminal 5 is running, you can drive the robot.

1.  **Focus the Window:** You must click on Terminal 5 so that it is the active window. The robot will not move if you type while looking at the Gazebo window!
    
2.  **Driving Controls:** Use the following keys to move:
    
    *   **`i`** : Move forward
        
    *   **`,`** (comma) : Move backward
        
    *   **`j`** : Turn left
        
    *   **`l`** : Turn right
        
    *   **`k`** : Stop completely
        
3.  **Speed Adjustment:**
    
    *   **`q` / `z`** : Increase/decrease max speeds by 10%
        
    *   **`w` / `x`** : Increase/decrease only linear speed by 10%
        
    *   **`e` / `c`** : Increase/decrease only angular speed by 10%