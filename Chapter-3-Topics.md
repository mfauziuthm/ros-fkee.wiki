# 📖 Chapter 3: Nodes, Topics, and Messages (Publisher/Subscriber)

## 1. The ROS 2 Computation Graph
Before looking at individual components, we need to understand how a ROS 2 system operates as a whole. A running ROS 2 system is essentially a peer-to-peer network called the **Computation Graph**.

![Diagram of a ROS 2 Computation Graph showing multiple nodes connected by topics](insert_link_to_computation_graph_diagram_here.png)
*(Figure 3.1: The Computation Graph. The circles are Nodes, and the arrows connecting them are Topics.)*

In this graph:
* You can have dozens or even hundreds of independent programs running simultaneously.
* These programs are distributed. They can be running on the same computer, or across multiple computers (e.g., a Raspberry Pi on the robot and a laptop on your desk) connected to the same Wi-Fi network.

## 2. Nodes: The Workers 🤖
A **Node** is a single, executable program that performs a highly specific task. 

In robotics, we follow the "single responsibility principle." You should never write one giant script that runs your entire robot. Instead, you break it down:
* Node 1: Reads data from the laser scanner.
* Node 2: Processes the laser data to look for obstacles.
* Node 3: Calculates the wheel speeds to avoid the obstacle.
* Node 4: Sends the electrical signals to the physical motors.

**Why do we do this?** Fault tolerance. If the laser scanner node crashes, the rest of the robot's software keeps running safely. You just restart the broken node.

### Useful Node CLI Commands:
You can inspect running nodes directly from your Ubuntu terminal:
* `ros2 node list`: Shows the names of all currently running nodes.
* `ros2 node info <node_name>`: Shows everything about a specific node (what it is publishing, subscribing to, and its services).

## 3. Topics: The Information Highways 🛣️
Nodes are completely independent. They don't know that other nodes exist. So, how does the obstacle detection node get data from the laser scanner node? Through a **Topic**.

A Topic is a named channel (a bus) over which nodes exchange messages. 
* Topics use a **Publish/Subscribe** model.
* **Many-to-Many:** One topic can have multiple nodes publishing to it, and multiple nodes subscribing to it simultaneously.
* **Asynchronous:** Data is streamed continuously. The publisher doesn't wait for a reply; it just broadcasts the data out to the network.

![Diagram showing the Publisher/Subscriber relationship over a Topic](insert_link_to_pub_sub_diagram_here.png)
*(Figure 3.2: A Publisher node sends data to a Topic, and a Subscriber node reads data from that same Topic. They are connected only by the Topic name.)*

### Useful Topic CLI Commands:
* `ros2 topic list`: Shows all active topics in the network.
* `ros2 topic echo <topic_name>`: Prints the live data traveling across that topic right into your terminal.
* `ros2 topic hz <topic_name>`: Shows how fast (in Hertz) messages are being published to the topic.

## 4. Messages: The Language ✉️
If a Topic is the highway, the **Message** is the car traveling on it. 

ROS 2 is strictly typed. A topic can only carry *one specific type* of message. This ensures that a node expecting a simple integer doesn't accidentally receive a complex 3D image.

Standard message types are categorized into packages. Some common ones include:
* `std_msgs/String`: A basic text string (e.g., "Hello World").
* `std_msgs/Int32`: A standard integer.
* `sensor_msgs/Image`: An array of pixels from a camera.
* `geometry_msgs/Twist`: Linear and angular velocity commands (used to make robots drive).

### Useful Message CLI Commands:
* `ros2 interface show <message_type>`: Displays the internal structure of a message. 
*(Example: `ros2 interface show geometry_msgs/msg/Twist` will show you the exact variables you need to fill out to move a robot).*

## 5. The Publisher/Subscriber Paradigm in Action
Let's put it all together with a classic robotics example: **Teleoperation (Driving a Robot).**

1. You run a `teleop_keyboard` **Node** on your laptop.
2. Every time you press the 'W' key, this node creates a `geometry_msgs/Twist` **Message** (setting linear speed to 1.0 m/s).
3. The keyboard node acts as a **Publisher** and sends this message to a **Topic** named `/cmd_vel` (Command Velocity).
4. On the robot, a `motor_controller` **Node** acts as a **Subscriber**. It is constantly listening to the `/cmd_vel` topic.
5. When the message arrives, the motor controller reads the 1.0 m/s value and turns the physical wheels.

Because of this modular design, if you want to replace human control with an AI navigation algorithm, you don't have to touch the motor code! You just turn off the keyboard node, and turn on the AI node, ensuring it publishes to the exact same `/cmd_vel` topic.