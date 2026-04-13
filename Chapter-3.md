# Basic Concepts
### Essential Companion Resource

As you work through these fundamental concepts, it is highly recommended to bookmark and follow along with the **[Official ROS 2 Jazzy Tutorials](https://docs.ros.org/en/jazzy/Tutorials.html)**.  

The official documentation provides **up‑to‑date, step‑by‑step interactive guides** specifically tailored for the **ROS 2 Jazzy Jalisco distribution**, ensuring your environment and commands are perfectly aligned.

---

## 3.1 ROS 2 Workspace File System

When you build a ROS 2 workspace, the system generates a structured set of folders to manage your code, executables, and logs.

![ROS 2 Workspace Structure](https://copilot.microsoft.com/th/id/BCO.5ab6526f-1206-49cf-b1d3-7a99b2e5a1a6.png)

#### Explanation
- **`src/`** → The core of your workspace.  
  Contains your ROS 2 packages and source code.  

- **`build/`** → Stores intermediate files used during compilation.  
  Useful for debugging build processes.  

- **`install/`** → Holds the final executables and setup scripts (e.g., `setup.bash`).  
  You must source this directory to make your nodes accessible.  
  For Jazzy, source `/opt/ros/jazzy/setup.bash` globally and `install/setup.bash` locally.  

- **`log/`** → Contains logging information from builds.  
  Essential for diagnosing compilation errors and tracking build progress.

At the bottom of the figure, the command `source install/setup.bash` reminds you to activate your workspace environment before running nodes.

### Creating a Package: Python vs. C++
Every node you create must live inside a package. To create a package, navigate to your src directory and run ros2 pkg create, specifying the build type (ament_python for Python or ament_cmake for C++).
Here is a side-by-side comparison of how to create and structure both types of packages:

### ROS 2 Package Comparison

| Feature             | Python Package 🐍                                                                 | C++ Package ⚙️                                                                 |
|---------------------|-----------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| **Creation Command** | `ros2 pkg create my_py_pkg --build-type ament_python --dependencies rclpy`        | `ros2 pkg create my_cpp_pkg --build-type ament_cmake --dependencies rclcpp`    |
| **Build System**     | `ament_python`                                                                   | `ament_cmake`                                                                  |
| **Folder Structure** | 📁 my_py_pkg/ <br> ├── 📁 my_py_pkg/ *(Python scripts go here!)* <br> ├── 📁 resource/ <br> ├── 📁 test/ <br> ├── 📄 package.xml <br> ├── 📄 setup.cfg <br> └── 📄 setup.py | 📁 my_cpp_pkg/ <br> ├── 📁 include/ <br> ├── 📁 src/ *(.cpp files go here!)* <br> ├── 📄 CMakeLists.txt <br> └── 📄 package.xml |
| **Build Instructions** | `setup.py`: Contains instructions for building and installing your Python nodes. | `CMakeLists.txt`: Contains instructions for compiling your C++ nodes and creating executables/libraries. |
| **Dependencies**     | `package.xml`: Required for all ROS 2 packages. Holds metadata and package dependencies. | `package.xml`: Required for all ROS 2 packages. Holds metadata and package dependencies. |

### Overlay and Underlay Workspaces in ROS 2

When working with ROS 2, it’s common to use multiple workspaces layered on top of each other. This allows you to build your own packages (overlay) while still using packages from another workspace (underlay).

| **Concept** | **Description** |
|-------------|-----------------|
| **Underlay Workspace** | The base workspace that contains already built packages (e.g., `/opt/ros/jazzy`). You typically source this first so your environment knows about the core ROS 2 installation. |
| **Overlay Workspace** | Your custom workspace (e.g., `~/ros2_ws`) where you develop and build your own packages. It sits "on top" of the underlay and can override or extend functionality. |
| **Sourcing Order** | Always source the underlay first, then the overlay. Example: <br> `source /opt/ros/jazzy/setup.bash` <br> `source ~/ros2_ws/install/setup.bash` |
| **Build Behavior** | When you run `colcon build` in the overlay, it uses packages from the underlay unless you provide replacements in your overlay. |
| **Practical Example** | If you create a custom `turtlesim` package in your overlay, it will override the default `turtlesim` from the underlay when sourced. |

#### Why This Matters
- **Modularity:** Keeps your custom packages separate from the system installation.  
- **Reproducibility:** Students can experiment without breaking the base ROS 2 environment.  
- **Flexibility:** Multiple overlays can be stacked for different projects.  

>For more details, see the **[ROS 2 Jazzy Tutorials on Workspaces](https://docs.ros.org/en/jazzy/Tutorials/Workspace/Creating-A-Workspace.html)**.

## 3.2 Client Libraries
Client libraries provide APIs that allow you to write ROS 2 nodes and implement concepts such as topics, services, and actions without needing to interact directly with the complex underlying communication middleware (such as DDS).
### The Core Architecture: rcl
In ROS 2, all client libraries are built on top of a common, foundational C API called the **ROS Client Library (rcl)**. This structure means the core ROS 2 logic is implemented once in pure C, and other programming languages simply wrap around this rcl interface to access its features. This avoids the need to build client libraries from scratch for every language and ensures consistent behavior across your entire robotic system.
### The Primary Libraries: rclpy and rclcpp
While the open-source community maintains libraries for languages like Rust (rclrs), Java (rcljava), C# (rcldotnet), and Node.js (rclnodejs), the two officially supported and most widely used client libraries in the **ROS 2 Jazzy** ecosystem are:
 * 🐍 **rclpy**: The client library for Python. It is highly favored for rapid prototyping, scripting, and machine learning integration.
 * ⚙️ **rclcpp**: The client library for C++. It is the standard for high-performance, real-time, and resource-intensive robotics applications.
> **💡 Note:** ROS 2 is completely language-agnostic at the network level. A node written in Python (rclpy) can seamlessly communicate and share messages with a node written in C++ (rclcpp).
> 
![Client Libraries in ROS 2 Jazzy](https://copilot.microsoft.com/th/id/BCO.ca94dc07-4753-47cd-9003-d3b2c1954b0b.png)

Both `rclpy` (Python) and `rclcpp` (C++) provide APIs to build ROS 2 nodes, but they differ in syntax, performance, and usage.  
Here’s a side‑by‑side comparison of their main components:
| Component        | rclpy (Python)                                | rclcpp (C++)                                | Description |
|------------------|-----------------------------------------------|---------------------------------------------|-------------|
| **Node**         | `class MyNode(Node)`                          | `class MyNode : public rclcpp::Node`        | Fundamental unit of computation in ROS 2. Provides access to publishers, subscribers, services, parameters, and logging. |
| **Publisher**    | `self.create_publisher(MsgType, "topic", qos)`| `this->create_publisher<MsgType>("topic", qos)` | Sends messages to a topic so other nodes can subscribe and receive data. |
| **Subscriber**   | `self.create_subscription(MsgType, "topic", qos, callback)` | `this->create_subscription<MsgType>("topic", qos, callback)` | Listens to a topic and triggers a callback when new messages arrive. |
| **Service Client** | `self.create_client(SrvType, "service")`    | `this->create_client<SrvType>("service")`   | Sends requests to a service server and waits for responses. |
| **Service Server** | `self.create_service(SrvType, "service", callback)` | `this->create_service<SrvType>("service", callback)` | Provides a service that handles incoming requests and sends back responses. |
| **Timer**        | `self.create_timer(seconds, callback)`        | `this->create_wall_timer(interval, callback)` | Executes a callback periodically based on a defined time interval. |
| **Parameters**   | `self.get_parameter("param_name")`            | `this->get_parameter("param_name")`         | Stores and retrieves runtime configuration values for nodes. |
| **Logging**      | `self.get_logger().info("message")`           | `RCLCPP_INFO(this->get_logger(), "message")` | Outputs messages for debugging, monitoring, and system logs. |
| **Initialization** | `rclpy.init(args=args)`                     | `rclcpp::init(argc, argv)`                  | Initializes the ROS 2 client library before creating nodes. |
| **Spin Loop**    | `rclpy.spin(node)`                            | `rclcpp::spin(node)`                        | Keeps the node alive, processes events, and executes callbacks until shutdown. |
| **Shutdown**     | `rclpy.shutdown()`                            | `rclcpp::shutdown()`                        | Cleans up resources and gracefully stops the ROS 2 system. |

### Relevant Files and Configuration
To use these client libraries in practice, you must declare them in your package's configuration files so the ROS 2 build system (colcon) knows to include them during compilation:

| **Language**   | **File**          | **Required Configuration**                                                                 |
|----------------|-------------------|--------------------------------------------------------------------------------------------|
| **Python & C++** | package.xml    | You must add `<depend>rclpy</depend>` or `<depend>rclcpp</depend>` to define the package dependencies. |
| **C++ Only**     | CMakeLists.txt | You must include `find_package(rclcpp REQUIRED)` to locate the library during the build process, and link it using `ament_target_dependencies(your_node rclcpp)`. |

## 3.3 Nodes
### Concept Overview
A node is a fundamental component of a robotic system that performs a specific task, such as sensor data processing, actuation, or communication. Unlike ROS 1, which required a central "master" node to coordinate everything, ROS 2 nodes communicate peer-to-peer over the DDS middleware. *For an interactive walkthrough on nodes, refer to the ROS 2 Jazzy Understanding Nodes Tutorial.* ROS 2 provides three main types of nodes, each designed for different use cases and system requirements.

#### 1. Standard Nodes
- **Definition:** Run as independent processes with their own memory space.  
- **Characteristics:**
  - Simple to create and manage.
  - Each node is isolated — if one crashes, others remain unaffected.
  - Communicate via topics, services, and actions using DDS middleware.
- **Use Cases:**
  - Sensor drivers (camera, LiDAR).
  - Control nodes (navigation, path planning).
  - Monitoring and logging nodes.
- **Example:**  
  A LiDAR node publishing point cloud data to `/scan`.

#### 2. Composable Nodes
- **Definition:** Allow multiple nodes to be loaded into a single process (called a container).  
- **Characteristics:**
  - Enable **zero‑copy communication** by sharing memory between nodes in the same process.
  - Reduce overhead compared to running each node separately.
  - Improve efficiency and lower latency.
- **Use Cases:**
  - Image processing pipelines (camera → filter → detector).
  - Embedded systems with limited CPU/RAM.
  - Applications requiring fast intra‑process communication.
- **Example:**  
  A container running both a camera driver and an image recognition node, sharing image data without copying.

#### 3. Lifecycle Nodes
- **Definition:** Managed nodes that follow a strict **state machine**.  
- **States:**
  - **Unconfigured** → Node created but not initialized.
  - **Inactive** → Node initialized but not running.
  - **Active** → Node fully running and processing callbacks.
  - **Finalized** → Node shut down and cleaned up.
- **Characteristics:**
  - Provide precise control over startup, execution, and shutdown phases.
  - Useful for deterministic and safety‑critical systems.
  - Allow external managers (like launch systems) to control node lifecycle.
- **Use Cases:**
  - Industrial robots requiring safe initialization.
  - Autonomous vehicles with strict startup/shutdown procedures.
  - Hardware drivers that must be verified before activation.
- **Example:**  
  A robot arm controller node that only transitions to **Active** after hardware checks pass.

#### ⚙️ Comparison Table

| Node Type        | Runs As | Key Feature | Best Use Case |
|------------------|---------|-------------|---------------|
| **Standard**     | Independent process | Simple, isolated | General robotics nodes (sensors, control, monitoring) |
| **Composable**   | Multiple nodes in one process | Zero‑copy communication | High‑efficiency pipelines, embedded systems |
| **Lifecycle**    | Managed process with states | Controlled startup/shutdown | Safety‑critical or deterministic systems |

#### 🔑 Key Takeaway
- **Standard Nodes** → Default, simple, isolated.  
- **Composable Nodes** → Efficient, memory‑sharing, great for pipelines.  
- **Lifecycle Nodes** → Managed, state‑driven, ideal for safety‑critical robotics.  

Together, these node types give ROS 2 developers flexibility: from quick prototyping with standard nodes, to high‑performance pipelines with composable nodes, to robust, state‑managed systems with lifecycle nodes.

### CLI Usage

The ROS 2 Command Line Interface (CLI) provides powerful tools to start and introspect your nodes:

- `ros2 run <package_name> <executable_name>`  
  Starts a specific node executable from a package.

- `ros2 node list`  
  Displays a list of all currently active nodes in your ROS 2 network.

- `ros2 node info <node_name>`  
  Shows detailed information about a running node, including its active topics, services, and actions.

- `ros2 run rqt_graph rqt_graph`  
  Launches the **rqt_graph** visualization tool, which shows the ROS 2 computation graph. This is particularly useful for debugging and teaching, as it makes node interactions visible.

![rqt_graph Visualization](https://copilot.microsoft.com/th/id/BCO.5c7b7f6b-fb49-469c-bfa2-7bd1af5e08d4.png)

> How to Read the Diagram
- **Nodes (boxes):** Represent active ROS 2 nodes (e.g., `/my_node_py`, `/listener_node`).
- **Topics (circles):** Represent communication channels (e.g., `/chatter`).
- **Arrows (connections):**
  - **Node → Topic:** The node **publishes** data to that topic.
  - **Topic → Node:** The node **subscribes** to that topic.
---
### Practice Example: Creating `my_node_py` in Python

This practice shows how to create a minimal ROS 2 node in Python, from creating a package to running the node in **VS Code on WSL2**.

#### Step 1 — Create the Package
From your workspace `src` folder:
```
ros2 pkg create --build-type ament_python my_node_py --dependencies rclpy
```
This generates the package structure:
```
my_node_py/
 ├── package.xml         # Package metadata and dependencies
 ├── setup.py            # Build configuration file (edit to add entry points)
 ├── setup.cfg           # Extra build settings (already generated)
 ├── resource/           # Resource index for ROS 2
 └── my_node_py/         # Source folder for your Python node files
      └── minimal_node.py   # Your Python node will appear after step 2
```
#### Step 2 — Write the Node (Python)
Create the file: `my_node_py/my_node_py/minimal_node.py`
```
import rclpy
from rclpy.node import Node

class MyNode(Node):
    def __init__(self):
        super().__init__('my_node_py')
        self.get_logger().info("Hello from my_node_py!")

def main(args=None):
    rclpy.init(args=args)
    node = MyNode()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```
##### Line‑by‑Line Explanation (Python)
```
import rclpy
from rclpy.node import Node
```
> This imports the ROS 2 Python client library (`rclpy`). It provides all the core classes and functions you need to create nodes, log messages, handle publishers/subscribers, timers, etc. Without these imports, you cannot use `Node`, `get_logger()`, or other ROS 2 Python APIs.

```
class MyNode(Node):
    def __init__(self):
        super().__init__('my_node_py')
        self.get_logger().info("Hello from my_node_py!")
```
> Defines a custom class `MyNode` that inherits from `Node`. By inheriting from ROS 2, your class becomes a ROS 2 node and gains access to node features (logging, parameters, publishers, etc.).

  * Constructor `__init__` → Calls the base class constructor with the node name `"my_node_py"`.

  * This sets the node’s identity in the ROS graph.

  * Inside the constructor, `self.get_logger().info("Hello from my_node_py!")` logs a startup message.

```
def main(args=None):
    rclpy.init(args=args)
    node = MyNode()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()
```
> The entry point of the program.
  * `rclpy.init(args=args)` → Initializes ROS 2.
  * `node = MyNode()` → Creates an instance of your node.
  * `rclpy.spin(node)` → Keeps the node alive, processing callbacks until shutdown.
  * `node.destroy_node()` → Cleans up the node instance.
  * `rclpy.shutdown()` → Cleans up ROS 2 resources before exiting.

```
if __name__ == '__main__':
    main()
```
> Ensures that `main()` runs only when the script is executed directly (not imported as a module).

#### Step 3 — Update `setup.py`
Open the file `my_node_py/setup.py` and add an entry point so ROS 2 can run the node:
```
entry_points={
    'console_scripts': [
        'minimal_node = my_node_py.minimal_node:main',
    ],
},
```
#### Step 4 — Build the Package
From the **workspace root** (e.g., `~/ros2_ws`), run the build command:
```
colcon build --packages-select my_node_py
```
After building, you need to source the overlay so your environment knows about the new package:
```
source install/setup.bash
```
#### Step 5 — Run the Node
After building and sourcing your workspace, you can run the node:
```
ros2 run my_node_py minimal_node
```
If everything is set up correctly, you should see output similar to: 
> `[INFO] [my_node_py]: Hello from my_node_py!`
---
### Practice Example: Creating `my_node_cpp` in C++
This practice shows how to create a minimal ROS 2 node in C++, from creating a package to running the node in **VS Code on WSL2**.

#### Step 1 — Create the Package
From your workspace `src` folder:
```
ros2 pkg create --build-type ament_cmake my_node_cpp --dependencies rclcpp
```
This generates the package structure:
```
my_node_cpp/
 ├── CMakeLists.txt      # Build configuration file (edit to add executables)
 ├── package.xml         # Package metadata and dependencies
 └── src/                # Source folder for your C++ node files
```
#### Step 2 — Write the Node (C++)
Create the file: `my_node_cpp/src/minimal_node.cpp`
```
#include "rclcpp/rclcpp.hpp"

class MyNode : public rclcpp::Node
{
public:
    MyNode() : Node("my_node_cpp")
    {
        RCLCPP_INFO(this->get_logger(), "Hello from my_node_cpp!");
    }
};

int main(int argc, char * argv[])
{
    rclcpp::init(argc, argv);
    auto node = std::make_shared<MyNode>();
    rclcpp::spin(node);
    rclcpp::shutdown();
    return 0;
}
```

##### Line‑by‑Line Explanation
* **`#include "rclcpp/rclcpp.hpp"`**\
  This is the **header file for ROS 2 C++ client library (rclcpp)**.\
  It provides all the core classes and functions you need to create nodes, log messages, handle publishers/subscribers, timers, etc.\
  Without this include, you cannot use `rclcpp::Node`, `RCLCPP_INFO`, or other ROS 2 C++ APIs.

* **`class MyNode : public rclcpp::Node`**\
  Defines a custom class `MyNode` that inherits from `rclcpp::Node`.\
  By inheriting, your class becomes a ROS 2 node and gains access to node features (logging, parameters, publishers, etc.).

* **Constructor `MyNode() : Node("my_node_cpp")`**\
  Calls the base class constructor with the node name `"my_node_cpp"`.\
  This sets the node’s identity in the ROS graph.\
  Inside the constructor, `RCLCPP_INFO(this->get_logger(), "Hello from my_node_cpp!");` logs a startup message.

* **`int main(int argc, char * argv[])`**\
  The entry point of the program.

  * `rclcpp::init(argc, argv);` → Initializes ROS 2.
  * `auto node = std::make_shared<MyNode>();` → Creates an instance of your node.
  * `rclcpp::spin(node);` → Keeps the node alive, processing callbacks until shutdown.
  * `rclcpp::shutdown();` → Cleans up ROS 2 resources before exiting.

##### Why `#include "rclcpp/rclcpp.hpp"` is Important

* It **unlocks all ROS 2 C++ functionality**.
* Provides the `rclcpp::Node` class, logging macros (`RCLCPP_INFO`, `RCLCPP_WARN`, etc.), and lifecycle functions (`init`, `spin`, `shutdown`).
* Without it, the compiler would not recognize any ROS 2 symbols, and your node could not be built.

#### Step 3 — Update `CMakeLists.txt`

Open `my_node_cpp/CMakeLists.txt` and add:

```cmake
add_executable(minimal_node src/minimal_node.cpp)        # Build executable from source
ament_target_dependencies(minimal_node rclcpp)          # Link against ROS 2 C++ library
install(TARGETS minimal_node DESTINATION lib/${PROJECT_NAME})  # Install for ros2 run
```

#### Step 4 — Build the Package
From the **workspace root** (e.g., `~/ros2_ws`), run:
```
colcon build --packages-select my_node_cpp
```
After the build completes, source the overlay so your shell knows about the new package:
```
source install/setup.bash
```
#### Step 5 — Run the Node
After building and sourcing your workspace, you can run the node:
```
ros2 run my_node_cpp minimal_node
```
If everything is set up correctly, you should see output similar to:
> `[INFO] [my_node_cpp]: Hello from my_node_cpp!`
---

<html>
<body>
<!--StartFragment--><html><head></head><body><h2 data-path-to-node="3" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">3.4 Interfaces (Messages) ✉️</h2><h3 data-path-to-node="4" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Concept Overview: The Language of ROS 2</h3><p data-path-to-node="5" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Nodes need a way to understand each other. If a camera node publishes an image, the object-detection node needs to know exactly how that image data is formatted. In ROS 2, this strict data structure is called an <b data-path-to-node="5" data-index-in-node="212" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Interface</b> (specifically, a Message or <code data-path-to-node="5" data-index-in-node="250" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">.msg</code>).</p><p data-path-to-node="6" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Both the publisher and the subscriber must agree on the exact same Message Type to communicate. To ensure different robots and software packages can talk to each other without needing custom code every time, ROS 2 provides several standardized message packages:</p>
Message Package | Common Data Types | Typical Use Case
-- | -- | --
std_msgs | String, Int32, Float32, Bool | Basic, simple data types (mostly used for testing or very simple sensors).
geometry_msgs | Twist, Pose, Point, Vector3 | Mathematical representations of physical points, velocities, and orientations in 3D space.
sensor_msgs | LaserScan, Imu, Image, BatteryState | Standardized formats for common robotic hardware and sensors.
nav_msgs | Odometry, Path, OccupancyGrid | Data specifically used for robot mapping, localization, and navigation.

<h3 data-path-to-node="33" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Applied Examples 🏗️</h3><h4 data-path-to-node="34" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">1. Motor Control (<code data-path-to-node="34" data-index-in-node="18" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">/cmd_vel</code>) - Python Publisher</h4><p data-path-to-node="35" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">The <code data-path-to-node="35" data-index-in-node="4" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Twist</code> message dictates movement. For a differential drive robot, we primarily use <code data-path-to-node="35" data-index-in-node="86" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">linear.x</code> (forward/backward) and <code data-path-to-node="35" data-index-in-node="118" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">angular.z</code> (turning left/right).</p><response-element class="" ng-version="0.0.0-PLACEHOLDER" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><!----><!----><!----><!----><!----><code-block _nghost-ng-c1827915975="" class="ng-tns-c1827915975-216 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><!----><div _ngcontent-ng-c1827915975="" class="code-block ng-tns-c1827915975-216 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" jslog="223238;track:impression,attention;BardVeMetadataKey:[[&quot;r_dfcb5ba5388d7b62&quot;,&quot;c_b8d92177fc5b46d8&quot;,null,&quot;rc_a1529d688d68901e&quot;,null,null,&quot;en&quot;,null,1,null,null,1,0]]" style="display: block; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c1827915975="" class="code-block-decoration header-formatted gds-title-s ng-tns-c1827915975-216 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span _ngcontent-ng-c1827915975="" class="ng-tns-c1827915975-216" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Python</span><div _ngcontent-ng-c1827915975="" class="buttons ng-tns-c1827915975-216 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><button _ngcontent-ng-c1827915975="" aria-label="Copy code" mat-icon-button="" mattooltip="Copy code" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-mdc-tooltip-trigger copy-button ng-tns-c1827915975-216 mat-unthemed ng-star-inserted" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" jslog="179062;track:generic_click,impression;BardVeMetadataKey:[[&quot;r_dfcb5ba5388d7b62&quot;,&quot;c_b8d92177fc5b46d8&quot;,null,&quot;rc_a1529d688d68901e&quot;,null,null,&quot;en&quot;,null,1,null,null,1,0]];mutable:true" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><mat-icon _ngcontent-ng-c1827915975="" role="img" fonticon="content_copy" class="mat-icon notranslate gds-icon-s google-symbols mat-ligature-font mat-icon-no-color" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="content_copy" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></mat-icon><!----><span class="mat-focus-indicator" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><span class="mat-mdc-button-touch-target" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span></button><!----><!----></div><!----><!----></div><!----><div _ngcontent-ng-c1827915975="" class="formatted-code-block-internal-container ng-tns-c1827915975-216" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c1827915975="" class="animated-opacity ng-tns-c1827915975-216" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><pre _ngcontent-ng-c1827915975="" class="ng-tns-c1827915975-216" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code _ngcontent-ng-c1827915975="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c1827915975-216" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">import</span> rclpy
<span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">from</span> rclpy.node <span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">import</span> Node
<span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">from</span> geometry_msgs.msg <span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">import</span> Twist

<span class="hljs-class" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">class</span> <span class="hljs-title" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">RobotDriver</span>(<span class="hljs-params" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Node</span>):</span>
    <span class="hljs-function" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">def</span> <span class="hljs-title" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">__init__</span>(<span class="hljs-params" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">self</span>):</span>
        <span class="hljs-built_in" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">super</span>().__init__(<span class="hljs-string" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">'robot_driver'</span>)
        self.publisher_ = self.create_publisher(Twist, <span class="hljs-string" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">'cmd_vel'</span>, <span class="hljs-number" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">10</span>)
        self.timer = self.create_timer(<span class="hljs-number" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">0.5</span>, self.move_robot)

    <span class="hljs-function" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">def</span> <span class="hljs-title" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">move_robot</span>(<span class="hljs-params" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">self</span>):</span>
        msg = Twist()
        msg.linear.x = <span class="hljs-number" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">0.5</span>  <span class="hljs-comment" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"># Move forward at 0.5 m/s</span>
        msg.angular.z = <span class="hljs-number" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">0.2</span> <span class="hljs-comment" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"># Turn left at 0.2 rad/s</span>
        self.publisher_.publish(msg)

<span class="hljs-function" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">def</span> <span class="hljs-title" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">main</span>(<span class="hljs-params" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">args=<span class="hljs-literal" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">None</span></span>):</span>
    rclpy.init(args=args)
    rclpy.spin(RobotDriver())
    rclpy.shutdown()

<span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">if</span> __name__ == <span class="hljs-string" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">'__main__'</span>:
    main()
</code></pre><!----></div></div></div><!----><!----><!----></code-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element><h4 data-path-to-node="37" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">2. Battery Monitoring (<code data-path-to-node="37" data-index-in-node="23" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">/battery_state</code>) - Python Publisher</h4><p data-path-to-node="38" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">The <code data-path-to-node="38" data-index-in-node="4" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">BatteryState</code> message broadcasts comprehensive power diagnostics.</p><response-element class="" ng-version="0.0.0-PLACEHOLDER" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><!----><!----><!----><!----><!----><code-block _nghost-ng-c1827915975="" class="ng-tns-c1827915975-217 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><!----><div _ngcontent-ng-c1827915975="" class="code-block ng-tns-c1827915975-217 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" jslog="223238;track:impression,attention;BardVeMetadataKey:[[&quot;r_dfcb5ba5388d7b62&quot;,&quot;c_b8d92177fc5b46d8&quot;,null,&quot;rc_a1529d688d68901e&quot;,null,null,&quot;en&quot;,null,1,null,null,1,0]]" style="display: block; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c1827915975="" class="code-block-decoration header-formatted gds-title-s ng-tns-c1827915975-217 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span _ngcontent-ng-c1827915975="" class="ng-tns-c1827915975-217" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Python</span><div _ngcontent-ng-c1827915975="" class="buttons ng-tns-c1827915975-217 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><button _ngcontent-ng-c1827915975="" aria-label="Copy code" mat-icon-button="" mattooltip="Copy code" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-mdc-tooltip-trigger copy-button ng-tns-c1827915975-217 mat-unthemed ng-star-inserted" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" jslog="179062;track:generic_click,impression;BardVeMetadataKey:[[&quot;r_dfcb5ba5388d7b62&quot;,&quot;c_b8d92177fc5b46d8&quot;,null,&quot;rc_a1529d688d68901e&quot;,null,null,&quot;en&quot;,null,1,null,null,1,0]];mutable:true" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><mat-icon _ngcontent-ng-c1827915975="" role="img" fonticon="content_copy" class="mat-icon notranslate gds-icon-s google-symbols mat-ligature-font mat-icon-no-color" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="content_copy" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></mat-icon><!----><span class="mat-focus-indicator" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><span class="mat-mdc-button-touch-target" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span></button><!----><!----></div><!----><!----></div><!----><div _ngcontent-ng-c1827915975="" class="formatted-code-block-internal-container ng-tns-c1827915975-217" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c1827915975="" class="animated-opacity ng-tns-c1827915975-217" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><pre _ngcontent-ng-c1827915975="" class="ng-tns-c1827915975-217" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code _ngcontent-ng-c1827915975="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c1827915975-217" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">import</span> rclpy
<span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">from</span> rclpy.node <span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">import</span> Node
<span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">from</span> sensor_msgs.msg <span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">import</span> BatteryState

<span class="hljs-class" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">class</span> <span class="hljs-title" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">BatteryMonitor</span>(<span class="hljs-params" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Node</span>):</span>
    <span class="hljs-function" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">def</span> <span class="hljs-title" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">__init__</span>(<span class="hljs-params" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">self</span>):</span>
        <span class="hljs-built_in" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">super</span>().__init__(<span class="hljs-string" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">'battery_monitor'</span>)
        self.publisher_ = self.create_publisher(BatteryState, <span class="hljs-string" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">'battery_state'</span>, <span class="hljs-number" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">10</span>)
        self.timer = self.create_timer(<span class="hljs-number" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">1.0</span>, self.publish_battery)

    <span class="hljs-function" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">def</span> <span class="hljs-title" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">publish_battery</span>(<span class="hljs-params" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">self</span>):</span>
        msg = BatteryState()
        msg.voltage = <span class="hljs-number" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">12.4</span>
        msg.current = -<span class="hljs-number" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">1.2</span>       <span class="hljs-comment" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"># Negative implies discharging</span>
        msg.percentage = <span class="hljs-number" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">0.85</span>    <span class="hljs-comment" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"># 85% charged</span>
        msg.power_supply_status = BatteryState.POWER_SUPPLY_STATUS_DISCHARGING
        self.publisher_.publish(msg)

<span class="hljs-function" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">def</span> <span class="hljs-title" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">main</span>(<span class="hljs-params" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">args=<span class="hljs-literal" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">None</span></span>):</span>
    rclpy.init(args=args)
    rclpy.spin(BatteryMonitor())
    rclpy.shutdown()

<span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">if</span> __name__ == <span class="hljs-string" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">'__main__'</span>:
    main()
</code></pre><!----></div></div></div><!----><!----><!----></code-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element><h4 data-path-to-node="40" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">3. Odometry (<code data-path-to-node="40" data-index-in-node="13" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">/odom</code>) - C++ Publisher</h4><p data-path-to-node="41" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">The <code data-path-to-node="41" data-index-in-node="4" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Odometry</code> message requires publishing both the robot's estimated pose (position/orientation) and its twist (velocity).</p><response-element class="" ng-version="0.0.0-PLACEHOLDER" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><!----><!----><!----><!----><!----><code-block _nghost-ng-c1827915975="" class="ng-tns-c1827915975-218 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><!----><div _ngcontent-ng-c1827915975="" class="code-block ng-tns-c1827915975-218 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" jslog="223238;track:impression,attention;BardVeMetadataKey:[[&quot;r_dfcb5ba5388d7b62&quot;,&quot;c_b8d92177fc5b46d8&quot;,null,&quot;rc_a1529d688d68901e&quot;,null,null,&quot;en&quot;,null,1,null,null,1,0]]" style="display: block; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c1827915975="" class="code-block-decoration header-formatted gds-title-s ng-tns-c1827915975-218 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span _ngcontent-ng-c1827915975="" class="ng-tns-c1827915975-218" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">C++</span><div _ngcontent-ng-c1827915975="" class="buttons ng-tns-c1827915975-218 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><button _ngcontent-ng-c1827915975="" aria-label="Copy code" mat-icon-button="" mattooltip="Copy code" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-mdc-tooltip-trigger copy-button ng-tns-c1827915975-218 mat-unthemed ng-star-inserted" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" jslog="179062;track:generic_click,impression;BardVeMetadataKey:[[&quot;r_dfcb5ba5388d7b62&quot;,&quot;c_b8d92177fc5b46d8&quot;,null,&quot;rc_a1529d688d68901e&quot;,null,null,&quot;en&quot;,null,1,null,null,1,0]];mutable:true" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><mat-icon _ngcontent-ng-c1827915975="" role="img" fonticon="content_copy" class="mat-icon notranslate gds-icon-s google-symbols mat-ligature-font mat-icon-no-color" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="content_copy" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></mat-icon><!----><span class="mat-focus-indicator" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><span class="mat-mdc-button-touch-target" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span></button><!----><!----></div><!----><!----></div><!----><div _ngcontent-ng-c1827915975="" class="formatted-code-block-internal-container ng-tns-c1827915975-218" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c1827915975="" class="animated-opacity ng-tns-c1827915975-218" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><pre _ngcontent-ng-c1827915975="" class="ng-tns-c1827915975-218" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code _ngcontent-ng-c1827915975="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c1827915975-218" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="hljs-meta" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">#<span class="hljs-meta-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">include</span> <span class="hljs-meta-string" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">"rclcpp/rclcpp.hpp"</span></span>
<span class="hljs-meta" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">#<span class="hljs-meta-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">include</span> <span class="hljs-meta-string" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">"nav_msgs/msg/odometry.hpp"</span></span>

<span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">using</span> <span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">namespace</span> <span class="hljs-built_in" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">std</span>::chrono_literals;

<span class="hljs-class" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">class</span> <span class="hljs-title" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">OdomPublisher</span> :</span> <span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">public</span> rclcpp::Node {
<span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">public</span>:
    OdomPublisher() : Node(<span class="hljs-string" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">"odom_publisher"</span>) {
        publisher_ = <span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">this</span>-&gt;create_publisher&lt;nav_msgs::msg::Odometry&gt;(<span class="hljs-string" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">"odom"</span>, <span class="hljs-number" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">10</span>);
        timer_ = <span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">this</span>-&gt;create_wall_timer(
            <span class="hljs-number" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">100</span>ms, <span class="hljs-built_in" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">std</span>::bind(&amp;OdomPublisher::publish_odom, <span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">this</span>));
    }

<span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">private</span>:
    <span class="hljs-function" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">void</span> <span class="hljs-title" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">publish_odom</span><span class="hljs-params" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">()</span> </span>{
        <span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">auto</span> msg = nav_msgs::msg::Odometry();
        msg.header.stamp = <span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">this</span>-&gt;get_clock()-&gt;now();
        msg.header.frame_id = <span class="hljs-string" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">"odom"</span>;
        msg.child_frame_id = <span class="hljs-string" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">"base_link"</span>;
        
        <span class="hljs-comment" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">// Example: Setting X position and X linear velocity</span>
        msg.pose.pose.position.x = <span class="hljs-number" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">1.5</span>;
        msg.twist.twist.linear.x = <span class="hljs-number" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">0.2</span>;
        
        publisher_-&gt;publish(msg);
    }
    rclcpp::TimerBase::SharedPtr timer_;
    rclcpp::Publisher&lt;nav_msgs::msg::Odometry&gt;::SharedPtr publisher_;
};

<span class="hljs-function" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">int</span> <span class="hljs-title" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">main</span><span class="hljs-params" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">(<span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">int</span> argc, <span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">char</span> * argv[])</span> </span>{
    rclcpp::init(argc, argv);
    rclcpp::spin(<span class="hljs-built_in" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">std</span>::make_shared&lt;OdomPublisher&gt;());
    rclcpp::shutdown();
    <span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">return</span> <span class="hljs-number" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">0</span>;
}
</code></pre><!----></div></div></div><!----><!----><!----></code-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element><h4 data-path-to-node="43" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">4. IMU Data (<code data-path-to-node="43" data-index-in-node="13" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">/imu/data</code>) - C++ Subscriber</h4><p data-path-to-node="44" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">The <code data-path-to-node="44" data-index-in-node="4" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Imu</code> message contains quaternion data for spatial orientation, as well as vectors for acceleration and angular velocity.</p><response-element class="" ng-version="0.0.0-PLACEHOLDER" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><!----><!----><!----><!----><!----><code-block _nghost-ng-c1827915975="" class="ng-tns-c1827915975-219 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><!----><div _ngcontent-ng-c1827915975="" class="code-block ng-tns-c1827915975-219 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" jslog="223238;track:impression,attention;BardVeMetadataKey:[[&quot;r_dfcb5ba5388d7b62&quot;,&quot;c_b8d92177fc5b46d8&quot;,null,&quot;rc_a1529d688d68901e&quot;,null,null,&quot;en&quot;,null,1,null,null,1,0]]" style="display: block; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c1827915975="" class="code-block-decoration header-formatted gds-title-s ng-tns-c1827915975-219 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span _ngcontent-ng-c1827915975="" class="ng-tns-c1827915975-219" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">C++</span><div _ngcontent-ng-c1827915975="" class="buttons ng-tns-c1827915975-219 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><button _ngcontent-ng-c1827915975="" aria-label="Copy code" mat-icon-button="" mattooltip="Copy code" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-mdc-tooltip-trigger copy-button ng-tns-c1827915975-219 mat-unthemed ng-star-inserted" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" jslog="179062;track:generic_click,impression;BardVeMetadataKey:[[&quot;r_dfcb5ba5388d7b62&quot;,&quot;c_b8d92177fc5b46d8&quot;,null,&quot;rc_a1529d688d68901e&quot;,null,null,&quot;en&quot;,null,1,null,null,1,0]];mutable:true" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><mat-icon _ngcontent-ng-c1827915975="" role="img" fonticon="content_copy" class="mat-icon notranslate gds-icon-s google-symbols mat-ligature-font mat-icon-no-color" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="content_copy" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></mat-icon><!----><span class="mat-focus-indicator" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><span class="mat-mdc-button-touch-target" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span></button><!----><!----></div><!----><!----></div><!----><div _ngcontent-ng-c1827915975="" class="formatted-code-block-internal-container ng-tns-c1827915975-219" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c1827915975="" class="animated-opacity ng-tns-c1827915975-219" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><pre _ngcontent-ng-c1827915975="" class="ng-tns-c1827915975-219" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code _ngcontent-ng-c1827915975="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c1827915975-219" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="hljs-meta" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">#<span class="hljs-meta-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">include</span> <span class="hljs-meta-string" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">"rclcpp/rclcpp.hpp"</span></span>
<span class="hljs-meta" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">#<span class="hljs-meta-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">include</span> <span class="hljs-meta-string" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">"sensor_msgs/msg/imu.hpp"</span></span>

<span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">using</span> <span class="hljs-built_in" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">std</span>::placeholders::_1;

<span class="hljs-class" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">class</span> <span class="hljs-title" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">ImuListener</span> :</span> <span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">public</span> rclcpp::Node {
<span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">public</span>:
    ImuListener() : Node(<span class="hljs-string" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">"imu_listener"</span>) {
        subscription_ = <span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">this</span>-&gt;create_subscription&lt;sensor_msgs::msg::Imu&gt;(
            <span class="hljs-string" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">"imu/data"</span>, <span class="hljs-number" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">10</span>, <span class="hljs-built_in" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">std</span>::bind(&amp;ImuListener::imu_callback, <span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">this</span>, _1));
    }

<span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">private</span>:
    <span class="hljs-function" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">void</span> <span class="hljs-title" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">imu_callback</span><span class="hljs-params" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">(<span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">const</span> sensor_msgs::msg::Imu &amp; msg)</span> <span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">const</span> </span>{
        RCLCPP_INFO(<span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">this</span>-&gt;get_logger(), <span class="hljs-string" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">"Linear Accel X: %.2f"</span>, msg.linear_acceleration.x);
        RCLCPP_INFO(<span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">this</span>-&gt;get_logger(), <span class="hljs-string" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">"Angular Vel Z: %.2f"</span>, msg.angular_velocity.z);
    }
    rclcpp::Subscription&lt;sensor_msgs::msg::Imu&gt;::SharedPtr subscription_;
};

