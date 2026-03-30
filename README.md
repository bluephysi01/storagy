# 🤖 Storagy AMR – ROS 2 자율주행 모바일 로봇 패키지

자율주행 모바일 로봇 **Storagy**의 ROS 2 워크스페이스 소스 패키지입니다.  
SLAM, 자율주행(Navigation2), 모터 제어, ArUco 마커 도킹 등 AMR 구동에 필요한 전체 소프트웨어 스택을 포함합니다.

---

## 📋 목차

- [시스템 요구 사항](#-시스템-요구-사항)
- [디렉토리 구조](#-디렉토리-구조)
- [패키지 설명](#-패키지-설명)
  - [storagy](#1-storagy--로봇-디스크립션--런치--설정)
  - [motor_driver2](#2-motor_driver2--모터-드라이버--오도메트리)
  - [aruco_moving1](#3-aruco_moving1--aruco-마커-도킹)
  - [OrbbecSDK_ROS2](#4-orbbecsdkros2--깊이-카메라-드라이버)
  - [navigation2](#5-navigation2--nav2-자율주행-스택)
- [ROS 토픽 & TF 구조](#-ros-토픽--tf-구조)
- [주요 런치 명령어](#-주요-런치-명령어)
- [설정 파일 가이드](#-설정-파일-가이드)
- [하드웨어 구성](#-하드웨어-구성)
- [주의 사항](#-주의-사항)

---

## 🖥 시스템 요구 사항

| 항목 | 사양 |
|------|------|
| **OS** | Ubuntu 22.04 LTS |
| **ROS 2** | Humble Hawksbill |
| **Python** | 3.8+ |
| **주요 의존성** | `navigation2`, `cartographer_ros`, `sick_scan_xd`, `orbbec_camera`, `cv_bridge`, `python3-opencv` |

---

## 📁 디렉토리 구조

```
storagy_src/
├── storagy/                  # 로봇 디스크립션, 런치파일, 설정 (ament_cmake)
│   ├── urdf/                 # URDF 로봇 모델
│   │   ├── storagy.urdf      #   메인 로봇 모델 (base_link, 휠, LiDAR, 카메라)
│   │   └── common_properties.urdf
│   ├── meshes/               # 3D 메쉬 파일 (STL)
│   │   ├── sensors/          #   LiDAR, 카메라 메쉬
│   │   ├── wheels/           #   휠 메쉬
│   │   └── bases/            #   본체 메쉬
│   ├── models/               # Gazebo 시뮬레이션 모델
│   ├── launch/               # 런치 파일
│   │   ├── bringup.launch.py            # ★ 전체 시스템 통합 런치
│   │   ├── hardware_bringup.launch.py   # 하드웨어 (모터, LiDAR, 카메라)
│   │   ├── robot_state_publisher.launch.py
│   │   ├── rviz2.launch.py
│   │   ├── navigation2/                 # Nav2 관련 런치
│   │   │   ├── navigation2.launch.py
│   │   │   ├── navigation_launch.py
│   │   │   ├── localization_launch.py
│   │   │   └── bringup_launch.py
│   │   ├── cartographer/                # SLAM 런치
│   │   │   ├── cartographer.launch.py
│   │   │   └── occupancy_grid.launch.py
│   │   └── test/                        # 개별 테스트 런치
│   ├── config/               # 센서 설정 파일
│   │   ├── cartographer/     #   Cartographer SLAM 설정
│   │   ├── sick_scan_xd/     #   SICK TiM 5xx LiDAR 설정
│   │   └── simulations/      #   시뮬레이션 설정
│   ├── param/                # 파라미터 파일
│   │   ├── setting.yaml      #   LED 밝기, 로컬 플래너, 볼륨
│   │   └── navigation2/
│   │       └── storagy.yaml  #   Nav2 전체 파라미터 (AMCL, costmap, planner 등)
│   ├── behavior_trees/       # BT XML (Nav2 복구 동작 포함)
│   ├── map/                  # 사전 생성된 맵 파일 (.pgm + .yaml)
│   ├── path/                 # 경로 데이터 (CSV)
│   ├── rviz/                 # RViz 설정 파일
│   └── worlds/               # Gazebo 월드 파일
│
├── motor_driver2/            # 모터 드라이버 노드 (ament_python)
│   ├── motor_driver2/
│   │   └── motor_driver2.py  # ★ 시리얼 통신 기반 모터 제어 + 오도메트리
│   ├── setup.py
│   └── package.xml
│
├── aruco_moving1/            # ArUco 마커 도킹 패키지 (ament_python)
│   ├── aruco_moving/
│   │   ├── aruco_detector.py # ★ ArUco 마커 검출 노드
│   │   └── aruco_moving.py   # ★ 마커 기반 도킹 제어 노드
│   ├── launch/
│   │   └── aruco_docking.launch.py  # 도킹 시스템 런치
│   ├── setup.py
│   └── package.xml
│
├── OrbbecSDK_ROS2/           # Orbbec 깊이 카메라 SDK (외부 패키지)
│   ├── orbbec_camera/        #   카메라 드라이버 노드
│   ├── orbbec_camera_msgs/   #   커스텀 메시지
│   └── orbbec_description/   #   카메라 URDF
│
├── navigation2/              # Navigation2 스택 (외부 패키지)
│   ├── nav2_amcl/            #   AMCL 위치추정
│   ├── nav2_bt_navigator/    #   Behavior Tree 네비게이터
│   ├── nav2_costmap_2d/      #   코스트맵
│   ├── nav2_dwb_controller/  #   DWB 로컬 플래너
│   ├── nav2_planner/         #   글로벌 플래너
│   ├── nav2_map_server/      #   맵 서버
│   └── ...                   #   (기타 Nav2 서브 패키지)
│
└── Log/                      # Orbbec SDK 로그 파일
```

---

## 📦 패키지 설명

### 1. `storagy` – 로봇 디스크립션 & 런치 & 설정

> **빌드 타입**: `ament_cmake` | **버전**: 1.0.0

로봇의 URDF 모델, 각종 런치 파일, Navigation2 파라미터, Cartographer SLAM 설정 등을 포함하는 **중심 패키지**입니다.

**URDF 로봇 모델 (`storagy.urdf`)**

| 프레임 구조 | 설명 |
|-------------|------|
| `base_footprint` → `base_link` | 로봇 본체 (400×300×260 mm) |
| `base_link` → `wheel_front_left_link` | 좌측 전륜 (r=65mm) |
| `base_link` → `wheel_front_right_link` | 우측 전륜 (r=65mm) |
| `base_link` → `front_base_scan` | 전방 2D LiDAR (SICK TiM 5xx) |
| `base_link` → `camera_link` → `camera_rgb_frame` → `camera_color_optical_frame` | Orbbec 깊이 카메라 |
| `base_link` → `imu_link` | IMU 센서 |

---

### 2. `motor_driver2` – 모터 드라이버 & 오도메트리

> **빌드 타입**: `ament_python` | **실행 노드**: `motor_driver2`

시리얼 통신(`/dev/ttyS4`, 115200 bps)을 통해 VCU(Vehicle Control Unit)와 통신하는 핵심 하드웨어 드라이버입니다.

**주요 기능:**
- `/cmd_vel` (Twist) 수신 → 선속도/각속도를 VCU로 전송
- VCU로부터 오도메트리(Px, Py, Yaw), 배터리 전압, 무게 데이터 수신
- `/odom` (Odometry) 및 `odom → base_footprint` TF 퍼블리시
- LED 상태 제어 (READY, DRIVING, OBSTACLE_STOP, ARRIVE, BATTERY_UNDER10, ERROR)
- 비상 정지(Emergency) 명령 처리
- 릴레이/밝기 제어

**시리얼 프로토콜:**

```
[PC → VCU] 12 bytes
| start(1) | Vx(4) | Wz(4) | LED(1) | Relay(1) | checksum(1) |

[VCU → PC] 24 bytes
| start(1) | emergency(1) | Px(4) | Py(4) | Yaw(4) | Voltage(4) | Weight(4) | checksum(1) | end(1) |
```

---

### 3. `aruco_moving1` – ArUco 마커 도킹

> **빌드 타입**: `ament_python` | **실행 노드**: `aruco_detector`, `aruco_moving`

ArUco 마커를 인식하여 자동 도킹을 수행하는 패키지입니다. 두 개의 노드로 구성됩니다.

#### 3-1. `aruco_detector` (ArUco 마커 검출)

| 항목 | 내용 |
|------|------|
| **구독 토픽** | `/camera/color/image_raw` (Image) |
| **발행 토픽** | `/aruco_detected` (Bool), `/aruco_pose` (PoseStamped), `/aruco_result_image` (Image) |
| **마커 사전** | `DICT_4X4_50` |
| **포즈 추정** | `cv2.solvePnP` (카메라 내부 파라미터 사용) |

**주요 파라미터:**
- `marker_length` (기본값: 0.05m) – 마커 한 변의 길이
- `target_marker_id` (기본값: -1) – 인식할 마커 ID (-1이면 전체)
- `fx`, `fy`, `cx`, `cy` – 카메라 내부 파라미터

#### 3-2. `aruco_moving` (MarkerDockingController)

PID 제어 기반 도킹 컨트롤러로 3단계 로직으로 동작합니다:

```
[마커 미감지] → 제자리 회전 (재탐색, 0.5 rad/s)
[마커 감지 + 오프셋 > 2cm] → 정렬 모드 (P 제어 angular)
[마커 감지 + 오프셋 ≤ 2cm] → 접근 모드 (PID 선속도 제어)
[목표 거리 20cm ± 2cm 도달] → 도킹 완료 → /docking_complete 발행
```

| 제어 파라미터 | 값 |
|--------------|-----|
| 거리 PID (Kp, Ki, Kd) | 1.2, 0.0, 0.3 |
| 정렬 P 게인 (Kp_a) | 2.0 |
| 최대 선속도 | 0.3 m/s |
| 최대 각속도 | 1.0 rad/s |
| 목표 도킹 거리 | 0.20 m |

---

### 4. `OrbbecSDK_ROS2` – 깊이 카메라 드라이버

> **외부 패키지** (Orbbec 공식 SDK)

Orbbec Astra Stereo U3 깊이 카메라의 ROS 2 드라이버입니다. RGB 이미지, 깊이 영상, 포인트 클라우드를 제공합니다.

---

### 5. `navigation2` – Nav2 자율주행 스택

> **외부 패키지** (ROS 2 Navigation2 공식)

AMCL 위치추정, 코스트맵, 글로벌/로컬 플래너, Behavior Tree 네비게이터 등 완전한 자율주행 스택입니다.

---

## 🔗 ROS 토픽 & TF 구조

### 주요 토픽

| 토픽 | 메시지 타입 | 발행 노드 | 설명 |
|------|-----------|----------|------|
| `/cmd_vel` | `geometry_msgs/Twist` | Nav2 / 사용자 | 로봇 속도 명령 |
| `/odom` | `nav_msgs/Odometry` | `motor_driver2` | 오도메트리 |
| `/scan` | `sensor_msgs/LaserScan` | `sick_scan_xd` | 2D LiDAR 스캔 |
| `/camera/color/image_raw` | `sensor_msgs/Image` | `orbbec_camera` | RGB 이미지 |
| `/aruco_detected` | `std_msgs/Bool` | `aruco_detector` | 마커 감지 여부 |
| `/aruco_pose` | `geometry_msgs/PoseStamped` | `aruco_detector` | 마커 위치 |
| `/docking_complete` | `std_msgs/Bool` | `aruco_moving` | 도킹 완료 플래그 |
| `/battery_voltage` | `std_msgs/String` | `motor_driver2` | 배터리 전압 |
| `/emergency` | `std_msgs/String` | 외부 | 비상 정지 (`brake`/`release`) |
| `/robot_state` | `std_msgs/String` | 외부 | LED 상태 제어 |

### TF 트리

```
map
 └── odom                          (Nav2 AMCL 제공)
      └── base_footprint           (motor_driver2 제공)
           └── base_link
                ├── wheel_front_left_link
                ├── wheel_front_right_link
                ├── front_base_scan        (2D LiDAR)
                ├── imu_link
                └── camera_link
                     └── camera_rgb_frame
                          └── camera_color_optical_frame
```

---

## 🚀 주요 런치 명령어

### 전체 시스템 시작 (실제 로봇)

```bash
ros2 launch storagy bringup.launch.py
```

이 명령은 아래 구성요소를 한 번에 실행합니다:
- `robot_state_publisher` (URDF → TF)
- `hardware_bringup` (모터 드라이버, LiDAR, 깊이 카메라)
- `navigation2` (Nav2 스택)
- `rviz2` (시각화)

### 개별 실행

```bash
# SLAM (지도 생성)
ros2 launch storagy cartographer.launch.py

# 자율주행 (기존 맵 사용)
ros2 launch storagy navigation2.launch.py

# ArUco 도킹
ros2 launch aruco_moving aruco_docking.launch.py
```

### ArUco 도킹 파라미터 설정

```bash
ros2 launch aruco_moving aruco_docking.launch.py \
    marker_length:=0.05 \
    target_marker_id:=0 \
    camera_topic:=/camera/color/image_raw
```

---

## ⚙ 설정 파일 가이드

| 파일 | 위치 | 설명 |
|------|------|------|
| `setting.yaml` | `storagy/param/` | LED 밝기, 로컬 플래너 선택, 볼륨 |
| `storagy.yaml` | `storagy/param/navigation2/` | Nav2 전체 파라미터 (AMCL, costmap, planner, controller) |
| `map.yaml` + `map.pgm` | `storagy/map/` | 사전 생성된 Occupancy Grid 맵 |
| `*.xml` | `storagy/behavior_trees/` | Nav2 Behavior Tree (복구 동작, 리플래닝 등) |
| `sick_tim_5xx_front.yaml` | `storagy/config/sick_scan_xd/` | SICK TiM 5xx LiDAR 설정 |

---

## 🔧 하드웨어 구성

| 구성 요소 | 사양 | 비고 |
|----------|------|------|
| **구동 모터** | 차동 구동 (2WD) | 시리얼 `/dev/ttyS4` @ 115200 bps |
| **2D LiDAR** | SICK TiM 5xx | 전방 장착, 프레임: `front_base_scan` |
| **깊이 카메라** | Orbbec Astra Stereo U3 | 전방 상부 장착, 프레임: `camera_link` |
| **IMU** | 내장 | 프레임: `imu_link` |
| **VCU** | Vehicle Control Unit | 오도메트리 + 배터리 + 무게 센서 통합 |

---

## ⚠ 주의 사항

1. **시리얼 포트 권한**: 모터 드라이버 노드 실행 전 시리얼 포트 접근 권한이 필요합니다.
   ```bash
   sudo chmod 666 /dev/ttyS4
   # 또는 사용자를 dialout 그룹에 추가
   sudo usermod -aG dialout $USER
   ```

2. **카메라 USB 권한**: Orbbec 카메라 사용 시 udev 규칙 설정이 필요할 수 있습니다.

3. **맵 파일**: `storagy/map/` 디렉토리에 사전 생성된 맵이 포함되어 있습니다. 새로운 환경에서는 Cartographer로 맵을 먼저 생성해야 합니다.

4. **Navigation2 파라미터**: `storagy/param/navigation2/storagy.yaml` 파일에서 로봇 크기, 속도 제한, 플래너 설정 등을 환경에 맞게 조정하세요.

5. **ArUco 마커**: 도킹 시스템은 `DICT_4X4_50` 사전의 마커를 사용합니다. 마커 크기 파라미터(`marker_length`)는 실제 인쇄된 마커와 일치해야 합니다.

---

## 📄 라이선스

- `storagy`, `motor_driver2`, `aruco_moving1`: 프로젝트 자체 라이선스
- `OrbbecSDK_ROS2`: Apache License 2.0
- `navigation2`: BSD License
