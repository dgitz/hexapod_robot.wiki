# Simulation Usage Instructions

## Launching
`roslaunch phantomx_gazebo phantomx_gazebo.launch`\
`roslaunch hexapod_robot move_base.launch`


## Closing Gazebo
To close Gazebo quickly, do the following from the `hexapod_robot/src/` directory:\
`./scripts/kill_gazebo.sh`


## Updating urdf
`cd ~/catkin_ws/src/phantomx/phantomx_description/urdf/`\
`xacro phantomx.xacro > autogen_phantomx.urdf`
