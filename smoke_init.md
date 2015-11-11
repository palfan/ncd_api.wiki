## api/decide/smoke/init/


###  功能说明

> 吸烟档案保存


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
smoke_age|true|int|烟龄    
num_per_day|true|int|每天吸烟支数    
price_per_packet|true|float|每盒烟价钱



### 请求实例

	{
	    "patient_id":"1",
	    "token":"ec4656d1881d11e5a72c4437e62d3a05",
	    "smoke_age": 34,
	    "num_per_day": 18,
	    "price_per_packet": 20.5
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

