# Mobile Robotics Final Project

This ROS package contains the final mobile robotics project for the course. It includes motion modeling, localization, planning, and control examples built on ROS 1.

## Package contents

- `src/line_follower.py` - follow a plan using PID control on steering.
- `src/laser_wanderer.py` - reactive obstacle avoidance using laser scans and rollout evaluation.
- `src/PathPlanner.py` and `src/path_planner.py` - path planning utilities for generating goal-directed plans.
- `src/ParticleFilter.py` - particle filter state estimation.
- `src/MotionModel.py` - kinematic motion model for particle propagation.
- `src/SensorModel.py` - laser sensor model for particle weight updates.
- `src/ReSample.py` - particle resampling methods.
- `src/ROI.py` - region-of-interest image processing utilities.
- `src/PID.py` - PID controller helpers.
- `src/utils.py` - shared utilities for transformations, conversions, and ROS support.
- `launch/line_follower.launch` - launch the line follower node.
- `launch/ROI.launch` - launch the ROI processing node.
- `launch/PathPlanner.launch` - launch the path planner.
- `launch/ParticleFilter.launch` - launch the particle filter.
- `maps/` - stored environment maps used by the package.
- `waypoints/` - waypoint data and planned paths.

## What this project does

This final project demonstrates several mobile robotics capabilities:

- plan following via `line_follower.py`
- laser-based wanderer navigation
- particle filter localization
- motion model simulation and trajectory generation
- planning using waypoints and path planning scripts
- region-of-interest image processing for perception tasks

## Prerequisites

- ROS 1 catkin workspace
- `rospy`, `std_msgs`, `geometry_msgs`, `sensor_msgs`, `nav_msgs`, `ackermann_msgs`
- A sourced workspace: `source devel/setup.bash`

## Build and run

From the root of your catkin workspace:

```bash
catkin_make
source devel/setup.bash
```

Then launch the package components you want to run:

```bash
roslaunch final line_follower.launch
roslaunch final ROI.launch
roslaunch final PathPlanner.launch
roslaunch final ParticleFilter.launch
```

## Notes

- The package manifest (`package.xml`) currently contains placeholder maintainer and license information.
- The `CMakeLists.txt` is a standard ROS package template and does not currently declare package dependencies beyond `catkin`.
- Use the `maps/` folder and waypoint files in `waypoints/` to configure environment-specific experiments.

## Helpful files

- `src/notes_pri.txt` - developer notes and project reminders.
- `waypoints/paths/` - example path CSV files.
- `maps/` - map files used for planning and localization.

## Recommended workflow

1. Source your workspace.
2. Launch the desired ROS nodes.
3. Verify topics and map service are available.
4. Tune launch parameters and script settings as needed for your environment.
