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

* Open your `package.xml` and change the `<license>` tag to `Apache-2.0`.
* Open your `setup.py` file. Change the `license` string to `'Apache-2.0'`.
* In `setup.py`, import `os` and `glob`. Update your build files to ensure the `urdf` and `launch` folders are installed correctly by adding them to the `data_files` array:


```python
(os.path.join('share', package_name, 'launch'), glob('launch/*.py')),
(os.path.join('share', package_name, 'urdf'), glob('urdf/*.urdf')),

```

### 4. Writing the URDF & Robot Specifications 

Create a `urdf` directory inside your package and write a file named `diff_bot.urdf`. Construct a 2-wheeled differential drive robot using primitive shapes:

* `base_link`**: A box representing the robot chassis.  (Dimensions: Length=0.4m, Width=0.3m, Height=0.1m)

* `left_wheel` & `right_wheel**`: Two cylinders connected to the chassis using continuous joints. Accurately calculate the xyz origin offsets.  (Dimensions: Radius=0.1m, Length=0.05m)

* `caster_wheel`**: A sphere attached to the bottom of the chassis using a fixed joint to provide balance.  (Dimensions: Radius=0.05m)
 
* `lidar_link`**: A small cylinder placed on top of the chassis using a fixed joint.  (Dimensions: Radius=0.05m, Length=0.05m)

**`urdf/diff_bot.urdf`**:

```xml
<?xml version="1.0"?>
<robot name="diff_bot">

  <link name="base_link">
    <visual>
      <geometry>
        <box size="0.4 0.3 0.1"/>
      </geometry>
      <material name="blue">
        <color rgba="0 0 1 1"/>
      </material>
    </visual>
  </link>

  <link name="left_wheel">
    <visual>
      <origin rpy="1.5708 0 0" xyz="0 0 0"/>
      <geometry>
        <cylinder radius="0.1" length="0.05"/>
      </geometry>
      <material name="black">
        <color rgba="0 0 0 1"/>
      </material>
    </visual>
  </link>

  <joint name="left_wheel_joint" type="continuous">
    <parent link="base_link"/>
    <child link="left_wheel"/>
    <origin xyz="0 0.175 0" rpy="0 0 0"/>
    <axis xyz="0 1 0"/>
  </joint>

  <link name="right_wheel">
    <visual>
      <origin rpy="1.5708 0 0" xyz="0 0 0"/>
      <geometry>
        <cylinder radius="0.1" length="0.05"/>
      </geometry>
      <material name="black"/>
    </visual>
  </link>

  <joint name="right_wheel_joint" type="continuous">
    <parent link="base_link"/>
    <child link="right_wheel"/>
    <origin xyz="0 -0.175 0" rpy="0 0 0"/>
    <axis xyz="0 1 0"/>
  </joint>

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

  <joint name="caster_wheel_joint" type="fixed">
    <parent link="base_link"/>
    <child link="caster_wheel"/>
    <origin xyz="0.15 0 -0.05" rpy="0 0 0"/>
  </joint>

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

  <joint name="lidar_joint" type="fixed">
    <parent link="base_link"/>
    <child link="lidar_link"/>
    <origin xyz="0.1 0 0.075" rpy="0 0 0"/>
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


3. **(1 Mark)** Suppose your robot chassis (`base_link`) is a box with dimensions L=0.4m, W=0.3m, and H=0.1m. If you want to place a wheel exactly on the right-side edge, centered lengthwise, what would the xyz coordinate values be for the joint's `<origin>` tag? 

---

## 🤝 Part C: Affective Assessment (1 Mark) 

**Instructions:** Assessed via instructor observation during the lab session. 

* Professional Ethics & Organization:** The URDF XML structure is properly indented and uses logical naming conventions. 

* Troubleshooting:** The student systematically troubleshoots any RViz TF tree warnings without frustration.  This includes understanding visual illusions (e.g., featureless cylinders spinning) and verifying movement using the TF axis displays.