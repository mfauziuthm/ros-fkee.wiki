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

![Concept of an Autonomous Navigation System](https://copilot.microsoft.com/th/id/BCO.b2b4eef7-196d-4a47-8757-2a273f69f1ef.png)
* * * * *

## 5.2 Introduction to Navigation2 (Nav2)

With the conceptual foundation established, we can look at how these theories are implemented in the ROS 2 ecosystem. Navigation2 (Nav2) is the spiritual successor to the original ROS 1 Navigation Stack. It is a production-grade framework that provides the "Plan" and parts of the "Sense" and "Act" capabilities for mobile robots.

### Purpose of Nav2 in Robotics

Rather than just finding the shortest path, Nav2 handles dynamic obstacle avoidance, recovery from getting stuck, and smooth trajectory execution. It orchestrates these complex, multi-step processes using a highly customizable Behavior Tree, allowing developers to define complex logic for how the robot should behave in various scenarios.

### Core Components

Nav2 is highly modular, but its primary operations revolve around three core plugins:

-   **Planners (Global Routing):** Responsible for computing the optimal path from the robot's current pose to the goal pose through a known map. Algorithms like NavFn, Smac (A* / Hybrid-A*), or Theta* are commonly used.

-   **Controllers (Local Trajectory):** Also known as local planners, these algorithms generate the specific velocity commands required to follow the global path while avoiding immediate, dynamic obstacles. Common implementations include DWB (Dynamic Window Approach) and MPPI (Model Predictive Path Integral).

-   **Recovery Behaviors:** When the robot gets stuck or the controller cannot find a valid trajectory, recoveries are triggered. These include clearing costmaps, backing up, spinning in place, or waiting for an obstacle to move.

### Integration with `ros2_control`

Nav2 does not directly control hardware. Instead, it computes and publishes velocity commands to the `/cmd_vel` topic (as `geometry_msgs/msg/Twist` messages). It is the job of `ros2_control` to subscribe to these high-level velocity commands and translate them into low-level motor signals (e.g., individual wheel speeds) tailored to the robot's specific kinematics.

#### 🔧 Why Use `ros2_control`?

`ros2_control` acts as the **bridge between high-level navigation commands and low-level hardware actuation**. While Nav2 computes *what* the robot should do (e.g., move forward at 0.2 m/s, turn left at 0.1 rad/s), `ros2_control` ensures the robot’s motors and joints actually execute those commands correctly and consistently.

#### ✨ Key Benefits
- **Hardware Abstraction**  
  Provides a standardized interface so the same navigation stack can work with different robots (2WD, 4WD, manipulators, etc.) without rewriting control logic.

- **Controller Management**  
  Supports modular controllers (e.g., `diff_drive_controller`, `joint_trajectory_controller`) that can be loaded, started, stopped, or swapped dynamically.

- **Separation of Concerns**  
  Nav2 focuses on *planning and decision-making*, while `ros2_control` focuses on *executing commands on hardware*. This separation makes systems more maintainable.

- **Simulation ↔ Real Hardware Consistency**  
  In Gazebo Harmonic, the `gz_ros2_control` plugin simulates hardware interfaces. When moving to a real robot, you only swap the plugin for a physical hardware driver, keeping the same controller configuration.

- **Feedback Loop**  
  Controllers not only send commands but also publish feedback (odometry, joint states). This ensures Nav2 receives accurate state information for localization and planning.

---

### 📌 Example: Differential Drive Robot
For a 2WD robot:
- Nav2 publishes velocity commands (`/cmd_vel`).
- `diff_drive_controller` converts these into left/right wheel speeds.
- The hardware interface (real or simulated) applies those speeds to the motors.
- Odometry is computed and published back to `/odom` and `tf`, closing the loop.

![ROS2 Control Workflow Diagram](https://copilot.microsoft.com/th/id/BCO.173a6e12-8f10-4967-923d-ede42dbb7bde.png)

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

## 5.6 Case Study: 2WD Robot Navigation

### Example YAML Configs for Controllers

Here is a minimal configuration for a 2WD robot using `diff_drive_controller`:

```yaml
controller_manager:
  ros__parameters:
    update_rate: 50
    use_sim_time: true

    diff_drive_base_controller:
      type: diff_drive_controller/DiffDriveController

diff_drive_base_controller:
  ros__parameters:
    left_wheel_names: ["left_wheel_joint"]
    right_wheel_names: ["right_wheel_joint"]
    wheel_separation: 0.35
    wheel_radius: 0.1
    use_stamped_vel: false
    base_frame_id: base_link
    publish_rate: 50.0
    odom_frame_id: odom
    enable_odom_tf: true
```

### Launch File Integration with Gazebo Harmonic

A complete launch file for testing involves several nodes:

1.  **Gazebo Sim:** Starting the Harmonic world.

2.  **Robot State Publisher:** Broadcasting the URDF to `tf`.

3.  **Spawner:** Injecting the URDF into Gazebo.

4.  **ROS-GZ Bridge:** Bridging `/scan`, `/clock`, and `/tf`.

5.  **Controller Spawner:** Starting the `diff_drive_controller` and `joint_state_broadcaster`.

6.  **Nav2 Bringup:** Launching the configured navigation stack.

### Running a Navigation Demo

When running the full stack, you can observe the interplay of systems. By setting a goal in RViz2 behind a dynamic obstacle (like a block dropped into Gazebo), you can watch the Nav2 global planner generate a path around it. If you move the block directly in front of the moving robot, the local controller (e.g., DWB) will instantly recalculate a trajectory to avoid collisions without needing a new global path.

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