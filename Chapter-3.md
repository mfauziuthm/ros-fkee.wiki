<html>
<body>
<!--StartFragment--><h1 data-pm-slice="1 1 []">Basic Concepts</h1><p><strong>📚 Essential Companion Resource:</strong>
As you work through these fundamental concepts, it is highly recommended to bookmark and follow along with the <a href="https://docs.ros.org/en/jazzy/Tutorials.html" title="null">Official ROS 2 Jazzy Tutorials Website</a>. The official documentation provides up-to-date, step-by-step interactive guides specifically tailored for the <strong>Jazzy Jalisco</strong> distribution, ensuring your environment and commands are perfectly aligned.</p><h2>3.1 File System</h2><p>In ROS 2, your robotics application lives inside a <strong>workspace</strong> (e.g., <code>ros2_ws</code>). When you build this workspace, ROS 2 generates a specific folder structure to manage your code, executables, and logs:</p><ul><li><p><strong><code>src/</code></strong>: The core of your workspace. This is where you create your ROS 2 packages and write your source code.</p></li><li><p><strong><code>build/</code></strong>: Contains intermediate files used by the system during the compilation process.</p></li><li><p><strong><code>install/</code></strong>: Holds the final built executables and setup scripts (like <code>setup.bash</code>). You must source this directory to make your newly built nodes accessible in your terminal. <em>(For Jazzy, you generally source <code>/opt/ros/jazzy/setup.bash</code> globally, and <code>install/setup.bash</code> for your local workspace).</em></p></li><li><p><strong><code>log/</code></strong>: Stores logging information from the build process, which is incredibly useful for debugging compilation errors.</p></li></ul><h3>Creating a Package: Python vs. C++</h3><p>Every node you create must live inside a package. To create a package, navigate to your <code>src</code> directory and use the <code>ros2 pkg create</code> command, specifying the build type (<code>ament_python</code> for Python, <code>ament_cmake</code> for C++).</p><p>Here is a side-by-side comparison of how to create and structure both types of packages:</p>
Feature | Python Package 🐍 | C++ Package ⚙️
-- | -- | --
Creation Command | ros2 pkg create my_py_pkg --build-type ament_python --dependencies rclpy | ros2 pkg create my_cpp_pkg --build-type ament_cmake --dependencies rclcpp
Build System | ament_python | ament_cmake
Folder Structure | 📁 my_py_pkg/ ├── 📁 my_py_pkg/ (Python scripts go here!) ├── 📁 resource/ ├── 📁 test/ ├── 📄 package.xml ├── 📄 setup.cfg └── 📄 setup.py | 📁 my_cpp_pkg/ ├── 📁 include/ ├── 📁 src/ (.cpp files go here!) ├── 📄 CMakeLists.txt └── 📄 package.xml
Build Instructions | setup.py: Contains the instructions for building and installing your Python nodes. | CMakeLists.txt: Contains instructions for compiling your C++ nodes and creating executables/libraries.
Dependencies | package.xml: Required for all ROS 2 packages. Holds metadata and package dependencies. | package.xml: Required for all ROS 2 packages. Holds metadata and package dependencies.

<h3>Loading Parameters from YAML Files 📄</h3><p>Passing parameters one by one via the command line (e.g., <code>ros2 run my_pkg my_node --ros-args -p my_param:=3</code>) works for small tests, but real robots require hundreds of parameters. We manage this efficiently using <strong>YAML files</strong>.</p><p>A typical YAML parameter file looks like this:</p><pre><code>/my_node_name:
  ros__parameters:
    my_param: 3
    publish_period: 0.5
</code></pre><p>You can load this file at runtime using the <code>--params-file</code> flag:</p><pre><code>ros2 run my_pkg my_node --ros-args --params-file ~/my_params.yaml
</code></pre><h2>3.8 Launch</h2><h3>Concept Overview: Starting Everything at Once 🚀</h3><p>As your ROS 2 application grows, opening a new terminal to start every single node and manually passing parameters becomes impossible. <strong>Launch files</strong> solve this problem by allowing you to start multiple nodes, configure parameters, remap topics, and organize namespaces all from a single file and a single command.</p><p>In ROS 2, launch files can be written in Python, XML, or YAML.</p><ul><li><p><strong>Python (<code>.launch.py</code>)</strong> is the default and provides immense flexibility for complex logic.</p></li><li><p><strong>XML (<code>.launch.xml</code>)</strong> is highly recommended for standard use cases because it is significantly simpler, cleaner, and requires much less code than its Python equivalent.</p></li></ul><p><em>Reference: </em><a href="https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Launch/Launch-Main.html" title="null"><em>ROS 2 Jazzy Launch System Tutorial</em></a></p><blockquote><p><strong>💡 Best Practice:</strong> Do not put launch files inside the packages that contain your node source code. Instead, create a dedicated package ending in <code>_bringup</code> (e.g., <code>my_robot_bringup</code>) specifically to hold your launch files and YAML parameter configurations.</p></blockquote><h3>CLI Usage</h3><p>To execute a launch file, use the <code>ros2 launch</code> command:</p><pre><code>ros2 launch &lt;package_name&gt; &lt;launch_file_name&gt;
</code></pre><!--EndFragment-->
</body>
</html>Chapter 3.0 BASIC CONCEPTS of ROS 2

