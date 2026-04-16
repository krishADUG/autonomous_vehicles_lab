# Autonomous Vehicles Lab Repository

This repository contains course assignments and a final project for mobile robotics / autonomous vehicle labs.

## Folder overview

- `lab1/`
  - First lab package with a PID-based line follower and a laser-based wanderer.
  - Contains `src/`, `launch/`, sample ROS bag files, and helper utilities.

- `lab2/`
  - Second lab package focused on particle filter localization, sensor modeling, motion propagation, and resampling.
  - Contains `src/`, `launch/`, and example bag files for testing.

- `lab3/`
  - Third lab package implementing MPPI control for goal-directed driving.
  - Contains the MPPI controller node, launch file, and map assets.

- `final/`
  - Final project package that brings together path planning, localization, control, and perception.
  - Contains ROS nodes for line following, laser-based wandering, particle filtering, path planning, ROI processing, and related launch files.

## How to use

Each folder is a separate ROS1 package. 

## Notes

- The packages are designed for ROS 1.
- Each package includes its own `CMakeLists.txt` and `package.xml`.
- Use the included `launch/` files to start package nodes, and refer to each package's own README for details.
