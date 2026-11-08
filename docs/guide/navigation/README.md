# 机器人导航

机器人导航是指机器人在环境中自主移动并完成任务的技术，是移动机器人的核心能力之一。本章节涵盖 SLAM（同时定位与建图）、定位、导航栈、建图等核心技术。

## 导航技术分类说明

| 分类 | 主要内容 | 典型项目 |
|------|---------|---------|
| **SLAM 教材与学习** | SLAM 理论教材与课程代码 | SLAM Handbook, 视觉SLAM十四讲, slam_lecture_codes |
| **视觉 SLAM** | 基于相机的 SLAM 系统 | pySLAM, SuperVINS, VGGT-SLAM, RTAB-Map |
| **激光 SLAM 与里程计** | 基于激光雷达的里程计与建图 | KISS-ICP, GLIM, mola, lidar_slam_ros2 |
| **ROS SLAM 与导航栈** | 集成 ROS 的 SLAM 与导航 | hector_slam, slam_toolbox, dddmr_navigation |
| **定位与组合导航** | 多传感器融合定位 | MINS, KF-GINS |

> **注意**：视觉语言导航 (VLN) 模型已归类到 [基础模型](/guide/embodied-models/vln/README) 目录下。通用优化库 g2o、GTSAM 已归类到 [数学基础/优化理论](/guide/math/optimization-theory/README)。

## 项目列表

### SLAM 教材与学习资源

- [SLAM 手册](/guide/navigation/slam-handbook/README) - 剑桥大学出版社《SLAM手册》，系统覆盖SLAM理论与应用
- [视觉SLAM十四讲](/guide/navigation/slambook2/README) - 从理论到实践的视觉SLAM系统教材及配套代码
- [SLAM课程代码](/guide/navigation/slam_lecture_codes/README) - 涵盖数学基础到完整SLAM系统的教程代码
- [slamplay](/guide/navigation/slamplay/README) - 集成 g2o/gtsam/ceres/OpenCV/PCL 的 SLAM 工具启动集

### 视觉 SLAM

- [pySLAM](/guide/navigation/pyslam/README) - 混合 Python/C++ 视觉SLAM管道，支持单目/立体/RGB-D
- [SuperVINS](/guide/navigation/SuperVINS/README) - 集成 SuperPoint+LightGlue 的视觉惯性SLAM框架
- [VGGT-SLAM](/guide/navigation/VGGT-SLAM/README) - 基于 SL(4) 流形优化的稠密RGB SLAM
- [VSLAM-LAB](/guide/navigation/VSLAM-LAB/README) - 视觉SLAM系统编译配置与评估框架
- [RTAB-Map](/guide/navigation/rtabmap/README) - 实时SLAM库，支持多种传感器和ROS集成

### 激光 SLAM 与里程计

- [KISS-ICP](/guide/navigation/kiss-icp/README) - 开箱即用的激光雷达里程计，几乎无需调参
- [GLIM](/guide/navigation/glim/README) - 基于点云的3D定位与建图框架，支持GPU加速
- [lidar_slam_ros2](/guide/navigation/lidar_slam_ros2/README) - ROS2 激光SLAM建图，输出Autoware-ready地图
- [lidar_localization_ros2](/guide/navigation/lidar_localization_ros2/README) - ROS2 激光雷达运行时定位与重定位
- [mola](/guide/navigation/mola/README) - 模块化定位与SLAM框架，支持激光里程计和LIO
- [mola_lidar_odometry](/guide/navigation/mola_lidar_odometry/README) - 基于 MOLA/MRPT 的激光里程计组件
- [gtsam_points](/guide/navigation/gtsam_points/README) - 基于 GTSAM 的点云匹配因子，用于距离传感器SLAM
- [KISS-Matcher](/guide/navigation/KISS-Matcher/README) - 快速鲁棒的点云配准工具，含ROS2 SLAM示例

### 点云匹配与建图工具

- [mp2p_icp](/guide/navigation/mp2p_icp/README) - 多原素ICP算法库，MOLA SLAM组件
- [map-anything](/guide/navigation/map-anything/README) - Meta AI 通用前馈式度量三维重建框架

### ROS SLAM 与导航栈

