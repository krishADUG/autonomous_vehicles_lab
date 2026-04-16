# Lab 1: AI for Self-Driving Cars

This ROS package contains the first assignment for the AI-for-self-driving-cars course.
It includes two Python nodes: a path-following PID controller and a laser-based wanderer.

## Package structure

- `src/line_follower.py` - PID-based planner follower that reads a pose plan and publishes Ackermann steering commands.
- `src/laser_wanderer.py` - reactive laser-based controller that evaluates trajectory rollouts and avoids collisions.
- `launch/line_follower.launch` - launch configuration for the line follower node.
- `launch/laser_wanderer.launch` - launch configuration for the laser wanderer node.
- `bags/` - sample ROS bag data used for testing and playback.
- `lab1_results/` - saved results and example node files.
- `test.txt` - notes/test output from development.

## What this lab does

### Line follower
- Subscribes to a trajectory plan on `/planner_node/car_plan`.
- Uses current pose from `/sim_car_pose/pose`.
- Computes steering commands published to `/vesc/high_level/ackermann_cmd_mux/input/nav_0`.
- Uses PID control and a fixed lookahead to follow the given plan.

### Laser wanderer
- Subscribes to laser scans on `/scan`.
- Evaluates candidate steering rollouts using a simple cost function.
- Publishes the selected steering command to `/vesc/high_level/ackermann_cmd_mux/input/nav_0`.
- Publishes rollout visualization poses to `/laser_wanderer/rollouts`.

## Prerequisites

- ROS 1 (catkin workspace)
- `rospy`, `std_msgs`, `geometry_msgs`, `sensor_msgs`, `ackermann_msgs`
- A built workspace that sources `devel/setup.bash`

## Build and run

1. From the root of your catkin workspace:

```bash
catkin_make
source devel/setup.bash
```

2. Run the line follower node:

```bash
roslaunch lab1 line_follower.launch
```

3. Run the laser wanderer node:

```bash
roslaunch lab1 laser_wanderer.launch
```

> Note: these nodes expect ROS topics to be available for the simulator or vehicle stack.

## Notes

- The package metadata in `package.xml` is still placeholder content; update maintainer and license information as needed.
- If the ROS launch files do not start the nodes directly in your environment, the Python scripts can be executed manually after sourcing the workspace.
- Tuning parameters for PID and rollout generation is required for stable performance.

## Helpful files

- `src/utils.py` - utility functions used by both controllers.
- `CMakeLists.txt` - ROS package build configuration.
- `package.xml` - ROS package manifest.