<span class="hljs-function" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">int</span> <span class="hljs-title" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">main</span><span class="hljs-params" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">(<span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">int</span> argc, <span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">char</span> * argv[])</span> </span>{
    rclcpp::init(argc, argv);
    rclcpp::spin(<span class="hljs-built_in" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">std</span>::make_shared&lt;ImuListener&gt;());
    rclcpp::shutdown();
    <span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">return</span> <span class="hljs-number" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">0</span>;
}
</code></pre><!----></div></div></div><!----><!----><!----></code-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element><h4 data-path-to-node="46" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">5. Lidar Scan (<code data-path-to-node="46" data-index-in-node="15" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">/scan</code>) - Python Subscriber</h4><p data-path-to-node="47" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">The <code data-path-to-node="47" data-index-in-node="4" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">LaserScan</code> message provides an array of distance measurements sweeping across the environment.</p><response-element class="" ng-version="0.0.0-PLACEHOLDER" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><!----><!----><!----><!----><!----><code-block _nghost-ng-c1827915975="" class="ng-tns-c1827915975-220 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><!----><div _ngcontent-ng-c1827915975="" class="code-block ng-tns-c1827915975-220 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" jslog="223238;track:impression,attention;BardVeMetadataKey:[[&quot;r_dfcb5ba5388d7b62&quot;,&quot;c_b8d92177fc5b46d8&quot;,null,&quot;rc_a1529d688d68901e&quot;,null,null,&quot;en&quot;,null,1,null,null,1,0]]" style="display: block; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c1827915975="" class="code-block-decoration header-formatted gds-title-s ng-tns-c1827915975-220 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span _ngcontent-ng-c1827915975="" class="ng-tns-c1827915975-220" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Python</span><div _ngcontent-ng-c1827915975="" class="buttons ng-tns-c1827915975-220 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><button _ngcontent-ng-c1827915975="" aria-label="Copy code" mat-icon-button="" mattooltip="Copy code" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-mdc-tooltip-trigger copy-button ng-tns-c1827915975-220 mat-unthemed ng-star-inserted" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" jslog="179062;track:generic_click,impression;BardVeMetadataKey:[[&quot;r_dfcb5ba5388d7b62&quot;,&quot;c_b8d92177fc5b46d8&quot;,null,&quot;rc_a1529d688d68901e&quot;,null,null,&quot;en&quot;,null,1,null,null,1,0]];mutable:true" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><mat-icon _ngcontent-ng-c1827915975="" role="img" fonticon="content_copy" class="mat-icon notranslate gds-icon-s google-symbols mat-ligature-font mat-icon-no-color" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="content_copy" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></mat-icon><!----><span class="mat-focus-indicator" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><span class="mat-mdc-button-touch-target" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span></button><!----><!----></div><!----><!----></div><!----><div _ngcontent-ng-c1827915975="" class="formatted-code-block-internal-container ng-tns-c1827915975-220" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c1827915975="" class="animated-opacity ng-tns-c1827915975-220" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><pre _ngcontent-ng-c1827915975="" class="ng-tns-c1827915975-220" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code _ngcontent-ng-c1827915975="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c1827915975-220" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">import</span> rclpy
<span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">from</span> rclpy.node <span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">import</span> Node
<span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">from</span> sensor_msgs.msg <span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">import</span> LaserScan

