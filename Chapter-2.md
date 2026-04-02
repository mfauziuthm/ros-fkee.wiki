# Foundation

This module introduces the core prerequisites and foundational skills required before diving into Robot Operating System (ROS 2) development. Having a strong grasp of these tools and languages will significantly smooth out your learning curve and make building robotics applications much easier.

---

## 2.1 Linux Basic Commands
Being comfortable with Linux, specifically **Ubuntu 24.04**, is mandatory because ROS 2 and its tools are deeply integrated with it. You do not need to be a Linux system administrator, but you must be familiar with navigating the file system, managing permissions, and utilizing ROS 2's specific command-line tools.

Utilizing the `Tab` key for auto-completion is highly recommended, as it speeds up your workflow and helps prevent typos in long package or node names.
### Ubuntu CLI Cheatsheet

| Category              | Command Example                  | Description                                |
|-----------------------|----------------------------------|--------------------------------------------|
| 📂 File & Directory   | `pwd`                            | Show current directory                     |
|                       | `ls` / `ls -l`                   | List files / detailed list                 |
|                       | `cd <dir>`                       | Change directory                           |
|                       | `mkdir <dir>`                    | Create directory                           |
|                       | `rm <file>` / `rm -r <dir>`      | Delete file / delete directory recursively |
| 📄 File Operations    | `cp <src> <dest>`                | Copy file                                  |
|                       | `mv <src> <dest>`                | Move or rename file                        |
|                       | `cat <file>`                     | View file contents                         |
|                       | `nano <file>`                    | Edit file in Nano                          |
|                       | `touch <file>`                   | Create empty file                          |
| ⚙️ System Info        | `uname -a`                       | Show system info                           |
|                       | `df -h`                          | Disk usage                                 |
|                       | `free -h`                        | Memory usage                               |
|                       | `top` / `htop`                   | Show running processes                     |
| 🔍 Search             | `find <dir> -name <file>`        | Search file                                |
|                       | `grep <pattern> <file>`          | Search text in file                        |
|                       | `grep -r <pattern> <dir>`        | Search recursively                         |
| 📦 Package Management | `sudo apt update`                | Update package list                        |
|                       | `sudo apt upgrade`               | Upgrade packages                           |
|                       | `sudo apt install <pkg>`         | Install package                            |
|                       | `sudo apt remove <pkg>`          | Remove package                             |
| 🔑 Permissions        | `chmod <mode> <file>`            | Change file permissions                    |
|                       | `chown <user>:<group> <file>`    | Change ownership                           |
|                       | `sudo <command>`                 | Run command as root                        |
| 🌐 Networking         | `ping <host>`                    | Test connectivity                          |
|                       | `ifconfig`                       | Show network interfaces                    |
|                       | `curl <url>`                     | Fetch data from URL                        |
|                       | `wget <url>`                     | Download file                              |
| 🗜️ Archiving          | `tar -cvf archive.tar <files>`   | Create tar archive                         |
|                       | `tar -xvf archive.tar`           | Extract tar archive                        |
|                       | `gzip <file>` / `gunzip <file.gz>` | Compress / decompress file               |


### Commonly Used CLI for ROS 2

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

### 2.2 Fundamentals of Python

#### Python Cheatsheet (Quick Reference)

| Concept              | Syntax / Example                          | Description                                   |
|----------------------|-------------------------------------------|-----------------------------------------------|
| Print Output         | `print("Hello World")`                    | Displays text or values in the terminal.      |
| Variables            | `x = 10`<br>`name = "Fauzi"`              | Store numbers, strings, or other data types.  |
| Data Types           | `int`, `float`, `str`, `bool`, `list`, `dict` | Common built-in types in Python.             |
| Lists                | `mylist = [1, 2, 3]`<br>`mylist.append(4)` | Ordered collection, supports indexing.        |
| Dictionaries         | `info = {"name":"Fauzi","age":50}`<br>`info["name"]` | Key-value pairs for structured data. |
| Conditional          | `if x > 5:\n    print("Big")`             | Executes code only if condition is true.      |
| Loops                | `for i in range(5): print(i)`<br>`while x < 10: x += 1` | Repeat actions. |
| Functions            | `def greet(name):\n    return "Hello " + name` | Encapsulate reusable logic.                  |
| Classes (OOP)        | `class Robot:\n    def __init__(self, name):\n        self.name = name` | Define objects with attributes & methods. |
| Input                | `user = input("Enter name: ")`            | Collect user input from terminal.             |
| Comments             | `# This is a comment`                     | Notes ignored by Python interpreter.          |
| Import Modules       | `import math`<br>`from datetime import date` | Bring in external libraries.                 |
| File I/O             | `open("file.txt","w")`<br>`open("file.txt","r")` | Write to or read from files.                 |

