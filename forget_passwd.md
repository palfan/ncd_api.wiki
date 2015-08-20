## api/account/passwd/forget/


###  功能说明

> 忘记密码


### 支持格式

	json

### 请求方式

	post

### 是否需要登录
> 否

### 请求参数

字段名  |是否必须  |类型  |说明 
-------|------ | -------|------
phone|true|string|手机号
passwd|true|string|密码
code|true|string|验证码




### 请求实例

	{"phone":"18810603152","passwd":"20161", "code":"fewlag"}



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











