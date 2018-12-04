# GC Procedure

The procedure of Gravity Compensation(GC) of Master Tool Manipulator(MTM) consists of three parts: (1) MTML or MTMR Coupling Data Collection, (2) Multi-steps Least Square Estimation(LSE) and Gravity Compensation Controller (GC Controller). We will talk them in following sections. 

## 1.MTML and MTMR Coupling Data Collection

* _Data Collection Process_
[[images/dataCollection.png]]


MTML and MTMR Coupling Data Collection will collect data from joint data from distal joints to approximal joints.  For every joint whose dynamic parameters need to be trained, another joint will participate in collecting coupling data. For example, when collecting coupling data which is used for training the dynamic parameters of joint5, the collecting joint angles pose will be the combination of a sets of angle points of joint5, the Trained Joint, and a sets of angle points of joint3, the Theta Joint, while the other 5 joint angles stay invariant. 

Both positive and negative direction will be implemented for every training joints in order to train two sets of dynamic parameters by different directions. 

Since no matter how angle of joint1 change, it will not contribute to the G term of MTM, therefore the coupling data will terminate at joint3. The dynamic parameters of joint2 and joint3 will be trained in one step using the coupling data of joint3.

For Joint1, we need to train the dynamic parameters of coefficients of polynomial function to fit the torque effect form cable. So, we apply decoupling data collection for joint 1.

## 2.Least Square Estimation(LSE)

After finishing data collection process, we can compute the estimated dynamic parameters using Multi-steps Least Square Estimation(LSE). The major difference between Multi-steps LSE and One-step LSE is that former method uses output dynamic parameters computed in previous steps as prior value to simplify the LSE equations. Due to uneven mass dristribution across the MTM, one step LSE fails to identify the parameters of distal joints. The multi LSE method solves the problem.

* _One-Step Least Square Estimation Process_
[[images/OLSE.png]]

* _Iterative Least Square Estimation Process_
[[images/ILSE.png]]



Two sets of dynamic parameters for every joints with different direction, positive and negative direction, will be computed in LSE process.

## 3. Gravity Compensation Controller (GC Controller)

Finally, we can implement GC Controller using MATLAB scripts. The script use ROS communication to subcribe and publish data. It receives the real-time data of joint pose and velocity from ros topics of dvrk and publish computed torques under torque control mode of DVRK.

* _GC Process_
[[images/GC.png]]

The GC controller load the parameters, the output parameter produced by LSE process, to form two 41 by 1 dynamic paramters vertors, the one with positve direction and one with negative direction. 

Regressor matrix will be created by substituting joint pose values. Two predict Torques will be computed by multiplication of regressor matrix and two dynamic parameters with positve and negative direction. 

 The aim of Smooth function is to blend two computed torque vectors, one with positve direction and one with negative, into one output torque vector based on the velocity of every joint. The smooth function is using sin() function. Using this method, we can compensate the effect of [coulomb friction](https://mech.subwiki.org/wiki/Coulomb_model_of_friction).


