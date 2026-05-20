# Embedded Robotics with micro-ROS

While high-level algorithms like Navigation2 run on powerful computers, the actual movement of a robot relies on low-level hardware — motors, encoders, and embedded microcontrollers. This chapter bridges the gap between the ROS 2 software stack and the physical world by introducing micro-ROS, enabling microcontrollers to act as first-class ROS 2 nodes.

## 6.1 Introduction to [micro-ROS](https://micro.vulcanexus.org)

### Why ROS 2 on [Microcontrollers](https://micro.vulcanexus.org/docs/overview/hardware)?

Historically, integrating microcontrollers (MCUs) with ROS required custom serial protocols and bridge nodes (like `rosserial`). micro-ROS changes this paradigm. It allows MCUs to run actual ROS 2 nodes, offering several advantages:

-   **Real-time execution:** MCUs excel at handling strict timing requirements for reading encoders or driving PWM signals.

-   **Low-cost & Energy-efficient:** MCUs consume a fraction of the power of a single-board computer (SBC) like a Raspberry Pi.

-   **Direct Integration:** Hardware sensors and actuators publish and subscribe directly to ROS 2 topics, utilizing standard ROS 2 message types.

### micro-ROS vs. Standard ROS 2

Standard ROS 2 relies on robust DDS (Data Distribution Service) implementations (like FastDDS or CycloneDDS), which require significant memory and processing power. Micro-ROS is built on **Micro XRCE-DDS** (eXtremely Resource Constrained Environments DDS). It is a lightweight client-server protocol designed specifically for the memory limitations of embedded systems.

### Overview of the micro-ROS Agent

Because the MCU is running a lightweight client, it cannot directly participate in the standard ROS 2 DDS network. It requires a **micro-ROS Agent**. The Agent runs on your main PC or SBC and acts as a proxy. It receives the lightweight XRCE-DDS messages from the MCU and translates them into standard DDS messages for the rest of your ROS 2 network.

* * * * *

## 6.2 Hardware and Software Setup

### Hardware: The ESP32

