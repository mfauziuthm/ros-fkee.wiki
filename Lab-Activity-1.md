# 📋 The Robotics Workstation Foundation

**Objective:** Set up a dual-boot environment (Windows 11 and Ubuntu 24.04), install ROS 2 Jazzy Jalisco, and configure a micro-ROS hardware bridge using an ESP32 microcontroller.

---

## Part A: Preparing the Dual-Boot Environment

Before altering your computer's hard drive, we must create a bootable installation drive and safely reserve space.

**Step 1: Download the Ubuntu 24.04 ISO**
* Navigate to the official Ubuntu download page.
* Download the **Ubuntu 24.04 LTS (Noble Numbat) Desktop image** (64-bit version).

**Step 2: Create the Live USB with Raspberry Pi Imager**
* Download and install the **Raspberry Pi Imager** on your Windows machine.
* Insert a USB thumb drive (at least 8GB). **Warning:** Everything on this drive will be erased!
* Open the Imager. Under **Choose OS**, scroll to the bottom and select **Use custom**. Browse and select your downloaded Ubuntu 24.04 ISO.
* Under **Choose Storage**, select your USB thumb drive.
* Click **Write** and wait for the process to complete.

**Step 3: Prepare the Windows Drive (Shrink Volume)**
* In Windows, right-click the Start button and select **Disk Management**.
* Locate your primary Windows partition (usually the `C:` drive).
* Right-click it and select **Shrink Volume**.
* Enter the amount of space to shrink in megabytes (e.g., `102400` for roughly 100GB). The suggestion is 64GB.
* Click **Shrink**. You will now see a black bar labeled **Unallocated Space**. Leave it exactly like this! 

### Additional Preparation: Disable BitLocker and Fast Startup

Before proceeding with dual-boot installation, ensure these Windows features are disabled to avoid boot conflicts:

**1. Disable BitLocker (if enabled):**
- Open **Control Panel** → **System and Security** → **BitLocker Drive Encryption**  
- Locate your system drive (usually C:)  
- If BitLocker is turned on, click **Turn off BitLocker** and follow the prompts to decrypt the drive  
  > *Note: Decryption may take time depending on drive size*

**2. Disable Fast Startup:**
- Open **Control Panel** → **Power Options** → **Choose what the power buttons do**  
- Click **Change settings that are currently unavailable**  
- Under **Shutdown settings**, uncheck **Turn on fast startup (recommended)**  
- Click **Save changes**

✅ These steps help ensure Ubuntu installs smoothly and prevent issues with disk access or bootloader conflicts.

---

## Part B: Booting and Installing Ubuntu

**Step 1: Accessing the Boot Menu**
* Insert your flashed Ubuntu USB drive and restart the computer.
* As soon as the manufacturer logo appears, rapidly tap your computer's **Boot Menu Key** (Common keys: Dell=F12, HP=F9, Lenovo=F12, Asus=Esc/F2, Acer=F12 or you may search to find the correct key for your computer's model).
* Select your USB drive (often labeled "UEFI: [Your USB Brand]") and press **Enter**. 

**Step 2: Installing Ubuntu 24.04**
* Select **Try or Install Ubuntu**.
* Follow the on-screen setup for Language, Keyboard, and Wi-Fi.
* **Crucial Step:** When asked for the Installation Type, select **"Install Ubuntu alongside Windows Boot Manager"**. 
    * *(If this option is missing, choose "Something else", locate your "Free Space", click `+`, and create an `ext4` partition with the mount point `/`)*.
* Complete the user setup and restart when prompted, removing the USB drive.

---

## Pre-Lab Note: A Quick Guide to the Linux Terminal 💻

In Ubuntu, we rely on the **Terminal** for software installation and system control. 
* **Open Terminal:** Press `Ctrl` + `Alt` + `T`.
* **Vocabulary:** 
    * `sudo`: "Superuser DO" (like Run as Administrator). When it asks for a password, your typing will be invisible for security. Just type it and hit Enter. 🔐
    * `apt`: Ubuntu's package manager for installing software.

---

## Part C: Bootloader, ROS 2 Jazzy, and Dev Tools

**Step 1: Installing the rEFInd Boot Manager**
rEFInd provides a clean, graphical menu to choose between Windows and Ubuntu on startup.
1. Open the Terminal. Run the following commands, pressing Enter after each:
   * `sudo apt-add-repository ppa:rodsmith/refind`
   * `sudo apt update`
   * `sudo apt install refind`
2. When the pink screen appears, highlight **Yes** and press Enter to install it to the EFI System Partition (ESP).

