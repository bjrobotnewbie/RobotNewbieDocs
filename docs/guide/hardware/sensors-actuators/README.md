# 传感器与执行器

传感器与执行器是机器人感知环境和执行动作的核心硬件。传感器负责采集环境信息，执行器负责将控制指令转化为物理运动。

## 项目列表

- [传感器](/guide/hardware/sensors/README)
  - [深度相机](/guide/hardware/sensors/depth-camera/README)
  - [触觉传感](/guide/hardware/sensors/tactile-sensing/README)
- [电机控制](/guide/hardware/motor-control/README) - STM32电机驱动
- [DynamixelSDK（ROBOTIS Dynamixel SD…）](/guide/hardware/sensors-actuators/DynamixelSDK/README)
- [LDS（支持 YDLIDAR X2/X3/X4、…）](/guide/hardware/sensors-actuators/LDS/README)
- [ouster-sdk（跨平台 C++ 和 Python SDK…）](/guide/hardware/sensors-actuators/ouster-sdk/README)
- [Livox-SDK2（接收激光雷达数据并控制激光雷达的驱动程序…）](/guide/hardware/sensors-actuators/Livox-SDK2/README)
- [invensense-imu（Arduino 与 CMake 库：用于…）](/guide/hardware/sensors-actuators/invensense-imu/README)
- [products（超核电子产品资料）](/guide/hardware/sensors-actuators/products/README)
- [YDLidar-SDK（接收 YD LiDAR 数据的驱动程序及…）](/guide/hardware/sensors-actuators/YDLidar-SDK/README)
- [Payload-SDK（DJI Payload SDK 官方仓库）](/guide/hardware/sensors-actuators/Payload-SDK/README)
- [apple-lidar-stream（使用 open3d 流式处理 Apple…）](/guide/hardware/sensors-actuators/apple-lidar-stream/README)
## 分类说明

| 项目 | 主要内容 | 技能要点 |
|------|---------|---------|
| **传感器** | 深度相机、触觉传感等 | 传感器原理、数据采集、信号处理 |
| **电机控制** | 直流/步进/无刷电机驱动 | PWM控制、编码器反馈、PID调速 |

## 知识体系

### 传感器

| 类型 | 常用器件 | 机器人应用 |
|------|---------|-----------|
| **视觉传感器** | RGB相机、深度相机、ToF | 环境感知、目标识别、视觉伺服 |
| **触觉传感器** | 压阻、电容、光纤触觉 | 抓取力控、滑动检测、材质识别 |
| **惯性传感器** | IMU、加速度计、陀螺仪 | 姿态估计、导航定位、运动控制 |
| **距离传感器** | 激光雷达、超声波、红外 | 避障、建图、距离测量 |

### 执行器

| 类型 | 常用器件 | 机器人应用 |
|------|---------|-----------|
| **直流电机** | 有刷/无刷直流电机 | 轮式驱动、关节驱动 |
| **步进电机** | 步进电机+驱动器 | 精密定位、轻负载运动 |
| **伺服电机** | 舵机、伺服电机 | 关节控制、末端执行 |
| **直线执行器** | 电动缸、直线电机 | 推拉机构、升降机构 |

## 相关章节

- [电子设计](/guide/hardware/electronics/README) - 驱动电路设计
- [感知系统](/guide/perception/README) - 传感器数据处理算法
- [控制系统](/guide/control/README) - 电机控制算法
