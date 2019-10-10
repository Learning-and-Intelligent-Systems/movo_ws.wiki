##  movo_7dof_moveit_config & movo_moveit_config
Both of these launch the arm manipulation demos. More details soon.

## movo_common
contains system info:
### movo_config
contains movo config bash file. [decently documented by kinova](https://github.com/Kinovarobotics/kinova-movo/tree/master/movo_common/movo_config)

### movo_description
contains movo urdf file and meshes

### movo_msgs
contains the movo_msgs.msg package that gets imported when you write code for the robot

### movo_navigation
contains some of the files used for the movo default teleop

### movo_third_party
third party libraries movo uses like the kinect stuff

## movo_demos