<span class="hljs-class" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">class</span> <span class="hljs-title" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">LidarListener</span>(<span class="hljs-params" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Node</span>):</span>
    <span class="hljs-function" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">def</span> <span class="hljs-title" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">__init__</span>(<span class="hljs-params" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">self</span>):</span>
        <span class="hljs-built_in" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">super</span>().__init__(<span class="hljs-string" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">'lidar_listener'</span>)
        self.subscription = self.create_subscription(
            LaserScan, <span class="hljs-string" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">'scan'</span>, self.scan_callback, <span class="hljs-number" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">10</span>)

    <span class="hljs-function" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">def</span> <span class="hljs-title" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">scan_callback</span>(<span class="hljs-params" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">self, msg</span>):</span>
        <span class="hljs-comment" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"># The 'ranges' array holds distance data for every angle measured</span>
        <span class="hljs-comment" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"># Getting the middle index gives us the distance directly ahead</span>
        middle_index = <span class="hljs-built_in" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">len</span>(msg.ranges) // <span class="hljs-number" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">2</span>
        front_distance = msg.ranges[middle_index]
        self.get_logger().info(<span class="hljs-string" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">f'Distance directly ahead: <span class="hljs-subst" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">{front_distance:<span class="hljs-number" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">.2</span>f}</span> meters'</span>)

<span class="hljs-function" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">def</span> <span class="hljs-title" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">main</span>(<span class="hljs-params" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">args=<span class="hljs-literal" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">None</span></span>):</span>
    rclpy.init(args=args)
    rclpy.spin(LidarListener())
    rclpy.shutdown()

<span class="hljs-keyword" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">if</span> __name__ == <span class="hljs-string" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">'__main__'</span>:
    main()
</code></pre><!----></div></div></div><!----><!----><!----></code-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element></body></html><!--EndFragment-->
</body>
</html>



## 3.4 Topics
### Concept Overview: The Radio Analogy 📻
Topics are used for unidirectional, continuous data streams between nodes. To understand how they work, imagine a radio broadcasting system:
 * **The Publisher (Radio Transmitter):** Sends out data on a specific frequency (e.g., 98.7 FM).
 * **The Subscriber (Radio Receiver):** Tunes into that specific frequency (98.7 FM) to listen to the broadcast.
 * **The Topic (Frequency):** The named channel over which the data is sent.
 * **The Message / Interface (Signal Type):** Both the transmitter and receiver must agree on the data type (e.g., they both must use an FM signal, not AM).
Topics are **anonymous** and **many-to-many**. A publisher doesn't know who is listening, and a subscriber doesn't know who is sending the data. You can have multiple publishers and multiple subscribers on the exact same topic.

### CLI Usage
You can interact with and debug topics directly from your terminal using the ros2 topic command:
 * ros2 topic list: Lists all currently active topics.
 * ros2 topic info <topic_name>: Shows the message type and the number of publishers/subscribers.
 * ros2 topic echo <topic_name>: Prints the data being published to the topic in real-time.
 * ros2 topic pub <topic_name> <msg_type> '<args>': Manually publishes data to a topic from the terminal.
### Programming Topics: Python vs. C++
When writing your nodes, you will use the client libraries to create publishers and subscribers. Here is how you initialize them inside your node's constructor:

| **Feature**          | **Python (rclpy) 🐍**                                                                 | **C++ (rclcpp) ⚙️**                                                                 |
|-----------------------|---------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| **Import / Include**  | `from std_msgs.msg import String`                                                     | `#include "std_msgs/msg/string.hpp"`                                                |
| **Create Publisher**  | `self.pub = self.create_publisher(String, "topic_name", 10)`                          | `pub_ = this->create_publisher<std_msgs::msg::String>("topic_name", 10);`           |
| **Publish Data**      | `msg = String()` <br> `msg.data = "Hello"` <br> `self.pub.publish(msg)`               | `auto msg = std_msgs::msg::String();` <br> `msg.data = "Hello";` <br> `pub_->publish(msg);` |
| **Create Subscriber** | `self.sub = self.create_subscription(String, "topic_name", self.callback, 10)`        | `sub_ = this->create_subscription<std_msgs::msg::String>("topic_name", 10, std::bind(&MyNode::callback, this, _1));` |

> **💡 Note:** The 10 in the publisher/subscriber creation refers to the **Queue Size** (Quality of Service). It buffers messages if they are being published faster than they can be processed.

## 3.5 Services (Client/Server)
### Concept Overview: The Weather Service Analogy ☁️
While topics are great for continuous data streams, they aren't ideal for quick, on-demand tasks. This is where **Services** come in, using a call-and-response model.
Imagine querying an online weather service:
 * **The Client:** Your computer sends a **Request** (e.g., your current location).
 * **The Server:** The weather application processes your location and sends back a **Response** (e.g., the current temperature).
Unlike topics, a service can have **multiple clients**, but only **one server** can exist for a specific service name. The interface for a service is divided into two parts (request and response), separated by three dashes (---) in its definition file.
*Reference: ROS 2 Jazzy Understanding Services Tutorial*
### CLI Usage
You can interact with services directly from your terminal using the ros2 service command:
 * ros2 service list: Lists all currently active services in the network.
 * ros2 service type <service_name>: Shows the interface type used by the service.
 * ros2 service call <service_name> <interface_name> "<request_in_json>": Acts as a client to send a request directly from the terminal and prints the response.
### Programming Services: Python vs. C++
Here is how you implement service servers (to provide a service) and service clients (to call a service) inside your nodes:

| **Feature**        | **Python (rclpy) 🐍**                                           | **C++ (rclcpp) ⚙️**                                                                 |
|---------------------|----------------------------------------------------------------|-------------------------------------------------------------------------------------|
| **Create Server**   | `self.create_service(SrvType, "name", self.callback)`          | `this->create_service<SrvType>("name", std::bind(&Node::cb, this, _1, _2));`        |
| **Server Callback** | Receives request and response. Modifies the response and returns it: `return response`. | Receives request and response pointers. Modifies response directly; returns `void`. |
| **Create Client**   | `self.client = self.create_client(SrvType, "name")`            | `client_ = this->create_client<SrvType>("name");`                                   |
| **Send Request**    | `self.client.call_async(request)`                              | `client_->async_send_request(request, std::bind(...));`                             |

> **💡 Note:** When sending a request from a client, it is crucial to use asynchronous calls (call_async or async_send_request). If you block the execution to wait for a response synchronously, the node cannot spin, meaning it cannot process the incoming response, leading to a deadlock.
> 
## 3.6 Actions
### Concept Overview: The Long-Running Task ⏳
While services are great for quick computations, they fall short when a task takes a long time to complete (e.g., a robot navigating to a distant room or downloading a large file). If you used a service for this, the client would be stuck waiting blindly with no idea of the progress, and no way to cancel the operation.
**Actions** solve this by introducing a more complex, non-blocking client-server relationship composed of three main parts:
 * **Goal:** The client sends a request to initiate the task (e.g., "Move to coordinate X, Y").
 * **Feedback:** The server sends continuous updates while executing the task (e.g., "Current distance to target: 2 meters").
 * **Result:** The final outcome sent by the server once the task is successfully completed, aborted, or canceled.
Because actions are designed for long-running tasks, they also feature a **Cancel Mechanism**, allowing the client to request a stop mid-execution. Under the hood, actions actually combine the previous two concepts: the Goal and Cancel mechanisms operate using *Services*, while the Feedback operates using *Topics*.
*Reference: ROS 2 Jazzy Understanding Actions Tutorial*
### CLI Usage
You can manage and monitor actions from the terminal just like topics and services:
 * ros2 action list: Lists all currently active actions.
 * ros2 action info <action_name> -t: Shows the servers and clients associated with an action, along with the interface type.
 * ros2 action send_goal <action_name> <action_type> "<goal_in_json>": Sends a goal to an action server. Appending --feedback to this command will also print the live feedback to your terminal.
### Programming Actions: Python vs. C++
Actions require importing specific action libraries (rclpy.action for Python and rclcpp_action for C++). Because of the feedback and cancel mechanisms, the code involves more callbacks than standard services.

| **Feature**           | **Python (rclpy) 🐍**                                                                 | **C++ (rclcpp) ⚙️**                                                                 |
|------------------------|---------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| **Action Server**      | `ActionServer(self, ActionType, 'name', execute_callback=...)`                        | `rclcpp_action::create_server(this, "name", goal_cb, cancel_cb, execute_cb);`        |
| **Execution Callback** | Handles the long-running loop. Publishes feedback via `goal_handle.publish_feedback()`. Returns the result. | Handles the long-running loop. Publishes feedback via `goal_handle->publish_feedback()`. Sets the result with `goal_handle->succeed(result)`. |
| **Action Client**      | `ActionClient(self, ActionType, 'name')`                                              | `rclcpp_action::create_client(this, "name");`                                       |
| **Send Goal**          | `client.send_goal_async(goal).add_done_callback(...)`                                 | `client_->async_send_goal(goal, options);` *(where options bind the feedback and result callbacks)* |

## 3.7 Parameters
### Concept Overview: Making Nodes Dynamic 🎛️
Parameters are configuration settings that can be provided to a node at runtime. Instead of hardcoding values (like a camera port, a publishing rate, or a robot's speed limit), parameters allow you to reuse the exact same code for different situations without recompiling.
A parameter is defined by a **name** and a **data type** (e.g., booleans, integers, floats, strings, and arrays). Parameter values are specific to the node; if the node is terminated, its parameter values are destroyed with it.
*Reference: ROS 2 Jazzy Understanding Parameters Tutorial*
### CLI Usage
You can query and modify parameters on the fly using the ros2 param tool:
 * ros2 param list: Lists all parameters for currently running nodes.
 * ros2 param get <node_name> <param_name>: Gets the current value of a parameter.
 * ros2 param set <node_name> <param_name> <value>: Dynamically changes a parameter's value while the node is running.
 * ros2 param dump <node_name>: Exports the node's current parameters into a format ready to be saved as a YAML file.
### Programming Parameters: Python vs. C++
To use a parameter, you must first declare it in the node's constructor (usually providing a default value, which implicitly sets its data type), and then retrieve its value.

| **Feature**        | **Python (rclpy) 🐍**                          | **C++ (rclcpp) ⚙️**                                   |
|---------------------|-----------------------------------------------|-------------------------------------------------------|
| **Declare Parameter** | `self.declare_parameter("my_param", 2)`        | `this->declare_parameter("my_param", 2);`              |
| **Read Value**       | `val = self.get_parameter("my_param").value`   | `int val = this->get_parameter("my_param").as_int();`  |

### Loading Parameters from YAML Files 📄
Passing parameters one by one via the command line (e.g., ros2 run my_pkg my_node --ros-args -p my_param:=3) works for small tests, but real robots require hundreds of parameters. We manage this efficiently using **YAML files**.
A typical YAML parameter file looks like this:
```
/my_node_name:
  ros__parameters:
    my_param: 3
    publish_period: 0.5
```
You can load this file at runtime using the --params-file flag:
```
ros2 run my_pkg my_node --ros-args --params-file ~/my_params.yaml
```
## 3.8 Launch
### Concept Overview: Starting Everything at Once 🚀
As your ROS 2 application grows, opening a new terminal to start every single node and manually passing parameters becomes impossible. **Launch files** solve this problem by allowing you to start multiple nodes, configure parameters, remap topics, and organize namespaces all from a single file and a single command.
In ROS 2, launch files can be written in Python, XML, or YAML.
 * **Python (.launch.py)** is the default and provides immense flexibility for complex logic.
 * **XML (.launch.xml)** is highly recommended for standard use cases because it is significantly simpler, cleaner, and requires much less code than its Python equivalent.
*Reference: ROS 2 Jazzy Launch System Tutorial*
> **💡 Best Practice:** Do not put launch files inside the packages that contain your node source code. Instead, create a dedicated package ending in _bringup (e.g., my_robot_bringup) specifically to hold your launch files and YAML parameter configurations.
> 
### CLI Usage
To execute a launch file, use the ros2 launch command:
```
ros2 launch <package_name> <launch_file_name>
```
---
### Further Reading

Once you are comfortable with the fundamentals, explore these advanced Jazzy tutorials to deepen your understanding:

- **[Launch Files](https://docs.ros.org/en/jazzy/Tutorials/Launch-Files.html)** – Automate the startup of multiple nodes and configurations.  
- **[Lifecycle Nodes](https://docs.ros.org/en/jazzy/Tutorials/Lifecycle.html)** – Learn how to manage node states for robust systems.  
- **[Quality of Service (QoS)](https://docs.ros.org/en/jazzy/Tutorials/Quality-of-Service.html)** – Control communication reliability and performance across publishers and subscribers.  
- **[Parameters](https://docs.ros.org/en/jazzy/Tutorials/Parameters.html)** – Advanced parameter usage and dynamic updates.  
- **[Actions](https://docs.ros.org/en/jazzy/Tutorials/Actions.html)** – Dive deeper into long‑running tasks with feedback and results.  

These resources will help you transition from **basic package creation and communication** into **scalable, production‑ready ROS 2 systems**.