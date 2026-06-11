🔬 Autonomous Navigation (Online Modality)
===================================================================

**Software Requirements:** Ubuntu 24.04 (native or WSL2), ROS 2 Jazzy Jalisco, Gazebo Harmonic

**🎯 Objective** To construct, configure, and deploy the ROS 2 autonomous navigation stack (`nav2`), enabling a custom differential drive robot model to perform real-time perception, optimal path planning, and autonomous trajectory execution within a simulated environment. Furthermore, to demonstrate psychomotor competency through the generation of comprehensive asynchronous video reporting.

**📋 Submission Requirements** Unlike the previous in-person sessions, this laboratory is executed entirely online. Your final submission to the learning management system must include two distinct artifacts:

1.  **A Demonstration Video (MP4 format or unlisted YouTube link):** A continuous, unedited screen recording showing the complete physical execution of Part A.

2.  **A Written Lab Report (PDF format):** Containing your analytical answers to the Cognitive Assessment in Part B, visual screenshots of your generated map files (`.yaml` and `.pgm`), and a copy of your customized `nav2_params.yaml` and `auto_nav.launch.py` source code demonstrating meaningful variable names and logical structure.

🛠️ Part A: Psychomotor Tasks (5 Marks Total)
---------------------------------------------

**Evaluation Criteria:** Psychomotor marks are awarded exclusively based on the visual evidence within the video demonstration. The video must simultaneously show your computer desktop with the Gazebo Harmonic client, RViz2, and all active terminal windows visible. The simulated robot must autonomously plan a global path and navigate to a distant coordinate goal without colliding with any simulated walls or obstacles.

### Step 1: Workspace Setup and Prerequisite Integration

You will utilize the simulated Gazebo environment constructed in [Lab Activity 5: Teleoperation & Open Loop Control](Lab-Activity-5). Ensure your ROS 2 workspace is actively sourced.

1.  Open a terminal emulator and navigate to your ROS 2 workspace source directory:

    ```
    cd ~/ros2_ws/src

    ```

2.  Create a new Python-based package named `lab6_navigation`. Include the necessary dependencies required for mapping and the navigation stack:

    ```
    ros2 pkg create --build-type ament_python lab6_navigation --dependencies rclpy nav2_bringup slam_toolbox rviz2 nav2_map_server

    ```

3.  Navigate into the newly created package directory and create subdirectories for your launch files, saved maps, and configuration parameters:

    ```
    cd lab6_navigation
    mkdir launch maps config

    ```

4.  **Crucial Configuration:** Update your `setup.py` file to ensure the `launch`, `maps`, and `config` directories are properly installed into the `share` directory during the Colcon build process. Failure to execute this step will result in ROS 2 being unable to locate your Python scripts. This mirrors the directory registration procedure performed in Lab 4 and Lab 5.

### Step 2: Environment Mapping (The SLAM Phase)

Before a robot can calculate an autonomous path, it requires a static, Cartesian map of its environment. You will generate this occupancy grid using the `slam_toolbox` algorithm.

1.  **Launch the Simulation:** Open Terminal 1 and launch your Gazebo simulation from Lab 5. Ensure your custom differential drive URDF model is successfully spawned into the environment.

    ```
    ros2 launch lab5_simulation gazebo_sim.launch.py

    ```

2.  **Initialize the Communication Bridge:** Open Terminal 2 and run the `ros_gz_bridge`. **Warning:** You must bridge the `/cmd_vel`, `/scan`, and `/odom` topics exactly as performed in Lab 5. If `/scan` or `/odom` are missing or misconfigured, the SLAM algorithm will fail to initialize entirely, resulting in fatal TF errors.

3.  **Launch SLAM Toolbox:** Open Terminal 3 and initiate the online asynchronous SLAM node provided by the system :

    ```
    ros2 launch slam_toolbox online_async_launch.py

    ```

4.  **Launch RViz2 Visualization:** Open Terminal 4 and execute `rviz2`. You must manually configure the graphical interface to observe the mapping process:

    -   Add a `Map` display and set the topic to `/map`.

    -   Add a `LaserScan` display and set the topic to `/scan` (adjust the point size for visibility).

    -   Set the Global Fixed Frame to `map`.

    -   *Observation:* You should see the immediate beginnings of a 2D occupancy grid forming based on the initial LiDAR sweep.

5.  **Teleoperate to Map:** Open Terminal 5 and run the standard teleoperation keyboard node utilized in previous labs:

    ```
    ros2 run teleop_twist_keyboard teleop_twist_keyboard

    ```

    *Action required for Video Evidence:* Drive the robot systematically around the entire extent of the Gazebo environment using the keyboard. Watch the RViz2 interface as the `slam_toolbox` utilizes scan matching to build a complete, continuous 2D map of all walls and rigid obstacles. Ensure no critical gaps exist in the outer boundaries of the mapped walls.

