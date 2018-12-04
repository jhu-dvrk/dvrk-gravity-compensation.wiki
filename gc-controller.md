_gc controller_(gravity compensation controller) is a Low-Friction Zero-G controller in MATLAB script. The script use ROS communication to subscribe and publish topics. It receives the real-time data of joint pose and velocity from ROS topics of dVRK and publish computed torques under torque control mode of dVRK.

- GC Process

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/CUHK-BRME/dvrk_Gravity_Compensation/images/gc_controller.png?token=ASrIosgsM3ntTnLU4pmE2TE1TmaGRCz8ks5cD2qgwA%3D%3D" width="800"  />
 </p>

The GC controller load two sets of dynamic parameters, the one with positive direction and one with negative direction. 

Two predict Torques will be computed by multiplication of regressor matrix and two dynamic parameters with positive and negative direction. 

 Low friction property is achieved by blending two computed torques according to each joint velocity. The blending function is using sin() function.
