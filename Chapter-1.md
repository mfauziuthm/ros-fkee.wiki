# 📖 Chapter 1: Introduction to Modern Robotics & ROS 2

## 🎯 1.1 The Landscape & Motivation

### 🕰️ The Pre-ROS Era: Reinventing the Wheel
Before the late 2000s, building a robot was an isolated and incredibly repetitive process. If a university research team wanted to build an autonomous rover, they couldn't just focus on the autonomy algorithm. They first had to:
1. Write low-level C code just to make the motors spin.
2. Write custom drivers to read data from a laser scanner.
3. Design a custom network protocol so the laser scanner software could talk to the motor software.

Because every team used different hardware and custom code, **sharing software was nearly impossible**. A breakthrough in path-planning at one university couldn't be easily used by another university because their robots spoke completely different "software languages."

### 🧠 The Software Bottleneck
Over time, robotic hardware (like LiDARs, cameras, and motors) became cheaper, more standardized, and highly capable. The primary bottleneck in robotics shifted from *hardware* to *software*. Modern robots require complex networks of sensors and heavy computational AI algorithms that must communicate with millisecond precision. 

### 🌉 Enter ROS: The Middleware Solution
To solve this fragmentation, the **Robot Operating System (ROS)** was introduced. Despite the name, ROS is **not** an operating system like Windows, macOS, or Linux. It is a **middleware**—a software framework that sits *between* the computer's actual operating system (usually Ubuntu Linux) and the custom programs you write for your robot. 

It provides four foundational pillars that save roboticists thousands of hours of work:
1. **🚰 Plumbing (Communication):** A standardized, invisible infrastructure that handles all the complex message-passing between different parts of a robot (e.g., getting camera frames to the object-detection algorithm).
2. **🛠️ Tools:** Powerful, built-in graphical interfaces for debugging, plotting real-time data charts, and visualizing 3D sensor data.
3. **⚙️ Capabilities:** Pre-written, highly optimized open-source algorithms for the hardest problems in robotics, such as SLAM (Simultaneous Localization and Mapping)

## 🕰️ 1.2 The Paradigm Shift: ROS 1 vs. ROS 2
While ROS 1 became the academic standard, it relied on a centralized Master Node. If this Master crashed, the entire robot failed. ROS 2 was built for industrial deployment using a decentralized architecture.

**Key Differences:**
| Feature | ROS 1 | ROS 2 |
| :--- | :--- | :--- |
| **Architecture** | Centralized (Master Node) | Decentralized (Auto-discovery) |
| **Communication** | Custom TCP/UDP | **DDS (Data Distribution Service)** |
| **Real-Time** | Poor | Designed for strict real-time control |
| **Microcontrollers**| Messy custom bridges | Native support via micro-ROS (e.g., ESP32) |

**Understanding DDS:**
Data Distribution Service (DDS) is an industry standard used in aerospace and military systems. It operates on a Publish/Subscribe model but adds **Quality of Service (QoS)** settings. For example, a camera feed might use "Best Effort" QoS (dropping a frame is okay to keep latency low), while a critical stop command uses "Reliable" QoS (the message *must* be delivered).

## 🌐 1.3 ROS 2 Distributions & Ecosystem

### 🐢 1.3.1 ROS 2 Distributions (Versions)
Just like Ubuntu has versions (e.g., 22.04, 24.04), ROS 2 releases new software updates called **Distributions**. 
* **Naming Convention:** They are released alphabetically and are often named after turtle species (e.g., *Foxy Fitzroy*, *Humble Hawksbill*, *Iron Irwini*, *Jazzy Jalisco*).
* **LTS vs. Non-LTS:** Distributions are either standard releases (supported for 1.5 years) or **Long Term Support (LTS)** releases (supported for 5 years). In commercial robotics, LTS releases are preferred for stability.
* **Our Course Standard:** In this course, we use **ROS 2 Jazzy Jalisco**. Released in May 2024, it is an LTS distribution designed to run specifically on **Ubuntu 24.04 LTS (Noble Numbat)**. 

### 🏗️ 1.3.2 The ROS 2 Ecosystem: How Code is Organized
When you write software in ROS 2, you don't just write a standalone script. You participate in a structured ecosystem designed for sharing and compiling complex code. 

**1. Workspaces 📁**
A workspace is the root directory on your computer where you develop your ROS 2 code (often named `ros2_ws`). When you compile your code, the system automatically creates a specific folder structure:
* `src/`: Where you put your actual source code (Python/C++ files).
* `build/`: Where intermediate files are stored during compilation.
* `install/`: Where the final executable files are placed.
* `log/`: Where error logs and warnings are saved.

