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

## 3.4 Interfaces ✉️

### Concept Overview: The Language of ROS 2

Nodes need a way to understand each other. If a camera node outputs an image, the object-detection node needs to know exactly how that image data is formatted. 

In ROS 2, applications typically communicate through interfaces of one of three types: **topics**, **services**, or **actions**. To ensure that nodes written in different programming languages (like Python and C++) can understand the same data, ROS 2 uses a simplified description language called the **Interface Definition Language (IDL)**. 



The IDL describes the data structures in simple text files. ROS 2 tools then use these files to automatically generate the required source code for whatever programming language you are using.

---

### Types of Interface Files

According to the official ROS 2 documentation, there are three supported interface file types:

1. **Messages (`.msg`)**: Simple text files that describe the fields of a ROS message. They are primarily used for **Topics** to send data on the network where no response is expected.
2. **Services (`.srv`)**: Files that describe a service. They are composed of two parts: a *request* and a *response*. Both parts function as message declarations, separated by `---`.
3. **Actions (`.action`)**: Files that describe actions (used for long-running tasks). They are composed of three parts: a *goal*, a *result*, and *feedback*, each separated by `---`. Each part is a message declaration itself.

---

### The Anatomy of a Message (`.msg`)

When you look inside an interface file (like a `.msg`), the data structure is defined using **Fields** and **Constants**.

#### 1. Fields
Each field represents a piece of data and consists of a **type** and a **name**, separated by a space.
* **Syntax:** `fieldtype fieldname`
* **Example:** `int32 my_int`

#### 2. Field Types
A field type determines what kind of data is being stored. They can be:
* **Built-in types:** Standard data variables such as `int8`, `int32`, `float64`, `bool`, and `string`.
* **Nested messages:** You can use other complex message definitions inside your message (e.g., using `geometry_msgs/Point` inside a larger message).

#### 3. Field Names
ROS 2 enforces strict naming conventions for fields. Field names must be **lowercase alphanumeric characters** separated by underscores (e.g., `sensor_reading`). They must start with an alphabetical character and cannot contain two consecutive underscores.

#### 4. Default Values
You can define a default value for a field. If a publisher doesn't explicitly set this field, it will automatically send the default value.
* **Syntax:** `fieldtype fieldname fielddefaultvalue`
* **Example:** `string full_name "John Doe"`
* **Example:** `uint8 x 42`

#### 5. Constants
A constant is similar to a field with a default value, except that **its value can never be changed programmatically**. Constants are defined using an equal sign (`=`).
* **Syntax:** `constanttype CONSTANT_NAME=constantvalue`
* **Example:** `int32 MAX_SPEED=100`

---

### Standard Interface Packages

To ensure different robots and software packages can talk to each other without needing custom code every time, ROS 2 provides several standardized interface packages:

| Message Package | Common Data Types | Typical Use Case |
| :--- | :--- | :--- |
| **`std_msgs`** | `String`, `Int32`, `Float32`, `Bool` | Basic, simple data types (mostly used for testing or very simple sensors). |
| **`geometry_msgs`** | `Twist`, `Pose`, `Point`, `Vector3` | Mathematical representations of physical points, velocities, and orientations in 3D space. |
| **`sensor_msgs`** | `LaserScan`, `Imu`, `Image`, `BatteryState` | Standardized formats for common robotic hardware and sensors. |
| **`nav_msgs`** | `Odometry`, `Path`, `OccupancyGrid` | Data specifically used for robot mapping, localization, and navigation. |

---

### CLI Usage: Inspecting Interfaces 💻

You don't have to guess what variables are inside these messages! You can use the ROS 2 Command Line Interface (CLI) to see the exact structure of any interface type directly from your terminal.

**Commands:**

* `ros2 interface list`: Lists all available interfaces (`.msg`, `.srv`, and `.action`) installed in your workspace.
* `ros2 interface package <package_name>`: Lists all interfaces defined within a specific package.
* `ros2 interface show <interface_name>`: Displays the exact structure and fields of a specific interface.

**Example Application:**

If you want to know what variables to fill out to make a robot move, you can inspect the standard movement message by running:

```bash
ros2 interface show geometry_msgs/msg/Twist
```

Your terminal will output the exact IDL structure defined in the `.msg` file:

