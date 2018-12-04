# Introduction
The goal of dataCollection process is to collect pose and torques data of MTM for further parameters identification. 
* _dataCollection Process_
 <img src="https://raw.githubusercontent.com/wiki/CUHK-BRME/dvrk_Gravity_Compensation/images/dataCollection.png?token=ASrIooXXTLZxtbIKemxyR4-GT1tfgH_sks5cD11CwA%3D%3D" width="800"  />


The order of collecting data is from distal joints to proximal joints. There are two kinds of dataCollection strategy: **coupling** and **decoupling**. Compared to decoupling collection, coupling collection need to collect data in 2 joint position combination in their joint ranges instead of 1. Data collects using coupling method is the key to estimate the dynamic parameters of both gravity model and cable dynamic model accurately. Other the other hand, the Joint#1 and #2 cannot use coupling method for estimation. So we choose decoupling instead.

Both positive and negative direction will be implemented for every training joints in order to train two sets of dynamic parameters by different directions. 

