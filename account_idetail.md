## api/account/idetail/


###  功能说明

> 根据uid查看详情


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
uid|true|string|用户id



### 请求实例
	{
	    "token": "f7a25391a57711e59c034437e62d3a05",
	    "uid":3
	 }

### 返回结果

	实例
	
	成功 ：  用户存在
	{
	  "status": 1,
	  "data": {
	    "name": "test user",
	    "phone": 18610799085
	  }
	} 

	或者 ： 用户不存在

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
data   | dict|data,用户不存在则返回空字典  
.name|string|用户姓名
.phone|string|用户手机号