```text
# This expresses velocity in free space broken into its linear and angular parts.

Vector3  linear
	float64 x
	float64 y
	float64 z
Vector3  angular
	float64 x
	float64 y
	float64 z
```

This immediately tells you that to control the robot, you need to access the `linear` and `angular` components, which each contain `x`, `y`, and `z` floating-point fields.

## 3.5 Topics 📻

### Concept Overview: The ROS 2 Data Bus
**Topics** are a vital element of the ROS graph that act as a **bus** for nodes to exchange messages. They are one of the primary ways data is moved between different parts of a robotic system.

Topics operate on an anonymous **Publish/Subscribe** mechanism:
* **Publishers:** Nodes that generate data and send it to a topic.
* **Subscribers:** Nodes that need data and listen to a topic.
* **Decoupled:** Publishers and subscribers do not know about each other's existence. They only know the topic's name.
* **Many-to-Many:** A topic can have zero, one, or several publishers, and simultaneously have zero, one, or several subscribers.
* **Type-Safe:** Every topic is strictly tied to a single **Message Type** (Interface). Nodes can communicate only if they use the same message type.

---

### CLI Usage: Investigating Topics 💻
The ROS 2 Command Line Interface allows you to inspect the data bus without writing any code. 

| Command | Description |
| :--- | :--- |
| `ros2 topic list` | Lists all currently active topics. (Add `-t` to see message types). |
| `ros2 topic info <topic>` | Shows the message type and the exact number of active publishers and subscribers. |
| `ros2 topic echo <topic>` | Prints the live data being published to the topic directly in your terminal. |
| `ros2 topic pub <topic> <type> "<args>"` | Manually publishes data to a topic. (Add `--rate 1` for continuous publishing at 1 Hz). |
| `ros2 topic hz <topic>` | Calculates the publishing rate (in Hertz) of the data stream. |
| `ros2 topic bw <topic>` | Displays the bandwidth (network traffic) consumed by the topic. |

---

### Programming Topics: Python vs. C++ 🐍⚙️
When writing nodes, you implement topics using your chosen client library. The `queue_size` dictates how many unread messages to buffer before dropping old ones (Quality of Service).

**Creating a Publisher (Queue Size = 10):**
* **Python:** `self.create_publisher(MessageType, 'topic_name', 10)`
* **C++:** `this->create_publisher<MessageType>("topic_name", 10);`

**Creating a Subscriber (Queue Size = 10):**
* **Python:** `self.create_subscription(MessageType, 'topic_name', self.callback_function, 10)`
* **C++:** `this->create_subscription<MessageType>("topic_name", 10, std::bind(&Node::callback_function, this, _1));`

---

### Application in Differential Mobile Robots 🤖
When controlling a physical robot, ROS 2 relies on standardized topics to ensure hardware drivers and navigation software communicate seamlessly.

| Robot Component | Standard Topic | Message Type | Purpose |
| :--- | :--- | :--- | :--- |
| **Motor Control** | `/cmd_vel` | `geometry_msgs/msg/Twist` | Sends linear and angular velocity commands to drive. |
| **Odometry** | `/odom` | `nav_msgs/msg/Odometry` | Estimates the robot's physical position and velocity. |
| **Lidar (Laser)** | `/scan` | `sensor_msgs/msg/LaserScan` | Provides 2D distance measurements for obstacle avoidance. |
| **IMU** | `/imu/data` | `sensor_msgs/msg/Imu` | Reports orientation, angular velocity, and acceleration. |
| **Battery** | `/battery_state`| `sensor_msgs/msg/BatteryState`| Reports voltage, current, and charge percentage. |

---

### Robot Topic Examples 🏗️

#### 1. Publishing Motor Commands (`/cmd_vel`) - Python 🐍
The `Twist` message dictates movement. We primarily use `linear.x` (forward/backward) and `angular.z` (turning left/right).

