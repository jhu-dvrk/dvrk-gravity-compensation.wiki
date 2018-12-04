MLSE(Multi-steps Least square Estimation) is applied in our method. 

- MLSE
<p align="center">
   <img src="https://raw.githubusercontent.com/wiki/CUHK-BRME/dvrk_Gravity_Compensation/images/MLSE.png?token=ASrIostEVPftpcONXR2MLklxwb0RMwxvks5cD2cFwA%3D%3D" width="800"  />
 </p>

Compared to One-step Least Square Estimation, Multi-steps Least Square Estimation separates one estimate process into several processes. In this case, we separate into 6 processes. The process starts from the distal joint to the proximal one. And the result from the former process serves as the input of the next process.

MLSE solves the problem of uneven mass distribution across the MTM, which One-step LSE presents a poor estimation result of parameters of distal joints. 