# Writeup: Track 3D-Objects Over Time

Please use this starter template to answer the following questions:

### 1. Write a short recap of the four tracking steps and what you implemented there (filter, track management, association, camera fusion). Which results did you achieve? Which part of the project was most difficult for you to complete, and why?


### 2. Do you see any benefits in camera-lidar fusion compared to lidar-only tracking (in theory and in your concrete results)? 


### 3. Which challenges will a sensor fusion system face in real-life scenarios? Did you see any of these challenges in the project?


### 4. Can you think of ways to improve your tracking results in the future?

## Filter

Kalman Filter/Extended Kalman Filter (EKF) is used to estimate an object's state (position and velocity) from noisy sensor measurements. The predict fuction predicts the next state of an object while the update function updates the predicted state with new measurement in other to reduce error over time.

The root mean square error for a tracked object is shown in the figure below
![RMSE of a single object](img/rmse.png)

## Track Management

Track management handles the lifecycle of tracked objects. It includes initiating tracks, increasing/decreasing track score based on new measurements, setting track state based on track score and deleting tracks when they are no longer relevant.

The root mean square error for managing a single track is shown in the figure below
![RMSE of a single object](img/rmse2.png)

## Association

Data association matches incoming sensor measurements to existing tracks. Multiple objects and noisy data can causes ambiguity. Data association is done with single nearest neighbor association and gating based on Mahalanobis distance.

The root mean square error for multi-tracks is shown in the figure below
![RMSE of a single object](img/rmse3.png)

## Camera Fusion

Camera fusion combines camera data with Lidar sensor to improve object detection and tracking. Camera fusion help confirm tracks and remove ghost tracks quickly.

The root mean square error for multi-tracks with camera fusion is shown in the figure below
![RMSE of a single object](img/rmse4.png)

## Benefits of Camera-Lidar Fusion:

The major benefits camera-lidar fusion is robustness. It reduces the impact of a sensor failure, hereby, improving safety.

### Which challenges will a sensor fusion system face in real-life scenarios? Did you see any of these challenges in the project?

A sensor fusion system will face different challenges like:

1. Efficient real-time processing
2. Data alignment and synchronisation
3. Robust calibration under noise
4. Precise sensor alignment
5. Cross-modal fusion Challenges

The challenges solved in this project are data alignment and synchronisation, precise sensor alignment and cross-modal fusion challenges.

### Ways to improve your tracking results in the future?

The tracking result can be improved in the future by:

1. Implementing a more advanced data association, e.g. Global Nearest Neighbor (GNN) or Joint Probabilistic Data Association (JPDA).
2. Use a non-linear motion model, e.g. a bicycle model, which is more appropriate for vehicle movement than our linear motion model, since a vehicle can only move forward or backward, not in any direction. e.t.c