```
import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist

class RobotDriver(Node):
    def __init__(self):
        super().__init__('robot_driver')
        self.publisher_ = self.create_publisher(Twist, 'cmd_vel', 10)
        self.timer = self.create_timer(0.5, self.move_robot)

    def move_robot(self):
        msg = Twist()
        msg.linear.x = 0.5  # Move forward at 0.5 m/s
        msg.angular.z = 0.2 # Turn left at 0.2 rad/s
        self.publisher_.publish(msg)
        self.get_logger().info(f'Driving -> linear: {msg.linear.x}, angular: {msg.angular.z}')

def main(args=None):
    rclpy.init(args=args)
    rclpy.spin(RobotDriver())
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```
This example demonstrates how a node continuously generates and broadcasts data. It acts as the "brain" commanding the robot's motors.

- Node Setup: Initializes a node named robot_driver.

- Publisher Creation: Uses self.create_publisher() to establish a connection to the cmd_vel topic. It specifies that it will send Twist messages and sets the queue size to 10 to manage network traffic.

- Timer Loop: Uses self.create_timer(0.5, ...) to create an infinite loop that triggers the move_robot function every 0.5 seconds (a 2 Hz publishing rate).

- Sending Data: Inside the timer function, it creates an empty Twist message, assigns a forward speed (0.5 m/s) and a turning speed (0.2 rad/s), and broadcasts it to the network using self.publisher_.publish(msg).

#### 2. Subscribing to IMU Data (`/imu/data`) - C++ ⚙️
The `Imu` message contains complex sensor data. Here, we subscribe to read the acceleration and velocity values.

```
#include "rclcpp/rclcpp.hpp"
#include "sensor_msgs/msg/imu.hpp"

using std::placeholders::_1;

class ImuListener : public rclcpp::Node {
public:
    ImuListener() : Node("imu_listener") {
        subscription_ = this->create_subscription<sensor_msgs::msg::Imu>(
            "imu/data", 10, std::bind(&ImuListener::imu_callback, this, _1));
    }

private:
    void imu_callback(const sensor_msgs::msg::Imu & msg) const {
        RCLCPP_INFO(this->get_logger(), "Linear Accel X: %.2f", msg.linear_acceleration.x);
        RCLCPP_INFO(this->get_logger(), "Angular Vel Z: %.2f", msg.angular_velocity.z);
    }
    rclcpp::Subscription<sensor_msgs::msg::Imu>::SharedPtr subscription_;
};

int main(int argc, char * argv[]) {
    rclcpp::init(argc, argv);
    rclcpp::spin(std::make_shared<ImuListener>());
    rclcpp::shutdown();
    return 0;
}
```
This example demonstrates how a node passively listens for incoming data. It acts as a monitor reading hardware sensor values.

- Node Setup: Initializes a node named imu_listener.

- Subscriber Creation: Uses this->create_subscription() to tune into the imu/data topic. It expects Imu messages and establishes a queue size of 10 to safely buffer incoming messages if they arrive too quickly.

- Event-Driven Callback: Unlike the publisher, this node does not use a timer. Instead, it binds an imu_callback function directly to the subscriber. This function only executes when a new message arrives.

- Processing Data: When a message is received, the callback function automatically extracts the relevant physics data (X-axis linear acceleration and Z-axis angular velocity) from the payload and prints it to the terminal screen using RCLCPP_INFO.

### Practice Example: Room Temperature Monitor 🌡️

#### 1. The Publisher (`temp_sensor.py`)
This node acts as a physical thermometer. It generates a decimal number using the `Float32` message type and publishes it to the `room_temperature` topic.

```
import rclpy
from rclpy.node import Node
from std_msgs.msg import Float32

class TempSensor(Node):
    def __init__(self):
        super().__init__('temp_sensor')
        self.publisher_ = self.create_publisher(Float32, 'room_temperature', 10)
        self.timer = self.create_timer(1.0, self.timer_callback)
        self.current_temp = 24.5  # Starting at 24.5 °C

    def timer_callback(self):
        msg = Float32()
        msg.data = self.current_temp
        self.publisher_.publish(msg)
        self.get_logger().info(f'Broadcasting Temp: {msg.data:.1f} °C')
        
        # Simulate the room getting slightly warmer
        self.current_temp += 0.1 

def main(args=None):
    rclpy.init(args=args)
    rclpy.spin(TempSensor())
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

#### 2. The Subscriber (temp_display.py)
This node acts as a digital thermostat on the wall. It listens to the room_temperature topic and prints the data to the screen.

```
import rclpy
from rclpy.node import Node
from std_msgs.msg import Float32

