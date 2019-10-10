# kinova_movo_bare guide
The folder where all the default files for the movo are `~/movo_ws/src/kinova_movo_bare` has a lot of folders and can be confusing to navigate. This section is especially useful if you are trying to find a certain config file on the movo to get an idea of where it might be. It's also useful when writing code for the movo.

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
default demos for the movo
### maps
save your maps here for the movo to recognize them

## movo_desktop
### movo_viz
default rviz launch for viewing the robot

## movo_robot
### movo_bringup
contains movo bringup script

### movo_sensor_filters
contains some configs for sensors especially laser scanner

## movo_simulation
contains all the gazebo-related simulation tools for the movo