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
	    }
	  }
	}


### 返回字段说明

字段名  |类型  |说明  |
-------|------ | --------
status  | string|响应状态标志，1为请求成功,-1为有异常
data   | dict|data
policy|dict|减重计划
.diet|true|字典|饮食计划
.activity|true|字典|运动计划
.diet.lunch|true|string|午饭几成饱
.diet.dinner|true|string|晚餐几成饱
.diet.fat|true|string|与周围人比较，平时饮食油脂摄入情况 0.5 or 0.75 or 1 or 1.5 or 2
.diet.snack|true|string|每周吃花生、瓜子、坚果或糕点等零食的天数    
.activity.light|true|字典|轻度运动状况   
.activity.normal|true|字典|中度运动状况    
.activity.intense|true|字典|强烈运动状况    
.activity.acute|true|字典|剧烈运动状况   
...times|true|string|一周运动次数
...minutes_per_time|true|string|每次运动时间   
