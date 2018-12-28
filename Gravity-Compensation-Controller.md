_Gravity Compensation Controller_(GC controller) is a Low-Friction Zero-G controller in MATLAB script. The script use ROS communication to subscribe and publish topics. It receives the real-time data of joint pose and velocity from ROS topics of dVRK and publish computed torques under torque control mode of dVRK.

- Gravity Compensation Controller

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/jhu-dvrk/dvrk-gravity-compensation/images/gc_controller.png" width="800"  />
 </p>

The Gravity Compensation controller loads two sets of dynamic parameters, the one with positive direction and one with negative direction. 

Two predict Torques will be computed by multiplication of regressor matrix and two dynamic parameters with positive and negative direction. 

 Low friction property is achieved by blending two computed torques according to each joint velocity. The blending function is using sin() function.
