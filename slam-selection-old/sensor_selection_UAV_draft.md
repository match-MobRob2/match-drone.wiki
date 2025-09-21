

### Frage 1: Wie haben es andere (z.B ORB-SLAM3) geschafft, das Problem der Kamera-Unzuverlässigkeit zu überwinden?

1)  ORB-SLAM3:
    * Lichtabhängigkeit: Robuste Feature-Extraktion mit **ORB-Deskriptoren** (invariant gegenüber Skalierung, Helligkeit, Rotation)
    * Bewegungsempfindlichkeit: **IMU-Integration** → Visual-Inertial SLAM (VIO) verbessert Tracking bei schneller Bewegung
    * Tiefenprobleme (bei Monokular): Unterstützt auch **verschiedene Kameratypen** Stereo und RGB-D, dadurch direktes Tiefenverständnis möglich
    * Homogene Flächen / Reflektionen: Verlust wird oft korrigiert nach **Loop Closure**
1)  RTAB-Map:
    * Lichtabhängigkeit: 	Unterstützt **verschiedene Kameratypen** (Stereo, RGB-D → weniger abhängig von Licht)
    * Bewegungsempfindlichkeit: **IMU-Integration**
    * Re-Localization & Fehlerkorrektur	**Loop Closure** über visuelle Deskriptoren + Graph-Optimierung (g2o / GTSAM)

### Frage 2: Nehmen wir Kamera oder LiDAR begleited zu IMU? Was sind die Strärken und Limitierungsfaktoren eines idealean Mappings bei Kamera vs LiDAR?

![alt text](lidar_vs_kamera.png)

### Frage 3: Benchmark SLAM algorithms

#### By ROS2 compatibility
|                 | Algorithm       |                      Sensorik                        |    ROS2-Kompatibilität    |               Note               |
|-----------------|-----------------|------------------------------------------------------|---------------------------|----------------------------------|
|  LiDAR-basiert  | LIO-SAM         |   LiDAR + IMU                                        |🟢 Ja                      | Sehr stabil           
|  LiDAR-basiert  | Cartographer    |   2D/3D LiDAR, optional IMU                          |🟡 Teilweise               | Komplexe Integration nötig
|  LiDAR-basiert  | LeGO-LOAM       |   LiDAR + IMU                                        |🔴 Nein (nur ROS1)         |                      
|  LiDAR-basiert  | ALOAM           |   LiDAR                                              |🔴 Nein (nur ROS1)         |            
|  Kamera-basiert | ORB-SLAM3       |   Kamera(Mono, Stereo, RGB-D), optional IMU          |🟡 Inoffizielle ROS2-Ports | Portierung möglich, aber aufwendig
| Multi-Sensor-basiert    | RTAB-Map        |   Kamera (Mono, Stereo, RGB-D), optional LiDAR + IMU |🟢 Ja                      | Sehr stabil
| Multi-Sensor-basiert    | VINS-Fusion     |   Kamera + IMU, optional GPS/LiDAR                   |🟡 Teilweise               | Nicht ROS2-nativ, Anpassung nötig

#### By mapping performancee metrics (from papers)

### Metrics:
| **Metric**             | **Description**                             | **Focus**           |
|------------------------|---------------------------------------------|---------------------|
| **ATE (RMSE)**         | Global position accuracy                    | Trajectory          |
| **RPE (RMSE)**         | Local drift / motion error over intervals   | Trajectory          |
| **Completeness**       | Percentage of Ground-Truth points covered   | Map                 |
| **Accuracy**           | Ratio of correct points (under threshold)   | Map                 |
| **Chamfer Distance**   | Mean nearest-point distance between maps    | Map                 |
| **Mean Map Entropy**   | Local point cloud density/structure measure | Map                 |
| **AWD**                | Global geometric accuracy (MapEval metric)  | Map                 |
| **SCS**                | Local consistency of map structure          | Map                 |
| **Correct Rate**       | % of poses within error limits              | Robustness          |
| **Relocalization Score** | Success in re-localization attempts       | Robustness          |

