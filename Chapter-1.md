# 📖 Introduction to ROS

## 🎯 1.1 The Landscape & Motivation
**The Pre-ROS Era: Reinventing the Wheel:** 
Historically, robotics software was written from scratch for every new robot. A team building a robotic arm would have to write their own hardware drivers, kinematic solvers, and communication protocols. This "reinventing the wheel" approach was expensive, slow, and severely limited collaboration. To illustrate the fragmented state of robotics software before ROS, consider this comic from IEEE Spectrum:

![How Robotics Research Keeps Reinventing the Wheel](https://spectrum.ieee.org/media-library/how-robotics-research-keeps-reinventing-the-wheel.png?id=25584268)

> This image humorously captures how researchers repeatedly built custom wheels, sensors, and software stacks—highlighting the need for a shared framework like ROS. 🔗 [Read the full article: The Origin Story of ROS, the Linux of Robotics – IEEE Spectrum](https://spectrum.ieee.org/the-origin-story-of-ros-the-linux-of-robotics)


**The Software Bottleneck:** 
Modern robotics requires a standardized framework. Robots are no longer just mechanical systems; they are complex networks of sensors (LiDAR, cameras), actuators, and heavy computational algorithms (AI, SLAM) that need to talk to each other in real-time.

## 💻 1.2 What is a "Robot Operating System"? 
Despite its name, ROS is **not** a traditional operating system like Windows or Ubuntu. It is a **middleware** that sits *on top* of a traditional OS. 

| Feature | 🖥️ General OS (e.g., Ubuntu Linux) | 🤖 Middleware (e.g., ROS 2) |
| :--- | :--- | :--- |
| **Primary Job** | Manages physical hardware. | Manages software communication. |
| **Resource Control** | Allocates RAM, schedules CPU time. | Passes messages between nodes. |

ROS provides four main things to roboticists:
1. **🚰 Plumbing (Communication):** A framework for different parts of a robot's software to pass messages to each other easily.
2. **🛠️ Tools:** Graphical tools for debugging and visualizing sensor data (like RViz).
3. **⚙️ Capabilities:** Pre-written algorithms for common robotics tasks like navigation and mapping.
4. **🌍 Ecosystem:** A massive global community sharing code via modular "packages."

## 🕰️ 1.3 The Paradigm Shift: ROS 1 vs. ROS 2
ROS 1 became the academic standard, but it relied on a single centralized "Master" node. If this master crashed, the entire robot failed. ROS 2 was built from the ground up for industrial deployment using a decentralized architecture.

**Key Differences:**
| Feature | ROS 1 | ROS 2 |
| :--- | :--- | :--- |
| **Architecture** | Centralized (Master Node) | Decentralized (Auto-discovery) |
| **Communication** | Custom TCP/UDP protocols | **DDS (Data Distribution Service)** |
| **Real-Time** | Poor | Designed for strict real-time control |
| **Microcontrollers**| Required messy custom bridges | Native support via **micro-ROS** |

**Understanding DDS (Data Distribution Service):**
DDS is an industry standard used in aerospace and military systems. It operates on a Publish/Subscribe model but adds **Quality of Service (QoS)** settings. For example, a camera feed might use "Best Effort" QoS (dropping a frame is okay to keep latency low), while a critical stop command uses "Reliable" QoS (the message *must* be delivered).

## 🥞 1.4 The ROS 2 Architecture Stack
To understand how your code interacts with the hardware, visualize ROS 2 as a stack of four distinct layers from the bottom up:
1. **🖥️ OS Layer:** The foundation (Ubuntu Linux 24.04). It manages the physical computer hardware.
2. **🌐 RMW (ROS Middleware Layer):** The networking engine where DDS lives, handling message delivery invisibly.
3. **📚 RCL (ROS Client Library):** The translator providing standard programming commands (`rclpy` for Python, `rclcpp` for C++).
4. **🤖 User Code:** The top layer where you work, containing your customized robotics applications.

![ROS 2 Architecture](https://github.com/mfauziuthm/ros-fkee/blob/main/Figure/ROS2%20Architecture.png)
*Figure: ROS 2 layered architecture[^1]*

[^1]: Francisco Martín Rico. (2023). *A Concise Introduction to Robot Programming with ROS2*. CRC Press. Retrieved from ROS 2 follows a layered architecture[^1].

[^1]: Francisco Martín Rico. (2023). *A Concise Introduction to Robot Programming with ROS2*. CRC Press. Retrieved from [GitHub](https://github.com/fmrico/book_ros2)

## 🧩 1.5 High-Level Core Concepts
ROS operates as a computation graph—a peer-to-peer network of independent programs:
* **📱 Nodes:** A single, executable program performing a specific task (e.g., one node reads laser data, another controls motors).
* **🛣️ Topics:** The "named buses" or channels over which Nodes exchange data.
* **✉️ Messages:** The actual data structure being transmitted (e.g., an integer or a 3D point cloud).
* **🗣️ Publishers & Subscribers:** A node *publishes* data to a topic, and other nodes *subscribe* to listen to that data.

## 🌐 1.6 ROS 2 Distributions & Ecosystem
**ROS 2 Jazzy Jalisco:**
In this course, we use **ROS 2 Jazzy Jalisco** (released May 2024 for Ubuntu 24.04 LTS). It is a Long Term Support release, meaning it will receive stability updates until May 2029.

**The Ecosystem Structure:**
* **📁 Workspaces:** The main directory (`ros2_ws`) where you build your custom code.
* **📦 Packages:** The fundamental modular unit of ROS 2. Instead of one giant script, a robot uses separate packages for different tasks.
* **🛠️ Colcon:** The build tool used to compile your workspace code into executables.

## 🚀 1.7 Applications of ROS 2
![ROS 2 Applications in Modern Robotics](https://copilot.microsoft.com/th/id/BCO.39076235-d58a-462d-8d15-2e8963e5ea6e.png)

> ROS 2 provides a unified framework for perception, navigation, and control across diverse environments.

Because ROS 2 is highly modular, the exact same architecture applies across different domains. Here are notable open-source projects:

### 🚗 Ground Robotics (UGVs & AMRs)
1. **[Nav2](https://github.com/ros-planning/navigation2):** The core ROS 2 navigation framework.
2. **[Autoware](https://autoware.org/):** Open-source autonomous driving software.
3. **[OpenMower](https://github.com/ClemensElflein/OpenMower):** An RTK GPS robotic lawnmower.
4. **[Linorobot2](https://github.com/linorobot/linorobot2):** DIY 2WD/4WD/Mecanum robot suite.
5. **[TurtleBot 4](https://clearpathrobotics.com/turtlebot-4/):** Official ROS 2 educational reference platform.
6. **[Open-RMF](https://github.com/open-rmf/rmf):** Multi-robot fleet management.
7. **[Husarion ROSbot XL](https://husarion.com/manuals/rosbot-xl/):** Native ROS 2 R&D platform.
8. **[AgileX LIMO](https://www.agilex.ai/products/limo):** Multi-modal steerable robot.
9. **[TIAGo Base](https://pal-robotics.com/robots/tiago-base/):** Indoor industrial logistics.
10. **[Clearpath Jackal](https://clearpathrobotics.com/jackal-small-unmanned-ground-vehicle/):** Rugged outdoor research UGV.

### 🚁 Air Robotics (UAVs & Swarms)
1. **[PX4 Autopilot](https://px4.io/):** Popular flight control integrating with DDS.
2. **[ArduPilot](https://ardupilot.org/):** Advanced autonomous flight suite.
3. **[Aerostack2](https://github.com/aerostack2/aerostack2):** Multi-aerial-robot system framework.
4. **[Crazyswarm2](https://github.com/IMRCLab/crazyswarm2):** Controls large flying swarms of nano-quadcopters.
5. **[RTABMap-ROS2-PX4](https://github.com/vahur6/RTABMap-ROS2-PX4):** 3D drone mapping and SLAM.
6. **[SJTU-Drone](https://github.com/Robotisim/drones_ROS2):** Multirotor Gazebo simulation.
7. **[Dronecode Foundation](https://www.dronecode.org/):** Hosts open-source drone standards.
8. **[ROS 2 Ardupilot SITL](https://github.com/zizou068/ros2-ardupilot-sitl-hardware):** Software-In-The-Loop simulation.
9. **[GISNav](https://github.com/hmakelin/gisnav):** Vision-based GPS estimation.
10. **[PX4 ROS 2 Star Flight](https://github.com/tanmay0145/px4-ros2-star-flight-mode):** Custom flight trajectory education.

### ⚓ Marine Robotics (USVs & ROVs)
1. **[BlueROV2](https://bluerobotics.com/store/rov/bluerov2/):** Accessible underwater ROV.
2. **[Stonefish Simulator](https://github.com/patrykcieslak/stonefish_ros2):** Advanced marine physics simulator.
3. **[Plankton](https://github.com/uuvsimulator/uuv_simulator):** UUV kinematics simulator.
4. **[VRX](https://github.com/osrf/vrx):** Surface vehicle (boat) simulator.
5. **[Isaac Underwater](https://github.com/leonlime/isaac_underwater):** NVIDIA Isaac Sim integration.
6. **[OceanGym](https://github.com/OceanGPT/OceanGym):** Deep learning benchmark for AUVs.
7. **[UUV Plume Simulator](https://github.com/uuvsimulator/uuv_plume_simulator):** Simulates turbulent chemical plumes.
8. **[Okanagan Marine AUV](https://github.com/Okanagan-Marine-Robotics/okmr_auv):** University-built AUV packages.
9. **[Multimodal-AUV](https://github.com/sams-tom/Multimodal-AUV):** Uncertainty-aware underwater mapping.
10. **[MBARI LRAUV](https://www.mbari.org/technology/long-range-auv/):** Long-Range oceanography AUV.

## 🤝 1.8 Community Support
When you run into bugs, the ROS community is your best resource:
* **🗣️ [ROS Discourse](https://discourse.ros.org/):** For news, updates, and major architectural discussions.
* **❓ [Robotics Stack Exchange](https://robotics.stackexchange.com/):** For specific error codes, troubleshooting, and programming help.
* **💻 [GitHub (ROS 2)](https://github.com/ros2):** Where the actual open-source code lives. Check the "Issues" tab here if a sensor driver isn't working.