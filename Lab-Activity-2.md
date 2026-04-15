# ROS 2 Core Communication (Publish/Subscribe)

### 🎯 Objective
To develop practical competency in creating ROS 2 packages and establishing one‑way communication between nodes using Topics.

---

### 🛠️ Part A: Psychomotor Tasks (5 Marks)
**Instructor Observation:** Students must successfully demonstrate the working system to the instructor to receive full marks.

1. **Workspace Setup**
   - Navigate to `ros2_ws/src`.
   - Create a new Python (or C++) package named `lab2_communication` with dependencies `rclpy` (or `rclcpp`) and `std_msgs`.

2. **Publisher Node**
   - Implement a node named `sonar_sensor` that simulates an ultrasonic distance sensor.
   - Publish a decreasing float value (starting at 5.0 m, decreasing by 0.1) to the topic `/obstacle_distance` at **2 Hz**.

3. **Subscriber Node**
   - Implement a node named `collision_monitor` subscribing to `/obstacle_distance`.
   - Print the received distance to the terminal.
   - If the distance < 1.0 m, display: **“WARNING: Collision Imminent!”**

4. **Build and Source**
   - Modify `setup.py` (or `CMakeLists.txt`) to register both executables.
   - Build the package using `colcon build` and source with `source install/setup.bash`.

5. **Execution**
   - Run `sonar_sensor` in one terminal.
   - Run `collision_monitor` in another terminal.

6. **CLI Verification**
   - Verify raw data stream:
     ```bash
     ros2 topic echo /obstacle_distance
     ```
   - Visualize node‑topic relationships:
     ```bash
     ros2 run rqt_graph rqt_graph
     ```
   - Confirm that `sonar_sensor` publishes to `/obstacle_distance` and `collision_monitor` subscribes correctly.

---

### 🧠 Part B: Cognitive Assessment (3 Marks)
**Student must log in to UTHM‑Author to get the instructions and submit the lab report there.**

---

### 🤝 Part C: Affective Assessment (1 Mark)
**Instructor Observation:**
- Student maintains a clean digital workspace (meaningful variable names, proper indentation, sufficient comments).
- Student demonstrates **independent working skills** and upholds professional ethics (no plagiarism).

---

### 📘 Reference Diagram
**Sonar Sensor Node (Publisher)** → **/obstacle_distance (Topic)** → **Collision Monitor Node (Subscriber)**  

![ROS2 Communication Flow](https://copilot.microsoft.com/th/id/BCO.2ce66e74-30e4-44b6-bfe4-856830890274.png)
