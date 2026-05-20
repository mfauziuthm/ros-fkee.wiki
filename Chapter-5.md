# Autonomous Navigation

Autonomous navigation is the cornerstone of mobile robotics, allowing a machine to independently determine how to move from its current location to a desired destination while safely avoiding obstacles. This chapter explores the fundamental concepts behind this technology and guides you through implementing it using Navigation2 (Nav2) and Gazebo Harmonic.

## 5.1 Concept of an Autonomous Navigation System

Before examining specific software frameworks, it is essential to understand the underlying architecture of any autonomous navigation system. At its core, navigation seeks to answer three fundamental questions for the robot: *"Where am I?"*, *"Where am I going?"*, and *"How do I get there safely?"*

To answer these questions, autonomous systems generally operate on a continuous **Sense-Plan-Act** loop, which is built upon four foundational pillars:

-   **Perception (Sense):** The robot must perceive its surroundings using sensors. This involves gathering raw data from LIDAR, depth cameras, ultrasonic sensors, and tactile bumpers, and translating that data into a usable representation of the environment, such as detecting walls, dynamic obstacles, or drop-offs.

-   **Localization and Mapping (Sense/Plan):** To navigate, a robot needs a map of its environment and must know its precise location within that map.

    -   *Mapping* is the process of building a spatial representation of the world.

    -   *Localization* is the mathematical estimation of the robot's coordinates (x, y, and rotation) relative to that map, often achieved by fusing sensor data (like wheel odometry and IMU) with algorithms that match current sensor readings to the known map.

-   **Path Planning (Plan):** Once the robot knows its location and its destination, it must calculate a route. This is typically divided into two stages:

    -   *Global Planning:* Calculating the optimal, high-level route from the starting point to the destination through known, static space (like a GPS routing you through city streets).

    -   *Local Planning (Trajectory Generation):* Adjusting the immediate path in real-time to follow the global route while actively avoiding unmapped or moving obstacles (like steering around a parked car in your lane).

-   **Motion Control (Act):** The final step translates the calculated local trajectory into specific electrical signals. The system computes the exact rotational velocities required for the left and right wheels to execute the planned movement and sends those commands to the motor drivers.

