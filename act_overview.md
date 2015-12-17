## api/decide/act/overview/


###  功能说明

> 身体活动概述


### 支持格式

	json

### 请求方式

	post

### 是否需要登录
> 是

### 请求参数

字段名  |是否必须  |类型  |说明 
-------|------ | -------|------
token|true|string|token
patient_id|true|string|病患id



### 请求实例
	{
	    "token": "232a3884a46f11e5a8a1d4ae52cddcab",
	    "patient_id":1
	 }

### 返回结果

	实例
	
	成功
	{
	  "status": 1,
	  "data": {
	    "policy": {
	      "acute": {
	        "minutes_per_time": "30",
	        "times": "113"
	      },
	      "light": {
	        "minutes_per_time": "40",
	        "times": "112"
	      },
	      "intense": {
	        "minutes_per_time": "30",
	        "times": "112"
	      },
	      "normal": {
	        "minutes_per_time": "40",
	        "times": "113"
	      }
	    },
	    "done_act": {
	      "light": {
	        "minutes": 140
	      },
	      "acute": {
	        "minutes": 130
	      },
	      "intense": {
	        "minutes": 130
	      },
	      "normal": {
	        "minutes": 140
	      }
	    },
	    "target": {
	      "total_tse": 2837.33,
	      "days": 3
	    },
	    "done_tse": 102
	  }
	}

	失败
	{
	  	"status": -1,
	  	"data": {
		    "error_code": -20104,
		    "error_msg": "form error"
	  	}
	}


### 返回字段说明

字段名  |类型  |说明  |
-------|------ | --------
status  | string|响应状态标志，1为请求成功,-1为有异常
data   | dict|概述  
.policy|dict|策略
.target|dict|目标
.target.total_tse|string|计划的总千步当量(tse代指千步当量)
.target.days|string|计划天数
.done_tse|string|已执行的千步当量
.done_act|dict|已执行的活动情况  
.done_act.light|string|已执行的轻度运动分钟数
.done_act.normal|string|已执行的中度运动分钟数
.done_act.intense|string|已执行的重度运动分钟数
.done_act.acute|string|已执行的剧烈运动分钟数

