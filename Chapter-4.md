# Robot Modeling, Transformations, and Simulation in ROS 2

---

## 4.1 Understanding ROS 2 Transformations (TF2)

In robotics, a robot consists of multiple physical parts (e.g., chassis, wheels, sensors, arms). Each part exists in a specific 3D space. **TF2 (Transform version 2)** is the ROS 2 package that lets the user keep track of multiple coordinate frames over time.

- TF2 maintains the relationship between coordinate frames in a **tree structure buffered in time**.  
- This allows users to transform points, vectors, and poses between any two coordinate frames at any desired point in time.

### 🔹 Core Concepts
- **Coordinate Frames**: Every component of a robot has its own local coordinate system (e.g., `base_link`, `lidar_link`).  
- **TF Tree**: Transformations are organized as a tree. Every frame has exactly one parent frame, preventing cycles.  
  - Common hierarchy: `map → odom → base_link → [sensor_links]`  
- **Broadcasters**: Nodes that publish transform data to `/tf` and `/tf_static`.  
- **Listeners**: Nodes that subscribe to `/tf`, storing the history of transforms and providing an API to query transforms.  

> **Note:**  
> - **Static transform (`/tf_static`)** → for components that never move relative to each other (e.g., camera fixed to chassis).  
> - **Dynamic transform (`/tf`)** → for moving parts (e.g., spinning wheel, robot moving relative to map).  

---

## 4.2 Unified Robot Description Format (URDF)

Before simulation, ROS 2 needs to know the robot’s structure, joints, and physical properties. The **URDF** is an XML format used to represent a robot model.

### 🔹 Key URDF Tags

| Tag        | Description |
|------------|-------------|
| `<robot>`  | Root element encapsulating the entire robot model. |
| `<link>`   | Defines a rigid body (visual geometry, collision geometry, inertial properties). |
| `<joint>`  | Defines the kinematic/dynamic connection between two links. |
| `<material>` | Defines color and texture of visual elements. |

### 🔹 Joint Types
- **fixed** → rigidly attached (e.g., caster wheel).  
- **continuous** → hinge with unlimited rotation (e.g., wheels).  
- **revolute** → hinge with limits (e.g., robotic elbow