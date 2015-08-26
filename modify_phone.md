## api/account/modify_phone/


###  功能说明

> 更改手机号


### 支持格式

	json

### 请求方式

	post

### 是否需要登录
> 是

### 请求参数

字段名  |是否必须  |类型  |说明  |
--------|----- | --------|-----
token|true|string|token
phone  | true | string|要更改成的手机号
code   | true | string|验证码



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
    "error_msg": "duplicated phone"
  	}
	}


### 返回字段说明

字段名  |类型  |说明  |
-------|------ | --------
status  | string|响应状态标志，1为请求成功,-1为有异常
data   | dict|成功无内容

