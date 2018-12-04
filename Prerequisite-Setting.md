# 1. Introduction 

Configuration file, [config.json](https://github.com/CUHK-BRME/dvrk_Gravity_Compensation/blob/release/config.json), stores the configuration setting when proceeding data collection, LSE(Least Square Estimation) and GC(Gravity Compensation) procedures. Most dvrk system share the same software system and same mechanical design. So user is not necessary to change most configuration in config.json file. However, every dvrk was installed in different environment. In order to prevent some accident cases like hitting environment when proceeding data collection, users need to customize several options in config.json. 

# 2. JSON Prerequisite Setting
There are several option you must change in [config.json](https://github.com/CUHK-BRME/dvrk_Gravity_Compensation/blob/release/config.json) based on your customized dvrk in order to prevent physical collision with enviroment.

##  2.1 Turn On Path Checking
```bash
  "data_collection": {
    "is_path_planning": true,
    "is_collecting_data": true
}
```
Set `"is_path_planning"` to true to turn on path checking.


##  2.2 Two Arm Setting

		"joint2_3":
		{
			"init_joint_range": {"MTML":[28,0,0,0,0,0,0], "MTMR":[-28,0,0,0,0,0,0]},}
		"joint1":
		{
			"train_angle_max": {"MTMR":10},
			"train_angle_min": {"MTML":-10},
		}

- "joint2_3"

`"init_joint_range":`Start Pose when collecting Joint3 coupling configuration data. 

There is chance that two arm will hit each other if angle of joint1 is too large. You can change joint angle of joint1 , 28 degree, to smaller value.

- "joint1"

`"train_angle_max"`: Maximum value of joint angle of trained joint.

`"train_angle_min"`: Minimum value of joint angle of trained joint.

Change value `"joint1":"train_angle_max":"MTMR":` and  `"joint1":"train_angle_min":"MTML"` if MTML and MTMR collide each other while training joint1.



## 2.3  Upper Plane Setting
	
	{
	"data_collection":
	{
	""
		"joint2_3":
		{
			"couple_upper_limit": 16,
		}
	}	
`"couple_upper_limit"`: Upper limit of sum of coupling joint, theta joint and trained joint.

 MTM also might hit the upper plane of environment.In order to prevent mtm hit the top platform of environment, you can change `"couple_upper_limit"`, 16 degree, to a smaller value.

## 2.4  Side Plane Setting

	{
	"data_collection":
	{
	""
	    "joint1":
		{
			"train_angle_max": {"MTML":40},
			"train_angle_min": {"MTMR":-40}
		}
	},


`"train_angle_max"`: Maximum value of joint angle of trained joint.

`"train_angle_min"`: Minimum value of joint angle of trained joint.

Change value `"joint1":"train_angle_max":"MTML":` and  `"joint1":"train_angle_min":"MTMR"` if MTML and MTMR collide side planes while training joint1.