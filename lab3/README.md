# Lab 3: Model Predictive Path Integral (MPPI) Control

This ROS package contains the third assignment for the AI-for-self-driving-cars course.
It implements an MPPI controller that generates steering and speed commands from a goal pose and particle-filter state estimate.

## Package contents

- `src/MPPI.py` - main MPPI controller node using PyTorch and ROS.
- `launch/MPPI.launch` - launch file for starting the MPPI node.
- `maps/` - local map files used by the package or launch environment.
- `package.xml` - ROS package manifest.
- `CMakeLists.txt` - ROS package build configuration.

## What this lab does

- Implements an MPPI controller over a fixed horizon `T` with `K` rollout samples.
- Uses PyTorch to generate noisy control rollouts and evaluate their cost.
- Sends Ackermann drive commands to `/vesc/high_level/ackermann_cmd_mux/input/nav0`.
- Uses the `/pf/viz/inferred_pose` estimate from the particle filter as the current state.
- Allows goal setting through RViz via `/move_base_simple/goal`.
- Publishes rollout paths for visualization on `/mppi/paths`.

## Prerequisites

- ROS 1 catkin workspace
- `rospy`, `std_msgs`, `geometry_msgs`, `nav_msgs`, `ackermann_msgs`, `vesc_msgs`
- `torch` and CUDA support if available
- `rosbag` for any bag-based testing
- `move_base_simple/goal` topic support from RViz or a goal publisher
- A sourced workspace: `source devel/setup.bash`

## Build and run

From the catkin workspace root:

```bash
catkin_make
source devel/setup.bash
```

Then launch the MPPI controller:

```bash
roslaunch lab3 MPPI.launch
```

## Notes on current implementation

- `src/MPPI.py` initializes the controller with horizon `T`, number of rollouts `K`, noise covariance `sigma`, and temperature `_lambda`.
- It reads static map information from the ROS `static_map` service and builds a permissible-region mask.
- It subscribes to:
  - `/move_base_simple/goal` for goal selection
  - `/pf/viz/inferred_pose` for current pose updates from the particle filter
- It publishes:
  - Ackermann drive commands to `/vesc/high_level/ackermann_cmd_mux/input/nav0`
  - planned rollout paths to `/mppi/paths`

## What was edited/implemented

- `src/MPPI.py`
  - Added MPPI rollout generation and cost evaluation using PyTorch.
  - Built a `running_cost()` function that penalizes distance to the goal, control effort, and invalid map states.
  - Implemented `kinematic_model_step()` for forward propagation of controls using a bicycle kinematic model.
  - Added callback logic to update the current pose, compute controls, send commands, and visualize rollouts.
  - Included GPU-ready tensor types when CUDA is available.

- `launch/MPPI.launch`
  - Added a ROS launch file to start `MPPI.py` as a node.
  - Note: it currently passes generic `sub_topic`/`pub_topic` parameters, which should be reviewed and updated for your runtime environment.

## Recommendations

- Tune `T`, `K`, `sigma`, and `_lambda` to balance trajectory quality and runtime performance.
- Confirm the correct VESC topic names and goal topic before running on real hardware.
- If using CUDA, ensure `torch.cuda.is_available()` is true and GPU memory is sufficient.
- The current implementation is a lab skeleton with comments and TODOs; some cost and control-update details may need refinement for stable execution.
