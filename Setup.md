# Setup Instructions
`cd catkin_ws/src`\
`mkdir phantomx && cd phantomx`\
`git clone https://github.com/dgitz/phantomx_control.git`\
`git clone https://github.com/dgitz/phantomx_gazebo.git`\
`git clone https://github.com/dgitz/phantomx_description`\
`cd ..`\
`git clone https://github.com/dgitz/hexapod_robot.git`\
`cd ..`\
`rosdep install --from-paths src -i -y --rosdistro melodic`\
`catkin_make`
