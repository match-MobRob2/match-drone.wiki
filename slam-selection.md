
Vor- und Nachteile der Sensoren
---

* **Kamera**: 

    🟢 sehr gute lokalisierung: sogar besser als LiDAR, da Kamera erkennt Formen + Farbinformationen, LiDAR erkennet nur Muster.

    🔴 kein zentimetergenaues Mapping, weil: 
    1. Begrenzte effektive Reichweite
    2. Geringe Kamera-Baseline (Distanz zwischen beiden Kameras bei einer Stereo-Kamera) reduziert die Tiefengenauigkeit auf große Distanzen
    3. Aufwendige Kalibrierung (calibration software needed)
    4. unfähig aggressive Bewegungen zu verarbeiten -> verursacht verzerrtes Output
        -> eignet sich mehr für Roboter als für Drohnen 
    5. for accuracy take two cameras+ depth camera, so more software

* **LiDAR**:

    🟢 ideals zentimetergenaues Mapping.

    ⚠️ frequency: Muss mindestens 10 Hz, 20 Hz ist ideal (da die Drohne volatile Bewegungen zurücklegt)
       -> **livox mid360** hat 10 Hz Frequenz, kann man vllt den Hersteller fragen, ob eine Variante mit 20Hz verfügbar wäre?

    🚩 Blindwinkel/bereich: lidar so ansetzen, dass der blindwinkel mit IR-Kamera (Realsense) kompensieren: IR-Sensor berechnet depth (bis 8 Meter Reichweite) und Kamera gibt an wo Objekt sich befindet
    -> Zweck: Hindernisserkennung in unmittelbarer Nähe, Safe Landing


Benchmark SLAM algorithms by ROS2 compatibility
---

|                 | Algorithm       |                      Sensorik                        |    ROS2-Kompatibilität    |               Note               |
|-----------------|-----------------|------------------------------------------------------|---------------------------|----------------------------------|
|  LiDAR-basiert  | LIO-SAM         |   LiDAR + IMU                                        |🟢 Ja                      | Sehr stabil           
|  LiDAR-basiert  | Cartographer    |   2D/3D LiDAR, optional IMU                          |🟡 Teilweise               | Komplexe Integration nötig
|  LiDAR-basiert  | LeGO-LOAM       |   LiDAR + IMU                                        |🔴 Nein (nur ROS1)         |                      
|  LiDAR-basiert  | ALOAM           |   LiDAR                                              |🔴 Nein (nur ROS1)         |            
|  Kamera-basiert | ORB-SLAM3       |   Kamera(Mono, Stereo, RGB-D), optional IMU          |🟡 Inoffizielle ROS2-Ports | Portierung möglich, aber aufwendig
| Multi-Sensor-basiert    | RTAB-Map        |   Kamera (Mono, Stereo, RGB-D), optional LiDAR + IMU |🟢 Ja                      | Sehr stabil
| Multi-Sensor-basiert    | VINS-Fusion     |   Kamera + IMU, optional GPS/LiDAR                   |🟡 Teilweise               | Nicht ROS2-nativ, Anpassung nötig

State of the art SLAM algorithms
---

* ORB-SLAM3: 

    🔴 detail-poor output map
        ![alt text](slam-selection-old/sparse_ORB_slam.png)
        
    -> macht die Navigation schwieriger ⚠️

* Fast-LIO/Fast-LIO2 vs LIO-SAM,LILI-OM: 
    
    🟢 capable of processing data in very fast speed Due to EKF

    🟢 dense detail-rich ouput map
    ![alt text](slam-selection-old/fast_lio2_map_density.png)
    🟢 Hardware-friendly (Quelle: https://github.com/hku-mars/FAST_LIO/blob/ROS2/doc/Fast_LIO_2.pdf)

    ⚠️⚠️BUT⚠️⚠️:

    🔴 No loop-closure.
    -> Solution:  FAST-LIO with Loop closure (https://www.youtube.com/watch?v=bO7jQo7DQpw&list=PLOOn04FL6kRgT9yJAsP7N7m_xye245QEO&index=3)

    🔴 fails when facing degenerated environment like featureless long corridor (See following picture)
        ![alt text](slam-selection-old/corridor_issue.png)



-> ✅✅Solution✅✅: hybrid approach: Use ORB-SLAM3 + fast-LIO2
        ![alt text](slam-selection-old/hybrid.png)