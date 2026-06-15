# 경로 확인 이슈

이 문서는 현재 백업 구조와 실제 코드 안의 하드코딩 경로가 다른 부분을 기록한다. 목표는 리팩토링이 아니라 재현 백업이므로, 코드는 그대로 두고 실행 전에 확인할 지점만 남긴다.

## 하드코딩 경로

| 파일 | 현재 코드의 경로 | 현재 백업 구조 기준 |
|---|---|---|
| `turtlebot3_ws/src/manipulator/launch/manipulatorCtrl.launch.py` | `/home/jetson/turtlebot3_ws/src/DynamixelSDK/ros/dynamixel_sdk_examples/src/read_write_node_omx.py` | `~/turtlebot3_ws/src/dynamixel_sdk_examples/src/read_write_node_omx.py` |
| `turtlebot3_ws/src/manipulator/launch/manipulatorGUI.launch.py` | `/home/jetson/turtlebot3_ws/src/DynamixelSDK/ros/dynamixel_sdk_examples/src/read_write_node_omx.py` | `~/turtlebot3_ws/src/dynamixel_sdk_examples/src/read_write_node_omx.py` |
| `turtlebot3_ws/src/camera_ros/camera_ros/publisher.py` | `/home/jetson/turtlebot3_ws/src/camera_ros/camera_ros/` | `~/turtlebot3_ws/src/camera_ros/camera_ros/` |
| `turtlebot3_ws/src/mediapipe_hand_tracker/mediapipe_hand_tracker/hand_tracker_node.py` | `/home/jetson/mp_env/...` | Jetson의 `mp_env` 존재 여부 확인 |

## 고정값

| 파일 | 값 | 확인 내용 |
|---|---|---|
| `turtlebot3_ws/src/rtreebot/web/user.html` | `ws://10.59.121.144:3000` | 실제 Jetson IP로 변경 |
| `turtlebot3_ws/src/manipulator/launch/*.launch.py` | `/dev/ttyACM1` | Dynamixel/OpenRB 포트 확인 |

## 처리 기준

GitHub 백업 단계에서는 실제 수업/Jetson 코드의 흔적을 보존한다. 실행이 막히면 위 경로를 현재 Jetson 구조에 맞게 바꾼 뒤, 그 변경을 별도 커밋으로 남긴다.
