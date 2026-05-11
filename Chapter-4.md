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

### 🧭 ROS Coordinate Frame Conventions ([REP 103](https://www.ros.org/reps/rep-0103.html]))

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

Writing raw URDF can be repetitive and difficult to maintain. **Xacro** is a macro language for URDF that makes robot description more modular and reusable.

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

## 4.3 Simulation in Gazebo

**Gazebo** is a robust 3D physics simulator used extensively in robotics.  
It calculates **gravity, friction, collisions, and sensor data** (like simulated LiDAR points or camera images) in real time.

---

### 🔹 Bridging ROS 2 and Gazebo

To make your URDF robot move in Gazebo, you must bridge the ROS 2 network with the Gazebo simulation environment.

- **Spawning the Robot**  
  - Use the `spawn_entity.py` node from the `gazebo_ros` package.  
  - This node takes your URDF/Xacro file and injects the robot model into the Gazebo world.  

- **Robot State Publisher**  
  - A crucial ROS 2 node that reads the URDF.  
  - Publishes **static transforms** to the TF tree, ensuring all links are correctly represented.  

- **Gazebo Plugins**  
  - XML tags added to the URDF that load specific Gazebo C++ libraries.  
  - These plugins bridge Gazebo physics to ROS topics.  
  - Example: A laser plugin uses Gazebo’s ray‑casting to generate data and publishes it as `sensor_msgs/LaserScan` in ROS 2.  

---

### 🔹 Workflow Summary
1. **Define robot model** in URDF/Xacro.  
2. **Spawn robot** into Gazebo using `spawn_entity.py`.  
3. **Robot State Publisher** ensures transforms are published.  
4. **Gazebo plugins** connect simulated sensors/actuators to ROS 2 topics.  
5. **ROS 2 nodes** (e.g., teleop, SLAM, navigation) interact with the simulated robot just like with a physical robot.  

## 🤖 4.4 Example: Building a 2WD Differential Drive Robot Step‑by‑Step

To understand how **URDF** and **Gazebo** work together, let's build a simple **2‑Wheel Drive (2WD) differential robot**.  
A differential drive robot has two independently driven wheels on a common axis and a passive caster wheel for balance.  
We will use **Xacro** to build this model logically, step‑by‑step.

---

### Step 1: The Base (Chassis and Footprint)

Best practice in ROS 2 dictates starting with a `base_footprint` (a 2D projection of the robot on the ground) and attaching the physical `base_link` (the chassis) to it.

```xml
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro" name="diff_drive_bot">

  <link name="base_footprint"/>

  <link name="base_link">
    <visual>
      <geometry>
        <box size="0.4 0.3 0.1"/>
      </geometry>
      <material name="blue">
        <color rgba="0 0 1 1"/>
      </material>
    </visual>
    <collision>
      <geometry>
        <box size="0.4 0.3 0.1"/>
      </geometry>
    </collision>
  </link>

  <joint name="base_joint" type="fixed">
    <parent link="base_footprint"/>
    <child link="base_link"/>
    <origin xyz="0 0 0.1" rpy="0 0 0"/>
  </joint>

</robot>
```

### Step 2: Adding the Drive Wheels using Xacro Macros

Instead of writing the same XML twice for the left and right wheels, we use a **Xacro macro**.  
This acts like a function where we pass the wheel’s prefix (`left`/`right`) and its Y‑axis offset.

> 🔹 Notice: The joint type is **continuous**, which allows the wheels to spin infinitely.

```xml
<xacro:macro name="wheel" params="prefix y_offset">
  <link name="${prefix}_wheel">
    <visual>
      <geometry>
        <cylinder radius="0.1" length="0.05"/>
      </geometry>
      <material name="black">
        <color rgba="0 0 0 1"/>
      </material>
    </visual>
    <collision>
      <geometry>
        <cylinder radius="0.1" length="0.05"/>
      </geometry>
    </collision>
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

### Step 3: Adding a Caster Wheel

To prevent the robot from dragging its rear on the floor, we add a simple **spherical caster wheel**.  
This uses a **fixed joint** since Gazebo handles the physics of a frictionless sphere sliding on the ground.

```xml
<link name="caster_wheel">
  <visual>
    <geometry>
      <sphere radius="0.05"/>
    </geometry>
  </visual>
  <collision>
    <geometry>
      <sphere radius="0.05"/>
    </geometry>
  </collision>
</link>

<joint name="caster_joint" type="fixed">
  <parent link="base_link"/>
  <child link="caster_wheel"/>
  <origin xyz="-0.15 0 -0.05" rpy="0 0 0"/>