### Step 3: Serializing the Generated Map

Once the environment is fully mapped visually in RViz2, you must save the occupancy grid data to your hard drive so the Nav2 global planner can ingest it later.  **Do not close your SLAM, Bridge, or Simulation terminals yet.**

1.  Open Terminal 6 and navigate directly to the `maps` directory of your `lab6_navigation` package:

    ```
    cd ~/ros2_ws/src/lab6_navigation/maps

    ```

2.  Run the `map_saver_cli` utility provided by the `nav2_map_server` package. This command-line tool actively subscribes to the `/map` topic broadcasted by the SLAM Toolbox and writes the probabilistic data to static files. Execute:

    ```
    ros2 run nav2_map_server map_saver_cli -f my_world_map

    ```

3.  **Verification:** Check the directory contents using the `ls` command. You must visually verify the existence of two files: `my_world_map.yaml` (containing metadata such as resolution and origin) and `my_world_map.pgm` (the raw grayscale image representing the grid). Upon verification, you may safely terminate the SLAM node (Terminal 3) and teleoperation node (Terminal 5) using `Ctrl+C`. Keep Gazebo and the Bridge running.

### Step 4: Navigation Configuration and Launch Design

To initialize the highly complex Nav2 stack, we will engineer a Python launch file that leverages the `IncludeLaunchDescription` action to call the default `bringup_launch.py` script provided by the system installation, while dynamically injecting our newly created map and customized parameter files.

1.  **Obtain Default Parameters:** The Nav2 system is governed by hundreds of distinct tuning parameters. Copy the default parameter file from the underlying ROS 2 Jazzy installation directory into your local `config` directory for modification:

    ```
    cp /opt/ros/jazzy/share/nav2_bringup/params/nav2_params.yaml ~/ros2_ws/src/lab6_navigation/config/

    ```

2.  **Create the Launch Script:** In your `launch` directory, create a file named `auto_nav.launch.py`. Implement the following Python logic to orchestrate the navigation stack startup. Pay close attention to how the paths are dynamically resolved.

    ```python
    import os
    from ament_index_python.packages import get_package_share_directory
    from launch import LaunchDescription
    from launch.actions import IncludeLaunchDescription
    from launch.launch_description_sources import PythonLaunchDescriptionSource

    def generate_launch_description():
        # Define package share directories
        nav2_bringup_dir = get_package_share_directory('nav2_bringup')
        lab6_dir = get_package_share_directory('lab6_navigation')

        # Define absolute paths to the map and parameter files
        map_yaml_file = os.path.join(lab6_dir, 'maps', 'my_world_map.yaml')
        nav2_params_file = os.path.join(lab6_dir, 'config', 'nav2_params.yaml')

        # Configure the launch inclusion for the main Nav2 Bringup script
        nav2_bringup_launch = IncludeLaunchDescription(
            PythonLaunchDescriptionSource(
                os.path.join(nav2_bringup_dir, 'launch', 'bringup_launch.py')
            ),
            launch_arguments={
                'map': map_yaml_file,
                'params_file': nav2_params_file,
                'use_sim_time': 'true' # Crucial parameter for synchronizing with Gazebo's clock
            }.items(),
        )

        return LaunchDescription([
            nav2_bringup_launch
        ])

    ```

3.  **Compile the Workspace:** Return to the root of your workspace (`~/ros2_ws`), execute the build system via `colcon build --packages-select lab6_navigation`, and subsequently source your installation environment (`source install/setup.bash`).

### Step 5: Parameter Tuning for Collision Avoidance

Before commanding the navigation stack to calculate paths, you must manually modify the robot's spatial constraints to guarantee physical safety.

1.  Open the newly copied `~/ros2_ws/src/lab6_navigation/config/nav2_params.yaml` file in your preferred text editor (e.g., Nano, Gedit, or VSCode).

2.  Utilize the search function to locate the `inflation_radius` parameter. You will find it declared twice: once governing the `global_costmap` parameters and once governing the `local_costmap` parameters.

3.  Modify the default value to establish a substantially larger buffer zone (e.g., set the value to `0.55` meters). This ensures the path planning algorithm treats walls with an artificial mathematical boundary, forcing the robot to maintain a wide berth. Save the configuration file.

### Step 6: Autonomous Execution and Video Recording

