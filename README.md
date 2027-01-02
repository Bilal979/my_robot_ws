## Simulation Demo

![ROS 2 Differential Drive Robot Simulation](media/robot_demo.gif)

# ROS 2 Differential-Drive Robot

A compact ROS 2 and Gazebo Sim project demonstrating how to describe,
visualize, and simulate a custom mobile robot. The workspace brings together a
modular Xacro robot model, ROS 2 launch files, an RViz configuration, and
`ros2_control` integration for controlling the robot in simulation.

## What this project demonstrates

- Building a robot model from reusable Xacro files, including links, joints,
  visual and collision geometry, materials, and inertial properties.
- Describing a simple differential-drive platform with two powered wheels and
  a caster wheel.
- Publishing the robot model and its transforms with `robot_state_publisher`.
- Inspecting the robot and its frames in RViz.
- Spawning the model in Gazebo Sim and using Gazebo's `ros2_control` hardware
  interface to control the drive wheels.
- Running the `joint_state_broadcaster` and `diff_drive_controller`
  controllers to publish joint states and odometry and accept velocity commands.

The robot model uses a rectangular base (0.6 m × 0.4 m × 0.2 m), two drive
wheels (0.1 m radius), and a spherical caster. Its dimensions and geometry are
defined in the Xacro files and can be adapted for experiments.

## Packages

| Package | Purpose |
| --- | --- |
| `my_robot_description` | Robot model, `ros2_control` hardware interface definition, RViz configuration, and a launch setup for viewing the model. |
| `my_robot_bringup` | Gazebo simulation launch file, controller configuration, and ROS–Gazebo clock bridge configuration. |

## Repository layout

```text
src/
├── my_robot_bringup/
│   ├── config/
│   │   ├── gazebo_bridge.yaml
│   │   └── my_robot_controllers.yaml
│   └── launch/
│       └── my_robot.launch.xml
└── my_robot_description/
    ├── launch/
    │   ├── display.launch.py
    │   └── display.launch.xml
    ├── rviz/
    │   └── urdf_config.rviz
    └── urdf/
        ├── common_properties.xacro
        ├── mobile_base.xacro
        ├── mobile_base_gazebo.xacro
        └── my_robot.urdf.xacro
```

## Requirements

Use a ROS 2 installation that is compatible with Gazebo Sim and the `ros_gz`
packages. The workspace relies on:

- `xacro`
- `robot_state_publisher`
- `joint_state_publisher_gui`
- `rviz2`
- `ros_gz_sim`
- `ros_gz_bridge`
- `controller_manager`
- `joint_state_broadcaster`
- `diff_drive_controller`
- `gz_ros2_control`

Install the ROS 2 and Gazebo packages appropriate for your ROS 2 distribution
before building. Package names and compatible simulator versions can vary by
distribution.

## Build

From the workspace root, source your ROS 2 installation and install any
dependencies declared by the packages:

```bash
source /opt/ros/$ROS_DISTRO/setup.bash
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

In each new terminal, source both the ROS 2 installation and this workspace
before running its launch files:

```bash
source /opt/ros/$ROS_DISTRO/setup.bash
source install/setup.bash
```

## Run

### View the robot in RViz

```bash
ros2 launch my_robot_description display.launch.py
```

This starts the robot state publisher, joint-state publisher GUI, and RViz with
the project's saved configuration. An equivalent XML launch file is also
available:

```bash
ros2 launch my_robot_description display.launch.xml
```

### Launch the Gazebo simulation

```bash
ros2 launch my_robot_bringup my_robot.launch.xml
```

The bringup launch file starts an empty Gazebo Sim world, publishes the robot
description, spawns the robot, loads the Gazebo `ros2_control` plugin, starts
the `joint_state_broadcaster` and `diff_drive_controller`, bridges Gazebo's
clock to ROS 2, and opens RViz.

To verify that both controllers are active:

```bash
ros2 control list_controllers
```

The controller configuration is in
`my_robot_bringup/config/my_robot_controllers.yaml`. It defines:

- `joint_state_broadcaster/JointStateBroadcaster`, which publishes wheel joint
  states on `/joint_states`.
- `diff_drive_controller/DiffDriveController`, which uses
  `base_left_wheel_joint` and `base_right_wheel_joint`, publishes odometry, and
  accepts velocity commands on
  `/diff_drive_controller/cmd_vel`.

### Drive the robot

Keep the bringup launch running, then start `teleop_twist_keyboard` in another
terminal:

```bash
source /opt/ros/$ROS_DISTRO/setup.bash
source install/setup.bash

ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args \
  -p stamped:=true \
  -p use_sim_time:=true \
  -r cmd_vel:=/diff_drive_controller/cmd_vel
```

Use the keyboard controls printed by `teleop_twist_keyboard` to move the
robot. If the command is not available, install the ROS 2
`teleop_twist_keyboard` package for your distribution.

## ROS–Gazebo bridge

The bridge configuration in `my_robot_bringup/config/gazebo_bridge.yaml`
currently connects Gazebo's `/clock` topic to ROS 2 for simulation time.
Velocity commands, wheel joint states, and robot transforms are handled by
`ros2_control` and the controller state publishers rather than by the legacy
Gazebo diff-drive and joint-state publisher plugins.

## Project scope

This repository focuses on robot description and basic simulation bringup. It
does not currently include a navigation stack, mapping, localization, or
perception pipeline. These can be added as future extensions to the platform.
