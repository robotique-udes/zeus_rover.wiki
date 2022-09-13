# Overview
The autonomous navigation mode was developped according to the URC2022 requirements. The path planning and control functionnalities are handled by the default ROS navigation stack. 

Since the ROS navigation stack does not meet the requirements on it's own, a custom package ([goal_manager](https://github.com/STEVE-Rover/goal_manager)) was created to act as a wrapper to add the missing functionnalities.  It allows to pass a list of WGS84 coordinates as goals and adopts the appropriate behavior depending on the goal type (normal, post or gate). For post or gate, the aruco detection will be activated when the rover is within a close range to the target.

The following figure shows the architecture of the autonomous navigation.
![Autonomous navigation diagram](images/autonomous_navigation_diagram.png?raw=true "Autonomous navigation diagram")

For localization, the global position is determined using an RTK GPS. This gives a good enough position that only using this sensor is sufficient for the position. The data is converted to something the ROS navigation stack will understand thanks to our custom [gnss_to_map](https://github.com/STEVE-Rover/gnss_to_map) package. The global orientation, a mix of gyroscope data and RTK GPS data is used. For more information about how the heading is calculated, see the documentation of our custom [gps_heading](https://github.com/STEVE-Rover/gps_heading) package. We decided to go with this approach instead of using a magnetometer because we found it to be unreliable and pratically impossible to cover it from magnetic interference.

# Usage
1. Start the rover and run the basic nodes as described in [Teleoperating the rover](Teleoperating-the-rover.md)
2. Start the autonomous navigation nodes with
    ```bash
    roslaunch zeus_nav autonomous_navigation.launch
    ```
3. Follow the instructions in the [goal_manager usage documentation](https://github.com/STEVE-Rover/goal_manager#usage). 