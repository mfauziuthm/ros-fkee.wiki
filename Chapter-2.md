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
> Output: `Hello, I am robot TurtleBot!`

##### Code Explanation
The snippet above uses **Object-Oriented Programming (OOP)**. OOP is a programming paradigm that organizes code around **"Objects"** rather than just a top-down list of isolated variables and functions. It allows you to bundle related **properties** (data, like a robot's name) and **behaviors** (functions, like a robot greeting) into single, reusable entities. 

Here is a breakdown of how these concepts are applied in the Python code:

* **The Blueprint (`class Robot:`):** A `class` is essentially a template. It doesn't represent a specific, active robot yet; it just defines what a "Robot" *should* have and do.
* **The Constructor (`def __init__(self, name):`):** This is a special built-in method in Python. The exact moment you create a new robot, this runs automatically to set up its default state (in this case, giving it a name).
* **The `self` Keyword:** This is a crucial concept. It refers to the *specific instance* of the robot being created or interacting with the code. By typing `self.name = name`, you are taking the name provided by the user and attaching it to this specific robot's internal memory.
* **The Method (`def greet(self):`):** A method is simply a function that belongs to a class. Because it takes `self` as its first parameter, it can easily access its own internal attributes (like `self.name`) to print the personalized greeting.
* **The Object / Instance (`robot = Robot("TurtleBot")`):** This is where you actually build a tangible software entity from your blueprint. You call the class, pass in the name `"TurtleBot"`, and store the newly created entity in the `robot` variable.
* **Execution (`robot.greet()`):** Finally, you ask the specific object you created to perform its built-in behavior. The object looks into its methods, finds `greet()`, and outputs the result to the terminal.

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
> Output: `Hello, I am robot TurtleBot!`

##### Code Explanation

Just like the Python example, this snippet relies on **Object-Oriented Programming (OOP)**, but it introduces some specific rules and structures unique to C++. Here is a breakdown of the key components:

* **Libraries and Namespace (`#include ...`)**: 
  In C++, we must explicitly include external libraries to use certain features. `<iostream>` allows us to output text to the terminal (using `cout`), and `<string>` lets us use text variables. The line `using namespace std;` is a shortcut that saves us from having to write `std::` before standard commands.
* **Access Specifiers (`private:` and `public:`)**: 
  C++ introduces strict data encapsulation. 
  * `private:` means the `name` variable is protected and can only be modified or read directly from *inside* the class. 
  * `public:` means the constructor and the `greet()` method can be called from *outside* the class.
* **The Constructor (`Robot(string n)`)**: 
  This is C++'s version of Python's `__init__` method. It is a special function with the exact same name as the class. It runs automatically when the object is created, taking the provided string `n` and assigning it to the hidden `name` attribute.
* **The Main Function (`int main()`)**: 
  Unlike Python, which can run scripts top-to-bottom, every C++ program must have a `main()` function. This is the designated starting point where execution begins.
* **The Object / Instance (`Robot myRobot("TurtleBot");`)**: 
  Inside `main()`, we actually build the software entity. We declare the type (`Robot`), name our variable (`myRobot`), and pass `"TurtleBot"` into the constructor.
* **Execution (`myRobot.greet();`)**: 
  Finally, we ask our specific `myRobot` instance to perform its behavior, printing the personalized greeting to the screen.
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

### Practice Exercises

**Exercise 1: CLI Proficiency**  
Open a terminal and practice these essential tasks:  
- Create a folder named `test_ws/src`.  
- Create a file in `src` named `hello.py`.  
- Use `chmod` to make it executable.  
- Try to find where your ROS 2 global setup script is located using `ls /opt/ros/`.  

---

**Exercise 2: Python and C++ OOP**  
Create a class `Robot` that takes a `name` and `battery_level`. Add a method `check_status` that prints: `"Robot [name] is at [level]%."`