**2. Packages 📦**
The `src/` folder doesn't just hold loose code files; it holds **Packages**. A package is the fundamental unit of ROS 2. It is a container that holds your code, configurations, and a list of dependencies. 
* By organizing code into packages (e.g., one package for a camera driver, another for wheel control), you can easily share that specific capability with the global ROS community without sharing your entire robot's codebase.

**3. Colcon (The Build Tool) 🛠️**
Because a ROS 2 workspace might contain a mix of C++ packages (which need to be compiled) and Python packages (which are interpreted), we use a universal build tool called `colcon`. 
* Running the command `colcon build` inside your workspace tells the computer to look through every package in your `src/` folder, figure out what language it is written in, and properly prepare it to run in the `install/` folder.

## 🚀 1.4 Application to Ground, Air, and Marine Robotics
Because ROS 2 is highly modular, the exact same software architecture and tools can be applied across completely different environments. Here are some notable open-source projects across different domains:

### 🚗 Ground Robotics (UGVs, AMRs, Autonomous Driving)
Ground robotics is the most mature area for ROS 2, ranging from DIY lawnmowers to full self-driving cars.

| Project Name | Description | Resource Link |
| :--- | :--- | :--- |
| **1. Nav2 (Navigation 2)** | The core, production-grade ROS 2 navigation framework used to safely move robots from point A to point B. | [GitHub](https://github.com/ros-planning/navigation2) |
| **2. Autoware** | The world's leading open-source software project for autonomous driving, built entirely on ROS 2. | [Project Page](https://autoware.org/) |
| **3. OpenMower** | An open-source robotic lawnmower project utilizing RTK GPS and ROS 2 for precise, perimeter-wire-free navigation. | [GitHub](https://github.com/ClemensElflein/OpenMower) |
| **4. Linorobot2** | A highly accessible suite of open-source ROS 2 software for building DIY 2WD, 4WD, and Mecanum mobile robots. | [GitHub](https://github.com/linorobot/linorobot2) |
| **5. TurtleBot 4** | The official ROS 2 reference platform by Clearpath and iRobot, designed specifically for education and research. | [Project Page](https://clearpathrobotics.com/turtlebot-4/) |
| **6. Open-RMF** | The Robotics Middleware Framework; a ROS 2 system for managing massive fleets of robots so they don't crash into each other. | [GitHub](https://github.com/open-rmf/rmf) |
| **7. Husarion ROSbot XL** | A native ROS 2 autonomous mobile robot platform designed for rapid prototyping and R&D. | [Project Page](https://husarion.com/manuals/rosbot-xl/) |
| **8. AgileX LIMO** | A multi-modal, ROS 2-compatible mobile robot that can switch between Ackermann, differential, and tracked steering. | [Project Page](https://www.agilex.ai/products/limo) |
| **9. TIAGo Base** | An indoor autonomous mobile base by PAL Robotics used for industrial logistics, running ROS 2. | [Project Page](https://pal-robotics.com/robots/tiago-base/) |
| **10. Clearpath Jackal** | A rugged, outdoor unmanned ground vehicle (UGV) heavily used in field research, featuring full ROS 2 support. | [Project Page](https://clearpathrobotics.com/jackal-small-unmanned-ground-vehicle/) |

### 🚁 Air Robotics (UAVs, Drones, Swarms)
ROS 2 integration in aerial robotics focuses heavily on allowing flight controllers to communicate with companion computers for heavy tasks like computer vision.

| Project Name | Description | Resource Link |
| :--- | :--- | :--- |
| **1. PX4 Autopilot** | A massively popular open-source flight control software that interfaces directly with ROS 2 via DDS bridges. | [Project Page](https://px4.io/) |
| **2. ArduPilot** | Another major open-source autopilot suite with dedicated ROS 2 integration for advanced autonomous flight. | [Project Page](https://ardupilot.org/) |
| **3. Aerostack2** | A modular ROS 2 framework developed specifically to control and manage autonomous multi-aerial-robot systems. | [GitHub](https://github.com/aerostack2/aerostack2) |
| **4. Crazyswarm2** | A ROS 2 architecture designed to control large flying swarms of nano-quadcopters. | [GitHub](https://github.com/IMRCLab/crazyswarm2) |
| **5. RTABMap-ROS2-PX4** | A project integrating RTAB-Map SLAM with PX4 in ROS 2 for 3D drone mapping and environment scanning. | [GitHub](https://github.com/vahur6/RTABMap-ROS2-PX4) |
| **6. SJTU-Drone (ROS 2)** | A Gazebo simulation package tailored for multirotor vehicles, ported to support the modern ROS 2 ecosystem. | [GitHub](https://github.com/Robotisim/drones_ROS2) |
| **7. Dronecode Foundation** | An umbrella project hosting many open-source standards and frameworks that connect drones to the ROS 2 ecosystem. | [Project Page](https://www.dronecode.org/) |
| **8. ROS 2 Ardupilot SITL** | A Software-In-The-Loop (SITL) integration repository for testing Ardupilot drones safely in ROS 2 Gazebo. | [GitHub](https://github.com/zizou068/ros2-ardupilot-sitl-hardware) |
| **9. GISNav** | A ROS 2 package that estimates a drone's global position by matching its live video feed to onboard GIS maps. | [GitHub](https://github.com/hmakelin/gisnav) |
| **10. PX4 ROS 2 Star Flight** | An educational Python repository demonstrating how to write custom ROS 2 messages to force a drone to fly in a star shape. | [GitHub](https://github.com/tanmay0145/px4-ros2-star-flight-mode) |

### ⚓ Marine Robotics (USVs, AUVs, ROVs)
Marine robotics presents unique challenges (like the lack of GPS underwater), making ROS 2 simulation extremely important.

| Project Name | Description | Resource Link |
| :--- | :--- | :--- |
| **1. BlueROV2** | An industry-standard, highly accessible ROV by Blue Robotics that integrates with ROS 2 for underwater exploration. | [Project Page](https://bluerobotics.com/store/rov/bluerov2/) |
| **2. Stonefish Simulator** | An advanced open-source physics simulation tool designed specifically for marine robotics, featuring a native ROS 2 interface. | [GitHub](https://github.com/patrykcieslak/stonefish_ros2) |
| **3. Plankton (UUV Simulator)** | The ROS 2 port of the highly popular UUV (Unmanned Underwater Vehicle) Simulator used for testing underwater kinematics. | [GitHub](https://github.com/uuvsimulator/uuv_simulator) |
| **4. VRX (Virtual RobotX)** | An open-source simulation environment built on Gazebo and ROS 2 specifically for Unmanned Surface Vehicles (boats). | [GitHub](https://github.com/osrf/vrx) |
| **5. Isaac Underwater** | A repository utilizing NVIDIA Isaac Sim and ROS 2 Humble/Jazzy for complex water surface and underwater ROV simulations. | [GitHub](https://github.com/leonlime/isaac_underwater) |
| **6. OceanGym** | A benchmark simulation environment for training underwater embodied AI and AUVs using deep learning. | [GitHub](https://github.com/OceanGPT/OceanGym) |
| **7. UUV Plume Simulator** | ROS 2 nodes designed to generate and simulate turbulent underwater chemical plumes for AUV tracking research. | [GitHub](https://github.com/uuvsimulator/uuv_plume_simulator) |
| **8. Okanagan Marine AUV** | An open-source repository containing autonomy and control packages for a university-built ROS 2 AUV. | [GitHub](https://github.com/Okanagan-Marine-Robotics/okmr_auv) |
| **9. Multimodal-AUV** | A project using Bayesian Neural Networks and ROS 2 for data fusion to create uncertainty-aware mapping of underwater habitats. | [GitHub](https://github.com/sams-tom/Multimodal-AUV) |
| **10. MBARI LRAUV** | The Monterey Bay Aquarium Research Institute's Long-Range AUV project, utilizing ROS architectures for oceanography. | [Project Page](https://www.mbari.org/technology/long-range-auv/) |

## 🤝 1.5 Community & Core Concepts Preview
As we move to Chapter 2, you'll begin working with **Nodes** (single executable programs) and **Topics** (the named buses for exchanging data). 

When you run into bugs along the way, the ROS community is your best resource:
* **🗣️ [ROS Discourse](https://discourse.ros.org/):** The official forum for news, release updates, and major architectural discussions.
* **❓ [Robotics Stack Exchange](https://robotics.stackexchange.com/):** The best place to search for specific error codes, troubleshooting, and programming help.
* **💻 [GitHub (ROS 2)](https://github.com/ros2):** Where the actual open-source code lives. If a specific sensor driver isn't working, developers check the "Issues" tab here to see if others have solved it.