# 📖 Chapter 4: Services and Actions in ROS 2

## 1. Beyond Topics: Why Do We Need More?
In Chapter 3, we learned about **Topics**, which use a Publish/Subscribe model. Topics are perfect for continuous streams of data, like a camera feed or wheel speeds. 

However, Topics are **unidirectional** and **continuous**. What if your robot needs to do something just *once*, and you need to know if it succeeded? 
* For example: "Turn on the flashlight" or "Calculate the inverse kinematics for this arm joint." 
* If you use a Topic, the publisher just shouts the command into the void and has no idea if the robot actually received it or completed the task.

To solve this, ROS 2 provides two other communication methods: **Services** and **Actions**.

## 2. Services: The Call-and-Response Model 📞
A **Service** is a synchronous, one-to-one communication system. It relies on a **Client/Server** architecture rather than Publisher/Subscriber.

![Diagram showing a ROS 2 Service architecture with a Client sending a Request and the Server sending a Response](insert_link_to_service_diagram_here.png)
*(Figure 4.1: The Service model. The Client waits until the Server provides a Response.)*

### How it Works:
1. **The Server** is a node that provides a specific capability (e.g., a node that can turn a physical LED on or off). It waits passively.
2. **The Client** sends a **Request** message to the Server (e.g., "Turn LED to ON").
3. The Server receives the request, performs the action, and sends a **Response** message back to the Client (e.g., "Success: LED is ON").

**Key Characteristics of Services:**
* **Synchronous:** When the Client sends a request, it usually pauses (blocks) what it is doing until it gets the response back.
* **Fast and Discrete:** Services are meant for tasks that happen almost instantly. You should never use a Service for a task that takes 10 seconds, because it will freeze your Client node for 10 seconds!

### Useful Service CLI Commands:
* `ros2 service list`: Shows all active services currently available in the network.
* `ros2 service type <service_name>`: Shows the message type the service requires.
* `ros2 service call <service_name> <service_type> <arguments>`: Allows you to manually trigger a service directly from your terminal.

## 3. Actions: The Goal-Oriented Model 🎯
What if you need the robot to perform a task that takes a long time? For example: "Navigate to the end of the hallway." 
* A Topic isn't right because you need to know when the robot arrives.
* A Service isn't right because it would freeze your program for the 5 minutes it takes the robot to drive there.

This is where **Actions** come in. Actions are for long-running, complex tasks. Like Services, they use a Client/Server model, but they are **asynchronous** and provide **feedback**.

![Diagram showing a ROS 2 Action architecture with Goal, Feedback, and Result](insert_link_to_action_diagram_here.png)
*(Figure 4.2: The Action model. It consists of three parts: a Goal, continuous Feedback, and a final Result.)*

### How an Action Works:
1. **Goal (Service):** The Action Client sends a "Goal" to the Action Server (e.g., "Drive to coordinate X:10, Y:5").
2. **Feedback (Topic):** While the robot is driving, the Action Server continuously sends "Feedback" updates back to the Client (e.g., "Current location is X:2. Distance remaining: 8m").
3. **Result (Service):** Once the robot reaches the destination, the Action Server sends a final "Result" (e.g., "Success: Reached destination").

**The Superpower of Actions:** Because Actions are asynchronous, the Client is not frozen. Even better, the Client can **cancel** the goal at any time! If an obstacle suddenly appears, the Client can send a cancel request to stop the robot before it reaches the original goal.

### Useful Action CLI Commands:
* `ros2 action list`: Shows all available action servers.
* `ros2 action send_goal <action_name> <action_type> <arguments>`: Sends a goal to the server from the terminal to test it.

## 4. Summary: When to use What?
Choosing the right communication paradigm is the most important part of designing a ROS 2 system. Use this cheat sheet:

| Communication Type | Model | Speed / Duration | Feedback? | Can be Canceled? | Best Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Topic** | Publisher / Subscriber | Continuous / Streaming | No | No | Sensor data (LiDAR, Camera), Motor speeds |
| **Service** | Client / Server | Instant / Fast | Yes (Response) | No | Changing settings, Quick calculations |
| **Action** | Client / Server | Long-running | Yes (Continuous) | **Yes** | Navigation, Robot arm grasping, complex routines |