![Concept of an Autonomous Navigation System](https://github.com/mfauziuthm/ros-fkee/blob/main/Figure/concept_of_autonomous_navigation_system.png)
* * * * *

## 5.2 Introduction to [Navigation2 (Nav2)](https://docs.nav2.org/index.html)

With the conceptual foundation established, we can look at how these theories are implemented in the ROS 2 ecosystem. Navigation2 (Nav2) is the spiritual successor to the original ROS 1 Navigation Stack. It is a production-grade framework that provides the "Plan" and parts of the "Sense" and "Act" capabilities for mobile robots.

---

### 🎯 Purpose of Nav2 in Robotics

Nav2 helps robots move safely and intelligently.  
It doesn’t just find the shortest path, it also:
- Avoids obstacles in real time  
- Recovers if the robot gets stuck  
- Executes smooth and natural trajectories  

All of this is coordinated using a **Behavior Tree**, which lets developers define how the robot should act in different situations.

---

### 🔀 Navigation 2 (Nav2) Architecture

Nav2 operates as a distributed, highly modular system. It relies on a central navigator that uses formal structures to orchestrate multiple independent Action Servers. This architecture allows developers to easily swap out algorithms or add custom behaviors tailored to specific robot kinematics.

![Nav2 Core Architecture](https://github.com/mfauziuthm/ros-fkee/blob/main/Figure/Nav2_Core_Architecture.png)

The system is built upon six core components:

#### 1\. Behavior Tree Navigator (`bt_navigator`)

The `bt_navigator` acts as the central decision-maker of the Nav2 stack.

-   **Concept:** It uses **Behavior Trees (BTs)**, an XML-defined hierarchical structure, to coordinate complex navigation tasks.

-   **Role:** The navigator orchestrates the overall mission by actively communicating with independent task servers (planners, controllers, and recoveries) over ROS interfaces. Based on the real-time status returned by these servers, the Behavior Tree dictates the robot's next logical action.

#### 2\. Planner Server (Global Planner)

The Planner Server is responsible for calculating a path to complete an objective function.

-   **Concept:** It treats navigation as a geometric graph-search problem, utilizing the static environmental representation (Global Costmap) to compute a route from the current pose to a goal pose.

-   **Plugins:** It relies on customizable algorithms. Common plugins include **NavFn** (for simple, shortest-path grid search) and the **Smac Planner** (which generates highly kinematically feasible paths for complex robots like Ackermann steering platforms).

#### 3\. Controller Server (Local Planner)

The Controller Server executes the path-following commands.

-   **Concept:** While the planner provides the route, the controller computes the precise control efforts (velocities) required for the motors. It uses live sensor data (Local Costmap) to dynamically adjust the trajectory, ensuring the robot follows the planned path while actively avoiding unmapped or moving obstacles.

-   **Plugins:** Common implementations include **DWB** (Dynamic Window Approach) and **MPPI** (Model Predictive Path Integral), which rolls out thousands of simulated trajectories to find the optimal movement profile.

#### 4\. Behavior Server (Recoveries)

The Behavior Server is dedicated to making the navigation system fault-tolerant.

-   **Concept:** In dynamic environments, robots inevitably encounter situations where a path is completely blocked or a controller cannot find a safe trajectory. The Behavior Server houses specific fault-tolerance actions.

-   **Role:** When the `bt_navigator` detects a failure, it calls upon this server to execute recovery behaviors---such as `ClearCostmap` (to erase potentially outdated sensor data), `Spin` (to look around and rebuild the local map), or `BackUp` (to blindly reverse out of a tight spot).

#### 5\. Costmap 2D (Environmental Representation)

Costmaps are the core data structures that Nav2 servers use to understand their environment safely and efficiently.

-   **Concept:** A costmap is a regular 2D grid of cells, where each cell contains a cost value representing free space, occupied space, or inflated buffer zones. Information from LIDAR, depth cameras, or sonar is buffered into the costmap via plugin layers.

-   **Global vs. Local:** Nav2 utilizes two distinct costmaps. The **Global Costmap** spans the entire known map and is used by the Planner Server to compute the full route. The **Local Costmap** is a smaller, rolling window centered on the robot, used by the Controller Server to react to immediate, dynamic surroundings.

#### 6\. Smoother Server (Optional)

The Smoother Server provides additional quality improvements to the planned path.

-   **Concept:** Grid-search planners often output jagged or mathematically abrupt paths. The Smoother Server mathematically refines the route generated by the Planner Server.

-   **Role:** It removes sharp corners and ensures continuous curvature, guaranteeing dynamic feasibility for the commands. This results in smoother execution by the Controller, reducing mechanical wear and producing a more natural movement profile.

---

### Integration with [`ros2_control`](https://control.ros.org/jazzy/index.html)

Nav2 does not directly control hardware. Instead, it computes and publishes velocity commands to the `/cmd_vel` topic (as `geometry_msgs/msg/Twist` messages). It is the job of `ros2_control` to subscribe to these high-level velocity commands and translate them into low-level motor signals (e.g., individual wheel speeds) tailored to the robot's specific kinematics.

#### 🔧 Why Use `ros2_control`?

`ros2_control` acts as the **bridge between high-level navigation commands and low-level hardware actuation**. While Nav2 computes *what* the robot should do (e.g., move forward at 0.2 m/s, turn left at 0.1 rad/s), `ros2_control` ensures the robot’s motors and joints actually execute those commands correctly and consistently.

#### ✨ Key Benefits
- **Hardware Abstraction**  
  Provides a standardized interface so the same navigation stack can work with different robots (2WD, 4WD, manipulators, etc.) without requiring control logic to be rewritten.

- **Controller Management**  
  Supports modular controllers (e.g., `diff_drive_controller`, `joint_trajectory_controller`) that can be loaded, started, stopped, or swapped dynamically.

- **Separation of Concerns**  
  Nav2 focuses on *planning and decision-making*, while `ros2_control` focuses on *executing commands on hardware*. This separation makes systems more maintainable.

- **Simulation ↔ Real Hardware Consistency**  
  In Gazebo Harmonic, the `gz_ros2_control` plugin simulates hardware interfaces. When moving to a real robot, you only swap the plugin for a physical hardware driver, keeping the same controller configuration.

- **Feedback Loop**  
  Controllers not only send commands but also publish feedback (odometry, joint states). This ensures Nav2 receives accurate state information for localization and planning.

* * * * *

## 5.3 Robot Requirements for Nav2

For Nav2 to function, the robot must provide specific data streams and adhere to a strict coordinate frame hierarchy.

### Topics and Transforms Needed

-   **TF Tree:** Nav2 relies heavily on the Transform library (`tf2`). You must maintain a continuous TF tree: `map` $\rightarrow$ `odom` $\rightarrow$ `base_link` $\rightarrow$ `[sensor_frames]`.

-   **/odom (Odometry):** The robot must publish its estimated position and velocity relative to its starting point.

-   **/tf and /tf_static:** Used to broadcast the relationship between the robot's base and its sensors, as well as the dynamic transform from `odom` to `base_link`.

-   **/cmd_vel:** The robot's controller must be listening to this topic to receive movement instructions from Nav2.

### Sensor Inputs

Nav2 builds "Costmaps" (2D or 3D grids representing safe and unsafe areas) using sensor data:

-   **LIDAR (LaserScan):** The most common sensor for 2D planar navigation. Used to populate the obstacle layer of the costmap.

-   **Depth Camera (PointCloud2):** Useful for 3D environments, detecting obstacles above or below the 2D LIDAR plane.

-   **IMU (Inertial Measurement Unit):** Crucial for providing accurate rotational data and stabilizing odometry, especially when wheels slip.

### Role of `diff_drive_controller` in 2WD Robots

For a 2WD (differential drive) robot, the `diff_drive_controller` (part of `ros2_controllers`) acts as the bridge between Nav2 and the wheels. It ingests the `/cmd_vel` target velocities, uses the robot's wheel radius and track width to calculate the required rotational speeds for the left and right wheels, and sends those commands to the hardware interface. Simultaneously, it computes wheel odometry and publishes it to the `/odom` topic and the `tf` tree.

### From Velocity Commands to Motor Control: The PID Loop

While Nav2 generates the high-level path and the `diff_drive_controller` calculates the required RPM for the left and right wheels, the system still needs a way to drive the physical motors to those exact speeds. This is where **PID (Proportional-Integral-Derivative) Control** comes in.

-   **The Command:** The `diff_drive_controller` outputs a target *velocity* command to the `ros2_control` hardware interface.

-   **The Feedback:** The wheel encoders read the *actual* velocity of the spinning wheels.

-   **The PID Loop:** The hardware interface continuously compares the target velocity against the actual velocity. It uses a PID algorithm to calculate the necessary *effort* (voltage or PWM) to send to the motors to close the gap between the two values.

In a simulation like Gazebo Harmonic, the `gz_ros2_control` plugin simulates this PID loop internally to apply virtual torque to the wheel joints. On real hardware, this PID loop is typically executed by the embedded microcontroller (like an ESP32) to ensure real-time responsiveness.

* * * * *

## 5.4 Environment Setup in Gazebo Harmonic

Gazebo Harmonic offers a robust, modern physics simulation environment for testing ROS 2 systems before deploying them to physical hardware.

### Loading Custom Worlds

Worlds in Gazebo Harmonic are defined using SDF (Simulation Description Format) files. You can launch a custom world using the Gazebo CLI or through a ROS 2 launch file using the `ros_gz_sim` package, which starts the simulation server and GUI.

### Spawning the Robot with `ros2_control`

To simulate the robot accurately, the URDF (Unified Robot Description Format) must include the `gz_ros2_control` plugin. This plugin acts as the simulated hardware interface. When the robot is spawned into Gazebo Harmonic via the `ros_gz_sim create` node, the plugin automatically loads the configured `ros2_controllers` (like the `diff_drive_controller`) and connects them to the simulated joints.

### Connecting Simulated Sensors to Nav2

Gazebo Harmonic operates on its own internal transport layer. To expose sensor data to Nav2, you must use the `ros_gz_bridge`. This node creates a bi-directional bridge between Gazebo topics and ROS 2 topics. For example, bridging the Gazebo LIDAR topic to a ROS 2 `sensor_msgs/msg/LaserScan` topic on `/scan`.

* * * * *

## 5.5 Nav2 Bringup Workflow

### Launching `nav2_bringup`

The standard way to start the navigation stack is by utilizing the provided launch files from the `nav2_bringup` package. A typical workflow involves launching `bringup_launch.py`, which initializes the behavior tree navigator, planners, controllers, costmaps, and AMCL (Adaptive Monte Carlo Localization) for map-based localization.

### Configuring Costmaps and Planners

Nav2's behavior is dictated by a dense parameter file (usually `nav2_params.yaml`).

-   **Global Costmap:** Uses the static map and inflates obstacles to ensure the global planner keeps a safe distance.

-   **Local Costmap:** Operates as a rolling window around the robot, utilizing live sensor data to track dynamic obstacles.

-   **Inflation Layer:** A critical setting that dictates how far the robot should stay away from walls by assigning exponentially decreasing costs the further away a cell is from an obstacle.

### Testing Navigation Goals in Gazebo

Once launched, testing is typically done using RViz2. You first initialize the robot's pose using the **"2D Pose Estimate"** tool to give AMCL a starting point. Then, use the **"Nav2 Goal"** tool to click a destination on the map. The resulting global path and local trajectory will be visualized in RViz2, and the robot will begin moving in Gazebo Harmonic.

* * * * *

## 5.6 Applied Example: 2WD Robot Navigation

In Chapter 4, we built a 2WD differential drive robot and simulated it in Gazebo. Now, we will extend that exact robot by integrating the Nav2 stack, enabling it to autonomously navigate through a simulated environment in Gazebo Harmonic using ROS 2 Jazzy.

This step-by-step guide will take you from setting up a clean workspace to setting your first autonomous navigation goal.

### Step 1: Workspace Creation and Package Setup

First, create a clean ROS 2 workspace and initialize a new package with the necessary dependencies.

```bash
# Create the workspace and source directory
mkdir -p ~/nav2_ws/src
cd ~/nav2_ws/src

# Create a new package
ros2 pkg create my_2wd_nav2 --build-type ament_cmake --dependencies rclcpp rclpy geometry_msgs sensor_msgs nav_msgs tf2_ros ros2_control ros2_controllers nav2_bringup ros_gz_sim ros_gz_bridge

# Create necessary subdirectories
cd my_2wd_nav2
mkdir launch urdf config maps rviz worlds

```

### Step 2: Preparing the URDF with Effort Limits

Your robot needs a Unified Robot Description Format (URDF) file that defines the physical links, Gazebo sensor plugins, and realistic joint limits to provide boundaries for the PID controller.

Create `urdf/robot.urdf.xacro`:

```xml
<?xml version="1.0"?>
<robot name="my_2wd_robot" xmlns:xacro="http://ros.org/wiki/xacro">

  <link name="base_link">
    <visual><geometry><box size="0.4 0.3 0.1"/></geometry></visual>
    <collision><geometry><box size="0.4 0.3 0.1"/></geometry></collision>
    <inertial>
      <mass value="5.0"/>
      <inertia ixx="0.04" ixy="0" ixz="0" iyy="0.07" iyz="0" izz="0.1"/>
    </inertial>
  </link>

  <link name="left_wheel">
    <visual><geometry><cylinder radius="0.1" length="0.05"/></geometry></visual>
    <collision><geometry><cylinder radius="0.1" length="0.05"/></geometry></collision>
  </link>
  <joint name="left_wheel_joint" type="continuous">
    <parent link="base_link"/>
    <child link="left_wheel"/>
    <origin xyz="0 0.175 0" rpy="-1.5708 0 0"/>
    <axis xyz="0 0 1"/>
    <limit effort="10.0" velocity="20.0"/>
  </joint>

  <link name="right_wheel">
    <visual><geometry><cylinder radius="0.1" length="0.05"/></geometry></visual>
    <collision><geometry><cylinder radius="0.1" length="0.05"/></geometry></collision>
  </link>
  <joint name="right_wheel_joint" type="continuous">
    <parent link="base_link"/>
    <child link="right_wheel"/>
    <origin xyz="0 -0.175 0" rpy="-1.5708 0 0"/>
    <axis xyz="0 0 1"/>
    <limit effort="10.0" velocity="20.0"/>
  </joint>

  <link name="lidar_link">
    <visual><geometry><cylinder radius="0.05" length="0.05"/></geometry></visual>
  </link>
  <joint name="lidar_joint" type="fixed">
    <parent link="base_link"/>
    <child link="lidar_link"/>
    <origin xyz="0.15 0 0.075" rpy="0 0 0"/>
  </joint>

  <gazebo reference="lidar_link">
    <sensor name="lidar" type="gpu_lidar">
      <pose>0 0 0 0 0 0</pose>
      <topic>/scan</topic>
      <update_rate>10</update_rate>
      <ray>
        <scan>
          <horizontal>
            <samples>360</samples>
            <resolution>1</resolution>
            <min_angle>-3.14159</min_angle>
            <max_angle>3.14159</max_angle>
          </horizontal>
        </scan>
        <range><min>0.12</min><max>10.0</max></range>
      </ray>
      <always_on>true</always_on>
      <visualize>true</visualize>
    </sensor>
  </gazebo>

  <ros2_control name="GazeboSystem" type="system">
    <hardware>
      <plugin>gz_ros2_control/GazeboSimSystem</plugin>
    </hardware>
    <joint name="left_wheel_joint">
      <command_interface name="velocity"/>
      <state_interface name="position"/>
      <state_interface name="velocity"/>
    </joint>
    <joint name="right_wheel_joint">
      <command_interface name="velocity"/>
      <state_interface name="position"/>
      <state_interface name="velocity"/>
    </joint>
  </ros2_control>

  <gazebo>
    <plugin filename="libgz_ros2_control-system.so" name="gz_ros2_control::GazeboSimROS2ControlPlugin">
      <parameters>$(find my_2wd_nav2)/config/ros2_controllers.yaml</parameters>
    </plugin>
  </gazebo>
</robot>

```

### Step 3: Configuring `ros2_control` with PID Gains

Define how `ros2_control` operates your hardware. Providing a `gains` block forces Gazebo to simulate physical torque instead of instant, perfect velocity.

Create `config/ros2_controllers.yaml`:

```yaml
controller_manager:
  ros__parameters:
    update_rate: 50
    use_sim_time: true
    joint_state_broadcaster:
      type: joint_state_broadcaster/JointStateBroadcaster
    diff_drive_controller:
      type: diff_drive_controller/DiffDriveController

# PID Gains for Gazebo Harmonic hardware simulation
gains:
  left_wheel_joint: {p: 1.0, i: 0.0, d: 0.0, i_clamp: 5.0, antiwindup: true}
  right_wheel_joint: {p: 1.0, i: 0.0, d: 0.0, i_clamp: 5.0, antiwindup: true}

diff_drive_controller:
  ros__parameters:
    left_wheel_names: ["left_wheel_joint"]
    right_wheel_names: ["right_wheel_joint"]
    wheel_separation: 0.35
    wheel_radius: 0.1
    use_stamped_vel: false
    base_frame_id: base_link

```

### Step 4: Low-Level Testing and PID Tuning (Before Nav2)

Before launching navigation, you must tune the math equation that drives the motors: $u(t) = K_p e(t) + K_i \int e(t) dt + K_d \frac{de(t)}{dt}$.

**1\. Create a Tuning Launch File:** Create `launch/hardware_tuning.launch.py` to spawn the robot and start `ros2_control` independently.

```python
import os
from launch import LaunchDescription
from launch.actions import IncludeLaunchDescription
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch_ros.actions import Node
from launch.substitutions import Command
from ament_index_python.packages import get_package_share_directory

def generate_launch_description():
    pkg_dir = get_package_share_directory('my_2wd_nav2')
    xacro_file = os.path.join(pkg_dir, 'urdf', 'robot.urdf.xacro')

    robot_state_publisher = Node(
        package='robot_state_publisher',
        executable='robot_state_publisher',
        parameters=[{'robot_description': Command(['xacro ', xacro_file]), 'use_sim_time': True}]
    )

    gz_sim = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(
            os.path.join(get_package_share_directory('ros_gz_sim'), 'launch', 'gz_sim.launch.py')
        ),
        launch_arguments={'gz_args': '-r empty.sdf'}.items()
    )

    spawn_robot = Node(
        package='ros_gz_sim',
        executable='create',
        arguments=['-name', 'my_2wd_robot', '-topic', 'robot_description', '-z', '0.1'],
        output='screen'
    )

    clock_bridge = Node(
        package='ros_gz_bridge',
        executable='parameter_bridge',
        arguments=['/clock@rosgraph_msgs/msg/Clock[gz.msgs.Clock'],
        output='screen'
    )

    joint_state_broadcaster = Node(
        package='controller_manager',
        executable='spawner',
        arguments=['joint_state_broadcaster', '--controller-manager', '/controller_manager'],
    )

    diff_drive_controller = Node(
        package='controller_manager',
        executable='spawner',
        arguments=['diff_drive_controller', '--controller-manager', '/controller_manager'],
    )

    return LaunchDescription([
        robot_state_publisher, gz_sim, spawn_robot, clock_bridge,
        joint_state_broadcaster, diff_drive_controller
    ])

```

**2\. Build, Launch, and Verify:**

```bash
cd ~/nav2_ws
colcon build --symlink-install
source install/setup.bash
ros2 launch my_2wd_nav2 hardware_tuning.launch.py
```

Open a new terminal and verify the controllers are active:

```bash
ros2 control list_controllers
```

**3\. Open rqt_plot:**

```bash
ros2 run rqt_plot rqt_plot
```

    *(Subscribe to `/joint_states` and plot the velocity of both wheels).*

**4\. Publish a constant velocity command:**

```bash
ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.5}, angular: {z: 0.0}}"
```

**5\. The Iterative Tuning Loop:**

For every adjustment you make below, you will follow this exact cycle:

1.  Edit `config/ros2_controllers.yaml` and save.

2.  Restart the Gazebo simulation and the `ros2_control` nodes.

3.  Publish your constant velocity command: `ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.5}, angular: {z: 0.0}}"`

4.  Observe the `/joint_states` velocity curves in `rqt_plot`.

### Step A: Tuning the Proportional Gain ($K_p$)

The proportional term acts like a spring. The further the actual velocity is from the target velocity, the harder it pushes the motor.

**1\. Initial Setup:**

Open your `ros2_controllers.yaml` and isolate the $K_p$ term by zeroing out the others.

```yaml
gains:
  left_wheel_joint: {p: 1.0, i: 0.0, d: 0.0, i_clamp: 5.0, antiwindup: true}
  right_wheel_joint: {p: 1.0, i: 0.0, d: 0.0, i_clamp: 5.0, antiwindup: true}

```

**2\. Observation & Adjustment:**

-   **If the response is too slow:** The velocity curve slowly ramps up and takes seconds to reach the target line. **Action:** Double the `p` value (e.g., from 1.0 to 2.0, then 4.0).

-   **If the response is erratic:** The velocity spikes violently above the target and drops down below it continuously without stopping. **Action:** Cut the `p` value in half.

**3\. The Goal:**

You want to find the "sweet spot" where the velocity shoots up quickly, briefly **overshoots** the target line (goes above 0.5 rad/s), and then bounces (oscillates) once or twice before settling. Once you see this slight bouncing, **stop adjusting $K_p$**.

### Step B: Tuning the Derivative Gain ($K_d$)

The derivative term acts as a shock absorber. It looks at the *rate of change* of the error. If the velocity is changing too rapidly (like when bouncing from a high $K_p$), it applies resistance to smooth it out.

**1\. Initial Setup:**

Keep the $K_p$ value you found in Step A. Start with a very small $K_d$ value.

```yaml
gains:
  left_wheel_joint: {p: 4.0, i: 0.0, d: 0.01, i_clamp: 5.0, antiwindup: true}

```

**2\. Observation & Adjustment:**

-   **If the curve still bounces (under-damped):** The shock absorber is too weak. **Action:** Gradually increase `d` (e.g., 0.01, 0.05, 0.1).

-   **If the curve becomes sluggish again (over-damped):** You added too much friction, and now the wheel is fighting itself to reach the target speed. **Action:** Decrease `d`.

**3\. The Goal:**

You are aiming for **critical damping**. The velocity curve should shoot up to the target line quickly, round off smoothly right as it hits the target, and stay perfectly flat. There should be zero bouncing.

### Step C: Tuning the Integral Gain ($K_i$)

The integral term looks at the past. It accumulates past errors over time. Sometimes, due to simulated friction or weight, $K_p$ and $K_d$ alone cannot push the wheel all the way to the target (e.g., it settles at 0.48 rad/s instead of 0.5 rad/s). This is called **steady-state error**.

**1\. Observation:**

Zoom in closely on your `rqt_plot` graph. If your flattened line from Step B is perfectly on 0.5, **skip this step entirely**. You do not need $K_i$.

**2\. Initial Setup (If Needed):**

If there is a steady-state error, introduce a very small $K_i$ value.

```yaml
gains:
  left_wheel_joint: {p: 4.0, i: 0.05, d: 0.1, i_clamp: 5.0, antiwindup: true}

```

**3\. The Importance of `i_clamp` (Anti-Windup):**

Because $K_i$ accumulates error over time, it can be dangerous. Imagine your simulated robot gets stuck against a wall. The target speed is 0.5, but the actual speed is 0.0. The integral term will accumulate that error indefinitely, eventually requesting a billion volts of torque and crashing the Gazebo physics engine (called "integral windup").

The `i_clamp: 5.0` parameter sets a hard limit on how much accumulated torque the integral term is allowed to request. Always ensure this is set when using $K_i$.

**4\. The Goal:**

With a small $K_i$ applied, you should watch the velocity curve in `rqt_plot` hit 0.48, and then slowly creep up over the next 1-2 seconds until it perfectly matches 0.5.

Once your curves are sharp, clean, and exact, your simulated motors are ready to reliably receive complex, rapidly changing commands from Nav2's local planner.

### Step 5: Fetch and Customize Nav2 Parameters

Once the wheels respond perfectly to raw commands, configure the Nav2 "brain" for your robot's exact dimensions.

1.  **Download the default Jazzy config:**

    ```bash
    cd ~/nav2_ws/src/my_2wd_nav2/config
    wget https://raw.githubusercontent.com/ros-navigation/navigation2/jazzy/nav2_bringup/params/nav2_params.yaml

    ```

2.  **Update the footprint:** A 0.4m x 0.3m robot needs a polygon footprint, not a circular radius, for accurate collision avoidance. Open `nav2_params.yaml` and update **both** the `local_costmap` and `global_costmap` sections. Comment out `robot_radius` and add your exact footprint:

    ```yaml
    # robot_radius: 0.22
    footprint: "[ [0.2, 0.15], [0.2, -0.15], [-0.2, -0.15], [-0.2, 0.15] ]"

    ```

### Step 6: Create the Full Navigation Launch File

This file bridges Gazebo Harmonic to ROS 2 and launches the Nav2 stack.

Create `launch/navigation_sim.launch.py`:

```python
import os
from launch import LaunchDescription
from launch.actions import IncludeLaunchDescription
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch_ros.actions import Node
from ament_index_python.packages import get_package_share_directory

def generate_launch_description():
    pkg_dir = get_package_share_directory('my_2wd_nav2')
    nav2_dir = get_package_share_directory('nav2_bringup')

    # 1. Start Gazebo Harmonic
    gz_sim = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(
            os.path.join(get_package_share_directory('ros_gz_sim'), 'launch', 'gz_sim.launch.py')
        ),
        launch_arguments={'gz_args': '-r empty.sdf'}.items()
    )

    # 2. Spawn Robot
    spawn_robot = Node(
        package='ros_gz_sim',
        executable='create',
        arguments=['-name', 'my_2wd_robot', '-topic', 'robot_description'],
        output='screen'
    )

    # 3. ROS-GZ Bridge (Crucial for Lidar and Clock)
    gz_bridge = Node(
        package='ros_gz_bridge',
        executable='parameter_bridge',
        arguments=[
            '/scan@sensor_msgs/msg/LaserScan[gz.msgs.LaserScan',
            '/clock@rosgraph_msgs/msg/Clock[gz.msgs.Clock'
        ],
        output='screen'
    )

    # 4. Nav2 Bringup (Using your updated footprint)
    nav2_bringup = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(os.path.join(nav2_dir, 'launch', 'bringup_launch.py')),
        launch_arguments={
            'map': os.path.join(pkg_dir, 'maps', 'my_map.yaml'), # Provide your saved map
            'params_file': os.path.join(pkg_dir, 'config', 'nav2_params.yaml'),
            'use_sim_time': 'true'
        }.items()
    )

    # 5. RViz2
    rviz = Node(
        package='rviz2',
        executable='rviz2',
        arguments=['-d', os.path.join(nav2_dir, 'rviz', 'nav2_default_view.rviz')],
        parameters=[{'use_sim_time': True}]
    )

    return LaunchDescription([
        gz_sim,
        spawn_robot,
        gz_bridge,
        nav2_bringup,
        rviz
    ])

```

*(Note: You will also need your `robot_state_publisher` node to parse the XACRO and publish `/robot_description`, typically included before spawning).*

### Step 7: Final Build and Autonomous Testing

Ensure your `CMakeLists.txt` installs all the directories you created:

```cmake
install(DIRECTORY launch config maps rviz urdf worlds
  DESTINATION share/${PROJECT_NAME}
)

```

**Build the workspace:**

```bash
cd ~/nav2_ws
colcon build --symlink-install
source install/setup.bash

```

**Run the complete system:**

```bash
ros2 launch my_2wd_nav2 navigation_sim.launch.py

```

**Operating in RViz2:**

1.  Click **"2D Pose Estimate"** in the toolbar and drag an arrow on the map to tell AMCL where the robot is currently spawned.

2.  Verify that the inflated costmaps (colorful gradients) tightly wrap around the walls based on your 0.4x0.3 footprint, and that the red Lidar dots align with the static map.

3.  Click **"Nav2 Goal"** and click a destination. Because you meticulously tuned the PID loop at the hardware level, the robot base will confidently and smoothly execute the Controller Server's trajectory to reach the goal.

* * * * *

## 5.7 Troubleshooting and Best Practices

### Common Issues

-   **TF Mismatches:** The most common failure point. If Nav2 complains about missing frames, ensure `robot_state_publisher` is running and that your `odom` to `base_link` transform is actively being published by your controller or localization node.

-   **Odometry Drift:** In simulation, wheels rarely slip unless physics are highly tuned. On real hardware, rely on `robot_localization` to fuse wheel odometry with an IMU to correct drift.

-   **Controller Errors:** If the robot spins erratically or fails to move, check that the `wheel_separation` and `wheel_radius` in your controller YAML exactly match your URDF dimensions.

### Debugging Tools

-   **rviz2:** Indispensable for visualizing costmaps. If the robot isn't moving, check if the costmap shows the robot trapped inside an inflated obstacle.

-   **`ros2 topic echo /cmd_vel`:** Use this to verify if Nav2 is actually generating velocity commands.

-   **`ros2 control list_controllers`:** Run this command to ensure your `diff_drive_controller` is in an `active` state and not `unconfigured` or `inactive`.

### Transitioning from Simulation to Real Hardware

When moving from Gazebo Harmonic to a physical 2WD robot:

1.  **Hardware Interface:** Change the `<ros2_control>` plugin in your URDF from `gz_ros2_control/GazeboSimSystem` to your physical hardware interface (e.g., a custom serial interface to your motor drivers).

2.  **Clock:** Set `use_sim_time` to `false` across all your parameter and launch files.

3.  **Tuning:** Physical friction, mass, and battery voltage sag will perform differently than in Gazebo. Expect to spend time re-tuning the PID parameters in your local trajectory controller (e.g., `dwb_core`) and motor drivers.