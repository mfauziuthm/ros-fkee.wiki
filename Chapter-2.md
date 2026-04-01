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
```

### Python 3 Quick Reference

| Concept | Syntax / Example | Description |
| :--- | :--- | :--- |
| **Imports** | `import rclpy` | Brings in ROS 2 libraries. |
| **Constructor** | `super().__init__('name')` | Sets the node name in the ROS graph. |
| **Logging** | `self.get_logger().info("...")` | Prints ROS-formatted logs to terminal. |
| **Spinning** | `rclpy.spin(node)` | Keeps the program running to process callbacks. |

---

## 2.3 Fundamentals of C++ ⚙️

While Python is fantastic for rapid prototyping, C++ is the language of choice for high-performance robotics applications, heavy algorithmic computations, and writing low-level hardware drivers. In ROS 2, the C++ client library is called `rclcpp`.

To be successful with C++ in ROS 2, you need to understand basic syntax, Object-Oriented Programming (OOP), memory management using smart pointers, and how to configure build systems. 

### 1. Basic Syntax & Data Types 🧱
C++ is a statically typed language, meaning you must declare the data type of a variable before using it. Here are the common types you will encounter:
* **Primitives:** `int` (whole numbers), `double` or `float` (decimals), and `bool` (`true`/`false`).
* **Strings:** `std::string` is used for text. You will need to include the `<string>` header.
* **ROS 2 Message Types:** When dealing with ROS 2 interfaces, you will often use strict size types like `int64_t` or `float64_t` to guarantee the size of the data across different systems.

### 2. Object-Oriented Programming (Classes and Inheritance) 🧬
Just like in Python, standard ROS 2 C++ nodes are written as classes that inherit from a core base class.
* [cite_start]**Inheritance:** Your custom node class will publicly inherit from `rclcpp::Node`[cite: 1168].
* [cite_start]**Constructor & Initialization Lists:** You use an initialization list to pass the node's name to the parent constructor: `MyCustomNode() : Node("node_name")`[cite: 1169, 1170].
* [cite_start]**Access Modifiers:** ROS 2 C++ nodes utilize `public` and `private` access modifiers to encapsulate variables (like publishers and timers) and expose only the necessary methods[cite: 1168, 1171]. [cite_start]By convention, class attributes often end with an underscore (e.g., `counter_`)[cite: 1178].

### 3. Smart Pointers 🧠
ROS 2 heavily relies on modern C++ smart pointers to automatically manage memory and prevent memory leaks. You will rarely use raw pointers or `new`/`delete` keywords.
* **`std::shared_ptr`:** Used to share ownership of an object (like your node, publishers, or messages) across different parts of the system.
* **`std::make_shared<T>()`:** The standard and safest way to instantiate objects and immediately wrap them in a shared pointer[cite: 1174].

### 4. Callbacks and `std::bind` 🔗
In C++, passing a class method as a callback to a timer or a subscriber requires binding the method to the specific instance of the class.
* **`std::bind`:** Used to attach the `this` pointer to the method so ROS 2 knows which object's method to execute: `std::bind(&MyCustomNode::print_hello, this)`[cite: 1178].

### 5. The Build System (CMake) 🛠️
Unlike Python, C++ is a compiled language. You cannot just run a `.cpp` file directly. 
* **`CMakeLists.txt`:** You must edit this file to tell the `ament_cmake` build system how to compile your code.
* [cite_start]**Core Commands:** You will routinely use `add_executable()` to name your program and link the source code, followed by `ament_target_dependencies()` to link ROS 2 libraries like `rclcpp`[cite: 1179]. [cite_start]Finally, you must use `install(TARGETS ...)` to ensure the compiled executable is placed in the correct workspace directory[cite: 1179].

---

### Example: The Anatomy of a ROS 2 C++ Node
[cite_start]Here is how these fundamental concepts come together in a standard ROS 2 C++ template [cite: 1155-1164]:

```cpp
#include "rclcpp/rclcpp.hpp" // Includes the core ROS 2 C++ library

// 1. Inheritance: MyCustomNode publicly inherits from rclcpp::Node
class MyCustomNode : public rclcpp::Node 
{
public:
    // 2. Constructor & Initialization List
    MyCustomNode() : Node("my_node_name"), counter_(0) 
    {
        // 3. Creating a timer and binding the callback method
        timer_ = this->create_wall_timer(
            std::chrono::seconds(1),
            std::bind(&MyCustomNode::timer_callback, this));
    }

private:
    // 4. Encapsulated class attributes
    int counter_;
    rclcpp::TimerBase::SharedPtr timer_; // Using a Smart Pointer for the timer

    // 5. The callback method
    void timer_callback()
    {
        RCLCPP_INFO(this->get_logger(), "Counter: %d", counter_);
        counter_++;
    }
};

// 6. Entry point
int main(int argc, char **argv)
{
    rclcpp::init(argc, argv); // Initialize ROS 2 communications
    
    // 7. Instantiating the node using a smart pointer
    auto node = std::make_shared<MyCustomNode>();
    
    rclcpp::spin(node); // Keep the node alive and processing callbacks
    rclcpp::shutdown(); // Shut down cleanly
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