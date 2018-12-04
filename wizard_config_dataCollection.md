# Introduction
In this process, user need to set the customized joint limits for further dataCollection process. Going through this process is extremely necessary because we don't want our MTMs hit the enviroments. For the reason that each MTM can be installed in different environment, we use this program to set some joints limits.



# Procedure
-----

#### A) Step #1:
Matlab cosole:
<p align="center">
 <img src="https://raw.githubusercontent.com/wiki/CUHK-BRME/dvrk_Gravity_Compensation/images/wizard_1.png?token=ASrIorh7-N4opBUSKuab-Wz4mCehXyQQks5cDhdqwA%3D%3D" width="1000"  />
</p>

The console will show some information of instructions， including instruction goal, MTM arm, Joint No which will be moved, the customized and current value and keyboard instruction. 

- To increase joint angle by 1 dergree, type _i_ and return. 

- To decrease joint angle by 1 dergree, type _d_ and type return.

- To set joint limit value, type _f_ and type return

Set the joint limit when distal link of MTM is around 10cm away from top panel.
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/CUHK-BRME/dvrk_Gravity_Compensation/images/wizard_1_real.png?token=ASrIotpndAu-qZ6UyQ_vogdFo3HS2ruTks5cDhd9wA%3D%3D" width="500"  />
 </p>
 

----------
#### A) Step #2:
Matlab cosole:
<p align="center">
 <img src="https://raw.githubusercontent.com/wiki/CUHK-BRME/dvrk_Gravity_Compensation/images/wizard_2.png?token=ASrIokYcS1bZtwM5CyAi7RHt7Jswr6jGks5cDheUwA%3D%3D" width="1000"  />
 </p>

Set the joint limit when distal link of MTM is around 10cm away from front panel.
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/CUHK-BRME/dvrk_Gravity_Compensation/images/wizard_2_real.png?token=ASrIopFx8cMTVktaWsePYzzgzlNoUMU1ks5cDhmUwA%3D%3D" width="500"  />
 </p>


----------
#### A) Step #3:
Matlab cosole:
<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/CUHK-BRME/dvrk_Gravity_Compensation/images/wizard_3.png?token=ASrIoktfBCnfEPH640inE1-jdt1WsGeSks5cDhl-wA%3D%3D" width="1000"  />
 </p>

Set the joint limit when distal link of MTM is around 10cm away from top panel.
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/CUHK-BRME/dvrk_Gravity_Compensation/images/wizard_3_real.png?token=ASrIonVuXOktKhX_ZgD-kqdp2Sp56rxJks5cDhmTwA%3D%3D" width="500"  />
 </p>


----------
#### A) Step #4:
Matlab cosole:
<p align="center">
   <img src="https://raw.githubusercontent.com/wiki/CUHK-BRME/dvrk_Gravity_Compensation/images/wizard_4.png?token=ASrIoj8QHQE_mHH0mAbmgzOIRTQ_rZ-nks5cDhnpwA%3D%3D" width="1000"  />
 </p>

Set the joint limit when distal link of MTM is around 10cm away from top panel.
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/CUHK-BRME/dvrk_Gravity_Compensation/images/wizard_3_real.png?token=ASrIonVuXOktKhX_ZgD-kqdp2Sp56rxJks5cDhmTwA%3D%3D" width="500"  />
 </p>


----------
#### A) Step #5:
Matlab cosole:
<p align="center">
 <img src="https://raw.githubusercontent.com/wiki/CUHK-BRME/dvrk_Gravity_Compensation/images/wizard_5.png?token=ASrIovPD2GhvkdoHHB52zmzj0j3fXaJtks5cDhq5wA%3D%3D" width="1000"  />
 </p>
 
Set the joint limit when distal link of MTM is around 10cm away from left panel.
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/CUHK-BRME/dvrk_Gravity_Compensation/images/wizard_5_real.png?token=ASrIopk4PBKxTDoAf61E5L3QA4Fv8BoVks5cDhqBwA%3D%3D" width="500"  />
 </p>


----------
#### A) Step #6:
Matlab cosole:
<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/CUHK-BRME/dvrk_Gravity_Compensation/images/wizard_6.png?token=ASrIor51OQxTuR7X4bkhmTPQQAEsFq33ks5cDhrlwA%3D%3D" width="1000"  />
 </p>
 
Set the joint limit when distal link of MTM is around 10cm away from right panel.
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/CUHK-BRME/dvrk_Gravity_Compensation/images/wizard_6_real.png?token=ASrIopB1-CELTkOYA2TeFx73aCFbLjFUks5cDhr5wA%3D%3D" width="500"  />
 </p>

Afterwards, it will execute **collsion checking**. If you set the limit properly according to the previous instructions, MTM will not hit the environment. But if it unluckily hits the environment by mistakes, push E-button immediately.  

**Collision checking** is making MTM to move according to preset trajectory which will be apply in dataCollection. Therefore, if collision checking passes, MTM in the dataCollection process will be free from collision. 