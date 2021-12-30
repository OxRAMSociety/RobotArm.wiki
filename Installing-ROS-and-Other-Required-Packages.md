NOTE: We will be using `catkin build` to create and manage a workspace rather than `catkin_make`.

http://wiki.ros.org/melodic/Installation/Ubuntu
Install ROS (Full Desktop version) using the instructions in the link provided. Also follow the instructions for installing rosdep.


http://docs.ros.org/en/melodic/api/moveit_tutorials/html/doc/getting_started/getting_started.html
Install MoveIt using the instructions in the link provided. Also follow the instructions to set up and configure a workspace using catkin, and add the line to automatically source the workspace to your `.bashrc`. You do not need to bother installing the config package for the panda arm, as we will be creating one for the RBX1 arm.


https://linuxize.com/post/getting-started-with-tmux/
OPTIONAL - Install Tmux. Given that we will often have 5 or more command line tabs running simultaneously when controlling the arm, this may prove to be very helpful for managing all of them.


https://github.com/equinor/kitchen-rbx1-ros
Download the RBX1 robot arm's GitHub repo. Move the `rbx1_urdf` folder to the `src` folder in your new workspace.


http://docs.ros.org/en/melodic/api/moveit_tutorials/html/doc/setup_assistant/setup_assistant_tutorial.html
Use the MoveIt Setup Assistant to configure the arm for use with MoveIt.

Notes for Each Step:
1 - Choose 'Create New MoveIt Configuration Package'. To load the URDF for the RBX1, select 'Browse' and select the file in the following location in your workspace: `/ws_moveit/src/rbx1_urdf/urdf/rbx1.urdf`. Then select 'Load Files'.