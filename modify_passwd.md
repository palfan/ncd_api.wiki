## api/account/passwd/modify/


###  功能说明

> 修改密码


### 支持格式

	json

### 请求方式

	post

### 是否需要登录
> 否

### 请求参数

字段名  |是否必须  |类型  |说明 
-------|------ | -------|------
token|true|string|token
old_passwd|true|string|旧密码
new_passwd|true|string|新证码




### 请求实例

	{
		"token":"1579de40548511e5a5184437e62d3a05",
	    "old_passwd":"2016911",
	    "new_passwd":"201691"   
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
	    "error_msg": "invalid passwd"
	  }
	}


### 返回字段说明

字段名  |类型  |说明  
-------|------ | -------
status  | string|响应状态标志，1为请求成功,-1为有异常