class TempDisplay(Node):
    def __init__(self):
        super().__init__('temp_display')
        self.subscription = self.create_subscription(
            Float32,
            'room_temperature',
            self.listener_callback,
            10)

    def listener_callback(self, msg):
        self.get_logger().info(f'Display Update: The room is currently {msg.data:.1f} °C')

def main(args=None):
    rclpy.init(args=args)
    rclpy.spin(TempDisplay())
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

#### 🛠️ Test & Visualize 
1. **Terminal 1:** Build your workspace and run the sensor node: `ros2 run my_node_py temp_sensor`
2. **Terminal 2:** Source your workspace and run the display node: `ros2 run my_node_py temp_display`
3. **Terminal 3:** Open the visualizer to see the data flow: `rqt_graph`

> **What you will see in `rqt_graph`:**
You will see a visual representation of your network where:
* The left oval (Publisher) is **`/temp_sensor`**
* The middle rectangle/arrow (Topic) is **`/room_temperature`**
* The right oval (Subscriber) is **`/temp_display`**

---

## 3.6 Services (Client/Server) 🛎️

### Concept Overview: The Call-and-Response Model
While Topics are designed for continuous data streams (like a radio broadcast), they are not ideal when you need a specific, one-time task completed. This is where **Services** come in. 

Services use a **Call-and-Response** model based on a **Client-Server** architecture:
* **The Client:** A node that sends a **Request** for a task to be performed and waits for the result.
* **The Server:** A node that receives the request, executes the task, and sends back a **Response**.

**Key Characteristics of Services:**
* **On-Demand:** Data is only exchanged when specifically requested by a client.
* **Synchronous/Asynchronous:** The client typically pauses (or waits asynchronously) until the server finishes the task and replies.
* **One Server, Many Clients:** A service name can only have **one** server providing it, but multiple clients can call that service. 

### Service Interfaces (`.srv`) ✉️
Just like Topics use `.msg` files, Services use `.srv` files to define their data structure. A service interface is uniquely divided into two parts separated by three dashes (`---`). 
* The top half defines the variables sent in the **Request**.
* The bottom half defines the variables sent in the **Response**.

### CLI Usage: Interacting with Services 💻
You can call services directly from your terminal, which is extremely useful for triggering robot behaviors manually.

| Command | Description |
| :--- | :--- |
| `ros2 service list` | Lists all currently active services in the ROS 2 network. |
| `ros2 service type <service_name>` | Shows the `.srv` interface type used by a specific service. |
| `ros2 service find <type_name>` | Finds all services currently running that use a specific interface type. |
| `ros2 service call <service_name> <type> "<request>"` | Acts as a client, sending a manual request to the server and printing the response. |

### Programming Services: Python vs. C++ 🐍⚙️
When writing nodes, you must implement the server or client logic using your respective client library. 

**Creating a Service Server:**
* **Python:** `self.create_service(SrvType, 'service_name', self.server_callback)`
* **C++:** `this->create_service<SrvType>("service_name", std::bind(&Node::server_callback, this, std::placeholders::_1, std::placeholders::_2));`

**Creating a Service Client:**
* **Python:** `self.create_client(SrvType, 'service_name')`
* **C++:** `this->create_client<SrvType>("service_name");`

> **⚠️ Crucial Warning for Clients:** When sending a request from a client in your code, you should generally use **asynchronous** calls (`call_async` or `async_send_request`). If you block the node's execution to wait for a response synchronously, the node cannot process incoming network traffic, which can lead to a system deadlock.

### Application in Differential Mobile Robots 🤖
In mobile robotics, services are used for state changes or discrete calculations rather than continuous movement. 

| Standard Service Name | Interface Type | Typical Purpose |
| :--- | :--- | :--- |
| `/reset_odom` | `std_srvs/srv/Empty` | Resets the robot's calculated odometry back to zero (X:0, Y:0). |
| `/set_led` | `std_srvs/srv/SetBool` | Sends a True/False request to turn a hardware warning LED on or off. |
| `/get_map` | `nav_msgs/srv/GetMap` | Requests the current map generated by the SLAM node. |
| `/set_parameters` | `rcl_interfaces/srv/SetParameters` | A built-in service on every node to dynamically change its settings. |

