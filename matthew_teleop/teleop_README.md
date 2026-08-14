## Remote Robot Operation, or Teleop

<img width="2880" height="2160" alt="image" src="https://github.com/user-attachments/assets/0ea40ae7-1913-4caf-a088-64c1fd0e0c67" />



(This section was taken directly from the main README)
- This project was a simple, easy-to-use teleop utility built to support the needs of my other projects
- Open two terminals (herefater refered to as T1 and T2)
  - In T1: ros2 launch kaiaai_bringup physical.launch.py
  - In T2: cd /ros_ws/src/matthew_summer26
  - In T2: ros2 run matthew_teleop teleop

<img width="975" height="664" alt="image" src="https://github.com/user-attachments/assets/49c71288-e668-42c8-9b2e-3d1434e3e7da" />


## Function Definitions
- TeleopNode.__init__()
    - This is the function that creates a new Telop_Node object
    - This function allows the user to change:
        - How often to publish new directions to the robot
        - Maximum speed that the robot can move
        - The starting speed the robot will have
        - How much the robot speeds up or slows down each time you press a key

- TeleopNode.get_key()
    - This function is a helper directly responsible for reading what key(s) the user has pressed

- TeleopNode.timer_callabck()
    - This function runs over and over again based on the frequency specified in __init__
    - This function is responsible for publishing current state information to the user in an easy to read way
    - This funciton recieves the pressed keys from get_key, and is thereofre responsible for:
        - Changing the linear and angular speed of the robot
        - Initiating an immediate emergency stop when instructed by the user

- TeleopNode.main()
    - This function is the entry point where the ndoe is created and started
