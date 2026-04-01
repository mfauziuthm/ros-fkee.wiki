# Chapter 2: Foundation

This module introduces the core prerequisites and foundational skills required before diving into Robot Operating System (ROS) development. Having a strong grasp of these tools and languages will significantly smooth out your learning curve and make building robotics applications much easier.

---

## 2.1 Linux Basic Commands

Being comfortable with Linux, specifically Ubuntu 24.04, is mandatory because ROS 2 and its tools are deeply integrated with it. You do not need to be a Linux system administrator, but you must be familiar with navigating the file system, managing permissions, and utilizing ROS 2's specific command-line tools.

Utilizing the `Tab` key for auto-completion is highly recommended, as it speeds up your workflow and helps prevent typos in long package or node names.

### Commonly Used CLI Examples

#### General Linux Operations
* **Navigation & Creation**: Create and navigate workspaces.
  * `mkdir -p ~/ros2_ws/src`: Creates a new workspace and source directory.
  * `cd ~/ros2_ws`: Changes current directory to the workspace root.
* **File Management**: Create files and grant execution permissions for Python nodes.
  * `touch my_node.py`: Creates an empty file.
  * `chmod +x my_node.py`: Makes the script executable.
* **System Maintenance**:
  * `sudo apt update && sudo apt upgrade`: Updates system packages.
  * `sudo apt install ros-jazzy-desktop`: Installs the full ROS 2 Desktop suite.

#### ROS 2 Environment & Build
* **Sourcing Environment**: Must be done in every new terminal or added to `~/.bashrc`.
  * `source /opt/ros/jazzy/setup.bash`: Sources global ROS 2.
  * `source ~/ros2_ws/install/setup.bash`: Sources local workspace.
* **Building**: ROS 2 uses `colcon` to compile code.
  * `colcon build`: Builds the entire workspace.
  * `colcon build --packages-select <pkg_name>`: Builds only one specific package.

#### Execution & Introspection
* `ros2 run <package> <executable>`: Starts a single node.
* `ros2 node list`: Displays all active nodes.
* `ros2 topic echo <topic_name>`: Views live data on a topic.

---

## 2.2 Fundamentals of Python

Python 3 is the primary language for rapid prototyping in ROS 2. It is easier to start with and allows for faster development cycles.

### Core Concepts
* **Object-Oriented Programming (OOP)**: ROS 2 is heavily based on OOP. Every node is a class that inherits from `rclpy.node.Node`.
* **Callbacks**: Methods that trigger automatically when events occur (e.g., a timer finishing or a message arriving).
* **Entry Points**: The `main()` function handles initialization and "spinning" the node to keep it alive.

### Example: Anatomy of a Python Node 

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node

class MyCustomNode(Node): 
    def __init__(self):
        super().__init__('my_node_name') 
        self.get_logger().info("Hello ROS 2")

def main(args=None):
    rclpy.init(args=args)
    node = MyCustomNode()
    rclpy.spin(node)
    rclpy.shutdown()

if __name__ == '__main__':
    main()