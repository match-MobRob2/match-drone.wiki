SLAM evaluation workflow
---

Use metrics like:
1) **ATE (Absolute Trajectory Error)** → Compares the estimated poses vs. ground-truth poses after alignment. 
    - Use case: Useful for seeing overall drift — e.g., "Did my SLAM diverge by 10 m after a loop closure?"

2) **RPE (Relative Pose Error)** → Checks local drift by comparing relative motion over fixed time/length windows. 
    - Use case: Useful for analyzing odometry accuracy — e.g., "Does my SLAM correctly estimate motion over 1 second, even if the whole trajectory drifts?"

👉 In short:
- ATE = how far off the trajectory is overall (global error).
- RPE = how well the algorithm estimates relative motion (local drift).


## EVO evaluation tool
EVO a Python package for evaluating SLAM/VO trajectories.
It supports common trajectory formats (e.g., TUM, KITTI, ROS bags) and provides:

* Error metrics: ATE, RPE, segment errors.
* Plots: Trajectory plots (2D/3D), error histograms, boxplots.
* Stats: Mean, median, RMSE, std.
    1. Mean / Median → average deviation between estimated and ground truth poses. Median is more robust to outliers
    2. RMSE (Root Mean Square Error) → emphasizes large deviations (penalizes outliers). Lower is better.
    3. Std (Standard deviation) → spread of errors; small std = consistent performance.

Run this node [EVO Evaluator](../sim_utils/sim_utils/evo_evaluate.py) in order to:
1. record ground truth poses → Gazebo’s /odom topic.
2. record estimated poses → Fast-LIO2’s /Odometry topic.
3. Convert recorded data to TUM format (timestamp tx ty tz qx qy qz qw)
4. Run evaluation via **evo_ape** and **evo_rpe** 
5. Plot results


* Useful evo Options:
```bash
--plot → plot 2D/3D trajectory
--plot_mode xyz → 3D plot (xyz trajectory)
--plot_mode xy → 2D top-down plot
--save_plot trajectory.pdf → save plot to file
--histogram → show histogram of errors
--save_results results.zip → save raw results (JSON + stats)
-va → verbose + alignment
--boxplot → boxplot of error distribution
```

🔹 If your focus is **Mapping**(building consistent global maps):

Prioritize ATE: Because mapping needs global consistency: if the map drifts 20 cm, walls won’t align when the robot loops around.

A low ATE = your trajectory stays close to ground truth overall → better map quality.

🔹 If your focus is **Navigation / Control** (short-term motion, odometry)

Prioritize RPE: Because the robot cares about local motion accuracy: “Did I move 1 m forward or 1.1 m?”

A low RPE = reliable odometry → better for path following and obstacle avoidance, even if global drift accumulates.

✅ Rule of thumb:

Mapping / SLAM evaluation → look at ATE.
Odometry / local navigation → look at RPE.

In research papers → both are reported to give the full picture.

---
---
---

* Check [Simple flight evaluation results](../match_slam/results/simple_flight/):
1. ATE: 
![alt text](../match_slam/results/simple_flight/pics/APE1.png)
![alt text](../match_slam/results/simple_flight/pics/APE-2D.png)
2. RPE
![alt text](../match_slam/results/simple_flight/pics/RPE.png)
![alt text](../match_slam/results/simple_flight/pics/RPE-3D.png)
