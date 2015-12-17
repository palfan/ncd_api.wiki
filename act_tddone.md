## api/decide/act/tddone/


###  功能说明

> 身体活动 今日已完成千步当量数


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
	    "tse": 204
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
data   | dict|data
.tse|string|今日已完成千步当量数