- [hector_slam](/guide/navigation/hector_slam/README) - 用于开放环境的ROS SLAM软件包
- [slam_toolbox](/guide/navigation/slam_toolbox/README) - ROS2 2D SLAM工具集，支持终身建图
- [dddmr_navigation](/guide/navigation/dddmr_navigation/README) - 移动机器人3D导航软件栈，集成SLAM+YOLO+路径规划
- [pb2025_sentry_nav](/guide/navigation/pb2025_sentry_nav/README) - RoboMaster哨兵导航套件，基于NAV2框架

### 定位与组合导航

- [MINS](/guide/navigation/MINS/README) - 多传感器紧耦合惯性导航系统，融合IMU/轮速/相机/GNSS/LiDAR
- [KF-GINS](/guide/navigation/KF-GINS/README) - 基于EKF的GNSS/INS组合导航系统

### 导航应用与建图工具

- [rtabmap_drone_example](/guide/navigation/rtabmap_drone_example/README) - 基于RTAB-Map的无人机2D自主导航示例
- [spatio_temporal_voxel_layer](/guide/navigation/spatio_temporal_voxel_layer/README) - 基于OpenVDB的3D体素环境表示，替代ROS导航栈voxel_grid
- [DotRecast](/guide/navigation/DotRecast/README) - Recast & Detour 导航网格工具集C#移植版
- [vortex-auv](/guide/navigation/vortex-auv/README) - 无人水下航行器(AUV)引导、导航与控制软件栈
- [All-3R-SLAM-in-this-Repo](/guide/navigation/All-3R-SLAM-in-this-Repo/README) - 3D几何基础模型(DUSt3R/MASt3R)与SLAM应用资源汇总
- [mrpt（:zap: 移动机器人编程工具包（MRP…）](/guide/navigation/mrpt/README)
- [awesome-NeRF-and-3DGS-SLAM（SLAM/机器人领域内隐式表示、NeRF…）](/guide/navigation/awesome-NeRF-and-3DGS-SLAM/README)
- [visual-slam-roadmap（2026年成为Visual-SLAM开发…）](/guide/navigation/visual-slam-roadmap/README)
- [OpenCPN（一款简洁的海图绘制器/导航仪。这是一款跨…）](/guide/navigation/OpenCPN/README)
- [mesh_navigation（Mesh Navigation Stac…）](/guide/navigation/mesh_navigation/README)
- [Ultra-Fusion（Ultra-Fusion：传感器退化与时…）](/guide/navigation/Ultra-Fusion/README)
- [SpiceyPy（SpiceyPy：SPICE工具包的Py…）](/guide/navigation/SpiceyPy/README)
- [XCSoar（……开源滑翔伞飞行电脑）](/guide/navigation/XCSoar/README)
- [kalman_filter_localization_ros2（基于卡尔曼滤波的gnss/imu定位）](/guide/navigation/kalman_filter_localization_ros2/README)
- [routingpy（🌎 这是一个 Python 库，用于以统…）](/guide/navigation/routingpy/README)
- [DynOSAM（DynoSAM：动态物体平滑建图 官方代…）](/guide/navigation/DynOSAM/README)
- [pure-maps（地图与导航）](/guide/navigation/pure-maps/README)
- [Awesome-Transformer-based-SLAM（基于Transformer的SLAM论文…）](/guide/navigation/Awesome-Transformer-based-SLAM/README)
- [UMI-3D（UMI-3D SLAM与数据处理流水线：…）](/guide/navigation/UMI-3D/README)
- [fast_LIMO（一个紧耦合实时激光雷达-惯性SLAM算法…）](/guide/navigation/fast_LIMO/README)
- [mrpt_navigation（封装了MRPT核心功能的ROS 2节点，…）](/guide/navigation/mrpt_navigation/README)
- [SuperSLAM（SuperSLAM：基于深度学习的视觉S…）](/guide/navigation/SuperSLAM/README)
- [GroundSLAM（GroundSLAM：一种利用地面纹理的…）](/guide/navigation/GroundSLAM/README)
- [evo（用于里程计与SLAM评估的Python包）](/guide/navigation/evo/README)
- [isaac_ros_visual_slam（基于NVIDIA加速cuVSLAM的视觉…）](/guide/navigation/isaac_ros_visual_slam/README)
- [NeuPAN（[TRO 2025] NeuPAN: 基…）](/guide/navigation/NeuPAN/README)
- [genz-icp（GenZ-ICP：SOTA 鲁棒激光雷达…）](/guide/navigation/genz-icp/README)
- [rko_lio（无需传感器特定建模的稳健激光雷达-惯性里…）](/guide/navigation/rko_lio/README)
- [Ground-Fusion（Ground-Fusion：一个对边缘场…）](/guide/navigation/Ground-Fusion/README)
- [li_slam_ros2（紧耦合激光雷达惯性NDT/GICP SL…）](/guide/navigation/li_slam_ros2/README)
- [rmcl（基于3D三角网格与几何场景图的移动机器人…）](/guide/navigation/rmcl/README)
- [VLX-Go（VLX-Go：开放世界具身AI导航）](/guide/navigation/VLX-Go/README)
- [organicmaps（🍃 Organic Maps 是一款面向…）](/guide/navigation/organicmaps/README)
- [autoware_universe](/guide/navigation/autoware_universe/README)
- [mapbox-navigation-ios（基于iOS Swift实现的逐向导航逻辑…）](/guide/navigation/mapbox-navigation-ios/README)
- [navit（一款适用于多种操作系统的开源（GPL v…）](/guide/navigation/navit/README)
- [awesome-visual-localization（一份精心整理的优秀视觉定位研究工作列表）](/guide/navigation/awesome-visual-localization/README)
- [LIO-SAM_based_relocalization（本系统开发了一个可基于构建地图重新定位机…）](/guide/navigation/LIO-SAM_based_relocalization/README)
- [Structure-PLP-SLAM（[ICRA'23] 结构 PLP-SLA…）](/guide/navigation/Structure-PLP-SLAM/README)
- [mapbox-java（Mapbox Java SDK – Ja…）](/guide/navigation/mapbox-java/README)
- [navigation2_tutorials（https://docs.nav2.or…）](/guide/navigation/navigation2_tutorials/README)
- [beluga（C++17 实现的通用蒙特卡洛局部化（M…）](/guide/navigation/beluga/README)
- [mick_robot（基于 ROS2 的移动机器人导航开源项目）](/guide/navigation/mick_robot/README)
- [MegaLoc（任意定位任务中的图像检索模型）](/guide/navigation/MegaLoc/README)
- [SAGE-3D_Official（这是论文"Towards Physica…）](/guide/navigation/SAGE-3D_Official/README)
- [vtr3（VT&R3 是 Teach and Re…）](/guide/navigation/vtr3/README)
- [ORB-SLAM3-ROS2-Docker（该仓库包含运行 ROS2 Humble …）](/guide/navigation/ORB-SLAM3-ROS2-Docker/README)
- [mrpt_slam（MRPT 中的 SLAM 算法 ROS …）](/guide/navigation/mrpt_slam/README)
- [Kimera-VIO（具有 SLAM 能力的视觉惯性里程计与三…）](/guide/navigation/Kimera-VIO/README)
- [OrienterNet（论文"OrienterNet 在带有神经…）](/guide/navigation/OrienterNet/README)
- [awesome-robot-social-navigation（机器人社交导航精选列表）](/guide/navigation/awesome-robot-social-navigation/README)
- [full_linear_wheel_odometry_factor（全线性轮式 odometry 因子为轮式…）](/guide/navigation/full_linear_wheel_odometry_factor/README)
- [FASTLIO2_ROS2（ROS2 / FAST_LIO / PG…）](/guide/navigation/FASTLIO2_ROS2/README)
- [Awesome-Learning-based-VO-VIO（基于学习的 odometry 论文综述）](/guide/navigation/Awesome-Learning-based-VO-VIO/README)
- [SOLiD（RA-L'24 接受 / ICRA'25…）](/guide/navigation/SOLiD/README)
- [docs.nav2.org（https://docs.nav2.or…）](/guide/navigation/docs.nav2.org/README)
- [JamBoy（GPS 剥夺下的无人机导航层：光流 + …）](/guide/navigation/JamBoy/README)
- [isaac_ros_nvblox（基于 NVIDIA 加速的 3D 场景重…）](/guide/navigation/isaac_ros_nvblox/README)
- [Awesome_Dynamic_SLAM（动态 SLAM，终身 SLAM 研究（激…）](/guide/navigation/Awesome_Dynamic_SLAM/README)
- [JanusVLN（[ICLR2026] "JanusVLN…）](/guide/navigation/JanusVLN/README)
- [Khronos（时空语义 SLAM）](/guide/navigation/Khronos/README)
- [BIEVR-LIO（🦫 BIEVR-LIO：基于凸图像增强的…）](/guide/navigation/BIEVR-LIO/README)
- [hello-slam（一个入门友好的 SLAM 迷你课程，使用…）](/guide/navigation/hello-slam/README)
- [ScaRF-SLAM（ScaRF-SLAM：具有前馈模型的尺度…）](/guide/navigation/ScaRF-SLAM/README)
- [lidarbot（使用 ROS2 Jazzy 运行在 Ra…）](/guide/navigation/lidarbot/README)
- [ellipselio（EllipseLIO 是一种具有椭圆表示…）](/guide/navigation/ellipselio/README)
- [2fast2lamaa（大规模环境中的实时激光雷达 - 惯性导航…）](/guide/navigation/2fast2lamaa/README)
- [3DTK（3D Toolkit 提供处理 3D 点…）](/guide/navigation/3DTK/README)
- [dune（DUNE：统一导航环境）](/guide/navigation/dune/README)
- [maps（直观且快速的图形界面中，检查、比较并对齐…）](/guide/navigation/maps/README)
- [VINA-SLAM](/guide/navigation/VINA-SLAM/README)
- [Gaussian-LIC（[ICRA 2025 & IJRR 20…）](/guide/navigation/Gaussian-LIC/README)
- [kiss-slam（一个无需额外配置的激光雷达 SLAM 系…）](/guide/navigation/kiss-slam/README)
- [SLAM-Former（[ECCV 2026] SLAM-For…）](/guide/navigation/SLAM-Former/README)
- [Leg-KILO（Leg-KILO：面向动态履带机器人的鲁…）](/guide/navigation/Leg-KILO/README)
- [awesome-LiDAR-Visual-SLAM（LiDAR-视觉融合 SLAM 相关资源…）](/guide/navigation/awesome-LiDAR-Visual-SLAM/README)
- [mast3r-slam](/guide/navigation/mast3r-slam/README)
- [headway（由OpenStreetMap提供支持的可…）](/guide/navigation/headway/README)
- [cuVSLAM（支持 CUDA 加速的视觉位姿估计与 S…）](/guide/navigation/cuVSLAM/README)
- [faster-lio（Faster-LIO：基于并行稀疏增量体…）](/guide/navigation/faster-lio/README)
- [RESPLE（基于激光测距里程计的六自由度基于样条的递…）](/guide/navigation/RESPLE/README)
- [FastDEM（嵌入式移动机器人的实时 2.5D 高程映…）](/guide/navigation/FastDEM/README)
- [VINS-RGBD-FAST（VINS-RGBD-FAST 是一个基于…）](/guide/navigation/VINS-RGBD-FAST/README)
- [glass-lio（适用于 Livox 的透明激光雷达 - …）](/guide/navigation/glass-lio/README)
- [se3-lio（SE(3)-LIO：基于 SE(3) 流…）](/guide/navigation/se3-lio/README)
- [LeSTA（[RA-L '24] 基于移动机器人导航…）](/guide/navigation/LeSTA/README)
- [small_point_lio（Point-LIO 算法的高级实现）](/guide/navigation/small_point_lio/README)
- [neonavigation（适用于 ROS 的 2-D/3-DOF …）](/guide/navigation/neonavigation/README)
- [NGD-SLAM（[IROS 2025] NGD-SLAM…）](/guide/navigation/NGD-SLAM/README)
- [MBCompass（一款无广告、无应用内购买、无追踪的现代自…）](/guide/navigation/MBCompass/README)
- [NavDP（[ICRA 2026] NavDP: 利…）](/guide/navigation/NavDP/README)
- [Awesome-LiDAR-Mapping（论文集合：带有代码的 LiDAR 里程计…）](/guide/navigation/Awesome-LiDAR-Mapping/README)
- [MASt3R-Fusion（基于前馈视觉模型与惯性测量单元（IMU）…）](/guide/navigation/MASt3R-Fusion/README)
- [lidar_inertial_odometry（紧耦合激光 - 惯性里程计）](/guide/navigation/lidar_inertial_odometry/README)
- [awesome-and-novel-works-in-slam（收集关于 SLAM 的新想法（涵盖语义、…）](/guide/navigation/awesome-and-novel-works-in-slam/README)
- [Vela（Android 地图与导航（地图 + 导…）](/guide/navigation/Vela/README)
- [DPVO（深度特征视觉定位/SLAM）](/guide/navigation/DPVO/README)
- [Air-IO（[IEEE RA-L] Air-IO: …）](/guide/navigation/Air-IO/README)
- [Batch-LIO（基于批次的点线激光：每~1ms 批次的 …）](/guide/navigation/Batch-LIO/README)
- [wave-go（WAVE-Go: Go2-W 世界模型动…）](/guide/navigation/wave-go/README)
- [open3d_slam（基于点云图的 SLAM 系统，使用 C+…）](/guide/navigation/open3d_slam/README)
- [roman（[RSS 2025] ROMAN: 一种…）](/guide/navigation/roman/README)
- [ELite（[ICRA 2025] ELite：即时…）](/guide/navigation/ELite/README)
- [TIC-VLA（[ICML 2026] 思考 - 控制 …）](/guide/navigation/TIC-VLA/README)
- [FMCW-LIO（FMCW-LIO：一种多普勒激光雷达 -…）](/guide/navigation/FMCW-LIO/README)
- [imu_gps_localization（使用卡尔曼滤波融合IMU和GPS数据以实…）](/guide/navigation/imu_gps_localization/README)
- [aruco_ekf_slam（基于 ArUco 的 EKF-SLAM）](/guide/navigation/aruco_ekf_slam/README)
- [YOPO-Tracker（无人机端到端敏捷跟踪与导航方法）](/guide/navigation/YOPO-Tracker/README)
- [LocationSimulator（这是一款用于欺骗/伪造/模拟你的iOS、…）](/guide/navigation/LocationSimulator/README)
- [sas.planet.src（SAS.Planet 是一款免费开源的地…）](/guide/navigation/sas.planet.src/README)
- [HI-SLAM2（HI-SLAM2: 基于高斯分布的几何感…）](/guide/navigation/HI-SLAM2/README)
- [genz-lio（GenZ-LIO：最先进的鲁棒 LiDA…）](/guide/navigation/genz-lio/README)
- [frontier_exploration_ros2（面向自主移动机器人的现代 C++ 前沿探…）](/guide/navigation/frontier_exploration_ros2/README)
- [FAST_LIO（一个计算高效且鲁棒的激光雷达 - 惯性里…）](/guide/navigation/FAST_LIO/README)
- [fiducials（SLAM  fiducial marke…）](/guide/navigation/fiducials/README)
- [2DGS-SLAM（2DGS-SLAM：基于 2D 高斯渲染…）](/guide/navigation/2DGS-SLAM/README)
- [visloc-rs（结构光 (SfM)、多视图立体视觉 (M…）](/guide/navigation/visloc-rs/README)
- [kornia-slam（基于 kornia-rs 构建的 Rus…）](/guide/navigation/kornia-slam/README)
- [Omni-LIVO（该仓库包含了 Omni-LIVO 的官方…）](/guide/navigation/Omni-LIVO/README)
- [SKiD-SLAM（SOTA 分布式激光雷达 SLAM @ …）](/guide/navigation/SKiD-SLAM/README)
- [Manual-Loop-Closure-Tools（离线手动闭环编辑与优化工具，用于激光雷达…）](/guide/navigation/Manual-Loop-Closure-Tools/README)
- [Pi3MOS-SLAM（基于通用 3D 先验的动态视觉 SLAM…）](/guide/navigation/Pi3MOS-SLAM/README)
- [SimpleSLAM](/guide/navigation/SimpleSLAM/README)
- [slam-study-note（生活不易，靓仔叹气（做好笔记））](/guide/navigation/slam-study-note/README)
## 与其他分类的区别

| 目录 | 定位 | 主要特点 |
|------|------|---------|
| **navigation/** | 传统导航技术栈 | SLAM、定位、建图、导航栈 |
| **embodied-models/vln/** | AI 导航模型 | 端到端、多模态融合、语言驱动的导航 |
| **planning/path-planning/** | 路径规划算法 | A*, RRT*, Dijkstra 等几何寻路算法 |
| **math/optimization-theory/** | 优化数学库 | g2o、GTSAM 等通用图优化/因子图优化库 |
