# 🔬 ROS 2 Core Communication (Publish/Subscribe)

### 🎯 Objective
To develop practical competency in creating ROS 2 packages and establishing one‑way communication between nodes using Topics.

---

### 🛠️ Part A: Psychomotor Tasks (5 Marks)
**Instructor Observation:** Students must successfully demonstrate the working system to the instructor to receive full marks.

Steps 1–5 instructions will be disclosed in the **UTHM‑Author platform** during the lab session.  
Students must follow the platform guidance to complete the tasks.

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
**Student must log in to UTHM‑Author to get the instruction and submit the lab report there.**

---

### 🤝 Part C: Affective Assessment (1 Mark)
**Instructor Observation:**
- Student maintains a clean digital workspace (meaningful variable names, proper indentation, sufficient comments).
- Student demonstrates **independent working skills** and upholds professional ethics (no plagiarism).

---

### 📘 Reference Diagram
**Sonar Sensor Node (Publisher)** → **/obstacle_distance (Topic)** → **Collision Monitor Node (Subscriber)**  

![ROS2 Communication Flow](https://copilot.microsoft.com/th/id/BCO.2ce66e74-30e4-44b6-bfe4-856830890274.png)
