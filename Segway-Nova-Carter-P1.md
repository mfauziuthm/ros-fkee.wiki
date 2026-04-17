![Nova Carter P1 at FKEE UTHM](https://github.com/mfauziuthm/ros-fkee/blob/main/Figure/Nova%20Carter%20at%20FKEE.png)

# **Autonomous Navigation Module with Robotics Development Platform**
> This Segway Nova Carter P1 was purchased by the Faculty of Electrical and Electronic Engineering (FKEE), Universiti Tun Hussein Onn Malaysia (UTHM). It is permanently located at the Industrial Robotics Lab, Block G1. The robot was officially delivered and commissioned on the 20th of April 2026.

## **1\. Introduction** 
The Segway Nova Carter P1 is a state-of-the-art Autonomous System designed for robotics research and application development.

* **The Brain:** Powered by the NVIDIA Jetson AGX Orin, it processes massive amounts of AI and sensor data in real-time.  
* **The Senses:** Equipped with a 360-degree sensor suite that includes a 3D LiDAR, 2D LiDARs, stereo cameras, and fisheye cameras. 
* **The Software:** Fully integrated with ROS 2 (Robot Operating System), making it ready out of the box for mapping and navigation.  
* **The Muscle:** Built on a reliable Segway mobility base with **TWO (2) Wheeled Drive** motors, capable of carrying up to a 50kg payload.

## **2\. Hardware Overview**

| Component | Quantity | Function/Purpose | Why It's Important |
| :---- | :---: | :---- | :---- |
| **NVIDIA Jetson AGX Orin** | 1 | The primary computing brain. | Processes AI models, runs ROS 2, and handles real-time path planning. |
| **3D LiDAR (Hesai XT-32)** | 1 | Emits laser pulses for a 360° 3D map. | Essential for precise localization and long-range obstacle detection. |
| **2D LiDARs** | 2 | Scans a flat 2D plane near the floor (front/rear). | A safety net to prevent collisions with low obstacles. |
| **Stereo Cameras** | 4 | Captures surround depth perception. | Enables object recognition, visual SLAM, and semantic mapping. |
| **Fisheye Cameras** | 4 | Captures 360-degree visual coverage. | Provides complete situational awareness for AI models. |
| **Drive Motors** | 2 | Differential drive setup. | Provides smooth locomotion and precise wheel odometry. |
| **Rear I/O Panel** | 1 | Physical connection hub (Ethernet, DP, USB). | Allows developers to connect laptops/monitors for debugging. |

## **3\. Critical Safety Protocols** 

* **Emergency Stop (E-Stop):** Pressing any of the red E-Stop buttons instantly cuts power to the drive motors. **Always keep an E-Stop within reach or assign a dedicated safety spotter during testing.** Twist the button clockwise to reset it.  
* **Pinch Points:** Keep hands, loose clothing, and cables clear of the wheels and the rotating 3D LiDAR.  
* **Lifting:** Only lift from the designated chassis handling points using proper team-lifting techniques. Never lift the robot by its sensor masts or camera mounts.

## **4\. Hardware Setup & Initialization** 

1. **Connect:** Connect an external monitor via DisplayPort and a mouse/keyboard via USB to the Rear I/O Panel. Alternatively, use SSH over the network once configured.  
2. **Power On:** Ensure all E-Stops are released (twisted up). Press and hold the main power button. Wait 60-90 seconds for the Jetson's internal boot to complete.  
3. **LED Status Indicator:** \* *Solid Green:* System booted and ready.  
   * *Flashing Red:* E-Stop engaged or critical system fault.

## **5\. Prerequisite for AI: Docker Setup**

NVIDIA Isaac ROS relies on Docker containers to run complex AI models cleanly. Before running any AI nodes, verify your container environment is ready.

**Step 1: Verify Docker and NVIDIA Toolkit**

Open a terminal and check that both Docker and the NVIDIA Container Toolkit are installed:
```
docker \--version  
nvidia-container-cli \-V
```

**Step 2: Configure User Permissions**

Add your current user to the `docker` group so you don't need root (`sudo`) privileges for every command:
```
sudo usermod \-aG docker $USER  
newgrp docker
```

**Step 3: Test the NVIDIA Runtime**

Run a basic NVIDIA container to ensure the GPU is accessible from within Docker:
```
docker run \--rm \--runtime=nvidia nvcr.io/nvidia/l4t-base:r35.3.1 echo "NVIDIA Container Runtime is working\!"
```

## **6\. Visualizing 3D LiDAR Data (First Test)**

Verify the robot's "eyes" are working by visualizing the 3D LiDAR data. Open a terminal and run:
1. Source the ROS 2 environment  
```
source /opt/ros/humble/setup.bash
```
2. Verify the LiDAR topic is active  
```
ros2 topic list
```
3. Launch the visualization tool  
```
rviz2
```
*In RViz2, change the **Fixed Frame** to `base\_link` in the left panel. Click **Add** \-\> **By topic**, and select your PointCloud2 topic (e.g., `/points\_raw`) to see the live 3D scan.*

## **7\. Building a Map (2D SLAM)**

Create a map of the department for the robot to navigate. You will need three separate terminal windows (remember to run `source /opt/ros/humble/setup.bash` in each).

1. In **Terminal 1**: Launch the SLAM node  
```
ros2 launch slam\_toolbox online\_async\_launch.py
```
2. In **Terminal 2**: Run the teleoperation node to drive the robot manually  
```
ros2 run teleop\_twist\_keyboard teleop\_twist\_keyboard  
```
> ⚠️ **Safety Operation Notice**  
> Drive slowly, close the loop (start/stop in the same place), and beware of glass walls.  
> * Glass walls are often invisible to LiDAR sensors because laser beams pass through them.  
> * Cameras may also misinterpret reflections or glare, leading to navigation errors.  
> * This can cause the robot to collide with the glass, risking damage to both the robot and the facility.  
> * Always supervise autonomous runs in areas with transparent or reflective surfaces.


3. In **Terminal 3**: Once mapping is complete, save the map files  
```
ros2 run nav2\_map\_server map\_saver\_cli \-f department\_map
```

## **8\. Autonomous Navigation (Nav2)**

Use the saved map to let the robot drive autonomously while avoiding dynamic obstacles. Launch the Nav2 stack with your new map:  

```
ros2 launch nav2\_bringup bringup\_launch.py use\_sim\_time:=false map:=department\_map.yaml
```

Open RViz2. Use the **2D Pose Estimate** tool in the top toolbar to tell the robot where it is starting on the map. Then use the **Nav2 Goal** tool to select a destination and watch it drive, as shown in Figure 1.

![Figure 1: Steps for Autonomous Navigation with Nav2](https://github.com/mfauziuthm/ros-fkee/blob/main/Figure/Nav2-Nova%20Carter.png)
*Figure 1: Steps for Autonomous Navigation with Nav2.*


## **9\. Maintenance and Charging**

To keep the Nova Carter P1 operating at peak performance for your research, regular maintenance and proper battery management are required.

### **🔌 Charging Protocols**

The robot is equipped with a high-capacity **1033Wh Lithium Battery**, providing up to 8 hours of continuous operation.

* **Manual Wall Charging:** Connect the included wall charger to the robot's charge port. The charger can be connected whether the robot is powered on or off.  
* *Important Safety Note:* The Nova Carter will **not** respond to any movement commands while the wall charger is plugged in.  
* **Charging Times:** A full charge from 0% takes approximately **5 hours** if the robot is in sleep mode, or about **9 hours** if the Jetson and ROS 2 nodes are left running idle.

### **🛠️ Routine Maintenance**

As a highly complex sensor platform, the physical hardware requires standard upkeep.

* **Sensor Cleaning:** The 3D LiDAR and cameras must be kept free of dust, smudges, and debris to ensure the AI mapping functions correctly. Use only a clean, dry microfiber cloth or specialized optical lens wipes. Never spray cleaning liquids directly onto the sensors.  
* **Tire Inspection:** Regularly check the 11-inch front drive wheels for adequate tire pressure and tread wear, and ensure no debris (such as string or tape) is tangled in the axles.  
* **E-Stop Verification:** Before every major test session, physically press and reset every E-Stop button to verify the mechanical switches are engaging correctly, and the front LED indicator successfully flashes red.  
* **Software Updates:** Periodically check the NVIDIA Isaac ROS and Segway repositories for driver updates and firmware patches for the Jetson AGX Orin.

## **10\. References & Resources** 

For official documentation, deep dives into the software architecture, and helpful visual guides, please refer to the following resources:

* **General Product Overview:** [Segway Nova Carter Official Page](https://segwaybots.com/nova.html)  
* **Software & AI Documentation:** [NVIDIA Isaac ROS for Nova Carter](https://nvidia-isaac-ros.github.io/nova/index.html)  
* **Quick Start Guide (PDF):** [Nova Carter Quick Start Guide v1.0](https://robotics.segway.com/wp-content/uploads/2023/11/Nova-Carter-Quick-Start-Guide-v1.0.pdf)  
* **Product Manual (PDF):** [Nova Carter Product Manual v1.0](https://robotics.segway.com/wp-content/uploads/2023/11/Nova-Carter-Product-Manual-v1.0.pdf)  
* **Video Interview & Overview:** [Introduction to Segway Nova Carter AMR Platform (YouTube)](https://www.youtube.com/watch?v=KrMsumU4voQ)  
* **Advanced AI Capabilities Video:** [Discover How Robots Use Generative AI to Reason and Act (YouTube)](https://www.youtube.com/watch?v=JlYVBAQC0tQ)