# Chapter 2: Foundation

This chapter introduces the core prerequisites and foundational skills required before diving into **Robot Operating System (ROS 2)** development. Having a strong grasp of these tools and languages will significantly smooth out your learning curve and make building robotics applications much easier.

---

## 2.1 Linux Basic Commands

Being comfortable with Linux, specifically **Ubuntu 24.04**, is mandatory because ROS 2 and its tools are deeply integrated with it. You do not need to be a Linux system administrator, but you must be familiar with navigating the file system, managing permissions, and utilizing ROS 2’s command-line tools.

### Commonly Used CLI Examples

#### General Linux Operations

- **Navigation & Creation**
  - Create and navigate workspaces:
    ```bash
    mkdir -p ~/ros2_ws/src
    cd ~/ros2_ws
    ```

- **File Management**
  - Create files and grant execution permissions for Python nodes:
    ```bash
    touch my_node.py
    chmod +x my_node.py
    ```

- **System Maintenance**
  ```bash
  sudo apt update && sudo apt upgrade
  sudo apt install ros-jazzy-desktop
