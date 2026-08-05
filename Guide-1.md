# Docker for ROS2 Humble
> Note: Tested on Ubuntu 26.04 


### 1\. `Dockerfile`

Place this file in your project directory (`~/workspaces/ros2_workshop/Dockerfile`):

```Dockerfile
# Base image: ROS 2 Humble Desktop (Ubuntu 22.04)
FROM osrf/ros:humble-desktop

# Set ROS distro environment variable
ENV ROS_DISTRO=humble
ENV DEBIAN_FRONTEND=noninteractive

# Install ROS packages + system dependencies
RUN apt-get update && apt-get install -y \
    tree \
    nano \
    ros-$ROS_DISTRO-teleop-twist-keyboard \
    ros-$ROS_DISTRO-teleop-twist-joy \
    ros-$ROS_DISTRO-joy \
    ros-$ROS_DISTRO-twist-mux \
    ros-$ROS_DISTRO-usb-cam \
    ros-$ROS_DISTRO-camera-calibration \
    ros-$ROS_DISTRO-vision-msgs \
    ros-$ROS_DISTRO-turtlesim \
    python3-pip \
    python3-colcon-common-extensions \
    libzbar0 \
    portaudio19-dev \
    python3-pyaudio \
    joystick \
    jstest-gtk \
    gazebo11 \
    libgazebo11-dev \
    ros-$ROS_DISTRO-gazebo-ros-pkgs \
    ros-$ROS_DISTRO-gazebo-ros \
    # --- SLAM Toolbox + Nav2 stack ---
    ros-$ROS_DISTRO-slam-toolbox \
    ros-$ROS_DISTRO-nav2-bringup \
    ros-$ROS_DISTRO-nav2-controller \
    ros-$ROS_DISTRO-nav2-planner \
    ros-$ROS_DISTRO-nav2-lifecycle-manager \
    ros-$ROS_DISTRO-nav2-map-server \
    ros-$ROS_DISTRO-nav2-amcl \
    ros-$ROS_DISTRO-nav2-costmap-2d \
    ros-$ROS_DISTRO-nav2-rviz-plugins \
 && rm -rf /var/lib/apt/lists/*

# Constraints for numpy
RUN echo "numpy<2.0.0" > /constraints.txt
ENV PIP_CONSTRAINT=/constraints.txt

# Automatically source ROS 2 setup in every bash session
RUN echo "source /opt/ros/$ROS_DISTRO/setup.bash" >> /root/.bashrc

# Set default working directory inside container
WORKDIR /root/ros2_ws
```

### 2\. `docker-compose.yml`

Place this file in your project directory (`~/workspaces/ros2_workshop/docker-compose.yml`):

```yaml
services:
  ros2_humble:
    build: .
    container_name: ros2_humble_dev
    network_mode: host
    ipc: host
    privileged: true
    environment:
      - DISPLAY=${DISPLAY}
      - QT_X11_NO_MITSHM=1
      - LIBGL_ALWAYS_SOFTWARE=1
      - ROS_DISTRO=humble
      - RMW_IMPLEMENTATION=rmw_fastrtps_cpp   # Explicit DDS middleware
    volumes:
      - /tmp/.X11-unix:/tmp/.X11-unix:rw
      - ~/workspaces/ros2_workshop:/root/ros2_ws
    devices:
      - /dev/dri:/dev/dri             # Graphics forwarding
      - /dev/input:/dev/input         # Joysticks / Gamepads
      - /dev/video0:/dev/video0       # USB Camera
      - /dev/snd:/dev/snd             # Audio Devices
    stdin_open: true
    tty: true
```

### 3\. ⌨️ Quick `nano` Editor Controls

When editing files like `Dockerfile` inside the terminal using `nano`:

-   💾 **Save changes:** Press `Ctrl` + `O`, then press `Enter` to confirm the filename.

-   🚪 **Exit nano:** Press `Ctrl` + `X`.

### 4\. 🚀 Host Deployment Workflow

Run these commands from your host terminal inside `~/workspaces/ros2_workshop`:

```Bash
# Enable GUI display permissions for container applications
xhost +local:root

# Rebuild image to include updated Dockerfile packages (tree, nano, etc.)
docker compose build

# Launch container in background
docker compose up -d

# Open a bash terminal inside the container
docker compose exec ros2_humble bash

```

### 5\. 🔌 Connecting in VS Code

1.  Open **VS Code** on the host.

2.  Open Command Palette (`Ctrl+Shift+P`) ➔ Select **Dev Containers: Attach to Running Container...**

3.  Select `ros2_humble_dev`.

4.  Go to **File > Open Folder...** and select `/root/ros2_ws`.