# 🔬 Robot Architecture & Transforms (URDF & Launch) 

## 🎯 Objective

To construct a physical robot model using the Unified Robotic Description Format (URDF), establish Transformation (TF) frames, and automate system startup using Launch files. 

---

## 🛠️ Part A: Psychomotor Tasks (5 Marks) 

**Instructor Observation**: Students must successfully demonstrate the working system to the instructor to receive full marks. 

### 1. System Dependencies Verification

Before creating the workspace, ensure your system has the required graphical packages installed for ROS 2 Jazzy to prevent missing package errors during launch.

* Run the following command in your terminal: `sudo apt update && sudo apt install ros-jazzy-joint-state-publisher-gui`

### 2. Workspace Setup 

* Create a new workspace named `lab4_ws` and navigate into its source directory by running: `mkdir -p ~/lab4_ws/src && cd ~/lab4_ws/src`
* Create a new package named `diff_2wd_robot`. Include dependencies for `urdf`, `rviz2`, `robot_state_publisher`, and `joint_state_publisher_gui`. Use the command: `ros2 pkg create --build-type ament_python diff_2wd_robot --dependencies urdf rviz2 robot_state_publisher joint_state_publisher_gui`
* Create `urdf` and `launch` directories inside the root of your new package.

### 3. Package Configuration (`setup.py` & `package.xml`)

* Open your `package.xml` and change the `<license>` tag to `Apache-2.0`. Apache 2.0 is chosen because it maximizes openness and reusability while protecting contributors and ensuring proper attribution — making it ideal for robotics and ROS projects.
* Open your `setup.py` file. Change the `license` string to `'Apache-2.0'`.
* In `setup.py`, import `os` and `glob`. Update your build files to ensure the `urdf` and `launch` folders are installed correctly by adding them to the `data_files` array:


```python
(os.path.join('share', package_name, 'launch'), glob('launch/*.py')),
(os.path.join('share', package_name, 'urdf'), glob('urdf/*.urdf')),

```

### 4. Writing the URDF & Robot Specifications

Inside your `urdf` directory, write a file named `diff_bot.urdf`. You will construct a 2-wheeled differential drive robot using primitive shapes. ROS 2 uses the metric system, so all dimensions are in meters and rotations are in radians.

**Robot Physical Specifications:**

* **Chassis (`base_link`):** A box representing the robot chassis. The dimensions are Length (x) = 0.4m, Width (y) = 0.3m, and Height (z) = 0.1m.
* **Drive Wheels (`left_wheel` & `right_wheel`):** Two cylinders connected to the chassis using continuous joints. Dimensions: Radius = 0.1m, Length (thickness) = 0.05m.
* **Caster Wheel (`caster_wheel`):** A sphere attached to the bottom of the chassis using a fixed joint to provide balance. Dimensions: Radius = 0.05m.
* **LiDAR Sensor (`lidar_link`):** A small cylinder placed on top of the chassis using a fixed joint. Dimensions: Radius = 0.05m, Length = 0.05m.

#### Step 4.1: Define the Robot and Chassis (Base Link)
Begin your URDF file by declaring the XML version and the `<robot>` tag. Then, define the `base_link` using a `<box>` geometry.

```xml
<?xml version="1.0"?>
<robot name="diff_bot">

  <link name="base_link">
    <visual>
      <geometry>
        <box size=" ? "/>
      </geometry>
      <material name="blue">
        <color rgba="0 0 1 1"/>
      </material>
    </visual>
  </link>

```

#### Step 4.2: Add the Drive Wheels 
You must accurately calculate the `xyz` offsets of the wheel origins to attach the wheels to the chassis.

* **Visual Rotation:** A cylinder in ROS stands upright on the Z-axis by default. To make it a wheel, you must rotate its visual geometry 90 degrees (1.5708 radians) around the X-axis (`rpy="1.5708 0 0"`).
* **Joint Placement:** The chassis width is 0.3m. To place the wheel exactly on the edge, the Y-offset is half the width (0.15m) plus half the wheel thickness (0.025m), resulting in `y = ±0.175m`.

```xml
  <link name="left_wheel">
    <visual>
      <origin rpy=" ? " xyz="0 0 0"/>
      <geometry>
        <cylinder radius="0.1" length="0.05"/>
      </geometry>
      <material name="black">
        <color rgba="0 0 0 1"/>
      </material>
    </visual>
  </link>

  <joint name="left_wheel_joint" type=" ? ">
    <parent link="base_link"/>
    <child link="left_wheel"/>
    <origin xyz=" ? " rpy="0 0 0"/>
    <axis xyz="0 1 0"/>
  </joint>

  <link name="right_wheel">
    <visual>
      <origin rpy=" ? " xyz="0 0 0"/>
      <geometry>
        <cylinder radius="0.1" length="0.05"/>
      </geometry>
      <material name="black"/>
    </visual>
  </link>

  <joint name="right_wheel_joint" type="continuous">
    <parent link="base_link"/>
    <child link="right_wheel"/>
    <origin xyz=" ? " rpy="0 0 0"/>
    <axis xyz="0 1 0"/>
  </joint>

```

