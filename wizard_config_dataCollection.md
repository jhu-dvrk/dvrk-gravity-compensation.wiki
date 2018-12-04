# Introduction
In this process, user need to set the customized joint limits for further dataCollection process. Going through this process is extremely necessary because we don't want our MTMs hit the environments. For the reason that each MTM can be installed in different environment, we use this program to set some joints limits.

After you step into this process, you will go through some instructions to set joint limits and then execute the collision checking. 

-----

#### A) Step #1:
MATLAB console:
<p align="center">
 <img src="https://raw.githubusercontent.com/wiki/jhu-dvrk/dvrk-gravity-compensation/images/wizard_1.png" width="1000"  />
</p>

The console will show some information of instructions， including instruction goal, MTM arm, Joint No which will be moved, the customized and current value and keyboard instruction. 

- To increase joint angle by 1 degree, type _i_ and return. 

- To decrease joint angle by 1 degree, type _d_ and type return.

- To set joint limit value, type _f_ and type return

Set the joint limit when distal link of MTM is around 10cm away from top panel.
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/jhu-dvrk/dvrk-gravity-compensation/images/wizard_1_real.png" width="500"  />
 </p>
 

----------
#### A) Step #2:
MATLAB console:
<p align="center">
 <img src="https://raw.githubusercontent.com/wiki/jhu-dvrk/dvrk-gravity-compensation/images/wizard_2.png" width="1000"  />
 </p>

Set the joint limit when distal link of MTM is around 10cm away from front panel.
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/jhu-dvrk/dvrk-gravity-compensation/images/wizard_2_real.png" width="500"  />
 </p>


----------
#### A) Step #3:
MATLAB console:
<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/jhu-dvrk/dvrk-gravity-compensation/images/wizard_3.png" width="1000"  />
 </p>

Set the joint limit when distal link of MTM is around 10cm away from top panel.
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/jhu-dvrk/dvrk-gravity-compensation/images/wizard_3_real.png" width="500"  />
 </p>


----------
#### A) Step #4:
MATLAB console:
<p align="center">
   <img src="https://raw.githubusercontent.com/wiki/jhu-dvrk/dvrk-gravity-compensation/images/wizard_4.png" width="1000"  />
 </p>

Set the joint limit when distal link of MTM is around 10cm away from top panel.
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/jhu-dvrk/dvrk-gravity-compensation/images/wizard_3_real.png" width="500"  />
 </p>


----------
#### A) Step #5:
MATLAB console:
<p align="center">
 <img src="https://raw.githubusercontent.com/wiki/jhu-dvrk/dvrk-gravity-compensation/images/wizard_5.png" width="1000"  />
 </p>
 
Set the joint limit when distal link of MTM is around 10cm away from left panel.
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/jhu-dvrk/dvrk-gravity-compensation/images/wizard_5_real.png" width="500"  />
 </p>


----------
#### A) Step #6:
MATLAB console:
<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/jhu-dvrk/dvrk-gravity-compensation/images/wizard_6.png" width="1000"  />
 </p>
 
Set the joint limit when distal link of MTM is around 10cm away from right panel.
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/jhu-dvrk/dvrk-gravity-compensation/images/wizard_6_real.pngD" width="500"  />
 </p>

Afterwards, it will execute **collision checking**. If you set the limit properly according to the previous instructions, MTM will not hit the environment. But if it unluckily hits the environment by mistakes, push E-button immediately.  

**Collision checking** is making MTM to move according to preset trajectory which will be apply in dataCollection. Therefore, if collision checking passes, MTM in the dataCollection process will be free from collision.  

