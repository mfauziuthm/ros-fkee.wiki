🔬 Teleoperation & Open-Loop Control Simulation
===============================================

**🎯 Objective** To integrate a robot model into a simulation environment, configure component interfaces, implement teleoperation control, and execute basic time-based autonomous movement.

* * * * *

🛠️ Part A: Psychomotor Tasks (5 Marks)
---------------------------------------

*Instructor Observation: Students must successfully demonstrate the working system to the instructor to receive full marks.*

1.  **Workspace Setup:** Create a package named `lab5_simulation`. Include dependencies for `ros_gz_sim`, `ros_gz_bridge`, `teleop_twist_keyboard`, and `rclpy` (or `rclcpp`). Copy your `diff_bot.urdf` from Lab Activity 4 into this package.

2.  **Adding Physics Properties (Crucial for Gazebo):** The URDF built in the Lab Activity 4 only contains visual geometries, which is why it will not spawn in Gazebo. You must update the robot description with physical properties:

    -   **Convert to Xacro:** Rename your file to `diff_bot.urdf.xacro` to utilize the Xacro inertia macros provided in Lecture Note Chapter 4.

    -   **Add Collision & Inertia:** Refer to Chapter 4 to add `<collision>` and `<inertial>` tags to **every link**. *Note: Without mass and inertia, the Gazebo physics engine will ignore the robot.* Use the specifications provided in the table below to configure your model:

| Component        | Geometry / Type | Dimensions (m)              | Mass (kg) | Joint Type & Position (xyz)   | Additional Properties                                                                 |
|------------------|-----------------|-----------------------------|-----------|-------------------------------|--------------------------------------------------------------------------------------|
| Base Link (base_link) | Box             | 0.4 × 0.3 × 0.1             | 5.0       | Root Link                     | Color: Blue                                                                          |
| Left Wheel (left_wheel) | Cylinder        | Radius: 0.1, Length: 0.05   | 1.0       | Continuous [-0.15, 0.175, 0.0] | Color: Black; Friction (μ₁, μ₂): 1.0                                                 |
| Right Wheel (right_wheel) | Cylinder        | Radius: 0.1, Length: 0.05   | 1.0       | Continuous [-0.15, -0.175, 0.0] | Color: Black; Friction (μ₁, μ₂): 1.0                                                 |
| Caster Wheel (caster_wheel) | Sphere         | Radius: 0.05                | 0.5       | Fixed [0.15, 0.0, -0.05]       | Color: Grey; Friction (μ₁, μ₂): 0.0 (Frictionless)                                   |
| LiDAR Sensor (lidar_link) | Cylinder        | Radius: 0.05, Length: 0.05  | 0.5       | Fixed [0.1, 0.0, 0.075]        | Color: Red; Update Rate: 10 Hz; Range: 0.12 m – 10.0 m; FOV: 360° (360 samples)      |


3.  **Adding Gazebo Plugins:** Modify your updated Xacro file to make it compatible with Gazebo Harmonic using the plugin specifications below:

    -   **Drive System:** `gz::sim::systems::DiffDrive`

    -   **Wheel Separation:** 0.35 m

    -   **Wheel Radius:** 0.1 m

    -   **Odometry Publish Frequency:** 30 Hz

    -   **Topics:** Control Topic: `cmd_vel`, Odometry Topic: `odom`

    -   Add the `gz-sim-diff-drive-system` plugin and map it to your continuous wheel joints.

    -   Add a GPU LiDAR plugin to your `lidar_link`.

4.  **The Simulation Launch File:** Create `gazebo_sim.launch.py`. This script must process your Xacro file using `robot_state_publisher`, launch an empty Gazebo Harmonic world, and spawn your URDF model into it using the `create` node from `ros_gz_sim`.

> [!TIP] 
> **In your Launch File (`gazebo_sim.launch.py`), should contain:**
> 
> * **Dynamic Xacro Processing:** Instead of manually compiling your Xacro file in the terminal before every launch, you can automate this by importing the `xacro` Python module into your launch file. Use `xacro.process_file()` to parse the `.urdf.xacro` and `toxml()` to convert it into a string format.
> * **Robot State Publisher (RSP):** The `robot_state_publisher` node is essential. You must pass your newly converted XML string to it using the parameter dictionary: `parameters=[{'robot_description': robot_desc}]`. This broadcasts your robot's state to the entire ROS 2 network.
> * **Gazebo Arguments (`gz_args`):** When you include the Gazebo simulation launch file (`gz_sim.launch.py`), pass `empty.sdf -r` to the `gz_args` launch argument. `empty.sdf` loads a blank environment, and the `-r` flag tells Gazebo to start the simulation unpaused (immediately running).
> * **Safe Robot Spawning:** When configuring the `create` node from `ros_gz_sim`, use the argument `['-topic', 'robot_description']` to command Gazebo to read the URDF directly from the RSP. Crucially, include the argument `['-z', '0.1']`. This spawns your robot **0.1 meters above the ground**, preventing the wheels from clipping into the floor upon initialization.