For this chapter, we will use the ESP32 (e.g., standard [ESP32 DevKit](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32/esp32-devkitc/user_guide.html) or an [M5StickC Plus](https://docs.m5stack.com/en/core/m5stickc_plus)). The ESP32 is highly recommended for micro-ROS due to its powerful dual-core processor, ample RAM, and built-in Wi-Fi and Bluetooth, making it ideal for untethered robotic applications.

### Software Setup: [Arduino IDE](https://www.arduino.cc/en/software/) / [PlatformIO](https://platformio.org)

You can develop micro-ROS firmware using standard embedded toolchains:

1.  **Arduino IDE:** The most beginner-friendly option. You can install the `micro_ros_arduino` library directly from the Library Manager or by importing the ZIP file from the official GitHub repository.

2.  **PlatformIO:** A more robust choice for complex projects, integrated into VS Code. You can easily add `micro_ros_arduino` to your `platformio.ini` dependencies.

### Installing the micro-ROS Agent (Ubuntu/WSL2)

The Agent must run on your ROS 2 machine. The easiest way to install and run it is via the ROS 2 package manager or Docker. To build it from source in your ROS 2 Jazzy workspace:

```bash
cd ~/ros2_ws/src
git clone -b jazzy https://github.com/micro-ROS/micro_ros_setup.git
cd ~/ros2_ws
rosdep install --from-paths src --ignore-src -y
colcon build
source install/setup.bash

# Create and build the agent
ros2 run micro_ros_setup create_agent_ws.sh
ros2 run micro_ros_setup build_agent.sh
source install/setup.bash

```

* * * * *

## 6.3 micro-ROS Architecture

The architecture consists of three core components:

-   **Client:** The ESP32 running your custom C/C++ firmware. It uses the `rclc` (ROS Client Library for C) API to create nodes, publishers, and subscribers.

-   **Agent:** The proxy node running on your Ubuntu machine that bridges the Client to the wider ROS 2 network.

-   **Transport Layer:** The physical or wireless medium connecting the Client and Agent.

    -   **Serial (USB/UART):** The most reliable method. Great for tethered setups or when the MCU is directly wired to a Raspberry Pi on the robot.

    -   **Wi-Fi (UDP):** Allows the ESP32 to connect to the PC wirelessly. Perfect for lightweight, standalone IoT sensors or simple mobile robots.

* * * * *

## 6.4 First Example: Publisher on ESP32

**Goal:** Configure the ESP32 to publish digital sensor data (e.g., a button state or basic IMU flag) to a ROS 2 topic.

### ESP32 Firmware (C++)

```c++
#include <Arduino.h>
#include <micro_ros_arduino.h>
#include <rcl/rcl.h>
#include <rcl/error_handling.h>
#include <rclc/rclc.h>
#include <rclc/executor.h>
#include <std_msgs/msg/int32.h>

rcl_publisher_t publisher;
std_msgs__msg__Int32 msg;
rcl_node_t node;
rclc_support_t support;
rcl_allocator_t allocator;
rclc_executor_t executor;

#define BUTTON_PIN 0 // Example GPIO pin

void setup() {
  Serial.begin(115200);
  pinMode(BUTTON_PIN, INPUT_PULLUP);

  // Initialize micro-ROS via Serial Transport
  set_microros_serial_transports(Serial);
  delay(2000);

  allocator = rcl_get_default_allocator();
  rclc_support_init(&support, 0, NULL, &allocator);

  // Create node and publisher
  rclc_node_init_default(&node, "esp32_node", "", &support);
  rclc_publisher_init_default(
    &publisher, &node,
    ROSIDL_GET_MSG_TYPE_SUPPORT(std_msgs, msg, Int32),
    "esp32_data"
  );
}

void loop() {
  // Read GPIO0 and publish
  msg.data = digitalRead(BUTTON_PIN);
  rcl_publish(&publisher, &msg, NULL);
  delay(100); // 10 Hz publishing rate
}

```

### Running the Example

1.  Flash the code to your ESP32.

2.  On your PC, start the micro-ROS Agent, specifying the serial port of your ESP32:


```bash 
ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyUSB0 -b 115200
```

1.  In a new terminal, verify the data is arriving in ROS 2:

```bash
ros2 topic echo /esp32_data
```

* * * * *

## 6.5 Example: Subscriber on ESP32

**Goal:** Allow the ESP32 to receive velocity commands (`/cmd_vel`) from ROS 2 to eventually drive motors.

### ESP32 Firmware (C++)

```c++
#include <Arduino.h>
#include <micro_ros_arduino.h>
#include <rcl/rcl.h>
#include <rclc/rclc.h>
#include <rclc/executor.h>
#include <geometry_msgs/msg/twist.h>

rcl_subscription_t subscriber;
geometry_msgs__msg__Twist cmd_vel_msg;
rcl_node_t node;
rclc_support_t support;
rcl_allocator_t allocator;
rclc_executor_t executor;

// Callback function triggered when a new message arrives
void cmd_vel_callback(const void * msgin) {
  const geometry_msgs__msg__Twist * msg = (const geometry_msgs__msg__Twist *)msgin;

  float linear_x = msg->linear.x;
  float angular_z = msg->angular.z;

  // Example: Print to hardware serial (or map to motor PWM)
  // Serial.printf("Linear: %f, Angular: %f\n", linear_x, angular_z);
}

void setup() {
  Serial.begin(115200);
  set_microros_serial_transports(Serial);
  delay(2000);

  allocator = rcl_get_default_allocator();
  rclc_support_init(&support, 0, NULL, &allocator);
  rclc_node_init_default(&node, "esp32_cmd_vel_node", "", &support);

  // Initialize Subscriber
  rclc_subscription_init_default(
    &subscriber, &node,
    ROSIDL_GET_MSG_TYPE_SUPPORT(geometry_msgs, msg, Twist),
    "cmd_vel"
  );

  // Initialize Executor to handle callbacks
  rclc_executor_init(&executor, &support.context, 1, &allocator);
  rclc_executor_add_subscription(&executor, &subscriber, &cmd_vel_msg, &cmd_vel_callback, ON_NEW_DATA);
}

void loop() {
  // Spin the executor to check for incoming messages
  rclc_executor_spin_some(&executor, RCL_MS_TO_NS(10));
  delay(10);
}
```

This node now actively listens for the same `geometry_msgs/msg/Twist` commands generated by `teleop_twist_keyboard` or Nav2.

* * * * *

## 6.6 Integration with ROS 2 Control + Nav2

To build a complete autonomous system, the ESP32 must interface directly with the high-level ROS 2 stack we explored in previous chapters.

-   **ESP32 to ROS 2 (Sensors):** The ESP32 reads physical wheel encoders. It calculates odometry (distance traveled and rotation) and publishes it. This data feeds into Nav2's localization system, helping the robot understand where it is in the real world.

-   **ROS 2 to ESP32 (Actuators):** Nav2 calculates the trajectory and outputs `/cmd_vel`. The ESP32 subscribes to this topic, translates the linear and angular velocities into specific left/right wheel RPMs, and outputs PWM signals to the motor drivers.

-   **Hardware-in-the-Loop (HIL):** You can run a hybrid setup where the environment and high-level logic (Nav2) are simulated in Gazebo Harmonic, but the actual motor control logic runs on a physical ESP32 sitting on your desk, allowing you to test embedded code safely before deploying it on a moving chassis.

* * * * *

## 6.7 Case Study: 2WD Robot with ESP32

Let's look at the physical architecture of moving the Chapter 4 & 5 2WD robot from Gazebo to the real world.

1.  **Hardware Assembly:** The ESP32 is wired to a dual motor driver (like an L298N or TB6612FNG). The motor driver provides the high current needed for the two DC motors.

2.  **Encoder Feedback:** The DC motors are equipped with magnetic encoders. The ESP32 uses hardware interrupts to count encoder ticks.

3.  **Odometry Calculation:** Inside the ESP32 firmware, standard differential drive kinematics are applied. Using the wheel radius ($r$) and track width ($L$), the ESP32 calculates the robot's real linear ($v$) and angular ($\omega$) velocity:

    $$v = \frac{v_R + v_L}{2}$$

    $$\omega = \frac{v_R - v_L}{L}$$

4.  **The Loop:** Nav2 publishes a target `/cmd_vel`. The ESP32 receives it, uses a basic PID controller on the microcontroller to match the physical wheel speeds to the target speeds, and publishes the resulting odometry back to ROS 2 via the micro-ROS agent.

* * * * *

## 6.8 Troubleshooting

Working with embedded systems introduces hardware-level bugs. Here are the most common issues:

### 1\. Serial Transport Issues (`/dev/ttyUSB0`)

If the micro-ROS agent fails to connect to the ESP32, it is almost always a permissions issue. Your Ubuntu user must have permission to read/write to the serial port.

-   **Fix:** Add your user to the `dialout` group:

    ```bash
    sudo usermod -a -G dialout $USER
    ```

    *(Note: You must log out and log back in for this to take effect).*

### 2\. QoS (Quality of Service) Mismatches

Sometimes your ESP32 publishes data, but `ros2 topic echo` shows nothing. This happens when the Publisher and Subscriber have incompatible QoS settings.

-   **Fix:** micro-ROS often defaults to `Best Effort` QoS to save bandwidth, while standard ROS 2 command-line tools default to `Reliable`. Force the CLI to use best-effort:

    ```bash
    ros2 topic echo /esp32_data --qos-reliability best_effort
    ```

### 3\. Debugging Tools

Always verify the connection chain:

-   First, ensure the agent is running and shows "Session established".

-   Run `ros2 node list` on the PC. You should see your `esp32_node`.

-   Run `ros2 topic list -t` to verify the topics and their message types are correctly registered on the ROS 2 network.

* * * * *

## 6.9 Future Applications in Commercial Mobile and Manipulation Robotics

While our examples have focused on an ESP32 controlling a simple 2WD robot, micro-ROS is rapidly transitioning from academic labs into enterprise deployments. By enabling microcontrollers to participate natively in the DDS network, micro-ROS is fundamentally changing how commercial robots are designed, moving the industry away from centralized monoliths toward modular, distributed architectures.

![Future Application of micro-ROS](https://github.com/mfauziuthm/ros-fkee/blob/main/Figure/future_micro-ROS.jpg)

### Distributed Architectures in Mobile Robots (AMRs)

Modern Autonomous Mobile Robots (AMRs) used in warehouses and hospitals require dozens of sensors. Traditionally, these are all wired back to a single, powerful central computer. micro-ROS enables a **distributed node architecture**:

-   **Smart Peripherals:** Instead of running thick wire harnesses across a robot chassis, manufacturers can build "smart bumpers" or "smart battery management systems." An embedded MCU handles the localized raw data and publishes clean ROS 2 messages (e.g., `sensor_msgs/BatteryState`) directly over a lightweight internal network (like CAN bus or Single-Pair Ethernet) to the central compute unit.

-   **Fault Isolation:** If a micro-ROS node managing a specific sensor array crashes, it does not bring down the main Linux OS running Nav2. The central computer simply registers that the node has dropped off the DDS network and can trigger specific safety protocols.

### Smart Actuators in Manipulation and Cobots

In robotic arms and collaborative robots (cobots), routing heavy cables through rotating joints is a major mechanical constraint and point of failure.

-   **Decentralized Joint Control:** micro-ROS allows for the creation of "smart joints." A microcontroller embedded directly inside the motor housing can run a Real-Time Operating System (RTOS) alongside micro-ROS. It handles the high-frequency, localized PID control loop for that specific joint while subscribing directly to `trajectory_msgs/JointTrajectory` from the central ROS 2 controller.

-   **Intelligent End-Effectors:** Robotic grippers, welding torches, or suction tools can run micro-ROS natively. This means a new gripper can be physically bolted onto an arm, plugged into the power and data bus, and immediately begin publishing its tactile feedback or force-torque data to the ROS 2 network, enabling true "plug-and-play" robotic tooling.

### Swarm Robotics and Industrial IoT

Micro XRCE-DDS's lightweight nature makes it ideal for environments with strict bandwidth and power constraints.

-   **Swarm Logistics:** In agricultural robotics or massive warehouse sorting grids, deploying hundreds of robots requiring full Linux SBCs is cost-prohibitive. micro-ROS enables fleets of low-cost, ESP32-class robots to share global coordinate data and coordinate movements natively over Wi-Fi or Thread networks.

-   **Infrastructure as a ROS Node:** micro-ROS extends the robotic ecosystem into the building itself. Smart factory doors, IoT light curtains, or conveyor belts can run micro-ROS firmware, acting as standard ROS 2 nodes that communicate directly with approaching mobile robots without needing intermediate cloud servers or custom API bridges.

---

### 🔗 References: Robots for Learning

- 🚜 [Linorobot2](https://github.com/linorobot/linorobot2)  
  Open‑source multi‑drive robot platform (diff drive, skid‑steer, mecanum, ackermann) with ROS 2 integration. Ideal for teaching navigation and SLAM.

- 🚜 [Yahboom MicroROS ESP32 Robot](https://www.yahboom.net/study/MicroROS-ESP32)  
  Educational robot kit using ESP32 + micro‑ROS. Includes tutorials for Wi‑Fi and serial transport, perfect for embedded ROS 2 labs.

- 🚜 [Husarion ROSbot Manual](https://husarion.com/manuals/rosbot/)  
  Official documentation for ROSbot 2R, 2 PRO, and ROSbot 3. Provides hardware specifications, setup guides, and ROS 2 navigation examples. Excellent for students learning autonomous mobile robotics with `ros2_control` and Nav2.

- 🚜 [LIMO‑Cobot (AgileX LIMO Pro + Elephant Robotics MyCobot)](https://www.elephantrobotics.com/en/limo-cobot-en)  
  A compound robot platform combining mobile navigation and collaborative manipulation. Can support ROS 2 Humble with micro‑ROS bridging for embedded hardware.
