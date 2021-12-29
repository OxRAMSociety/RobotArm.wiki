NOTE: We will be using `catkin build` to create and manage a workspace rather than `catkin_make`.

http://wiki.ros.org/melodic/Installation/Ubuntu
Install ROS (Full Desktop version) using the instructions in the link provided. Also follow the instructions for installing rosdep.


http://docs.ros.org/en/melodic/api/moveit_tutorials/html/doc/getting_started/getting_started.html
Install MoveIt using the instructions in the link provided. Also follow the instructions to set up and configure a workspace using catkin, and add the line to automatically source the workspace to your `.bashrc`. You do not need to bother installing the config package for the panda arm, as we will be creating one for the RBX1 arm.


https://linuxize.com/post/getting-started-with-tmux/
OPTIONAL - Install Tmux. Given that we will often have 5 or more command line tabs running simultaneously when controlling the arm, this may prove to be very helpful for managing all of them.


https://github.com/equinor/kitchen-rbx1-ros
Download the URDF RBX1 robot arm's GitHub repo. Move the `rbx1_urdf` folder to the `src` folder in your new workspace.

http://docs.ros.org/en/melodic/api/moveit_tutorials/html/doc/setup_assistant/setup_assistant_tutorial.html