</joint>
```

### Step 4: Bridging to Gazebo (The Diff Drive Plugin)

Finally, we need to tell **Gazebo** how to move this physical model.  
We add the **libgazebo_ros_diff_drive.so** plugin. This plugin automatically:

- Subscribes to ROS 2 velocity commands (`/cmd_vel`)  
- Applies rotational force to the continuous wheel joints  
- Publishes odometry (`/odom`) and TF data back to ROS 2  

```xml
<gazebo>
  <plugin name="diff_drive" filename="libgazebo_ros_diff_drive.so">
    
    <ros>
      <namespace>/</namespace>
      <remapping>cmd_vel:=cmd_vel</remapping>
      <remapping>odom:=odom</remapping>
    </ros>

    <left_joint>left_wheel_joint</left_joint>
    <right_joint>right_wheel_joint</right_joint>
    
    <wheel_separation>0.35</wheel_separation>
    <wheel_diameter>0.2</wheel_diameter>

    <max_wheel_torque>200</max_wheel_torque>
    <max_wheel_acceleration>10.0</max_wheel_acceleration>

    <publish_odom>true</publish_odom>
    <publish_odom_tf>true</publish_odom_tf>
    <publish_wheel_tf>true</publish_wheel_tf>
    <odometry_frame>odom</odometry_frame>
    <robot_base_frame>base_footprint</robot_base_frame>
    
  </plugin>
</gazebo>
```

### Step 5: Adding Physical Properties (Inertia) ⚙️

For Gazebo to accurately simulate **real‑world physics** (gravity, momentum, collisions), every physical link must include an `<inertial>` tag. This defines two critical properties:

- **Mass** → how heavy the object is (in kilograms)  
- **Moment of Inertia** → a 3×3 matrix (`Ixx`, `Iyy`, `Izz`, etc.) describing how difficult it is to rotate the object along the X, Y, and Z axes  

Manually calculating inertia formulas (e.g.,  


\[
I_{xx} = \frac{1}{12} m (h^2 + d^2)
\]

  
for a box) can be tedious. Instead, we use **Xacro macros** to automate these calculations based on shape dimensions.

---

#### 🔹 Define Inertia Macros (at the top of your file)

```xml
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
```

### Step 5: Adding Physical Properties (Inertia) ⚙️ (continued)

Once the inertia macros are defined, you can **call them inside your links** to automatically assign mass and inertia values.

#### 🔹 Example: Updating `base_link` and the wheel macro

```xml
<link name="base_link">
  <!-- Apply box inertia: mass = 5.0 kg, dimensions = 0.4 × 0.3 × 0.1 m -->
  <xacro:box_inertia m="5.0" w="0.4" h="0.3" d="0.1"/>
</link>

<xacro:macro name="wheel" params="prefix y_offset">
  <link name="${prefix}_wheel">
    <!-- Apply cylinder inertia: mass = 1.0 kg, radius = 0.1 m, height = 0.05 m -->
    <xacro:cylinder_inertia m="1.0" r="0.1" h="0.05"/>
  </link>
</xacro:macro>
```

### Step 6: Launching the Simulation (Quick Command Reference) 🚀

Once your Xacro file is complete, you need to launch Gazebo, parse the URDF, and spawn the robot.  
Here is the standard **multi‑terminal workflow** for testing a robot model:

---

#### 🖥️ Terminal 1: Start Gazebo
Launch the empty Gazebo world.
```
ros2 launch gazebo_ros gazebo.launch.py
```

#### 🖥️ Terminal 2: Start the Robot State Publisher
This node reads the Xacro file, publishes the static TF tree, and makes the URDF available on the `/robot_description` topic.  
*(Replace `my_robot.urdf.xacro` with your actual filename.)*

```
ros2 run robot_state_publisher robot_state_publisher --ros-args -p robot_description:="$(xacro my_robot.urdf.xacro)"
```

#### 🖥️ Terminal 3: Spawn the Robot
Tell Gazebo to read the `/robot_description` topic and inject the model into the physics engine.

```
ros2 run gazebo_ros spawn_entity.py -topic robot_description -entity diff_drive_bot
```

#### 🖥️ Terminal 4: Drive the Robot!
Use the standard keyboard teleop node to send velocity commands to the `/cmd_vel` topic.  
Watch your robot move in Gazebo!

```
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```
---

### 🏆 Challenge Exercise: Expanding the Robot

Now that you have a basic driving base, it is time to apply what you have learned about links, joints, and transformations.

#### *Your Mission*: Add a LiDAR Sensor

Autonomous navigation requires perception. Your task is to modify the Xacro file to include a 2D LiDAR scanner.

1. Create the Link: Add a new link named `lidar_link`. Give it a small cylindrical visual and collision geometry (e.g., radius 0.05m, length 0.05m). Don't forget the `<inertial>` tags!

2. Create the Joint: Attach the `lidar_link` to the `base_link` using a `fixed` joint.

3. Positioning (TF): Calculate the origin of the joint so that the LiDAR sits exactly on top of the chassis, near the front of the robot. Make sure the geometry does not overlap/collide with the chassis.

4. Verification: Launch the robot in Gazebo. Open a new terminal and run:
   ```
   ros2 run tf2_tools view_frames
   ```
   Open the generated frames.pdf file. You should see a successful TF tree flowing from `odom` -> `base_footprint` -> `base_link` -> `lidar_link`.