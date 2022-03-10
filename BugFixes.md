# Fixes for common bugs/issues
This page contains solutions for common problems that might be encountered during the installation and testing of GBPlanner2. The page will be updated as new bugs/issues are found.

## Issue with reading xacro file on ROS-Melodic
This is a known issue in the community and xacro 1.14.13 fixes this. However, as of March 10, 2022, it is not synced with the public ros repositories. You can either install this version from the source or via the ros-testing repositories. The instructions for doing the same can be found here: [http://wiki.ros.org/TestingRepository](http://wiki.ros.org/TestingRepository)

Further information about the issue:  
https://github.com/ethz-asl/rotors_simulator/issues/695#issue-113445556  
https://github.com/ros/xacro/issues/316#issue-1155057122  
https://github.com/ros/rosdistro/issues/32236