This phase constitutes the primary evidence for your 5-mark psychomotor grade. Ensure your screen recording software is active and capturing the entire desktop.

1.  Ensure Terminal 1 (Gazebo Harmonic) and Terminal 2 (`ros_gz_bridge`) are actively executing without errors.

2.  **Launch the Navigation Stack:** Open a new terminal, source the workspace, and launch your Python script:

    ```
    ros2 launch lab6_navigation auto_nav.launch.py

    ```

3.  **Configure RViz2 for Navigation:** Open a final terminal and execute `rviz2`. To accurately visualize the autonomous execution, configure your display precisely as follows:

    -   Add `Map` (Set Topic:  `/map`, Set Color Scheme:  `map`).

    -   Add `Map` (Set Topic:  `/global_costmap/costmap`, Set Color Scheme:  `costmap`).

    -   Add `Map` (Set Topic:  `/local_costmap/costmap`, Set Color Scheme:  `costmap`).

    -   Add `RobotModel` to visualize your URDF interacting with the environment.

    -   Add `Path` (Set Topic:  `/plan`) to visualize the trajectory calculated by the global planner.

4.  **Localization Initialization (AMCL):** In the RViz2 toolbar, click the **2D Pose Estimate** tool. Click and drag a directional arrow on the map grid corresponding to the exact spatial location and orientation where your robot currently resides within the Gazebo window. This action seeds the Adaptive Monte Carlo Localization (AMCL) algorithm with an initial pose matrix. You will observe a dense cluster of green arrows (the particle filter) converge immediately around the robot's base.

5.  **Demonstration of True Autonomy:** In the RViz2 toolbar, click the **Nav2 Goal** tool. Click an arbitrary distant location across the map.

    -   *Observation required for video:* The global planner must instantly draw a colored path line that explicitly curves around the inflated obstacle boundaries.

    -   *Execution required for video:* The robot must autonomously engage its virtual motors, driving toward the goal in Gazebo while utilizing the dynamic local costmap and live LiDAR data to continuously adjust its velocity.

Allow the robotic simulation to reach the goal independently. Once it arrives safely and comes to a complete halt without having collided with any structures, you may conclude the screen recording. Submit this MP4 file alongside your written report.

🧠 Part B: Cognitive Assessment (3 Marks Total)
-----------------------------------------------

To rigorously evaluate your theoretical comprehension of the navigation architecture implemented in Part A, provide answers to the following three questions within your written lab report. Limit your answers to one dense, concise paragraph per question.

1.  **(1 Mark) Dual Costmap Architecture:** The Nav2 framework inherently utilizes both a *Global Costmap* and a *Local Costmap*. Briefly elucidate the distinct functional role of each layer during an autonomous navigation cycle, and explicitly define which distinct data sources each map relies upon to calculate spatial costs.

2.  **(1 Mark) Sensor Fusion Dependencies:** Why does the Nav2 localization system require the concurrent processing of both Odometry data AND Laser Scan (LiDAR) data? Detail the specific mathematical function of each sensor stream. Furthermore, predict the specific catastrophic navigational failure that would occur if the wheel odometry was highly inaccurate (e.g., suffering from severe simulated wheel slip).

3.  **(1 Mark) Spatial Risk and Kinematics:** During the tuning phase (Step 5), you manually intervened to adjust the `inflation_radius` parameter within the `nav2_params.yaml` file. Define what the inflation radius represents conceptually. Explain the specific physical risk to the physical chassis of the robot (both simulated and real-world) if this mathematical value is set at, or dangerously close to, `0.0`.

🤝 Part C: Affective Assessment (1 Mark Total)
----------------------------------------------

Given that this laboratory is conducted via an asynchronous online modality, your affective assessment is derived from the professionalism of your submitted digital artifacts, rather than live behavioral observation.

-   **Professional Ethics & Digital Workspace Organization:** Full affective marks will be awarded if the submitted video demonstrates a systematically organized screen topology. Terminal windows must be tiled or rendered transparent so as not to obscure the critical simulation visualization in Gazebo or RViz2.

-   **Systematic Troubleshooting:** The student must demonstrate an optimized, engineering-minded approach to parameter testing. If the robot exhibits erratic behavior or crashes in the video, the student must demonstrate a logical, systematic troubleshooting cycle: modifying the `nav2_params.yaml` file, followed by a proper restart of the Nav2 nodes, rather than random parameter guessing or brute-force system reboots.

-   **Code Cleanliness:** Source code (Launch files and configuration scripts) submitted within the PDF report must feature meaningful Python variable names, strict standard indentation, and adequate commenting explaining the logic behind the `IncludeLaunchDescription` parameters.