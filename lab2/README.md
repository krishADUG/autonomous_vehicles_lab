# Lab 2: Particle Filter and Sensor Modeling

This ROS package contains the second assignment for the AI-for-self-driving-cars course.
It includes code for particle-filter localization, sensor modeling, motion propagation, and resampling.

## Package contents

- `src/MotionModel.py` - kinematic motion model for propagating particles using motor and servo state.
- `src/ParticleFilter.py` - particle filter node that integrates motion, sensor, and resampling models.
- `src/ReSample.py` - resampling algorithms including naive and low variance resampling.
- `src/SensorModel.py` - laser sensor model for updating particle weights from scan data.
- `src/utils.py` - shared utilities for map transforms and conversions.
- `launch/MotionModel.launch` - launch the motion model node.
- `launch/ParticleFilter.launch` - launch the particle filter node.
- `launch/ReSample.launch` - launch the resampling test node.
- `launch/SensorModel.launch` - launch the sensor model node using a ROS bag and map server.
- `bags/laser_scans/` - example bag files for sensor model testing.

## What this lab does

- Estimates robot pose using a particle filter.
- Uses a kinematic motion model to propagate particles from vehicle odometry/servo commands.
- Uses a laser sensor model to weight particles based on range observations.
- Resamples particles using either naive or low-variance sampling.

## Prerequisites

- ROS 1 catkin workspace
- `rospy`, `std_msgs`, `nav_msgs`, `sensor_msgs`, `geometry_msgs`, `tf`, `vesc_msgs`
- `range_libc` for fast range queries
- A sourced workspace: `source devel/setup.bash`

## Build and run

From the catkin workspace root:

```bash
catkin_make
source devel/setup.bash
```

Then launch the nodes you need:

```bash
roslaunch lab2 MotionModel.launch
roslaunch lab2 ParticleFilter.launch
roslaunch lab2 SensorModel.launch
roslaunch lab2 ReSample.launch
```

## Notes

- `SensorModel.launch` includes a default `bag_path` that may need to be updated for your environment.
- `package.xml` and `CMakeLists.txt` currently contain placeholder metadata; update maintainer/license fields if required.
- This package is designed for the course lab and assumes the required ROS topics and map service are available.

## Helpful files

- `lab2_spec.pdf` - lab assignment specification.
- `bags/laser_scans/` - sample laser scan bag files used in lab tests.

## Answers and code modifications for `lab2_spec.pdf`

### Lab answers summary

- Motion model noise was chosen to reflect realistic actuation and pose uncertainty. The current implementation uses:
  - `KM_V_NOISE = 0.05` for velocity noise
  - `KM_DELTA_NOISE = 0.2` for steering angle noise
  - `KM_X_FIX_NOISE = 0.01`, `KM_Y_FIX_NOISE = 0.02` for positional noise after propagation
  - `KM_THETA_FIX_NOISE = 0.1` for heading noise
  These values preserve the deterministic kinematic update while adding enough variance to model imperfect control and sensor uncertainty.

- The laser sensor model is implemented as a precomputed mixture table of four components: hit, short, max, and random. The current weights are:
  - `Z_HIT = 0.85`
  - `Z_SHORT = 0.05`
  - `Z_MAX = 0.05`
  - `Z_RAND = 0.05`
  - `SIGMA_HIT = 2`
  This makes the hit model dominant while still allowing for sensor noise, missed returns, and random measurements.

- The resampling answer is implemented in `src/ReSample.py`:
  - `resample_naiive()` uses weighted sampling with `np.random.choice` and replacement.
  - `resample_low_variance()` uses one random start `r`, then equally spaced thresholds and `np.digitize()` to generate lower-variance resampling.

- The particle filter architecture follows the assignment design: particles are initialized globally on permissible map cells, updated asynchronously by motion and sensor inputs, and resampled when a new laser scan arrives.

### What each Python script was edited to do

- `src/MotionModel.py`
  - Converts VESC motor and servo messages into controls using configured offsets and gains.
  - Samples noisy speed and steering commands for each particle.
  - Applies the kinematic car motion model to update x, y, and θ in-place.
  - Adds per-particle process noise in position and heading.
  - Provides visualization support for motion model testing.

- `src/SensorModel.py`
  - Down-samples laser scans and replaces invalid ranges with `MAX_RANGE_METERS`.
  - Precomputes a sensor likelihood table over expected and observed pixel ranges.
  - Uses `range_libc` ray casting to compute expected measurements for all particles.
  - Updates particle weights in-place and applies a squashing exponent to avoid over-peaked distributions.

- `src/ReSample.py`
  - Implements both naive and low-variance particle resampling.
  - Uses weight normalization and in-place updates of `self.particles`.
  - Includes a test harness in `__main__` to compare sampling behavior across trials.

- `src/ParticleFilter.py`
  - Initializes particles over permissible map cells and converts them to world coordinates.
  - Computes the expected pose using weighted average for x/y and circular mean for θ.
  - Resets particles around an RViz-clicked initial pose with Gaussian noise.
  - Publishes inferred pose, particle visualization, laser scan, and odometry topics.
  - Triggers resampling on laser updates and visualizes the filter state after each step.