### Applied Examples 🏗️

#### 1. The Service Interface: `std_srvs/srv/Empty` ✉️
Many robot services use the "Empty" type. As the name suggests, it contains no data in the request or the response. It acts like a simple "ping" to trigger an event.

```
---
```

#### 2. The Service Server (Python) 🐍
This node "hosts" the service. When called, it sets its internal coordinate variables back to zero.

```
import rclpy
from rclpy.node import Node
from std_srvs.srv import Empty

class OdomResetServer(Node):
    def __init__(self):
        super().__init__('odom_reset_server')
        # Create service: SrvType, 'service_name', callback_function
        self.srv = self.create_service(Empty, 'reset_odom', self.reset_callback)
        self.get_logger().info("Odometry Reset Server is ready.")

    def reset_callback(self, request, response):
        # Logic to reset internal variables would go here
        self.get_logger().info('Resetting Odometry to (0,0)...')
        return response # Return the empty response to acknowledge completion

def main():
    rclpy.init()
    rclpy.spin(OdomResetServer())
    rclpy.shutdown()
```

#### 3. The Service Client (Python) 🐍
This node sends the "request" to trigger the reset. Note the use of wait_for_service() to ensure the server is actually running before we try to call it.

```
import rclpy
from rclpy.node import Node
from std_srvs.srv import Empty

class OdomResetClient(Node):
    def __init__(self):
        super().__init__('odom_reset_client')
        self.client = self.create_client(Empty, 'reset_odom')
        
        # Wait until the server is available
        while not self.client.wait_for_service(timeout_sec=1.0):
            self.get_logger().info('Service not available, waiting...')
        
        self.req = Empty.Request()

    def send_request(self):
        # Send the request asynchronously
        self.future = self.client.call_async(self.req)
        self.get_logger().info('Request sent to reset odometry.')

def main():
    rclpy.init()
    client_node = OdomResetClient()
    client_node.send_request()
    
    # Wait for the result
    while rclpy.ok():
        rclpy.spin_once(client_node)
        if client_node.future.done():
            client_node.get_logger().info('Service call successful!')
            break
    rclpy.shutdown()
```

## 3.7 Actions 🎬

### Concept Overview: Managing Long-Running Tasks
We know that **Topics** are for continuous data streams (like sensor readings) and **Services** are for quick tasks (like resetting a variable). But what if a task takes a long time, like a robot driving across a room? If we used a Service, the system would freeze while waiting for the robot to arrive!

This is where **Actions** come in. Actions are designed for long-running, preemptable tasks. They are built on top of Topics and Services and use a **Client-Server** model.

An Action consists of three distinct parts:
1. **Goal:** The client sends a request to start a task (e.g., "Drive to the kitchen").
2. **Feedback:** The server sends continuous updates while the task is running (e.g., "I am 50% there... 75% there...").
3. **Result:** The server sends a final message when the task is complete (e.g., "Arrived successfully").

**Key Characteristics:**
* **Asynchronous:** The client can do other work while the server processes the goal.
* **Cancelable:** The client can abort the goal midway through if needed, or the server can preempt it.

### Action Interfaces (`.action`) ✉️
Action definitions use `.action` files. They contain three sections separated by three dashes (`---`), representing the Goal, Result, and Feedback in that exact order.

### CLI Usage: Interacting with Actions 💻
You can send goals and monitor feedback directly from the terminal.

| Command | Description |
| :--- | :--- |
| `ros2 action list` | Lists all currently active action servers. |
| `ros2 action info <action_name>` | Shows the `.action` interface type and the number of active clients/servers. |
| `ros2 action send_goal <action_name> <type> "<goal>"` | Sends a goal from the terminal. Add `--feedback` to see the live updates as the action runs. |

### Application in Differential Mobile Robots 🤖
Actions are heavily used in the **Nav2** (Navigation) stack for autonomous movement.

| Standard Action Name | Interface Type | Typical Purpose |
| :--- | :--- | :--- |
| `/navigate_to_pose` | `nav2_msgs/action/NavigateToPose` | Sends a target X/Y coordinate for the robot to drive to autonomously. |
| `/spin` | `nav2_msgs/action/Spin` | Commands the robot to rotate in place by a certain angle. |