#### Step 4.3: Add the Caster Wheel 

The caster wheel prevents the robot from tipping over. It needs to be positioned at the front of the chassis (`x = 0.15m`) and drop down just enough to touch the ground (`z = -0.05m`).

```xml
  <link name="caster_wheel">
    <visual>
      <geometry>
        <sphere radius="0.05"/>
      </geometry>
      <material name="grey">
        <color rgba="0.5 0.5 0.5 1"/>
      </material>
    </visual>
  </link>

  <joint name="caster_wheel_joint" type=" ? ">
    <parent link="base_link"/>
    <child link="caster_wheel"/>
    <origin xyz=" ? " rpy="0 0 0"/>
  </joint>

```

#### Step 4.4: Add the LiDAR Sensor

Finally, place the LiDAR sensor on top of the chassis. Move it slightly forward (`x = 0.1m`) and sit it on top of the 0.1m tall chassis (`z = 0.05m` for half the chassis height + `0.025m` for half the sensor height = `0.075m`).

```xml
  <link name="lidar_link">
    <visual>
      <geometry>
        <cylinder radius="0.05" length="0.05"/>
      </geometry>
      <material name="red">
        <color rgba="1 0 0 1"/>
      </material>
    </visual>
  </link>

  <joint name="lidar_joint" type=" ? ">
    <parent link="base_link"/>
    <child link="lidar_link"/>
    <origin xyz=" ? " rpy="0 0 0"/>
  </joint>

</robot>

```

### 5. Writing the Launch File 

Create a `launch` directory and write a Python launch file named `display.launch.py` to simultaneously launch the `robot_state_publisher`, the `joint_state_publisher_gui`, and `rviz2`. 

* *Crucial Step:* Ensure that the `joint_state_publisher_gui` node is passed the `parameters=[{'robot_description': robot_desc}]` argument to prevent an empty GUI window without sliders.

**`launch/display.launch.py`**:

```python
import os
from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    pkg_name = 'diff_2wd_robot'
    urdf_file = os.path.join(get_package_share_directory(pkg_name), 'urdf', 'diff_bot.urdf')

    with open(urdf_file, 'r') as infp:
        robot_desc = infp.read()

    return LaunchDescription([
        Node(
            package='robot_state_publisher',
            executable='robot_state_publisher',
            name='robot_state_publisher',
            output='screen',
            parameters=[{'robot_description': robot_desc}]
        ),
        Node(
            package='joint_state_publisher_gui',
            executable='joint_state_publisher_gui',
            name='joint_state_publisher_gui',
            output='screen',
            parameters=[{'robot_description': robot_desc}]
        ),
        Node(
            package='rviz2',
            executable='rviz2',
            name='rviz2',
            output='screen'
        )
    ])

```

### 6. Build and Source

* Navigate to the root of your new workspace (`~/lab4_ws`).
* Build and source your workspace. (`colcon build --packages-select diff_2wd_robot` then `source install/setup.bash`). 



### 7. Execution & Visualization

* Run your launch file (`ros2 launch diff_2wd_robot display.launch.py`). Verify that the complete robot appears in RViz without any TF errors. 


* Change the **Fixed Frame** to `base_link` and add the **RobotModel** display.
* *Verification Note:* Add the **TF** display to visualize the axis arrows on your joints. Because the wheels are featureless black cylinders, you will need the TF arrows to see the rotation.
* Use the GUI slider to manually rotate the wheels, verifying the continuous joints actuate correctly. 



---

## 🧠 Part B: Cognitive Assessment (3 Marks) 

**Instructions:** Students must answer the following questions in the lab report. 

1. **(1 Mark)** In your URDF, what is the fundamental difference in behavior and application between a fixed joint and a continuous joint? 


2. **(1 Mark)** What is the specific function of the `robot_state_publisher` node in relation to the TF (Transform) tree? If this node crashes, what happens to your RViz visualization? 


3. **(1 Mark)** Suppose your robot chassis (`base_link`) is a box with dimensions L=0.2m, W=0.1m, and H=0.04m. If you want to place a wheel exactly on the right-side edge, centered lengthwise, what would the xyz coordinate values be for the joint's `<origin>` tag? 

---

## 🤝 Part C: Affective Assessment (1 Mark) 

**Instructions:** Assessed via instructor observation during the lab session. 

* **Professional Ethics & Organization:** The URDF XML structure is properly indented and uses logical naming conventions. 

* **Troubleshooting:** The student systematically troubleshoots any RViz TF tree warnings without frustration.  This includes understanding visual illusions (e.g., featureless cylinders spinning) and verifying movement using the TF axis displays.