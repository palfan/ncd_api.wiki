## api/account/logout/


###  功能说明

> 退出登录


### 支持格式

	json

### 请求方式

	post

### 是否需要登录
> 是

### 请求参数

字段名  |是否必须  |类型  |说明 
-------|------ | -------|------
token|是|string|token

### 请求实例

	{
		"token":"c770142170b911e5869e4437e62d3a05"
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
	        "error_code": -20109, 
	        "error_msg": "invalid id_number"
	    }
	}			


### 返回字段说明

字段名  |类型  |说明  
-------|------ | -------
status  | string|响应状态标志，1为请求成功,-1为有异常

