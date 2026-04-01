# 📖 Chapter 2: ROS 2 Architecture, Workspaces, and Packages

## 1. The ROS 2 Workspace: Your Development Factory
In standard software development, you might just create a folder on your desktop and put a Python script inside. ROS 2 requires a much more organized structure called a **Workspace**. 

Think of a workspace as a self-contained factory where you write, compile, and store your robotics software. 

![Diagram showing the standard ROS 2 workspace directory tree](insert_link_to_workspace_structure_here.png)
*(Figure 2.1: The standard ROS 2 workspace directory tree.)*

When you create a workspace (e.g., `~/ros2_ws`), it is divided into four main directories:
* **`src` (Source):** This is the *only* folder where you will actually write code. It contains all your raw Python scripts, C++ files, and configuration files.
* **`build`:** Where intermediate files are stored while the code is being compiled. You rarely need to touch this folder.
* **`install`:** Where the final, executable programs are placed after they are successfully built. When you run a ROS 2 command, it looks in this folder.
* **`log`:** Contains troubleshooting logs and warnings generated during the build process.

## 2. What is a ROS 2 Package?
You cannot just put a raw Python script into the `src` folder and expect ROS 2 to run it. All code in ROS 2 must be organized into **Packages**.

A package is the fundamental unit of ROS 2 code. It is a container that holds your code, data, and the instructions on how to build it. By breaking a robot's software into packages (e.g., a `camera_driver` package, a `wheel_control` package), developers can easily share and reuse code.

![Diagram showing the contents of a standard ROS 2 package](insert_link_to_package_structure_here.png)
*(Figure 2.2: The contents of a standard ROS 2 package, highlighting the package.xml and build files.)*

### The Two Types of Packages:
Depending on the programming language you are using, you will create one of two types of packages:
1. **`ament_python`:** Used for pure Python nodes.
2. **`ament_cmake`:** Used for C++ nodes (or packages that mix C++ and Python).

### Anatomy of a Package: The Vital Files
Every ROS 2 package, regardless of language, must have certain files for the system to recognize it:
* **`package.xml`:** The "ID Card" of your package. It contains metadata (package name, version, author email) and, most importantly, **dependencies** (what other ROS 2 packages your code needs to run).
* **`CMakeLists.txt` (for C++) OR `setup.py` (for Python):