### Applied Example 🏗️

#### 1. The Action Interface: `DriveDistance.action`
Imagine we create a custom action to drive a specific distance.

```text
# Goal: Distance to drive in meters
float32 distance
---
# Result: Total distance actually traveled
float32 total_traveled
---
# Feedback: Current distance covered so far
float32 distance_covered
```
#### 2. The Action Client (Python) 🐍
Here is a simplified example of how a client sends a goal and sets up callbacks to listen for both the continuous feedback and the final result.

```
import rclpy
from rclpy.node import Node
from rclpy.action import ActionClient
from my_custom_interfaces.action import DriveDistance

class DriveClient(Node):
    def __init__(self):
        super().__init__('drive_client')
        self._action_client = ActionClient(self, DriveDistance, 'drive_distance')

    def send_goal(self, distance):
        self.get_logger().info('Waiting for action server...')
        self._action_client.wait_for_server()

        goal_msg = DriveDistance.Goal()
        goal_msg.distance = distance

        self.get_logger().info(f'Sending goal: Drive {distance} meters')
        # Send the goal and specify the feedback callback
        self._send_goal_future = self._action_client.send_goal_async(
            goal_msg, feedback_callback=self.feedback_callback)
        self._send_goal_future.add_done_callback(self.goal_response_callback)

    def feedback_callback(self, feedback_msg):
        # This triggers every time the server sends a progress update
        feedback = feedback_msg.feedback
        self.get_logger().info(f'Feedback: Covered {feedback.distance_covered:.2f} m')

    def goal_response_callback(self, future):
        goal_handle = future.result()
        if not goal_handle.accepted:
            self.get_logger().info('Goal was rejected by server.')
            return
        self.get_logger().info('Goal accepted, waiting for result...')
        self._get_result_future = goal_handle.get_result_async()
        self._get_result_future.add_done_callback(self.get_result_callback)

    def get_result_callback(self, future):
        result = future.result().result
        self.get_logger().info(f'Result: Finished! Total traveled: {result.total_traveled:.2f} m')
        rclpy.shutdown()

def main(args=None):
    rclpy.init(args=args)
    action_client = DriveClient()
    action_client.send_goal(2.5) # Tell the robot to drive 2.5 meters
    rclpy.spin(action_client)

if __name__ == '__main__':
    main()
```

## 3.8 Parameters 🎛️

### Concept Overview: Making Nodes Dynamic
In ROS 2, **Parameters** are configuration settings tied to individual nodes. Instead of hard-coding values into your source code (like a camera's frame rate or a robot's maximum speed), you define them as parameters. 

This allows you to change how a node behaves at runtime or during launch without ever needing to recompile your code. 

**Key Characteristics:**
* **Node-Specific:** Every parameter belongs to a specific node in the network. 
* **Data Types:** Parameters support standard types including booleans, integers, floats, strings, byte arrays, and lists of these types.
* **Dynamic:** They can be queried and modified on the fly while the node is actively running.

### CLI Usage: Tuning on the Fly 💻
The ROS 2 CLI is incredibly powerful for parameters, allowing you to tune a live robot directly from the terminal.

| Command | Description |
| :--- | :--- |
| `ros2 param list` | Lists all parameters belonging to all currently running nodes. |
| `ros2 param get <node_name> <parameter_name>` | Displays the current value of a specific parameter. |
| `ros2 param set <node_name> <parameter_name> <value>` | Changes a parameter's value instantly while the node is running. |
| `ros2 param dump <node_name>` | Saves all of a node's current parameter values into a YAML file for future use. |
| `ros2 param load <node_name> <file_name>.yaml` | Loads saved parameter values from a YAML file into a running node. |

### Programming Parameters: Python vs. C++ 🐍⚙️
To use a parameter in your code, you must first **declare** it (which registers its name and assigns a default value) and then **get** it to read its current state.

**Declaring a Parameter:**
* **Python:** `self.declare_parameter('my_param', 'default_value')`
* **C++:** `this->declare_parameter<std::string>("my_param", "default_value");`

**Getting a Parameter's Value:**
* **Python:** `my_variable = self.get_parameter('my_param').value`
* **C++:** `std::string my_variable = this->get_parameter("my_param").as_string();`

