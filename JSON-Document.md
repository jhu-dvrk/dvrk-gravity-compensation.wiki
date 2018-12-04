#JSON Document 
Here we provide a template of dVRK in CUHK and we will further explain the meaning the every configuration options.

**[config.json]:**
```json
	"is_path_planning" : true,
	"is_collecting_data" : false,
	"root_data_path" : "./../CUHK_test",
	"is_pos_dir" : true,
	"is_neg_dir" : true,
	"sample_num" : 10,
```

`"is_path_planning"`: Set true if you check MTM moving path.  It is necessary to run planning to check if mtm hits environment while running data collection

`"is_collecting_data"`: Set true if you want to collect torque data

`"root_data_path"`: Path you want to save collecting data.
 
`"is_pos_dir"`:Collect data moving joints by positive position].

`"is_neg_dir"`: Collect data moving joints by negative position. 

`"sample_num"`: Number of data sets you want to collect in every joint angle configuration.

```json
    "joint6":
	{
		"init_joint_range": [0,0,0,0,0,0,0],
		"Train_Joint_No": 6,
		"train_angle_max": 40,
		"train_angle_min": -40,
		"train_angle_delta": 2,
		"Theta_Joint_No": 5,
		"theta_angle_max": 90,
		"theta_angle_min": -90,
		"theta_angle_delta": 30,
                "couple_upper_limit": 16,
                "couple_lower_limit": -11
	},
},
```
`"joint[$Joint_No$]"`: Index of Joint which need to be trained. 

`"init_joint_range"`: Start Pose when collecting coupling configuration data.

`"Train_Joint_No"`: The joint number index you train.

`"train_angle_max"`: Maximum value of joint angle of trained joint.

`"train_angle_min"`: Minimum value of joint angle of trained joint.

`"train_angle_delta"`: Minimum step angle of training Joint

`"Theta_Joint_No"`: The joint number index of theta joint.

`"theta_angle_max"`: Maximum value of joint angle of theta joint.

`"theta_angle_min"`: Minimum value of joint angle of theta joint.

`"theta_angle_delta"`: Minimum step angle of theta Joint.

`"couple_upper_limit"`: Upper limit of sum of coupling joint, theta joint and trained joint.

`"couple_lower_limit"`: Lower limit of sum of coupling joint, theta joint and trained joint.








```json
"lse":
{
	"issave_figure": false,
	"isplot": false,
	"symbolic_file": "symbolic_MMPM_6_4POL.mat",
	"std_filter": 0.3,
	"g_constant": 9.81,
	"joint6":{"fit_method":"4POL"},
	"joint5":{"fit_method":"4POL"},
	"joint4":{"fit_method":"4POL"},
	"joint2_3":{"fit_method":"4POL"},
	"joint1":{"fit_method":"4POL"}
},
```
'"issave_figure"': Set True if you want to save the plotting figure of LSE

'"isplot"': Set True if you want to visualize the figures when running scipts

'"symbolic_file"': Symbolic file which stores various LSE symbolic variables.

'"std_filter"': standard deviation of noise filter

'"g_constant"': Gravity constant.

'"joint$Joint_No$:{"fit_method"}"': Fitting method of LSE in joint$Joint_No$. You can choose "4POL","3POL","2POL","1POL","drift" and "origin", representing for 4 Polynomial Function, 4th order polynomial function, 3rd order polynomial function, 2nd order polynomial function, 1st order polynomial function, constant drift and original G term.

```json
"GC":
{
    "safe_upper_torque_limit" : [1, 1, 1, 0.2, 1, 1, 1],
    "safe_lower_torque_limit" : [-1,-1,-1, -0.2,-1,-1,-1],
    "beta_vel_amplitude" : [2,2,2,2,10,6,2]
}
}
```
'"safe_upper_torque_limit"': Upper limit of output torques of gravity compensation. 

'"safe_lower_torque_limit"': Lower limit of output torques of gravity compensation.

Output torque **tau** satisfies: **"safe_lower_torque_limit"**<=**tau**<=**"safe_upper_torque_limit"**

'"beta_vel_amplitude"'： Velocity amplitude of smooth function.

