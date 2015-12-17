## api/decide/act/publish/


###  功能说明

> 身体活动计划发布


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
end_date|true|string|结束日期的时间戳(秒)，比如到12月17日，则end_date为12月17日0点的时间戳
patient_id|true|string|病患id
policy|true|dict|策略
.light|true|dict|轻度运动状况   
.normal|true|dict|中度运动状况    
.intense|true|dict|强烈运动状况    
.acute|true|dict|剧烈运动状况   
...times|true|string|一周运动次数
...minutes_per_time|true|string|每次运动时间   



### 请求实例
	{
	    "token": "232a3884a46f11e5a8a1d4ae52cddcab",
	    "end_date":"1450498807",
	    "patient_id":1,
	    "policy":{
	        "acute": {"minutes_per_time": "30", "times": "113"}, 
	        "light": {"minutes_per_time": "40", "times": "112"}, 
	        "intense": {"minutes_per_time": "30", "times": "112"}, 
	        "normal": {"minutes_per_time": "40", "times": "113"}
	    }
 	}

### 返回结果

	实例
	
	成功
	{
	  	"status": 1,
	  	"data": {}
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
data   | dict|成功无内容