### Application in Differential Mobile Robots 🤖
Parameters are essential for configuring hardware drivers and tuning navigation algorithms without altering the core logic.

| Robot Component / Node | Typical Parameter | Example Value | Purpose |
| :--- | :--- | :--- | :--- |
| **Motor Controller** | `max_linear_speed` | `0.5` (m/s) | Sets a hard safety limit on how fast the robot can drive forward. |
| **Lidar Driver** | `serial_port` | `"/dev/ttyUSB0"` | Specifies which USB port the physical sensor is plugged into. |
| **Navigation (Nav2)** | `robot_radius` | `0.2` (meters) | Tells the path planner the physical footprint of the robot to avoid collisions. |
| **Camera Node** | `frames_per_second` | `30` | Adjusts the publishing rate of the video stream. |

### Applied Example 🏗️

#### The Parameterized Node (Python) 🐍
Here is an example of a node that controls a robot's speed limit. Instead of hard-coding `0.5` m/s, we expose it as a parameter so we can tune it on the fly.

```python
import rclpy
from rclpy.node import Node

class SpeedController(Node):
    def __init__(self):
        super().__init__('speed_controller')
        
        # 1. Declare the parameter with a name and a default value
        self.declare_parameter('max_speed', 0.5)
        
        # Create a timer to constantly check and use the parameter
        self.timer = self.create_timer(2.0, self.timer_callback)

    def timer_callback(self):
        # 2. Get the current value of the parameter
        current_max_speed = self.get_parameter('max_speed').value
        
        # In a real robot, this is where you would enforce the speed limit
        self.get_logger().info(f'The robot speed limit is currently set to: {current_max_speed} m/s')

def main(args=None):
    rclpy.init(args=args)
    node = SpeedController()
    rclpy.spin(node)
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```
#### 🛠️ How to Test Parameter Tuning
Run this node in your terminal: ros2 run my_node_py speed_controller

You will see it print 0.5 m/s every two seconds.

Open a second terminal and run the following command to change the speed limit:

```
ros2 param set /speed_controller max_speed 1.2
```
Look back at your first terminal—the node will have instantly updated and started printing 1.2 m/s without you ever having to restart the code!

## 3.9 Launch Files 🚀

### Concept Overview: Starting the Entire Robot at Once
Up until now, we have used `ros2 run` to start one node at a time. This is fine for testing, but a real autonomous robot consists of dozens of nodes running simultaneously—lidar drivers, motor controllers, odometry calculators, and navigation algorithms. Opening 20 different terminals to start a robot is simply not practical!

This is where **Launch Files** come in. The ROS 2 Launch system is an orchestration tool that allows you to start, configure, and manage multiple nodes with a single command. 

**Key Capabilities of Launch Files:**
* **Automation:** Start an unlimited number of nodes at exactly the same time.
* **Configuration:** Pass specific Parameters (like `max_speed` or `serial_port`) to nodes as they boot up.
* **Remapping:** Change the names of Topics or Services a node uses without rewriting the node's source code.
* **Logic:** Include conditional statements (e.g., "Only launch the Lidar node if we are running on the real physical robot, not the 3D simulation").

### CLI Usage: Firing the Launch Sequence 💻
To start a launch file, you use the `ros2 launch` command. Note that unlike `ros2 run`, which targets a compiled *executable*, `ros2 launch` targets a specific *script file*.

| Command | Description |
| :--- | :--- |
| `ros2 launch <package_name> <launch_file_name>` | Executes a specific launch file located within a package. |
| `ros2 launch <package_name> <launch_file_name> <argument>:=<value>` | Launches the file while passing in dynamic arguments. |

### Programming Launch Files: Python vs. XML/YAML 🐍⚙️
In ROS 1, launch files were written exclusively in XML. In ROS 2, while XML and YAML are supported, **Python is the standard and most powerful way to write launch files**. 

Because Python is a full programming language, your launch files can contain complex logic, dynamic loops, and conditionals that static XML files simply cannot handle.

**The Anatomy of a Python Launch File:**
Every Python launch file must contain a specific function called `generate_launch_description()`. This function returns a `LaunchDescription` object, which is essentially a master list of all the nodes and configurations ROS 2 needs to start.

