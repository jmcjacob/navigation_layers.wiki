Document your startups and all links here!

1. `source ~/catkin_ws/devel/setup.bash` in each tab
1. `roslaunch strands_morse uol_mht_morse.launch env:=uol_mht_human_nocam_fast`
1. In order to be able to use the `human_pose_simulator` we need a static transform that link the simulation coordinate system `/world` to the robot's map `/map`: ` rosrun tf static_transform_publisher 2.5 3.2 0.01 0 0 0 /world /map 50` (the coordinates are taking form the MORSE [builder script](https://github.com/strands-project/strands_morse/blob/indigo-devel/uol/uol_mht_nocam_fast.py#L15) of the robot's start position.
1. `roslaunch strands_morse uol_mht_nav2d.launch'