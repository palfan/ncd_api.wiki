## api/decide/smoke/assess/


###  功能说明

> 吸烟依赖性评估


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
assess_point|true|int|评估试题得分总数



### 请求实例

	{
	    "patient_id":"1",
	    "token":"ec4656d1881d11e5a72c4437e62d3a05",
	    "assess_point": 10
	 }


### 返回结果

	实例
	
	{
	  "status": 1,
	  "data": {
	    "assess": "重度烟草依赖"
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
.assess|string|吸烟依赖性评估结果    