### Application in Differential Mobile Robots 🤖
Launch files are the backbone of robot deployment. A standard differential drive robot usually organizes its launch files hierarchically (launch files can actually launch *other* launch files!).

| Standard Launch File | Typical Purpose |
| :--- | :--- |
| `bringup.launch.py` | The "Master" launch file. It boots up the entire physical robot, starting the motors, encoders, and base sensors all at once. |
| `slam.launch.py` | Starts the mapping nodes required to build a 2D map of the room. |
| `nav2_bringup.launch.py` | Starts the complex Navigation 2 stack, which consists of dozens of individual nodes for path planning and obstacle avoidance. |

### Applied Example 🏗️

#### 1. Creating the Launch File (`robot_bringup.launch.py`)
Imagine we want to start our `temp_sensor` and `temp_display` nodes from Section 3.5 at the exact same time. We create a `launch` folder inside our package and add this script:

```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        # Launch the Sensor Node (Publisher)
        Node(
            package='my_node_py',        # The package where the node lives
            executable='temp_sensor',    # The executable name (from setup.py)
            name='temperature_sensor',   # (Optional) Rename the node on the fly
            output='screen'              # Ensure the node's print statements show in the terminal
        ),
        
        # Launch the Display Node (Subscriber)
        Node(
            package='my_node_py',
            executable='temp_display',
            name='thermostat_display',
            output='screen'
        )
    ])
```
#### 2. Updating `setup.py` to Install the Launch File
A common trap for beginners is forgetting to tell ROS 2 where the launch files are! If you are using a Python package (`ament_python`), you must update your `setup.py` so the `colcon build` tool knows to copy the launch files into your final install directory.

In your `setup.py`, you need to import the `glob` and `os` modules, and add your `launch/` directory to the `data_files` array:

```python
import os
from glob import glob
from setuptools import find_packages, setup

package_name = 'my_node_py'

setup(
    name=package_name,
    version='0.0.0',
    packages=find_packages(exclude=['test']),
    data_files=[
        ('share/ament_index/resource_index/packages',
            ['resource/' + package_name]),
        ('share/' + package_name, ['package.xml']),
        
        # --- ADD THIS LINE TO INSTALL LAUNCH FILES ---
        (os.path.join('share', package_name, 'launch'), glob(os.path.join('launch', '*launch.[pxy][yma]*')))
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='Your Name',
    maintainer_email='you@email.com',
    description='TODO: Package description',
    license='TODO: License declaration',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
            'temp_sensor = my_node_py.temp_sensor:main',
            'temp_display = my_node_py.temp_display:main',
        ],
    },
)
```
#### 🛠️ How to Test the Launch File
1. Make sure your `robot_bringup.launch.py` is saved inside a `launch/` folder in your package.
2. Rebuild your workspace so the new launch file configuration is installed: 
   `colcon build --packages-select my_node_py`
3. Source your workspace to refresh your environment: 
   `source install/setup.bash`
4. Boot up the entire system with one single command: 
   `ros2 launch my_node_py robot_bringup.launch.py`

Both the sensor node and the display node will start instantly, and you will see the publisher broadcasting and the subscriber receiving data simultaneously in the exact same terminal window!

### Further Reading

Once you are comfortable with the fundamentals, explore these advanced Jazzy tutorials to deepen your understanding:

- **[Launch Files](https://docs.ros.org/en/jazzy/Tutorials/Launch-Files.html)** – Automate the startup of multiple nodes and configurations.  
- **[Lifecycle Nodes](https://docs.ros.org/en/jazzy/Tutorials/Lifecycle.html)** – Learn how to manage node states for robust systems.  
- **[Quality of Service (QoS)](https://docs.ros.org/en/jazzy/Tutorials/Quality-of-Service.html)** – Control communication reliability and performance across publishers and subscribers.  
- **[Parameters](https://docs.ros.org/en/jazzy/Tutorials/Parameters.html)** – Advanced parameter usage and dynamic updates.  
- **[Actions](https://docs.ros.org/en/jazzy/Tutorials/Actions.html)** – Dive deeper into long‑running tasks with feedback and results.  

These resources will help you transition from **basic package creation and communication** into **scalable, production‑ready ROS 2 systems**.