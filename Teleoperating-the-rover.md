To teleoperate the rover you will need to power and start the rover, boot the base station computer and to connect it to the base station antenna. Once everything is booted, you can confirm that the connection works by pinging the [other devices on the network](List-of-ip-addresses).

Once all of the rover's computers are booted, the base nodes will automatically start thanks to the preconfigured [robot_upstart](robot_upstart-guide).

# Steps to connect and teleoperate the rover
1. On the base station computer, start the base station nodes with
    ```bash
    roslaunch zeus_control base_station.launch
    ```
    You should now see all of the ROS nodes running on the network, including the ones on the rover
    ```bash
    rosnode list
    ```

2. SSH into the rover's Jetson Xavier NX and execute the follwing command
    ```bash
    roslaunch zeus_control control.launch
    ```

3. On the base station computer, plug in the gamepad and launch the teleop_gamepade launch file.
    ```bash
    roslaunch zeus_control teleop_gamepad.launch
    ```
    You should now be able able to control the rover.

# Visualization
Three main tools are used to visualize the rover data: RViz, Mapviz and rqt_image_view

- RViz
    ```bash
    roslaunch zeus_viz
    ```

- Mapviz
    1. (optional) start the mapproxy server to have access to Google Maps satelite images
    ```bash
    cd ~/catkin_ws/src/zeus_rover/zeus_viz/src
    ./start_mapproxy.sh
    ```
    2. Launch Mapviz
    ```bash
    roslaunch zeus_viz mapviz.launch
    ```

- rqt_image_view
    ```bash
    rqt_image_view
    ```

# Troubleshooting
If the rover isn't responding to gamepad commands:
- Make sure you can ping the rover.
- Use `rostopic echo` to make sure the commands are reaching the rover.
- Check the watchdog status to make sure it is working properly and that all topics it is monitoring are publishing at the correct rate.
- If messages published from a node running on the base station computer aren't being received by the rover computers, make sure you have followed the multimaster setup guide correctly. If the problem persists, try restarting every computer and try again.