5.  **Package Configuration & The Communication Bridge:** 

* **Configure `setup.py`:** 
Before building your package with `colcon build`, you must update `setup.py` so ROS 2 knows where to find your new URDF and launch files.

> [!IMPORTANT] 
> **Updating `data_files` in `setup.py`:** Make sure to import `os` and `glob` at the top of your `setup.py` file, then append the paths for your `launch` and `urdf` directories into the `data_files` list like so:

 ```python
 import os
 from glob import glob
 # ... inside setup() ...
 data_files=[
     ('share/ament_index/resource_index/packages', ['resource/' + package_name]),
     ('share/' + package_name, ['package.xml']),
     (os.path.join('share', package_name, 'launch'), glob(os.path.join('launch', '*launch.[pxy][yma]*'))),
     (os.path.join('share', package_name, 'urdf'), glob(os.path.join('urdf', '*.xacro'))),
 ],
 ```
> **entry_points:** To ensure the `timed_mover` Python node you will create in Step 7 can be executed via the ros2 run command, register it under console_scripts:

```python
entry_points={
    'console_scripts': [
        'timed_mover = lab5_simulation.timed_mover:main',
    ],
},
```

* **Configure the Bridge:** 
Prepare to run the `ros_gz_bridge` node. *Crucial Step:* You must configure the bridge to translate `/cmd_vel` (to drive), `/scan` (LiDAR data), and `/odom` (wheel odometry) between ROS 2 and Gazebo. *Note: `/scan` and `/odom` are strictly required for Lab Activity 6.*

6.  **Execution & Teleoperation:**

    -   Launch your simulation.

    -   Open a new terminal and run `ros2 run teleop_twist_keyboard teleop_twist_keyboard`.

    -   *Demonstration 1:* Drive the differential drive robot around the Gazebo Harmonic environment using your keyboard.

7.  **Time-Based Autonomous Control:**

    -   Write a simple ROS 2 publisher node (Python or C++) named `timed_mover`.

    -   Program the node to publish `geometry_msgs/msg/Twist` messages to the `/cmd_vel` topic using a sequence of states (e.g., move forward for 5 seconds, turn for 1.5 seconds, and repeat or stop).

    -   *Demonstration 2:* Launch the simulation and run your `timed_mover` node to show the robot moving autonomously without keyboard input.

> [!TIP] 
> **In `timed_mover` Node:**
>
> -   **Non-blocking State Machine:** Avoid using `time.sleep()`, as it freezes your ROS 2 node and prevents it from handling callbacks. Instead, use a high-frequency timer (e.g., `self.create_timer(0.1, self.timer_callback)`). Inside the callback, use a variable like `self.current_state` (e.g., "FORWARD", "TURN") to track what the robot should be doing at that exact moment.
>
> -   **Time Tracking:** Import Python's `time` module. Record the start time of the current state (`self.state_start_time = time.time()`). During each timer callback, calculate `elapsed_time = time.time() - self.state_start_time`. When the elapsed time exceeds your desired duration, switch to the next state and reset the `state_start_time` tracker.
>
> -   **Graceful Shutdown (Crucial):** If you terminate your node (via CTRL+C) while the robot is moving, Gazebo will continue applying the last received velocity command, causing a "runaway robot"! To fix this, wrap your `rclpy.spin()` function inside a `try... except KeyboardInterrupt:` block. In the `except` block, publish one final `Twist` message with `linear.x = 0.0` and `angular.z = 0.0` before destroying the node.
>

* * * * *

🧠 Part B: Cognitive Assessment (3 Marks)
-----------------------------------------

*Students must answer the following questions in their lab report.*

1.  **(1 Mark)** Explain the specific purposeof the `ros_gz_bridge` package. Why can't your ROS 2 teleoperation node communicate directly with Gazebo Harmonic without it?

2.  **(1 Mark)** The keyboard node and your custom script both publish a `geometry_msgs/msg/Twist` message. What are the two primary vector components contained within a `Twist` message, and which specific axes are used to move and turn a standard ground robot?

3.  **(1 Mark)** In Step 7, you programmed the robot to move using strictly time-based commands (open-loop control). Explain one major limitation of this approach in the real world. Why might the robot fail to travel the exact intended distance or angle?

* * * * *

🤝 Part C: Affective Assessment (1 Mark)
----------------------------------------

*Assessed via instructor observation during the lab session.*

-   **Professional Ethics, Organization & Understanding:**

    -   **Workspace Hygiene:** The ROS 2 workspace and packages are neatly organized, with appropriately named files and clean build directories.

    -   **Code Quality:** The `timed_mover` codeis cleanly formatted, uses appropriate variable names, and includes basic comments explaining the timing logic.

    -   **Accountability:** The student can articulate exactly *how* their code works when questioned by the instructor, proving they did not blindly copy the solution. They demonstrate patience and a systematic approach to troubleshooting bridge or plugin errors.