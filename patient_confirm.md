## api/patient/confirm/


###  功能说明

> 用户确定管理该病患,并向病患发送验证码，向关键管理者发送通知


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
phone|true|string|病患手机号
id_number|true|string|病患身份证号



### 请求实例

	{"token":"13e75f4f43da11e594114437e62d3a05", "phone":"1888888888"， "id_number":"4123261987110223442"}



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









