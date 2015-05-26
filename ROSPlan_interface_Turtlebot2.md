ROSPlan_interface_Turtlebot2
============================

This package makes the robot to rotate around quickly so that the laser scans (white lines created in Rviz when robot is facing an obstacle) can be matched to the map in order to localise the vehicle. Instead of manually giving a pose estimate of the robot in RViz, this component will be able to "_localise_" the robot in current map; so that pose of robot in `sh /base_link` will match actual location in /map.  