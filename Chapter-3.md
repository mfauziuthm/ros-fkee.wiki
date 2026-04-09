# Basic Concepts

## 📚 Essential Companion Resource:
As you work through these fundamental concepts, it is highly recommended to bookmark and follow along with the [Official ROS 2 Jazzy Tutorials Website](https://docs.ros.org/en/jazzy/Tutorials.html). The official documentation provides up-to-date, step-by-step interactive guides specifically tailored for the Jazzy Jalisco distribution, ensuring your environment and commands are perfectly aligned.

3.1 File System

In ROS 2, your robotics application lives inside a workspace (e.g., ros2_ws). When you build this workspace, ROS 2 generates a specific folder structure to manage your code, executables, and logs:

src/: The core of your workspace. This is where you create your ROS 2 packages and write your source code.

build/: Contains intermediate files used by the system during the compilation process.

install/: Holds the final built executables and setup scripts (like setup.bash). You must source this directory to make your newly built nodes accessible in your terminal. (For Jazzy, you generally source /opt/ros/jazzy/setup.bash globally, and install/setup.bash for your local workspace).

log/: Stores logging information from the build process, which is incredibly useful for debugging compilation errors.