📚 Essential Companion Resource:
As you work through these fundamental concepts, it is highly recommended to bookmark and follow along with the [Official ROS 2 Jazzy Tutorials Website](https://docs.ros.org/en/jazzy/Tutorials.html). The official documentation provides up-to-date, step-by-step interactive guides specifically tailored for the Jazzy Jalisco distribution, ensuring your environment and commands are perfectly aligned.

3.1 File System

In ROS 2, your robotics application lives inside a workspace (e.g., ros2_ws). When you build this workspace, ROS 2 generates a specific folder structure to manage your code, executables, and logs:

src/: The core of your workspace. This is where you create your ROS 2 packages and write your source code.

build/: Contains intermediate files used by the system during the compilation process.

install/: Holds the final built executables and setup scripts (like setup.bash). You must source this directory to make your newly built nodes accessible in your terminal. (For Jazzy, you generally source /opt/ros/jazzy/setup.bash globally, and install/setup.bash for your local workspace).

log/: Stores logging information from the build process, which is incredibly useful for debugging compilation errors.

Creating a Package: Python vs. C++

Every node you create must live inside a package. To create a package, navigate to your src directory and use the ros2 pkg create command, specifying the build type (ament_python for Python, ament_cmake for C++).

Here is a side-by-side comparison of how to create and structure both types of packages:

Feature

Python Package 🐍

C++ Package ⚙️

Creation Command

ros2 pkg create my_py_pkg --build-type ament_python --dependencies rclpy

ros2 pkg create my_cpp_pkg --build-type ament_cmake --dependencies rclcpp

Build System

ament_python

ament_cmake

Folder Structure

📁 my_py_pkg/



 ├── 📁 my_py_pkg/ (Python scripts go here!)



 ├── 📁 resource/



 ├── 📁 test/



 ├── 📄 package.xml



 ├── 📄 setup.cfg



 └── 📄 setup.py

📁 my_cpp_pkg/



 ├── 📁 include/



 ├── 📁 src/ (.cpp files go here!)



 ├── 📄 CMakeLists.txt



 └── 📄 package.xml

Build Instructions

setup.py: Contains the instructions for building and installing your Python nodes.

CMakeLists.txt: Contains instructions for compiling your C++ nodes and creating executables/libraries.

Dependencies

package.xml: Required for all ROS 2 packages. Holds metadata and package dependencies.

package.xml: Required for all ROS 2 packages. Holds metadata and package dependencies.

3.2 Client Libraries

Client libraries provide the APIs that allow you to write ROS 2 nodes and implement concepts like topics, services, and actions without needing to interact directly with the complex underlying communication middleware (like DDS).

The Core Architecture: rcl

In ROS 2, all client libraries are built on top of a common, foundational C API called the ROS Client Library (rcl). This structure means the core ROS 2 logic is implemented once in pure C, and other programming languages simply wrap around this rcl interface to access its features. This avoids the need to build client libraries from scratch for every language and ensures consistent behavior across your entire robotic system.

The Primary Libraries: rclpy and rclcpp

While the open-source community maintains libraries for languages like Rust (rclrs), Java (rcljava), C# (rcldotnet), and Node.js (rclnodejs), the two officially supported and most widely used client libraries in the ROS 2 Jazzy ecosystem are:

🐍 rclpy: The client library for Python. It is highly favored for rapid prototyping, scripting, and machine learning integration.

⚙️ rclcpp: The client library for C++. It is the standard for high-performance, real-time, and resource-intensive robotics applications.

💡 Note: ROS 2 is completely language-agnostic at the network level. A node written in Python (rclpy) can seamlessly communicate and share messages with a node written in C++ (rclcpp).

Relevant Files and Configuration

To use these client libraries in practice, you must declare them in your package's configuration files so the ROS 2 build system (colcon) knows to include them during compilation:

Language

File

Required Configuration

Python & C++

📄 package.xml

You must add <depend>rclpy</depend> or <depend>rclcpp</depend> to define the package dependencies.

C++ Only

📄 CMakeLists.txt

You must include find_package(rclcpp REQUIRED) to locate the library during the build process, and link it using ament_target_dependencies(your_node rclcpp).

3.3 Nodes

Concept Overview

A node is a fundamental component of a robotic system that performs a specific task, such as sensor data processing, actuation, or communication. Unlike ROS 1, which required a central "master" node to coordinate everything, ROS 2 nodes communicate peer-to-peer over the DDS middleware.

For an interactive walkthrough on nodes, refer to the [ROS 2 Jazzy Understanding Nodes Tutorial](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html).

There are three main types of nodes in ROS 2:

Standard Nodes: These run as independent processes with their own memory space.

Composable Nodes: These allow multiple nodes to be loaded into a single process (a container), enabling highly efficient zero-copy communication by sharing memory.

Lifecycle Nodes: These are managed nodes with a strict state machine (Unconfigured, Inactive, Active, Finalized) that gives you precise control over their startup, execution, and shutdown phases.

CLI Usage

The ROS 2 Command Line Interface (CLI) provides powerful tools to start and introspect your nodes:

ros2 run <package_name> <executable_name>: Starts a specific node executable from a package.

ros2 node list: Displays a list of all currently active nodes in your ROS 2 network.

ros2 node info <node_name>: Shows detailed information about a running node, including its active topics, services, and actions.

Programming Nodes: Python vs. C++

The recommended approach for writing nodes in ROS 2 is using Object-Oriented Programming (OOP). By inheriting from the base Node class, you gain access to all ROS 2 functionalities (like logging, timers, and communication interfaces).

Python (rclpy)

import rclpy
from rclpy.node import Node

class MyCustomNode(Node):
    def __init__(self):
        # Initialize the node with a specific name
        super().__init__("my_node_name")
        self.get_logger().info("Python Node Started!")

def main(args=None):
    rclpy.init(args=args)
    node = MyCustomNode()
    rclpy.spin(node) # Keeps the node alive to process callbacks
    rclpy.shutdown()

if __name__ == "__main__":
    main()


C++ (rclcpp)

#include "rclcpp/rclcpp.hpp"

class MyCustomNode : public rclcpp::Node 
{
public:
    // Initialize the node with a specific name
    MyCustomNode() : Node("my_node_name") 
    {
        RCLCPP_INFO(this->get_logger(), "C++ Node Started!");
    }
};

int main(int argc, char **argv)
{
    rclcpp::init(argc, argv);
    auto node = std::make_shared<MyCustomNode>();
    rclcpp::spin(node); // Keeps the node alive to process callbacks
    rclcpp::shutdown();
    return 0;
}


3.4 Topics

Concept Overview: The Radio Analogy 📻

Topics are used for unidirectional, continuous data streams between nodes. To understand how they work, imagine a radio broadcasting system:

The Publisher (Radio Transmitter): Sends out data on a specific frequency (e.g., 98.7 FM).

The Subscriber (Radio Receiver): Tunes into that specific frequency (98.7 FM) to listen to the broadcast.

The Topic (Frequency): The named channel over which the data is sent.

The Message / Interface (Signal Type): Both the transmitter and receiver must agree on the data type (e.g., they both must use an FM signal, not AM).

Topics are anonymous and many-to-many. A publisher doesn't know who is listening, and a subscriber doesn't know who is sending the data. You can have multiple publishers and multiple subscribers on the exact same topic.

Reference: [ROS 2 Jazzy Understanding Topics Tutorial](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html)

CLI Usage

You can interact with and debug topics directly from your terminal using the ros2 topic command:

ros2 topic list: Lists all currently active topics.

ros2 topic info <topic_name>: Shows the message type and the number of publishers/subscribers.

ros2 topic echo <topic_name>: Prints the data being published to the topic in real-time.

ros2 topic pub <topic_name> <msg_type> '<args>': Manually publishes data to a topic from the terminal.

Programming Topics: Python vs. C++

When writing your nodes, you will use the client libraries to create publishers and subscribers. Here is how you initialize them inside your node's constructor:

Feature

Python (rclpy) 🐍

C++ (rclcpp) ⚙️

Import / Include

from std_msgs.msg import String

#include "std_msgs/msg/string.hpp"

Create Publisher

self.pub = self.create_publisher(String, "topic_name", 10)

pub_ = this->create_publisher<std_msgs::msg::String>("topic_name", 10);

Publish Data

msg = String()



msg.data = "Hello"



self.pub.publish(msg)

auto msg = std_msgs::msg::String();



msg.data = "Hello";



pub_->publish(msg);

Create Subscriber

self.sub = self.create_subscription(String, "topic_name", self.callback, 10)

sub_ = this->create_subscription<std_msgs::msg::String>("topic_name", 10, std::bind(&MyNode::callback, this, _1));

💡 Note: The 10 in the publisher/subscriber creation refers to the Queue Size (Quality of Service). It buffers messages if they are being published faster than they can be processed.

3.5 Services (Client/Server)

Concept Overview: The Weather Service Analogy ☁️

While topics are great for continuous data streams, they aren't ideal for quick, on-demand tasks. This is where Services come in, using a call-and-response model.

Imagine querying an online weather service:

The Client: Your computer sends a Request (e.g., your current location).

The Server: The weather application processes your location and sends back a Response (e.g., the current temperature).

Unlike topics, a service can have multiple clients, but only one server can exist for a specific service name. The interface for a service is divided into two parts (request and response), separated by three dashes (---) in its definition file.

Reference: [ROS 2 Jazzy Understanding Services Tutorial](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Services/Understanding-ROS2-Services.html)

CLI Usage

You can interact with services directly from your terminal using the ros2 service command:

ros2 service list: Lists all currently active services in the network.

ros2 service type <service_name>: Shows the interface type used by the service.

ros2 service call <service_name> <interface_name> "<request_in_json>": Acts as a client to send a request directly from the terminal and prints the response.

Programming Services: Python vs. C++

Here is how you implement service servers (to provide a service) and service clients (to call a service) inside your nodes:

Feature

Python (rclpy) 🐍

C++ (rclcpp) ⚙️

Create Server

self.create_service(SrvType, "name", self.callback)

this->create_service<SrvType>("name", std::bind(&Node::cb, this, _1, _2));

Server Callback

Receives request and response. Modifies the response and returns it: return response.

Receives request and response pointers. Modifies response directly; returns void.

Create Client

self.client = self.create_client(SrvType, "name")

client_ = this->create_client<SrvType>("name");

Send Request

self.client.call_async(request)

client_->async_send_request(request, std::bind(...));

💡 Note: When sending a request from a client, it is crucial to use asynchronous calls (call_async or async_send_request). If you block the execution to wait for a response synchronously, the node cannot spin, meaning it cannot process the incoming response, leading to a deadlock.

3.6 Actions

Concept Overview: The Long-Running Task ⏳

While services are great for quick computations, they fall short when a task takes a long time to complete (e.g., a robot navigating to a distant room or downloading a large file). If you used a service for this, the client would be stuck waiting blindly with no idea of the progress, and no way to cancel the operation.

Actions solve this by introducing a more complex, non-blocking client-server relationship composed of three main parts:

Goal: The client sends a request to initiate the task (e.g., "Move to coordinate X, Y").

Feedback: The server sends continuous updates while executing the task (e.g., "Current distance to target: 2 meters").

Result: The final outcome sent by the server once the task is successfully completed, aborted, or canceled.

Because actions are designed for long-running tasks, they also feature a Cancel Mechanism, allowing the client to request a stop mid-execution. Under the hood, actions actually combine the previous two concepts: the Goal and Cancel mechanisms operate using Services, while the Feedback operates using Topics.

Reference: [ROS 2 Jazzy Understanding Actions Tutorial](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Actions/Understanding-ROS2-Actions.html)

CLI Usage

You can manage and monitor actions from the terminal just like topics and services:

ros2 action list: Lists all currently active actions.

ros2 action info <action_name> -t: Shows the servers and clients associated with an action, along with the interface type.

ros2 action send_goal <action_name> <action_type> "<goal_in_json>": Sends a goal to an action server. Appending --feedback to this command will also print the live feedback to your terminal.

Programming Actions: Python vs. C++

Actions require importing specific action libraries (rclpy.action for Python and rclcpp_action for C++). Because of the feedback and cancel mechanisms, the code involves more callbacks than standard services.

Feature

Python (rclpy) 🐍

C++ (rclcpp) ⚙️

Action Server

ActionServer(self, ActionType, 'name', execute_callback=...)

rclcpp_action::create_server<ActionType>(this, "name", goal_cb, cancel_cb, execute_cb);

Execution Callback

Handles the long-running loop. Publishes feedback via goal_handle.publish_feedback(). Returns the result.

Handles the long-running loop. Publishes feedback via goal_handle->publish_feedback(). Sets the result with goal_handle->succeed(result).

Action Client

ActionClient(self, ActionType, 'name')

rclcpp_action::create_client<ActionType>(this, "name");

Send Goal

client.send_goal_async(goal).add_done_callback(...)

client_->async_send_goal(goal, options); (where options binds the feedback and result callbacks)

3.7 Parameters

Concept Overview: Making Nodes Dynamic 🎛️

Parameters are configuration settings that can be provided to a node at runtime. Instead of hardcoding values (like a camera port, a publishing rate, or a robot's speed limit), parameters allow you to reuse the exact same code for different situations without recompiling.

A parameter is defined by a name and a data type (e.g., booleans, integers, floats, strings, and arrays). Parameter values are specific to the node; if the node is terminated, its parameter values are destroyed with it.

Reference: [ROS 2 Jazzy Understanding Parameters Tutorial](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Parameters/Understanding-ROS2-Parameters.html)

CLI Usage

You can query and modify parameters on the fly using the ros2 param tool:

ros2 param list: Lists all parameters for currently running nodes.

ros2 param get <node_name> <param_name>: Gets the current value of a parameter.

ros2 param set <node_name> <param_name> <value>: Dynamically changes a parameter's value while the node is running.

ros2 param dump <node_name>: Exports the node's current parameters into a format ready to be saved as a YAML file.

Programming Parameters: Python vs. C++

To use a parameter, you must first declare it in the node's constructor (usually providing a default value, which implicitly sets its data type), and then retrieve its value.

Feature

Python (rclpy) 🐍

C++ (rclcpp) ⚙️

Declare Parameter

self.declare_parameter("my_param", 2)

this->declare_parameter("my_param", 2);

Read Value

val = self.get_parameter("my_param").value

int val = this->get_parameter("my_param").as_int();

Loading Parameters from YAML Files 📄

Passing parameters one by one via the command line (e.g., ros2 run my_pkg my_node --ros-args -p my_param:=3) works for small tests, but real robots require hundreds of parameters. We manage this efficiently using YAML files.

A typical YAML parameter file looks like this:

/my_node_name:
  ros__parameters:
    my_param: 3
    publish_period: 0.5


You can load this file at runtime using the --params-file flag:

ros2 run my_pkg my_node --ros-args --params-file ~/my_params.yaml


3.8 Launch

Concept Overview: Starting Everything at Once 🚀

As your ROS 2 application grows, opening a new terminal to start every single node and manually passing parameters becomes impossible. Launch files solve this problem by allowing you to start multiple nodes, configure parameters, remap topics, and organize namespaces all from a single file and a single command.

In ROS 2, launch files can be written in Python, XML, or YAML.

Python (.launch.py) is the default and provides immense flexibility for complex logic.

XML (.launch.xml) is highly recommended for standard use cases because it is significantly simpler, cleaner, and requires much less code than its Python equivalent.

Reference: [ROS 2 Jazzy Launch System Tutorial](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Launch/Launch-Main.html)

💡 Best Practice: Do not put launch files inside the packages that contain your node source code. Instead, create a dedicated package ending in _bringup (e.g., my_robot_bringup) specifically to hold your launch files and YAML parameter configurations.

CLI Usage

To execute a launch file, use the ros2 launch command:

ros2 launch <package_name> <launch_file_name><html>
<body>
<!--StartFragment--><h1 data-pm-slice="1 1 []">Chapter 3.0 BASIC CONCEPTS of ROS 2</h1><p><strong>📚 Essential Companion Resource:</strong>
As you work through these fundamental concepts, it is highly recommended to bookmark and follow along with the <a href="https://docs.ros.org/en/jazzy/Tutorials.html" title="null">Official ROS 2 Jazzy Tutorials Website</a>. The official documentation provides up-to-date, step-by-step interactive guides specifically tailored for the <strong>Jazzy Jalisco</strong> distribution, ensuring your environment and commands are perfectly aligned.</p><h2>3.1 File System</h2><p>In ROS 2, your robotics application lives inside a <strong>workspace</strong> (e.g., <code>ros2_ws</code>). When you build this workspace, ROS 2 generates a specific folder structure to manage your code, executables, and logs:</p><ul><li><p><strong><code>src/</code></strong>: The core of your workspace. This is where you create your ROS 2 packages and write your source code.</p></li><li><p><strong><code>build/</code></strong>: Contains intermediate files used by the system during the compilation process.</p></li><li><p><strong><code>install/</code></strong>: Holds the final built executables and setup scripts (like <code>setup.bash</code>). You must source this directory to make your newly built nodes accessible in your terminal. <em>(For Jazzy, you generally source <code>/opt/ros/jazzy/setup.bash</code> globally, and <code>install/setup.bash</code> for your local workspace).</em></p></li><li><p><strong><code>log/</code></strong>: Stores logging information from the build process, which is incredibly useful for debugging compilation errors.</p></li></ul><h3>Creating a Package: Python vs. C++</h3><p>Every node you create must live inside a package. To create a package, navigate to your <code>src</code> directory and use the <code>ros2 pkg create</code> command, specifying the build type (<code>ament_python</code> for Python, <code>ament_cmake</code> for C++).</p><p>Here is a side-by-side comparison of how to create and structure both types of packages:</p>
Feature | Python Package 🐍 | C++ Package ⚙️
-- | -- | --
Creation Command | ros2 pkg create my_py_pkg --build-type ament_python --dependencies rclpy | ros2 pkg create my_cpp_pkg --build-type ament_cmake --dependencies rclcpp
Build System | ament_python | ament_cmake
Folder Structure | 📁 my_py_pkg/ ├── 📁 my_py_pkg/ (Python scripts go here!) ├── 📁 resource/ ├── 📁 test/ ├── 📄 package.xml ├── 📄 setup.cfg └── 📄 setup.py | 📁 my_cpp_pkg/ ├── 📁 include/ ├── 📁 src/ (.cpp files go here!) ├── 📄 CMakeLists.txt └── 📄 package.xml
Build Instructions | setup.py: Contains the instructions for building and installing your Python nodes. | CMakeLists.txt: Contains instructions for compiling your C++ nodes and creating executables/libraries.
Dependencies | package.xml: Required for all ROS 2 packages. Holds metadata and package dependencies. | package.xml: Required for all ROS 2 packages. Holds metadata and package dependencies.

<h3>Loading Parameters from YAML Files 📄</h3><p>Passing parameters one by one via the command line (e.g., <code>ros2 run my_pkg my_node --ros-args -p my_param:=3</code>) works for small tests, but real robots require hundreds of parameters. We manage this efficiently using <strong>YAML files</strong>.</p><p>A typical YAML parameter file looks like this:</p><pre><code>/my_node_name:
  ros__parameters:
    my_param: 3
    publish_period: 0.5
</code></pre><p>You can load this file at runtime using the <code>--params-file</code> flag:</p><pre><code>ros2 run my_pkg my_node --ros-args --params-file ~/my_params.yaml
</code></pre><h2>3.8 Launch</h2><h3>Concept Overview: Starting Everything at Once 🚀</h3><p>As your ROS 2 application grows, opening a new terminal to start every single node and manually passing parameters becomes impossible. <strong>Launch files</strong> solve this problem by allowing you to start multiple nodes, configure parameters, remap topics, and organize namespaces all from a single file and a single command.</p><p>In ROS 2, launch files can be written in Python, XML, or YAML.</p><ul><li><p><strong>Python (<code>.launch.py</code>)</strong> is the default and provides immense flexibility for complex logic.</p></li><li><p><strong>XML (<code>.launch.xml</code>)</strong> is highly recommended for standard use cases because it is significantly simpler, cleaner, and requires much less code than its Python equivalent.</p></li></ul><p><em>Reference: </em><a href="https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Launch/Launch-Main.html" title="null"><em>ROS 2 Jazzy Launch System Tutorial</em></a></p><blockquote><p><strong>💡 Best Practice:</strong> Do not put launch files inside the packages that contain your node source code. Instead, create a dedicated package ending in <code>_bringup</code> (e.g., <code>my_robot_bringup</code>) specifically to hold your launch files and YAML parameter configurations.</p></blockquote><h3>CLI Usage</h3><p>To execute a launch file, use the <code>ros2 launch</code> command:</p><pre><code>ros2 launch &lt;package_name&gt; &lt;launch_file_name&gt;
</code></pre><!--EndFragment-->
</body>
</html>Chapter 3.0 BASIC CONCEPTS of ROS 2

📚 Essential Companion Resource:
As you work through these fundamental concepts, it is highly recommended to bookmark and follow along with the [Official ROS 2 Jazzy Tutorials Website](https://docs.ros.org/en/jazzy/Tutorials.html). The official documentation provides up-to-date, step-by-step interactive guides specifically tailored for the Jazzy Jalisco distribution, ensuring your environment and commands are perfectly aligned.

3.1 File System

In ROS 2, your robotics application lives inside a workspace (e.g., ros2_ws). When you build this workspace, ROS 2 generates a specific folder structure to manage your code, executables, and logs:

src/: The core of your workspace. This is where you create your ROS 2 packages and write your source code.

build/: Contains intermediate files used by the system during the compilation process.

install/: Holds the final built executables and setup scripts (like setup.bash). You must source this directory to make your newly built nodes accessible in your terminal. (For Jazzy, you generally source /opt/ros/jazzy/setup.bash globally, and install/setup.bash for your local workspace).

log/: Stores logging information from the build process, which is incredibly useful for debugging compilation errors.

Creating a Package: Python vs. C++

Every node you create must live inside a package. To create a package, navigate to your src directory and use the ros2 pkg create command, specifying the build type (ament_python for Python, ament_cmake for C++).

Here is a side-by-side comparison of how to create and structure both types of packages:

Feature

Python Package 🐍

C++ Package ⚙️

Creation Command

ros2 pkg create my_py_pkg --build-type ament_python --dependencies rclpy

ros2 pkg create my_cpp_pkg --build-type ament_cmake --dependencies rclcpp

Build System

ament_python

ament_cmake

Folder Structure

📁 my_py_pkg/



 ├── 📁 my_py_pkg/ (Python scripts go here!)



 ├── 📁 resource/



 ├── 📁 test/



 ├── 📄 package.xml



 ├── 📄 setup.cfg



 └── 📄 setup.py

📁 my_cpp_pkg/



 ├── 📁 include/



 ├── 📁 src/ (.cpp files go here!)



 ├── 📄 CMakeLists.txt



 └── 📄 package.xml

Build Instructions

setup.py: Contains the instructions for building and installing your Python nodes.

CMakeLists.txt: Contains instructions for compiling your C++ nodes and creating executables/libraries.

Dependencies

package.xml: Required for all ROS 2 packages. Holds metadata and package dependencies.

package.xml: Required for all ROS 2 packages. Holds metadata and package dependencies.

3.2 Client Libraries

Client libraries provide the APIs that allow you to write ROS 2 nodes and implement concepts like topics, services, and actions without needing to interact directly with the complex underlying communication middleware (like DDS).

The Core Architecture: rcl

In ROS 2, all client libraries are built on top of a common, foundational C API called the ROS Client Library (rcl). This structure means the core ROS 2 logic is implemented once in pure C, and other programming languages simply wrap around this rcl interface to access its features. This avoids the need to build client libraries from scratch for every language and ensures consistent behavior across your entire robotic system.

The Primary Libraries: rclpy and rclcpp

While the open-source community maintains libraries for languages like Rust (rclrs), Java (rcljava), C# (rcldotnet), and Node.js (rclnodejs), the two officially supported and most widely used client libraries in the ROS 2 Jazzy ecosystem are:

🐍 rclpy: The client library for Python. It is highly favored for rapid prototyping, scripting, and machine learning integration.

⚙️ rclcpp: The client library for C++. It is the standard for high-performance, real-time, and resource-intensive robotics applications.

💡 Note: ROS 2 is completely language-agnostic at the network level. A node written in Python (rclpy) can seamlessly communicate and share messages with a node written in C++ (rclcpp).

Relevant Files and Configuration

To use these client libraries in practice, you must declare them in your package's configuration files so the ROS 2 build system (colcon) knows to include them during compilation:

Language

File

Required Configuration

Python & C++

📄 package.xml

You must add <depend>rclpy</depend> or <depend>rclcpp</depend> to define the package dependencies.

C++ Only

📄 CMakeLists.txt

You must include find_package(rclcpp REQUIRED) to locate the library during the build process, and link it using ament_target_dependencies(your_node rclcpp).

3.3 Nodes

Concept Overview

A node is a fundamental component of a robotic system that performs a specific task, such as sensor data processing, actuation, or communication. Unlike ROS 1, which required a central "master" node to coordinate everything, ROS 2 nodes communicate peer-to-peer over the DDS middleware.

For an interactive walkthrough on nodes, refer to the [ROS 2 Jazzy Understanding Nodes Tutorial](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html).

There are three main types of nodes in ROS 2:

Standard Nodes: These run as independent processes with their own memory space.

Composable Nodes: These allow multiple nodes to be loaded into a single process (a container), enabling highly efficient zero-copy communication by sharing memory.

Lifecycle Nodes: These are managed nodes with a strict state machine (Unconfigured, Inactive, Active, Finalized) that gives you precise control over their startup, execution, and shutdown phases.

CLI Usage

The ROS 2 Command Line Interface (CLI) provides powerful tools to start and introspect your nodes:

ros2 run <package_name> <executable_name>: Starts a specific node executable from a package.

ros2 node list: Displays a list of all currently active nodes in your ROS 2 network.

ros2 node info <node_name>: Shows detailed information about a running node, including its active topics, services, and actions.

Programming Nodes: Python vs. C++

The recommended approach for writing nodes in ROS 2 is using Object-Oriented Programming (OOP). By inheriting from the base Node class, you gain access to all ROS 2 functionalities (like logging, timers, and communication interfaces).

Python (rclpy)

import rclpy
from rclpy.node import Node

class MyCustomNode(Node):
    def __init__(self):
        # Initialize the node with a specific name
        super().__init__("my_node_name")
        self.get_logger().info("Python Node Started!")

def main(args=None):
    rclpy.init(args=args)
    node = MyCustomNode()
    rclpy.spin(node) # Keeps the node alive to process callbacks
    rclpy.shutdown()

if __name__ == "__main__":
    main()


C++ (rclcpp)

#include "rclcpp/rclcpp.hpp"

class MyCustomNode : public rclcpp::Node 
{
public:
    // Initialize the node with a specific name
    MyCustomNode() : Node("my_node_name") 
    {
        RCLCPP_INFO(this->get_logger(), "C++ Node Started!");
    }
};

int main(int argc, char **argv)
{
    rclcpp::init(argc, argv);
    auto node = std::make_shared<MyCustomNode>();
    rclcpp::spin(node); // Keeps the node alive to process callbacks
    rclcpp::shutdown();
    return 0;
}


3.4 Topics

Concept Overview: The Radio Analogy 📻

Topics are used for unidirectional, continuous data streams between nodes. To understand how they work, imagine a radio broadcasting system:

The Publisher (Radio Transmitter): Sends out data on a specific frequency (e.g., 98.7 FM).

The Subscriber (Radio Receiver): Tunes into that specific frequency (98.7 FM) to listen to the broadcast.

The Topic (Frequency): The named channel over which the data is sent.

The Message / Interface (Signal Type): Both the transmitter and receiver must agree on the data type (e.g., they both must use an FM signal, not AM).

Topics are anonymous and many-to-many. A publisher doesn't know who is listening, and a subscriber doesn't know who is sending the data. You can have multiple publishers and multiple subscribers on the exact same topic.

Reference: [ROS 2 Jazzy Understanding Topics Tutorial](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html)

CLI Usage

You can interact with and debug topics directly from your terminal using the ros2 topic command:

ros2 topic list: Lists all currently active topics.

ros2 topic info <topic_name>: Shows the message type and the number of publishers/subscribers.

ros2 topic echo <topic_name>: Prints the data being published to the topic in real-time.

ros2 topic pub <topic_name> <msg_type> '<args>': Manually publishes data to a topic from the terminal.

Programming Topics: Python vs. C++

When writing your nodes, you will use the client libraries to create publishers and subscribers. Here is how you initialize them inside your node's constructor:

Feature

Python (rclpy) 🐍

C++ (rclcpp) ⚙️

Import / Include

from std_msgs.msg import String

#include "std_msgs/msg/string.hpp"

Create Publisher

self.pub = self.create_publisher(String, "topic_name", 10)

pub_ = this->create_publisher<std_msgs::msg::String>("topic_name", 10);

Publish Data

msg = String()



msg.data = "Hello"



self.pub.publish(msg)

auto msg = std_msgs::msg::String();



msg.data = "Hello";



pub_->publish(msg);

Create Subscriber

self.sub = self.create_subscription(String, "topic_name", self.callback, 10)

sub_ = this->create_subscription<std_msgs::msg::String>("topic_name", 10, std::bind(&MyNode::callback, this, _1));

💡 Note: The 10 in the publisher/subscriber creation refers to the Queue Size (Quality of Service). It buffers messages if they are being published faster than they can be processed.

3.5 Services (Client/Server)

Concept Overview: The Weather Service Analogy ☁️

While topics are great for continuous data streams, they aren't ideal for quick, on-demand tasks. This is where Services come in, using a call-and-response model.

Imagine querying an online weather service:

The Client: Your computer sends a Request (e.g., your current location).

The Server: The weather application processes your location and sends back a Response (e.g., the current temperature).

Unlike topics, a service can have multiple clients, but only one server can exist for a specific service name. The interface for a service is divided into two parts (request and response), separated by three dashes (---) in its definition file.

Reference: [ROS 2 Jazzy Understanding Services Tutorial](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Services/Understanding-ROS2-Services.html)

CLI Usage

You can interact with services directly from your terminal using the ros2 service command:

ros2 service list: Lists all currently active services in the network.

ros2 service type <service_name>: Shows the interface type used by the service.

ros2 service call <service_name> <interface_name> "<request_in_json>": Acts as a client to send a request directly from the terminal and prints the response.

Programming Services: Python vs. C++

Here is how you implement service servers (to provide a service) and service clients (to call a service) inside your nodes:

Feature

Python (rclpy) 🐍

C++ (rclcpp) ⚙️

Create Server

self.create_service(SrvType, "name", self.callback)

this->create_service<SrvType>("name", std::bind(&Node::cb, this, _1, _2));

Server Callback

Receives request and response. Modifies the response and returns it: return response.

Receives request and response pointers. Modifies response directly; returns void.

Create Client

self.client = self.create_client(SrvType, "name")

client_ = this->create_client<SrvType>("name");

Send Request

self.client.call_async(request)

client_->async_send_request(request, std::bind(...));

💡 Note: When sending a request from a client, it is crucial to use asynchronous calls (call_async or async_send_request). If you block the execution to wait for a response synchronously, the node cannot spin, meaning it cannot process the incoming response, leading to a deadlock.

3.6 Actions

Concept Overview: The Long-Running Task ⏳

While services are great for quick computations, they fall short when a task takes a long time to complete (e.g., a robot navigating to a distant room or downloading a large file). If you used a service for this, the client would be stuck waiting blindly with no idea of the progress, and no way to cancel the operation.

Actions solve this by introducing a more complex, non-blocking client-server relationship composed of three main parts:

Goal: The client sends a request to initiate the task (e.g., "Move to coordinate X, Y").

Feedback: The server sends continuous updates while executing the task (e.g., "Current distance to target: 2 meters").

Result: The final outcome sent by the server once the task is successfully completed, aborted, or canceled.

Because actions are designed for long-running tasks, they also feature a Cancel Mechanism, allowing the client to request a stop mid-execution. Under the hood, actions actually combine the previous two concepts: the Goal and Cancel mechanisms operate using Services, while the Feedback operates using Topics.

Reference: [ROS 2 Jazzy Understanding Actions Tutorial](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Actions/Understanding-ROS2-Actions.html)

CLI Usage

You can manage and monitor actions from the terminal just like topics and services:

ros2 action list: Lists all currently active actions.

ros2 action info <action_name> -t: Shows the servers and clients associated with an action, along with the interface type.

ros2 action send_goal <action_name> <action_type> "<goal_in_json>": Sends a goal to an action server. Appending --feedback to this command will also print the live feedback to your terminal.

Programming Actions: Python vs. C++

Actions require importing specific action libraries (rclpy.action for Python and rclcpp_action for C++). Because of the feedback and cancel mechanisms, the code involves more callbacks than standard services.

Feature

Python (rclpy) 🐍

C++ (rclcpp) ⚙️

Action Server

ActionServer(self, ActionType, 'name', execute_callback=...)

rclcpp_action::create_server<ActionType>(this, "name", goal_cb, cancel_cb, execute_cb);

Execution Callback

Handles the long-running loop. Publishes feedback via goal_handle.publish_feedback(). Returns the result.

Handles the long-running loop. Publishes feedback via goal_handle->publish_feedback(). Sets the result with goal_handle->succeed(result).

Action Client

ActionClient(self, ActionType, 'name')

rclcpp_action::create_client<ActionType>(this, "name");

Send Goal

client.send_goal_async(goal).add_done_callback(...)

client_->async_send_goal(goal, options); (where options binds the feedback and result callbacks)

3.7 Parameters

Concept Overview: Making Nodes Dynamic 🎛️

Parameters are configuration settings that can be provided to a node at runtime. Instead of hardcoding values (like a camera port, a publishing rate, or a robot's speed limit), parameters allow you to reuse the exact same code for different situations without recompiling.

A parameter is defined by a name and a data type (e.g., booleans, integers, floats, strings, and arrays). Parameter values are specific to the node; if the node is terminated, its parameter values are destroyed with it.

Reference: [ROS 2 Jazzy Understanding Parameters Tutorial](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Parameters/Understanding-ROS2-Parameters.html)

CLI Usage

You can query and modify parameters on the fly using the ros2 param tool:

ros2 param list: Lists all parameters for currently running nodes.

ros2 param get <node_name> <param_name>: Gets the current value of a parameter.

ros2 param set <node_name> <param_name> <value>: Dynamically changes a parameter's value while the node is running.

ros2 param dump <node_name>: Exports the node's current parameters into a format ready to be saved as a YAML file.

Programming Parameters: Python vs. C++

To use a parameter, you must first declare it in the node's constructor (usually providing a default value, which implicitly sets its data type), and then retrieve its value.

Feature

Python (rclpy) 🐍

C++ (rclcpp) ⚙️

Declare Parameter

self.declare_parameter("my_param", 2)

this->declare_parameter("my_param", 2);

Read Value

val = self.get_parameter("my_param").value

int val = this->get_parameter("my_param").as_int();

Loading Parameters from YAML Files 📄

Passing parameters one by one via the command line (e.g., ros2 run my_pkg my_node --ros-args -p my_param:=3) works for small tests, but real robots require hundreds of parameters. We manage this efficiently using YAML files.

A typical YAML parameter file looks like this:

/my_node_name:
  ros__parameters:
    my_param: 3
    publish_period: 0.5


You can load this file at runtime using the --params-file flag:

ros2 run my_pkg my_node --ros-args --params-file ~/my_params.yaml


3.8 Launch

Concept Overview: Starting Everything at Once 🚀

As your ROS 2 application grows, opening a new terminal to start every single node and manually passing parameters becomes impossible. Launch files solve this problem by allowing you to start multiple nodes, configure parameters, remap topics, and organize namespaces all from a single file and a single command.

In ROS 2, launch files can be written in Python, XML, or YAML.

Python (.launch.py) is the default and provides immense flexibility for complex logic.

XML (.launch.xml) is highly recommended for standard use cases because it is significantly simpler, cleaner, and requires much less code than its Python equivalent.

Reference: [ROS 2 Jazzy Launch System Tutorial](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Launch/Launch-Main.html)

💡 Best Practice: Do not put launch files inside the packages that contain your node source code. Instead, create a dedicated package ending in _bringup (e.g., my_robot_bringup) specifically to hold your launch files and YAML parameter configurations.

CLI Usage

To execute a launch file, use the ros2 launch command:

ros2 launch <package_name> <launch_file_name>