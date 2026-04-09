# Basic Concepts

📚 **Essential Companion Resource**  
As you work through these fundamental concepts, bookmark and follow along with the [Official ROS 2 Jazzy Tutorials](https://docs.ros.org/en/jazzy/Tutorials.html).  
These guides are tailored for the Jazzy Jalisco distribution and ensure your environment and commands are perfectly aligned.

---

## 3.1 File System

In ROS 2, your robotics application lives inside a **workspace** (e.g., `ros2_ws`).  
When you build this workspace, ROS 2 generates a specific folder structure:

- **src/** → Create packages and write source code.  
- **build/** → Intermediate compilation files.  
- **install/** → Final executables and setup scripts (`setup.bash`).  
  - For Jazzy: source `/opt/ros/jazzy/setup.bash` globally, and `install/setup.bash` for your local workspace.  
- **log/** → Build logs for debugging.

### Creating a Package: Python vs. C++

| Feature            | Python Package 🐍 | C++ Package ⚙️ |
|--------------------|------------------|----------------|
| **Creation Command** | `ros2 pkg create my_py_pkg --build-type ament_python --dependencies rclpy` | `ros2 pkg create my_cpp_pkg --build-type ament_cmake --dependencies rclcpp` |
| **Build System**   | `ament_python`   | `ament_cmake`  |
| **Folder Structure** | `my_py_pkg/` → scripts, `package.xml`, `setup.py` | `my_cpp_pkg/` → `src/`, `include/`, `CMakeLists.txt`, `package.xml` |
| **Build Instructions** | `setup.py` | `CMakeLists.txt` |
| **Dependencies**   | `package.xml` | `package.xml` |

---

## 3.2 Client Libraries

Client libraries provide APIs to write ROS 2 nodes without directly handling DDS middleware.

- **Core Architecture:** All libraries build on the C API `rcl`.  
- **Primary Libraries in Jazzy:**  
  - 🐍 `rclpy` → Python (rapid prototyping, ML integration).  
  - ⚙️ `rclcpp` → C++ (real-time, performance-critical robotics).  

### Configuration
- **package.xml** → Add `<depend>rclpy</depend>` or `<depend>rclcpp</depend>`.  
- **CMakeLists.txt (C++ only)** → `find_package(rclcpp REQUIRED)` and `ament_target_dependencies(...)`.

---

## 3.3 Nodes

Nodes are the fundamental building blocks of ROS 2.

- **Types of Nodes:**  
  - Standard Nodes  
  - Composable Nodes  
  - Lifecycle Nodes  

### CLI
- `ros2 run <package> <executable>` → Run a node.  
- `ros2 node list` → List active nodes.  
- `ros2 node info <node>` → Inspect a node.

### Programming Templates

**Python (rclpy):**
```python
import rclpy
from rclpy.node import Node

class MyCustomNode(Node):
    def __init__(self):
        super().__init__("my_node_name")
        self.get_logger().info("Python Node Started!")

def main(args=None):
    rclpy.init(args=args)
    node = MyCustomNode()
    rclpy.spin(node)
    rclpy.shutdown()

if __name__ == "__main__":
    main()
