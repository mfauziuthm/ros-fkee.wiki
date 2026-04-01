# Foundation

This module introduces the core prerequisites and foundational skills required before diving into Robot Operating System (ROS 2) development. Having a strong grasp of these tools and languages will significantly smooth out your learning curve and make building robotics applications much easier.

---

## 2.1 Linux Basic Commands
Being comfortable with Linux, specifically **Ubuntu 24.04**, is mandatory because ROS 2 and its tools are deeply integrated with it. You do not need to be a Linux system administrator, but you must be familiar with navigating the file system, managing permissions, and utilizing ROS 2's specific command-line tools.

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

### [cite_start]Example: Anatomy of a Python Node [cite: 1073-1081]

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
```

### Python 3 Quick Reference

| Concept | Syntax / Example | Description |
| :--- | :--- | :--- |
| **Imports** | `import rclpy` | Brings in ROS 2 libraries. |
| **Constructor** | `super().__init__('name')` | Sets the node name in the ROS graph. |
| **Logging** | `self.get_logger().info("...")` | Prints ROS-formatted logs to terminal. |
| **Spinning** | `rclpy.spin(node)` | Keeps the program running to process callbacks. |

---

## 2.3 Fundamentals of C++
C++ is used for high-performance nodes, hardware drivers, and complex math.

### Core Concepts
* **Smart Pointers**: ROS 2 C++ uses `std::shared_ptr` for nearly all objects to automate memory management.
* **Build System (CMake)**: You must define executables and link dependencies in `CMakeLists.txt`.
* **std::bind**: Used to connect class methods to ROS 2 callbacks.

### [cite_start]Example: Anatomy of a C++ Node [cite: 1155-1164]

```cpp
#include "rclcpp/rclcpp.hpp"

class MyCustomNode : public rclcpp::Node {
public:
    MyCustomNode() : Node("my_node_name") {
        RCLCPP_INFO(this->get_logger(), "Hello ROS 2");
    }
};

int main(int argc, char **argv) {
    rclcpp::init(argc, argv);
    auto node = std::make_shared<MyCustomNode>();
    rclcpp::spin(node);
    rclcpp::shutdown();
    return 0;
}
```

---

## 2.4 Comparison: Python vs. C++
ROS 2 is language-agnostic; Python and C++ nodes can communicate seamlessly on the same network.

| Feature | Python (`rclpy`) | C++ (`rclcpp`) |
| :--- | :--- | :--- |
| **Learning Curve** | Gentle; great for beginners. | Steeper; requires OOP & pointer knowledge. |
| **Development** | Fast; no compilation required. | Slower; requires CMake compilation. |
| **Performance** | Slower; higher memory usage. | Extremely fast; memory-efficient. |
| **Best For** | AI, logic, rapid prototyping. | Drivers, heavy math, real-time control. |

---

## 2.5 Git and Workspace Management
Version control is vital for managing modular ROS 2 packages and collaborating via platforms like GitHub.

### Important Considerations
* **Repository Scope**: Do not initialize Git in the root of `ros2_ws`. Only track the `src` folder or individual packages within it.
* **The .gitignore Rule**: Never commit the `build/`, `install/`, or `log/` folders. These are machine-specific and regenerated during every build.
* **Open Source**: Use Git to pull community "plug-and-play" stacks (like Navigation or MoveIt) into your workspace.

---

## 2.6 Simulators and Visualization Tools
* **Gazebo**: A 3D physics simulator. It simulates gravity, friction, and collisions. Use it to test how your robot interacts with the world without breaking physical hardware.
* **RViz**: A visualization tool. It shows what the robot "sees" (sensor data, TFs, laser scans). It does not simulate physics; it only displays existing data.
* **rqt_graph**: A visual tool to see all running nodes and the topics connecting them.

---

## Practice Exercises

### Exercise 1: Python OOP
Create a class `Robot` that takes a `name` and `battery_level`. Add a method `check_status` that prints: `"Robot [name] is at [level]%."`

### Exercise 2: CLI Proficiency
Open a terminal and:
1. Create a folder named `test_ws/src`.
2. Create a file in `src` named `hello.py`.
3. Use `chmod` to make it executable.
4. Try to find where your ROS 2 global setup script is located using `ls /opt/ros/`.

### Exercise 3: Visualization Reflection
If your robot is hitting a wall in Gazebo but you don't see any obstacle data in RViz, what does that tell you about your system? (Hint: Think about the difference between physics simulation and sensor visualization).