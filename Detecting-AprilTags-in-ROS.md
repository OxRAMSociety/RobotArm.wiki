Requirements: [`apriltag`](https://github.com/AprilRobotics/apriltag) and [`apriltag_ros`](https://github.com/AprilRobotics/apriltag_ros) packages, both cloned into your workspace

This guide assumes you already have the Sonix webcam running with ROS.

1) Go to /apriltag_ros/config and edit both the config files to suit the AprilTags that you are using. You must specify the right AprilTag type, and add each AprilTag ID that you are using as well as their sizes.

2) Run the continuous detection node: `roslaunch apriltag_ros continuous_detection.launch camera_name:="/camera" image_topic:="/color/image_repub"`

We can visualise the AprilTag detection in RViz;

3) Load RViz: `rosrun rviz rviz`

4) Click "Add" and then select "TF" from the available options.

