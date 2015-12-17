## api/decide/act/record/


###  功能说明

> 身体活动 录入今日运动情况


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
record|true|dict|运动情况


### 请求实例
	{
	    "token": "232a3884a46f11e5a8a1d4ae52cddcab",
	    "patient_id":1,
	    "record":{
	        "acute": {"minutes": "130"}, 
	        "light": {"minutes": "140"}, 
	        "intense": {"minutes": "130"}, 
	        "normal": {"minutes": "140"}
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
data   | dict|data
