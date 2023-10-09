Welcome to the hmip_ros wiki!

This page documents the [hmip_framework](https://github.com/maleenj/hmip_ros/wiki#hmip_framework) package and the [hand_gaze_trackers](https://github.com/maleenj/hmip_ros/wiki#hand_gaze_trackers) package.

# hmip_framework

The predictive framework contains 3 nodes.

1. Vector Field Node ([predict_hand_vf](https://github.com/maleenj/hmip_ros/wiki#vector-field-node)): Can independently predict hand endpoints based on proposed vector field representation.
2. Gaze Node ([predict_gaze](https://github.com/maleenj/hmip_ros/wiki#gaze-predict-node)): Independently predict hand endpoints based on gaze fixation.
3. Naive Bayes Classifier ([predict_nbc](https://github.com/maleenj/hmip_ros/wiki#nbc-node)): Combines the above two modalities to provide a fused prediction result.

## Vector Field Node

This node subscribes to '/hand_tracker/hand_traj' which should contain hand-tracking data (positions and velocities in 3DOF) as a JointTrajectoryPoint. This hand-tracking data can be from any state-of-the-art hand-tracking system (reformatted and remapped to the /hand_tracker/hand_traj topic) or the visual hand-tracking system provided in our package [hand_gaze_trackers](https://github.com/maleenj/hmip_ros/wiki#hand_gaze_trackers)

### Dependencies

ROS Noetic

### Configuration

To configure the endpoint locations of this package edit the "h" field in the file 'hmip_framework/config/object_locations.yaml'

Object locations require x, y, z locations relative to the tracking sensor.

Example:

h: [0.33398817630410427, -0.011374734314259742, 0.581207004031759]

### Topics

Subscribes to:
* /hand_tracker/hand_traj <be>  
msg type: trajectory_msg.JointTrajectoryPoint

Publishes:
* /predict_hand_vf/prediction <be> 
msg type: prediction_msgs.Prediction

## Gaze Predict node

This node subscribes to '/gaze_tracker/gaze_traj' which should contain gaze-fixation data (gaze counts) as a JointTrajectoryPoint. This gaze-tracking data can be from any state-of-the-art gaze-tracking system (reformatted and remapped to the /gaze_tracker/gaze_traj topic) or the visual gaze-tracking system provided in our package [hand_gaze_trackers](https://github.com/maleenj/hmip_ros/wiki#hand_gaze_trackers)

### Dependencies
ROS Noetic

### Configuration
To configure the endpoint locations of this package edit the "g" field in the file 'hmip_framework/config/object_locations.yaml'

Object locations require x, y, z locations relative to the tracking sensor.

Example:

h: [0.33398817630410427, -0.011374734314259742, 0.581207004031759]

### Topics

Subscribes to:
* /gaze_tracker/gaze_traj <be>  
msg type: trajectory_msg.JointTrajectoryPoint

Publishes:
* /predict_gaze/prediction <be>  
msg type: prediction_msgs.Prediction

## NBC node

The NBC node subscribes to '/predict_hand_vf/prediction' and '/predict_gaze/prediction' and provides a combined prediction,

### Dependencies

* ROS Noetic
* scipy

### Configuration

Object locations need to completed at 'hmip_framework/config/object_locations.yaml'

### Topics

Subscribes to:

* /predict_hand_vf/prediction <be> 
msg type: prediction_msgs.Prediction

* /predict_gaze/prediction <be>  
msg type: prediction_msgs.Prediction

Publishes:

* /predict_nbc/comb_prediction <be>  
msg type: prediction_msgs.Prediction

* /predict_nbc/hand_prediction <be>  
msg type: prediction_msgs.Prediction

* /predict_nbc/gaze_prediction <be>  
msg type: prediction_msgs.Prediction


# hand_gaze_trackers

The hand and gaze tracker nodes provide a visual tracking system for hand and gaze data based on Google Mediapipe libraries.

## handtrack node

### Dependencies

* ROS Noetic
* Opencv (opencv-python: CV2)
* cv_bridge
* mediapipe

### Configuration

Calibration: Camera calibration should be carried out. Calibrated values should be included at '/hmip_framework/config/calibration'

### Topics

Subscribes to:
* /usb_cam/image_raw <be>  
msg type: sensor_msgs.Image

* /usb_cam/camera_info <be>  
msg type: sensor_msgs.CameraInfo

Publishes:
*/hand_tracker/image <be>  
msg type: trajectory_msg.JointTrajectoryPoint

* /usb_cam/image_raw <be>  
msg type: sensor_msgs.Image

## gazetrack node

### Dependencies

* ROS Noetic
* Opencv (opencv-python: CV2)
* cv_bridge
* mediapipe

### Configuration

Calibration: Camera calibration should be carried out. Calibrated values should be included at '/hmip_framework/config/calibration'

### Topics

Subscribes to:
* /usb_cam/image_raw <be>  
msg type: sensor_msgs.Image

* /usb_cam/camera_info <be>  
msg type: sensor_msgs.CameraInfo

Publishes:
* /gaze_tracker/gaze_traj <be>  
msg type: trajectory_msg.JointTrajectoryPoint

* /gaze_tracker/image <be>  
msg type: sensor_msgs.Image

