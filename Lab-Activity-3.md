# 🔬 Advanced Communication (Services)

## 🎯 Objective
To implement synchronous, request/response communication by writing a Service server and client to control robot hardware states.

---

## 🛠️ Part A: Psychomotor Tasks (5 Marks)
**Instructor Observation:** Students must successfully demonstrate the working system to the instructor to receive full marks.

1. **Workspace Setup**  
   - Navigate to your `ros2_ws/src` directory.  
   - Create a new package named `lab3_services` with dependencies: `rclpy` (or `rclcpp`), `std_msgs`, and `std_srvs`.

2. **The Service Server (Controllable Sensor)**  
   - Write a node named `controllable_sonar`.  
   - It should publish the decreasing distance to `/obstacle_distance` just like in Lab 2.  
   - **New Feature:** Add a Service Server named `/toggle_sonar` using the `SetBool` service type.  
     - If the service receives a request with `data=True`, the sensor should publish data.  
     - If `data=False`, the timer should stop publishing and log: **"Sonar disabled."**

3. **The Service Client (Controller)**  
   - Write a node named `sonar_controller`.  
   - On startup, it should send a request to `/toggle_sonar` with `data=False` to turn the sensor off.  
   - Wait for the response and print the response message to the terminal.

4. **Build and Source**  
   - Modify your `setup.py` (or `CMakeLists.txt`) to register both executables.  
   - Build the workspace using `colcon build`.  
   - Source the setup file.

5. **Execution**  
   - Open two terminals:  
     - Run `controllable_sonar` in the first → it should publish.  
     - Run `sonar_controller` in the second → the publisher in the first terminal should stop.

6. **CLI Verification**  
   - Open a third terminal.  
   - Manually turn the sensor back on:  
     ```bash
     ros2 service call /toggle_sonar std_srvs/srv/SetBool "{data: True}"
     ```

---

## 🧠 Part B: Cognitive Assessment (3 Marks)
Students must answer the following questions in their lab report.

1. **(1 Mark)** Explain the fundamental difference in communication style between a ROS 2 **Topic** and a ROS 2 **Service**.  
   - Give a real-world robotics example for when you would use each.

2. **(1 Mark)** A Service requires a `.srv` definition (like `SetBool`).  
   - What are the two distinct parts that make up the structure of a Service definition?

3. **(1 Mark)** If your `sonar_controller` client node attempts to send a request before the `controllable_sonar` server node is fully running:  
   - What will happen?  
   - Which ROS 2 client library method can you use to prevent this error?

---

## 🤝 Part C: Affective Assessment (1 Mark)
**Assessed via instructor observation during the lab session.**

- **Professional Ethics & Organization:**  
  - The student handles errors gracefully in their code (e.g., failed service calls).  
  - The student maintains organized code files and adheres to lab regulations.