---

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
* **Inheritance:** Your custom node class will publicly inherit from `rclcpp::Node`.
* **Constructor & Initialization Lists:** You use an initialization list to pass the node's name to the parent constructor: `MyCustomNode() : Node("node_name")`.
* **Access Modifiers:** ROS 2 C++ nodes utilize `public` and `private` access modifiers to encapsulate variables (like publishers and timers) and expose only the necessary methods. By convention, class attributes often end with an underscore (e.g., `counter_`).

### 3. Smart Pointers 🧠
ROS 2 heavily relies on modern C++ smart pointers to automatically manage memory and prevent memory leaks. You will rarely use raw pointers or `new`/`delete` keywords.
* **`std::shared_ptr`:** Used to share ownership of an object (like your node, publishers, or messages) across different parts of the system.
* **`std::make_shared<T>()`:** The standard and safest way to instantiate objects and immediately wrap them in a shared pointer.

### 4. Callbacks and `std::bind` 🔗
In C++, passing a class method as a callback to a timer or a subscriber requires binding the method to the specific instance of the class.
* **`std::bind`:** Used to attach the `this` pointer to the method so ROS 2 knows which object's method to execute: `std::bind(&MyCustomNode::print_hello, this)`.

### 5. The Build System (CMake) 🛠️
Unlike Python, C++ is a compiled language. You cannot just run a `.cpp` file directly. 
* **`CMakeLists.txt`:** You must edit this file to tell the `ament_cmake` build system how to compile your code.
* **Core Commands:** You will routinely use `add_executable()` to name your program and link the source code, followed by `ament_target_dependencies()` to link ROS 2 libraries like `rclcpp`. Finally, you must use `install(TARGETS ...)` to ensure the compiled executable is placed in the correct workspace directory.

---

### Example: The Anatomy of a ROS 2 C++ Node
Here is how these fundamental concepts come together in a standard ROS 2 C++ template:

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

Simulation tools are essential in robotics education and research. They allow us to test algorithms, visualize robot behavior, and validate designs before deploying on real hardware. In ROS, simulators also provide a safe environment for debugging and experimentation.

### Gazebo
Gazebo is the traditional simulator for ROS. It provides:
- Physics-based simulation (ODE, Bullet, DART engines).
- Integration with ROS topics and services.
- Support for multiple robot models and sensors.

### RViz
RViz is a visualization tool rather than a physics simulator. It is used to:
- Visualize sensor data (e.g., LiDAR, camera feeds).
- Display robot states, paths, and maps.
- Debug navigation and SLAM algorithms.

---

### NVIDIA Isaac Sim
Isaac Sim is a modern simulator built on **NVIDIA Omniverse**. It offers:
- **High-fidelity physics and rendering** using GPU acceleration.
- **ROS/ROS 2 integration** for publishing and subscribing to topics.
- **Synthetic data generation** for training AI models (e.g., computer vision).
- **Multi-robot simulation** with realistic environments.
- Cloud and local deployment options.

Use cases:
- Training perception models with photorealistic datasets.
- Testing collaborative robotics in complex industrial environments.
- Exploring reinforcement learning in simulation before real-world deployment.

---

### Webots
Webots is an open-source robotics simulator widely used in academia. It provides:
- A large library of robot models (wheeled, legged, drones).
- **Native ROS/ROS 2 support** for communication with simulated robots.
- Realistic physics and sensor simulation.
- Cross-platform compatibility (Windows, Linux, macOS).

Use cases:
- Educational projects and competitions.
- Rapid prototyping of robot behaviors.
- Testing algorithms for mobile robots and manipulators.

---

### Comparison Table

| Simulator       | Key Features                                | Best Use Cases                          |
|-----------------|---------------------------------------------|-----------------------------------------|
| **Gazebo**      | Physics-based, ROS integration              | General robotics simulation, SLAM, navigation |
| **RViz**        | Visualization of ROS data                   | Debugging, sensor visualization, mapping |
| **Isaac Sim**   | GPU-accelerated, photorealistic rendering   | AI training, industrial robotics, multi-robot |
| **Webots**      | Open-source, large robot library            | Education, competitions, prototyping     |

---

### Course Focus

While advanced simulators like NVIDIA Isaac Sim and Webots are valuable, in this course we will concentrate on the **core ROS tools** that provide the most practical foundation:

- **Gazebo** → for physics-based simulation and testing robot models.  
- **RViz** → for visualizing sensor data, robot states, and debugging navigation.  
- **rqt_graph** → for understanding the flow of topics and nodes in a ROS system.

✅ These three tools will be our main focus, ensuring students gain hands-on skills in simulation, visualization, and system debugging before exploring more advanced platforms.

![ROS Simulation Workflow](https://copilot.microsoft.com/th/id/BCO.568fc0cb-6ed6-41ac-98ea-d09d873d8005.png)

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