## api/decide/smoke/publish/


###  功能说明

> 吸烟计划发布


### 支持格式

	json

### 请求方式

	post

### 是否需要登录
> 是

### 请求参数

字段名  |是否必须  |类型  |说明 
-------|------ | -------|------
token  | true | string|token
patient_id|true|string|病患id    
smoke_type|true|int|吸烟计划类型 1为戒烟 2为控烟    
num_per_day|false|int|每日控烟支数 当smoke_type为2时才需提供    




### 请求实例

	{
	    "patient_id":"1",
	    "token":"ec4656d1881d11e5a72c4437e62d3a05",
	    "smoke_type": 2,
	    "num_per_day": 23
	 }

### 返回结果

	实例
	
	{
	  "status": 1,
	  "data": {
	  }
	}




	失败
		{
	  "status": -1,
	  "data": {
	    "error_code": -20110,
	    "error_msg": "token has expired"
	  }
	}


### 返回字段说明

字段名  |类型  |说明  
-------|------ | -------
status  | string|响应状态标志，1为请求成功,-1为有异常 














