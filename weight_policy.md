## api/decide/weight/policy/


###  功能说明

> 体重最近一次的计划


### 支持格式

	json

### 请求方式

	post

### 是否需要登录
> 是

### 请求参数

字段名  |是否必须  |类型  |说明  |
--------|----- | --------|-----
token|true|string|token
patient_id  | true | string|病患id




### 请求实例    
	    {
	    "token": "03a8e5b04bc711e5ab110800272aae6b",
	    "patient_id": "1"
	}


### 返回结果

	实例
	
	成功
	{
    "status": 1,
    "data": {
        "policy": {
            "diet": {
                "lunch": "3",
                "dinner": "4",
                "snack": "3",
                "fat": "0.75"
            },
            "activity": {
                "light": {
                    "minutes_per_time": "20",
                    "times": "5"
                },
                "normal": {
                    "minutes_per_time": "20",
                    "times": "5"
                },
                "intense": {
                    "minutes_per_time": "20",
                    "times": "5"
                },
                "acute": {
                    "minutes_per_time": "20",
                    "times": "5"
                }
            }
        },
        "lws": "0.25-0.5",
        "current_weight": "66.2"
    }
	}


### 返回字段说明

字段名  |类型  |说明  |
-------|------ | --------
status  | string|响应状态标志，1为请求成功,-1为有异常
data   | dict|data
policy|dict|减重计划
lws|string|建议每周减重速度(kg/week),即lose weight speed    
current_weight|string|当前体重    
.diet|dict|饮食计划
.activity|dict|运动计划
.diet.lunch|string|午饭几成饱
.diet.dinner|string|晚餐几成饱
.diet.fat|string|与周围人比较，平时饮食油脂摄入情况 0.5 or 0.75 or 1 or 1.5 or 2
.diet.snack|string|每周吃花生、瓜子、坚果或糕点等零食的天数    
.activity.light|dict|轻度运动状况   
.activity.normal|dict|中度运动状况    
.activity.intense|dict|强烈运动状况    
.activity.acute|dict|剧烈运动状况   
...times|string|一周运动次数
...minutes_per_time|string|每次运动时间   

