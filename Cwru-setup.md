Install ROS according to the directions on http://www.ros.org/wiki/ROS/Installation for CTurtle on your OS . If using Ubuntu, make sure to select the CWRU mirror. For example, on 10.04 Lucid:

@sudo sh -c 'echo "deb http://mobilerobots.case.edu/mirror/code.ros.org/packages/ros/ubuntu/ lucid main" > /etc/apt/sources.list.d/ros-latest.list'@

Install the package "sudo apt-get install ros-cturtle-base" to get the base system.

To setup the CWRU specific repositories, do the following:

# Create a folder to hold your development stacks (I use ~/code/dev_stacks)
@mkdir -p ~/code/dev_stacks@
# Add that folder to your ROS_PACKAGE_PATH in your .bashrc. For example, add
@export ROS_PACKAGE_PATH=/home/eric/code/dev_stacks:$ROS_PACKAGE_PATH@
# Source your updated .bashrc
@source ~/.bashrc@
# Clone cwru-robotics/cwru-ros-pkg to that directory (see the home pages for the repository for the exact URL)
@cd ~/code/dev_stacks@
@git clone git://github.com/cwru-robotics/cwru-ros-pkg.git@
# Do @rosmake --rosdep-install cwru_semi_stable@ to build all of our packages.
