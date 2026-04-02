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

Python 3 is the primary language for rapid prototyping in ROS 2.  
It is easier to start with and allows for faster development cycles.

---

#### Practice Snippet: "Hello Robot" in Python
```python
class Robot:
    def __init__(self, name):
        self.name = name

    def greet(self):
        print(f"Hello, I am robot {self.name}!")

robot = Robot("TurtleBot")
robot.greet()
```
#### Practice Snippet Output (Python)
```text
Hello, I am robot TurtleBot!
```
---

### 2.3 Fundamentals of C++

#### C++ Cheatsheet (Quick Reference)

| Concept              | Syntax / Example                                      | Description                                   |
|----------------------|-------------------------------------------------------|-----------------------------------------------|
| Print Output         | `std::cout << "Hello World" << std::endl;`            | Displays text or values in the terminal.      |
| Variables            | `int x = 10;`<br>`std::string name = "Fauzi";`        | Store numbers, strings, or other data types.  |
| Data Types           | `int`, `float`, `double`, `char`, `bool`, `string`    | Common built-in types in C++.                 |
| Arrays               | `int arr[3] = {1,2,3};`                               | Fixed-size collection of elements.            |
| Vectors              | `std::vector<int> v = {1,2,3};`<br>`v.push_back(4);`  | Dynamic array with flexible size.             |
| Conditional          | `if (x > 5) { std::cout << "Big"; }`                  | Executes code only if condition is true.      |
| Loops                | `for (int i=0; i<5; i++) {}`<br>`while (x < 10) {}`   | Repeat actions.                               |
| Functions            | `int add(int a, int b) { return a+b; }`               | Encapsulate reusable logic.                   |
| Classes (OOP)        | `class Robot { public: Robot(std::string n){name=n;} };` | Define objects with attributes & methods. |
| Input                | `std::cin >> user;`                                   | Collect user input from terminal.             |
| Comments             | `// Single line`<br>`/* Multi-line */`                 | Notes ignored by compiler.                    |
| Include Libraries    | `#include <iostream>`<br>`#include <vector>`           | Bring in external libraries.                  |
| File I/O             | `std::ofstream out("file.txt");`<br>`std::ifstream in("file.txt");` | Write to or read from files. |

---

C++ is the backbone of **performance-critical ROS 2 nodes**.  
- It offers fine control over memory and execution speed.  
- Many ROS 2 core libraries and drivers are written in C++, so understanding its syntax is essential for extending or customizing robot behavior.  
- While Python is easier for rapid prototyping, C++ is often chosen for **real-time robotics applications** where efficiency matters most.

---

#### Python vs C++ Quick Comparison

| Concept        | Python Example                          | C++ Example                                      |
|----------------|-----------------------------------------|--------------------------------------------------|
| Print Output   | `print("Hello World")`                  | `std::cout << "Hello World" << std::endl;`       |
| Variables      | `x = 10`<br>`name = "Fauzi"`            | `int x = 10;`<br>`std::string name = "Fauzi";`   |
| Conditional    | `if x > 5:\n    print("Big")`           | `if (x > 5) { std::cout << "Big"; }`             |
| Loop           | `for i in range(5): print(i)`           | `for (int i=0; i<5; i++) { std::cout << i; }`   |
| Function       | `def add(a,b): return a+b`              | `int add(int a, int b) { return a+b; }`          |
| Class (OOP)    | `class Robot:\n    def __init__(self,name): self.name=name` | `class Robot { public: Robot(std::string n){name=n;} };` |

---

#### Practice Snippet: "Hello Robot" in C++

```cpp
#include <iostream>
#include <string>
using namespace std;

class Robot {
private:
    string name;

public:
    Robot(string n) {
        name = n;
    }

    void greet() {
        cout << "Hello, I am robot " << name << "!" << endl;
    }
};

int main() {
    Robot myRobot("TurtleBot");
    myRobot.greet();
    return 0;
}
```
#### Practice Snippet Output (C++)
```text
Hello, I am robot TurtleBot!
```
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