# learning_tf2_cpp

基于 ROS 2 TF2 的海龟跟随示例。程序将两只海龟的位姿广播为 `world -> turtle1`、`world -> turtle2` 坐标变换，并由 `turtle2` 监听 `turtle1` 的 TF，生成速度指令实现跟随。

## 功能

- 启动 `turtlesim` 仿真窗口。
- 将 `turtle1`、`turtle2` 的位姿转换为 TF 变换并广播到 `/tf`。
- 通过 `/spawn` 创建 `turtle2`。
- 监听 `turtle1` 相对于 `turtle2` 的坐标变换，按 1 Hz 发布 `/turtle2/cmd_vel`。
- 启动 RViz2，加载 `turtle_tf.rviz` 查看 TF 坐标关系。

## 环境依赖

- ROS 2（Humble 或 Jazzy）
- `rclcpp`、`rclcpp_components`
- `tf2`、`tf2_ros`
- `geometry_msgs`
- `turtlesim`
- `rviz2`

安装依赖示例（以 Humble 为例）：

```bash
sudo apt update
sudo apt install \
  ros-humble-turtlesim \
  ros-humble-tf2-ros \
  ros-humble-rclcpp-components \
  ros-humble-rviz2
```

## 构建与运行

将仓库放入 ROS 2 工作空间的 `src` 目录后构建：

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
git clone https://github.com/tudoupr/20240816.git

# 仓库根目录存在空的 COLCON_IGNORE，会让 colcon 跳过其下的 learning_tf2_cpp
rm -f 20240816/COLCON_IGNORE

cd ~/ros2_ws
source /opt/ros/humble/setup.bash
colcon build --packages-select learning_tf2_cpp
source install/setup.bash
ros2 launch learning_tf2_cpp turtle_tf2_demo_launch.py
```

启动后会看到：

- `turtlesim` 窗口出现 `turtle1`。
- `TurtleTfListener` 等待 `/spawn` 服务就绪后创建 `turtle2`，初始位置为 `(2.0, 2.0, 0.0)`。
- RViz2 打开并加载 TF 显示配置。
- `turtle2` 按当前 TF 关系持续朝 `turtle1` 移动。

## 启动节点

| 节点 / 容器 | 作用 |
|-|-|
| `turtlesim_node` | 海龟仿真器，提供位姿话题和 `/spawn` 服务 |
| `turtle1_tf_broadcaster` | 加载 `TurtleTfBroadcaster`，广播 `world -> turtle1` |
| `turtle2_tf_broadcaster` | 加载 `TurtleTfBroadcaster`，广播 `world -> turtle2` |
| `turtle2_listen_turtle1` | 加载 `TurtleTfListener`，监听 TF 并控制 `turtle2` |
| `rviz2` | 加载 `config/turtle_tf.rviz` 显示坐标帧 |

## 话题、服务与 TF

| 名称 | 类型 | 方向 / 说明 |
|-|-|-|
| `/turtle1/pose` | `turtlesim/msg/Pose` | `turtlesim` → `TurtleTfBroadcaster` |
| `/turtle2/pose` | `turtlesim/msg/Pose` | `turtlesim` → `TurtleTfBroadcaster` |
| `/turtle2/cmd_vel` | `geometry_msgs/msg/Twist` | `TurtleTfListener` → `turtlesim`，1 Hz |
| `/spawn` | `turtlesim/srv/Spawn` | `TurtleTfListener` 创建 `turtle2` |
| `/tf` | `tf2_msgs/msg/TFMessage` | 广播 `world -> turtle1`、`world -> turtle2` |

## 参数

| 参数 | 默认值 | 节点 | 作用 |
|-|-|-|-|
| `turtle_name` | `turtle1` | `TurtleTfBroadcaster` | 指定订阅的位姿话题及广播的子坐标系名称 |
| `target_frame` | `turtle1` | `TurtleTfListener` | 指定 `turtle2` 要跟随的目标坐标系 |

## 跟随控制逻辑

`TurtleTfListener` 使用 `target_frame` 在 `turtle2` 坐标系下的位置 `(x, y)` 计算速度：

```text
linear.x  = 0.5 * sqrt(x² + y²)
angular.z = atan2(y, x)
```

速度指令以 1 Hz 发布到 `/turtle2/cmd_vel`。

## 目录结构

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

## 注意事项

- 仓库根目录的 `COLCON_IGNORE` 会导致 `colcon` 跳过整个仓库目录；构建前需要移除，或者只把 `learning_tf2_cpp` 复制到工作空间的 `src` 下。
- 启动 RViz2 需要图形显示环境。
- `turtle2` 由监听节点自动创建，重复启动前先关闭旧的 `turtlesim` 和 launch 进程。
- 包内 `LICENSE` 为 Apache-2.0。
