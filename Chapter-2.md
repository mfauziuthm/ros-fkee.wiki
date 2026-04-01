# Chapter 2: Foundation

This chapter introduces the core prerequisites and foundational skills required before diving into **Robot Operating System (ROS 2)** development. Having a strong grasp of these tools and languages will significantly smooth out your learning curve and make building robotics applications much easier.

---

## 2.1 Linux Basic Commands

Being comfortable with Linux, specifically **Ubuntu 24.04**, is mandatory because ROS 2 and its tools are deeply integrated with it.  
You do not need to be a Linux system administrator, but you must be familiar with navigating the file system, managing permissions, and utilizing ROS 2’s specific command-line tools.

---

### Commonly Used CLI Examples

#### General Linux Operations
- **Navigation & Creation: Create and navigate workspaces**
  - `mkdir -p ~/ros2_ws/src` → Creates a new workspace and source directory.
  - `cd ~/ros2_ws` → Changes current directory to the workspace root.

- **File Management: Create files and grant execution permissions for Python nodes**
  - `touch my_node.py` → Creates an empty file.
  - `chmod +x my_node.py` → Makes the script executable.

- **System Maintenance**
  - `sudo apt update && sudo apt upgrade` → Updates system packages.
  - `sudo apt install ros-jazzy-desktop` → Installs the full ROS 2 Desktop suite.

---

#### ROS 2 Environment & Build
- **Sourcing Environment: Must be done in every new terminal or added to `~/.bashrc`**
  - `source /opt/ros/jazzy/setup.bash` → Sources global ROS 2.
  - `source ~/ros2_ws/install/setup.bash` → Sources local workspace.

- **Building: ROS 2 uses colcon to compile code**
  - `colcon build` → Builds the entire workspace.
  - `colcon build --packages-select <pkg_name>` → Builds only one specific package.

---

#### Execution & Introspection
- `ros2 run <package> <executable>` → Starts a single node.
- `ros2 node list` → Displays all active nodes.
- `ros2 topic echo <topic_name>` → Views live data on a topic.
