+++
title = "Kinova Pick-and-Place Conveyor"
date = "2026-04-29"
weight = 2
image = "rviz-marker.png"
summary = "ROS 2 and Gazebo simulation: robot arm, conveyor and OpenCV block detection."
description = "ROS 2 and Gazebo simulation of a Kinova Gen3 Lite picking five block sizes off a conveyor, with a separate OpenCV block detector on a UR5e."
period = "March – April 2026"
role = "Team of two, ECE 383 final project. I worked on the vision nodes and the UR5e pick-and-place"
status = "Complete in simulation; vision and conveyor not integrated"
tools = ["ROS 2 Jazzy", "Gazebo Harmonic", "MoveIt 2", "OpenCV", "Python"]
links = [{ name = "GitHub", url = "https://github.com/hujohn1/pick-and-place-conveyor" }, { name = "Video", url = "https://youtu.be/3LXQvxrNYZ4" }]
+++

This was the final project for ECE 383 (Intro to Robotics) at Duke, done with Aizzat Chaudhury. A conveyor delivers blocks of different sizes to a robot arm, which picks each one up and sorts it. Everything runs in simulation.

The project has two halves. Aizzat built the Kinova Gen3 Lite and conveyor simulation. I worked on the OpenCV vision nodes and a separate pick-and-place with a UR5e arm.

## Conveyor and pick sequence

The belt is a custom SDF model with a moving surface on a prismatic joint. A ROS 2 topic, bridged to Gazebo, sets its speed. Five blocks, from 4 to 7 cm, are spawned one at a time at the far end of the belt.

For each block, MoveIt 2 plans the same sequence:

1. Open the gripper and move above the pickup point
2. Descend in a straight line to a height set by the block size
3. Close the gripper to a position calibrated for that block
4. Lift, move above the drop location, descend and release

## Finding the blocks

{{< fig src="cube-detection.png" alt="Terminal output with block coordinates next to a camera view with red, green and blue blocks outlined" width="700" >}}Detected blocks, with their positions in the camera and base frames{{< /fig >}}

A fixed camera above the workspace publishes color and depth images. The vision node:

* Thresholds the image in HSV for red, green and blue
* Finds the contours with `cv2.findContours` and takes the center of each block
* Reads the depth at that pixel and projects it to 3D with a pinhole camera model
* Transforms the point into the robot's base frame with TF2

{{< fig src="vision-pipeline.png" alt="Flow chart: pixel, depth, position in camera frame, TF transform, position in base frame" width="380" >}}Vision pipeline, from pixel to base frame{{< /fig >}}

To check the result, the node also publishes the position as a marker.

{{< fig src="rviz-marker.png" alt="UR5e arm in RViz with a red marker at the detected block position" width="600" >}}UR5e in RViz, with the red block's position drawn as a marker{{< /fig >}}

## Results and limitations

The Kinova picked and placed all five block sizes from the conveyor, and the detector located the colored blocks. We ran into problems with different ROS and Gazebo versions, so we didn't get the camera feeding the conveyor pipeline.

* The UR5e pick-and-place worked except for attaching the block to the gripper in simulation.
* HSV thresholds are sensitive to lighting, and dark blue was hard to classify reliably.
* Inverse kinematics sometimes gave discontinuous solutions.