* Absolute Trajectory Error (ATE): Measures the difference between the estimated robot trajectory and the ground truth trajectory. This is a global error measure, providing an overall assessment of the trajectory accuracy.
* Relative Pose Error (RPE): Evaluates the error between consecutive poses in the estimated trajectory. This metric focuses on the local accuracy of the robot's movement.
* Root Mean Square Error (RMSE): Calculates the square root of the average of the squared differences between estimated and ground truth poses. It provides a single value summarizing the overall accurac
* CPU-Usage
* RAM-Usage
* Mapping Accuracy
* Completeness (Kartenabdeckung)
* Loop Closure
* CPU-Usage
* Relocalization capability

### Quellen:

| **Paper (Titel)**                                  | **Autor\:innen**               | **Erwähnte Metriken**                                |
| -------------------------------------------------- | ------------------------------ | ---------------------------------------------------- |
| *Benchmarking and Comparing Popular Visual SLAM*   | Amey Kasar                     | ATE, RPE (RMSE)                                      |
| *Representations and Benchmarking of Modern VSLAM* | Yuchen Cao et al.              | ATE, RPE                                             |
| *MapEval Framework*                                | Xiangcheng Hu et al.           | AWD, SCS, sowie traditionelle Map-Metriken           |
| *SLAMB\&MAI Methodology*                           | verschiedene, *Robotica*, 2024 | Completeness, Accuracy, ATE/RPE, Orientierungsfehler |
| *Evaluation Visual vs. LiDAR SLAM*                 | MDPI Sensors (2022)            | RMSE, Mean, Max, Standard Deviation                  |


## Benchmark
| Algorithm       | RMSE            | CPU-Usage       | RAM             | FPS             | Resolution      | Failure rate      | Accuracy        | Image frame rate  |    
|-----------------|-----------------|-----------------|-----------------|-----------------|-----------------|-----------------  |-----------------|-------------------|
| LIO-SAM         |                 |                 |                 |                 |                 |                   |                 |                   |
| ORB-SLAM3       |                 |                 |                 |                 |                 |                   |                 |                   |
| RTAB-Map        |                 |                 |                 |                 |                 |                   |                 |                   |
| VINS-Fusion     |                 |                 |                 |                 |                 |                   |                 |                   |


Parts of the mapping runs have to work with very difficult
sensor data (low resolution and frame rate), that’s why there
are quite high failure rates and bad ATE, compared to Fig. 7.
We observe that ORB-SLAM2 performs better (Monocular)
or equal (Stereo) to ORB-SLAM3, while ORB-SLAM3 is
better when using IMU data, which ORB-SLAM2 does not
support. VINS-Mono is, in terms of failure rate, better than
ORB-SLAM3, while the latter seems to have better accuracy
with good data. Comparing VINS-Fusion with ORB-SLAM3,
we can say that VINS-Fusion is more robust (lower failure
rate in Fig. 13a), but ORB-SLAM3 is more accurate if it does
not fail (so more accurate with good data).


## People reviews

* ORB-SLAM3 Issues: 
    1) Camera(s) calibration can take up to weeks + calibration software needed 
    2) Camera range is too small
    3) sparse detail-poor output map (yumao)
        ![alt text](sparse_ORB_slam.png)
        -> macht die Navigation schwieriger
    4) unfähig aggressive Bewegungen zu verarbeiten -> verursacht distorted Output
        -> eignet sich mehr für Roboter als für Drohnen 
    5) for accuracy take two cameras
    6) for distance estimation needs extra depth-camera
    7) camera-based SLAM is less developed than lidar-based SLAM (at least open source)

* Fast-LIO/Fast-LIO2 vs LIO-SAM,LILI-OM: 
    
    * capable of processing data in very fast speed Due to EKF
    * dense detail-rich ouput map
    ![alt text](fast_lio2_map_density.png)
    * Hardware-friendly
    - Quelle: https://github.com/hku-mars/FAST_LIO/blob/ROS2/doc/Fast_LIO_2.pdf

    BUT:
    * No loop-closure
        -> Solution:  FAST-LIO with Loop closure 
        - https://www.youtube.com/watch?v=bO7jQo7DQpw&list=PLOOn04FL6kRgT9yJAsP7N7m_xye245QEO&index=3
    * fails when facing degenerated environment like featureless long corridor
        ![alt text](corridor_issue.png)
    -> Solution: hybrid approach: Use ORB-SLAM3 + fast-LIO2
        ![alt text](hybrid.png)

# TODO-Liste

1) gibt es vllt ROS2-Wrapper für orb-slam3 und vins-fusion?
2) SLAM Hive Benchmarking Suite (https://slam-hive.net/) - angucken

