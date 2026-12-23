# learning_tf2_cpp

A ROS 2 TF2 example in which one turtle follows another. The package broadcasts the poses of two turtles as `world -> turtle1` and `world -> turtle2` transforms, then has `turtle2` look up `turtle1` through TF and generate velocity commands to follow it.

## Features

- Starts a `turtlesim` window.
- Converts the poses of `turtle1` and `turtle2` into TF transforms and broadcasts them on `/tf`.
- Spawns `turtle2` through `/spawn`.
- Looks up `turtle1` relative to `turtle2` and publishes `/turtle2/cmd_vel` at 1 Hz.
- Starts RViz2 with `turtle_tf.rviz` to display the coordinate frames.

## Requirements

- ROS 2 (Humble or Jazzy)
- `rclcpp`, `rclcpp_components`
- `tf2`, `tf2_ros`
- `geometry_msgs`
- `turtlesim`
- `rviz2`

Install dependencies (Humble example):

```bash
sudo apt update
sudo apt install \
  ros-humble-turtlesim \
  ros-humble-tf2-ros \
  ros-humble-rclcpp-components \
  ros-humble-rviz2
```

## Build and run

Clone the repository into a ROS 2 workspace `src` directory and build the package:

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
git clone https://github.com/tudoupr/20240816.git

# The repository root contains an empty COLCON_IGNORE, which makes colcon
# skip learning_tf2_cpp.
rm -f 20240816/COLCON_IGNORE

cd ~/ros2_ws
source /opt/ros/humble/setup.bash
colcon build --packages-select learning_tf2_cpp
source install/setup.bash
ros2 launch learning_tf2_cpp turtle_tf2_demo_launch.py
```

After launch:

- `turtle1` appears in the `turtlesim` window.
- Once the `/spawn` service is ready, `TurtleTfListener` spawns `turtle2` at `(2.0, 2.0, 0.0)`.
- RViz2 opens with the TF display configuration loaded.
- `turtle2` moves toward `turtle1` based on the current TF relationship.

## Launched nodes

| Node / container | Purpose |
|-|-|
| `turtlesim_node` | Turtle simulator providing pose topics and the `/spawn` service |
| `turtle1_tf_broadcaster` | Loads `TurtleTfBroadcaster` and broadcasts `world -> turtle1` |
| `turtle2_tf_broadcaster` | Loads `TurtleTfBroadcaster` and broadcasts `world -> turtle2` |
| `turtle2_listen_turtle1` | Loads `TurtleTfListener`, listens to TF, and controls `turtle2` |
| `rviz2` | Loads `config/turtle_tf.rviz` to display coordinate frames |

## Topics, services, and TF

| Name | Type | Direction / description |
|-|-|-|
| `/turtle1/pose` | `turtlesim/msg/Pose` | `turtlesim` -> `TurtleTfBroadcaster` |
| `/turtle2/pose` | `turtlesim/msg/Pose` | `turtlesim` -> `TurtleTfBroadcaster` |
| `/turtle2/cmd_vel` | `geometry_msgs/msg/Twist` | `TurtleTfListener` -> `turtlesim`, 1 Hz |
| `/spawn` | `turtlesim/srv/Spawn` | `TurtleTfListener` creates `turtle2` |
| `/tf` | `tf2_msgs/msg/TFMessage` | Broadcasts `world -> turtle1` and `world -> turtle2` |

## Parameters

| Parameter | Default | Node | Purpose |
|-|-|-|-|
| `turtle_name` | `turtle1` | `TurtleTfBroadcaster` | Selects the pose topic to subscribe to and the child frame name to broadcast |
| `target_frame` | `turtle1` | `TurtleTfListener` | Selects the target frame for `turtle2` to follow |

## Following control

`TurtleTfListener` calculates velocity from the position `(x, y)` of `target_frame` as seen in the `turtle2` frame:

```text
linear.x  = 0.5 * sqrt(x² + y²)
angular.z = atan2(y, x)
```

The velocity command is published to `/turtle2/cmd_vel` at 1 Hz.

## Repository layout

```text
learning_tf2_cpp/
├── CMakeLists.txt
├── package.xml
├── config/
│   └── turtle_tf.rviz
├── include/learning_tf2_cpp/
│   ├── turtle_tf_broadcaster.hpp
│   └── turtle_tf_listener.hpp
├── launch/
│   └── turtle_tf2_demo_launch.py
└── src/
    ├── turtle_tf_broadcaster.cpp
    └── turtle_tf_listener.cpp
```

## Notes

- The root `COLCON_IGNORE` causes `colcon` to skip the entire repository directory. Remove it before building, or copy only `learning_tf2_cpp` into the workspace `src` directory.
- RViz2 requires a graphical display.
- `turtle2` is spawned by the listener node. Stop any previous `turtlesim` and launch processes before starting again.
- The package `LICENSE` is Apache-2.0.