**Step 2: Installing ROS 2 Jazzy Jalisco 🐢**
Open a new Terminal and carefully run these commands:

1. **Enable Ubuntu Universe repository:**
   * ```sudo apt install software-properties-common```
   * ```sudo add-apt-repository universe```
2. **Add the ROS 2 GPG Key:**
   * ```sudo apt update && sudo apt install curl -y```
   * ```sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg```
3. **Add the ROS 2 Repository:**
   * ```echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null```
4. **Install ROS 2 Desktop and Dev Tools:**
   * ```sudo apt update```
   * ```sudo apt install ros-jazzy-desktop```
   * ```sudo apt install ros-dev-tools```
5. **Environment Setup:**
   * ```echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc```
   * ```source ~/.bashrc```

**Step 3: Installing Developer IDEs ⌨️**

* **Visual Studio Code:** Run `sudo snap install --classic code`
* **Arduino IDE:** 
  1. Download the latest Linux AppImage (64-bit) from the [Arduino Software page](https://www.arduino.cc/en/software).
  2. Because Ubuntu 24.04 requires FUSE to run AppImage files, open your Terminal and install `libfuse2` by running the following commands:
     ```bash
     sudo add-apt-repository universe
     sudo apt install libfuse2
     ```
  3. Locate the downloaded Arduino AppImage file (usually in your `Downloads` folder).
  4. Right-click the downloaded file > **Properties** > **Permissions** tab, and check the box for "**Allow executing file as program**".
  5. Double-click the file to launch the Arduino IDE.

---

## Part D: Verifying the ROS 2 Installation 

**Step 1:** Open a Terminal and run: `ros2 run demo_nodes_cpp talker`
**Step 2:** Open a *second* Terminal and run: `ros2 run demo_nodes_py listener`

If the listener terminal prints messages matching the talker terminal, your ROS 2 environment is operational. Press `Ctrl` + `C` in both windows to stop.

---

## Part E: micro-ROS and ESP32 Setup 🤖

**Step 1: Preparing the Arduino IDE**
1. Open Arduino IDE. Go to **File > Preferences**.
2. Add to Additional boards manager URLs: `https://espressif.github.io/arduino-esp32/package_esp32_index.json`
3. Go to **Tools > Board > Boards Manager**, install `esp32` by Espressif.
4. Download the micro-ROS library for ROS2 Jazzy from https://github.com/micro-ROS/micro_ros_arduino/archive/refs/tags/v2.0.8-jazzy.zip
4. Then, go to **Sketch > Include Library > Add .ZIP Library...**,  to add the micro-ROS library

**Step 2: Building the micro-ROS Agent 🏗️**
Open a Terminal and run:
1. `mkdir -p ~/microros_ws/src`
2. `cd ~/microros_ws/src`
3. `git clone -b jazzy https://github.com/micro-ROS/micro_ros_setup.git src/micro_ros_setup`
4. `sudo apt update && rosdep update`
5. `rosdep install --from-paths src --ignore-src -y`
6. `colcon build`
7. `source install/local_setup.bash`
8. `ros2 run micro_ros_setup create_agent_ws.sh`
9. `ros2 run micro_ros_setup build_agent.sh`
10. `source install/local_setup.bash`

**Step 3: Run the Agent 🌐**
In the same terminal, start the listener:
`ros2 run micro_ros_agent micro_ros_agent udp4 --port 8888`
*(The terminal will appear to hang—this means it is successfully listening!)*

**Step 4: Programming the ESP32 📡**
1. In Arduino IDE, select your ESP32 board and COM port.
2. Paste the following code. **Update the Wi-Fi credentials and Agent IP (your Ubuntu machine's IP) before uploading!**

```cpp
#include <micro_ros_arduino.h>
#include <stdio.h>
#include <rcl/rcl.h>
#include <rcl/error_handling.h>
#include <rclc/rclc.h>
#include <rclc/executor.h>
#include <std_msgs/msg/int32.h>

rcl_publisher_t publisher;
std_msgs__msg__Int32 msg;
rclc_executor_t executor;
rclc_support_t support;
rcl_allocator_t allocator;
rcl_node_t node;
rcl_timer_t timer;

#define RCCHECK(fn) { rcl_ret_t temp_rc = fn; if((temp_rc != RCL_RET_OK)){error_loop();}}
#define RCSOFTCHECK(fn) { rcl_ret_t temp_rc = fn; if((temp_rc != RCL_RET_OK)){}}

void error_loop(){
  while(1){ delay(100); }
}

void timer_callback(rcl_timer_t * timer, int64_t last_call_time) {
  RCLC_UNUSED(last_call_time);
  if (timer != NULL) {
    RCSOFTCHECK(rcl_publish(&publisher, &msg, NULL));
    msg.data++; 
  }
}

void setup() {
  // UPDATE THESE CREDENTIALS
  set_microros_wifi_transports("WIFI_SSID", "WIFI_PASSWORD", "AGENT_IP_ADDRESS", 8888);
  delay(2000);

  allocator = rcl_get_default_allocator();
  RCCHECK(rclc_support_init(&support, 0, NULL, &allocator));
  RCCHECK(rclc_node_init_default(&node, "micro_ros_esp32_node", "", &support));
  RCCHECK(rclc_publisher_init_default(&publisher, &node, ROSIDL_GET_MSG_TYPE_SUPPORT(std_msgs, msg, Int32), "esp32_ping"));
  
  const unsigned int timer_timeout = 1000;
  RCCHECK(rclc_timer_init_default(&timer, &support, RCL_MS_TO_NS(timer_timeout), timer_callback));
  RCCHECK(rclc_executor_init(&executor, &support.context, 1, &allocator));
  RCCHECK(rclc_executor_add_timer(&executor, &timer));

  msg.data = 0; 
}

void loop() {
  delay(100);
  RCSOFTCHECK(rclc_executor_spin_some(&executor, RCL_MS_TO_NS(100)));
}
```
**Step 5: Verifying the Hardware Connection 🤝**
1. With the Agent running in one terminal, open a new Terminal.
2. Run `ros2 topic list`. You should see `/esp32_ping`.
3. Run `ros2 topic echo /esp32_ping` to watch the data arrive from your microcontroller!

---

## Troubleshooting Common Issues 🛠️

* **Boots straight to Windows:** Enter BIOS/UEFI settings (F2/F10/Del) and change "Boot Option #1" to `ubuntu` or `rEFInd`.
* **Arduino "Permission denied" on serial port:** Open Terminal, run `sudo usermod -a -G dialout $USER`, and restart your computer.
* **"ros2: command not found":** Ensure you sourced the environment by running `source /opt/ros/jazzy/setup.bash`.
* **Topic `/esp32_ping` not showing:** * Verify Wi-Fi SSID, Password, and Agent IP in the Arduino code.
    * Ensure both devices are on the exact same network.
    * Open port 8888 on Ubuntu by running `sudo ufw allow 8888/udp`.

---

## 📋 Grading Rubric: Lab Activity 1 (5% Total)

**Submission Requirements:** Submit a short PDF document containing screenshots/photos of the rEFInd boot menu, the Talker/Listener terminal output, the Arduino IDE "Done uploading" message, and the `/esp32_ping` topic echo output. **Upload this compiled PDF to the UTHM Author Platform (Group Activities).**

| Evaluation Criteria | Excellent (Full Points) | Satisfactory (Partial Points) | Needs Improvement (Zero Points) | Max Points |
| :--- | :--- | :--- | :--- | :--- |
| **Part A & B: Dual-Boot Environment** | Provides clear photo of rEFInd boot screen showing both OS options. (1.0 pt) | Shows evidence of Ubuntu installation, but dual-boot/rEFInd menu is missing or bypassed. (0.5 pts) | No evidence of successful Ubuntu or dual-boot setup. (0 pts) | **1.0** |
| **Part C & D: ROS 2 Core Setup** | Talker and Listener terminal screenshots clearly show successful message passing. (1.0 pt) | Shows ROS 2 is installed (e.g., terminal prompt), but Talker/Listener test failed or is missing. (0.5 pts) | No evidence of ROS 2 installation or functionality. (0 pts) | **1.0** |
| **Part E: micro-ROS Agent & Network** | Terminal screenshot proves the micro-ROS agent is successfully built and listening on port 8888. (1.0 pt) | Agent is built (shows workspace setup) but fails to run or listen on the correct port. (0.5 pts) | Workspace not created; Agent build failed or missing. (0 pts) | **1.0** |
| **Part E: ESP32 Hardware Integration** | Screenshot clearly shows `ros2 topic echo /esp32_ping` receiving incrementing integers from the ESP32. (1.5 pts) | Code uploaded to ESP32 successfully, but no messages are arriving at the Ubuntu Agent (network/topic error). (0.75 pts) | ESP32 not flashed or not communicating. (0 pts) | **1.5** |
| **Documentation & Code Quality** | Submission is clearly formatted, and the `.ino` code file is included with correct network modifications. (0.5 pts) | Submission is disorganized, or the code file is missing/unmodified. (0.25 pts) | No document submitted. (0 pts) | **0.5** |
| **Total** | | | | **5.0 / 5.0** |