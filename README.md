# lidarre

ROS 1 (`catkin`) C++ driver package and Python subscriber scripts for the **Benewake TFmini / TFmini Plus** infrared LiDAR rangefinder, publishing live distance measurements as `sensor_msgs/Range` messages on `/tfmini_ros_node/TFmini`.

---

## Repository Structure

| Path | Language | Responsibility |
| :--- | :--- | :--- |
| `TFmini-ROS/tfmini_ros/src/TFmini.cpp` & `include/TFmini.h` | C++ | Serial UART packet parser and sensor driver for the Benewake TFmini rangefinder. |
| `TFmini-ROS/tfmini_ros/src/TFmini_ros_node.cpp` | C++ (`roscpp`) | ROS 1 publisher node (`tfmini_ros_node`) streaming distance readings to `/tfmini_ros_node/TFmini` (`sensor_msgs/Range`). |
| `TFmini-ROS/tfmini_ros/launch/tfmini.launch` | ROS Launch XML | Starts `tfmini_ros_node` (`/dev/ttyUSB0` at `115200` baud) and a `static_transform_publisher` (`base_link` → `TFmini`). |
| `TFmini-ROS/tfmini_ros/scripts/tfmini_sub.py` | Python (`rospy`) | Continuous ROS subscriber logging incoming `Range.range` readings from `/tfmini_ros_node/TFmini`. |
| `TFmini-ROS/tfmini_ros/scripts/tfmini_sub_distance.py` | Python (`rospy`) | Polling listener using `rospy.wait_for_message` with a 1-second timeout to print single-shot distance readings. |
| `lidarre/TFmini-ROS/` | C++ / Python | Nested backup copy of the `tfmini_ros` package with an alternate `tfmini_sub.py`. |

---

## ROS Interface

| Item | Name / Type | Details |
| :--- | :--- | :--- |
| **Node** | `tfmini_ros_node` | Configured via `serial_port` (default `/dev/ttyUSB0`) and `baud_rate` (default `115200`). |
| **Published Topic** | `/tfmini_ros_node/TFmini` (`sensor_msgs/Range`) | Object distance in meters (publishes only when a target is within sensor range). |
| **TF Transform** | `base_link` → `TFmini` | Identity static transform at `100 ms` period. |

---

## Build & Run

1. Copy `TFmini-ROS/tfmini_ros` into your ROS 1 workspace (`~/catkin_ws/src/`) and build:
   ```bash
   cd ~/catkin_ws
   catkin_make
   source devel/setup.bash
   ```
2. Grant serial permissions if needed (`sudo chmod 666 /dev/ttyUSB0`) and launch the driver:
   ```bash
   roslaunch tfmini_ros tfmini.launch
   ```
3. Inspect distance readings in another terminal:
   ```bash
   rosrun tfmini_ros tfmini_sub.py
   # or single-shot polling with timeout:
   rosrun tfmini_ros tfmini_sub_distance.py
   ```
