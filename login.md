## api/account/login/


###  功能说明

> 登录接口


### 支持格式

	json

### 请求方式

	post

### 是否需要登录
> 否

### 请求参数

字段名  |是否必须  |类型  |说明 
-------|------ | -------|------
phone  | true | string|手机号
passwd   | true | string|密码


### 返回结果

	实例
	
	成功
	{
  	"status": 1,
  	"data": {
    	"token": "16e97180427611e5a54c4437e62d3a05",
		"is_exp_user": 1,
                "uid": 2
  	}
	}

	失败
	{
  	"status": -1,
  	"data": {
    	"error_code": -20105,
    	"error_msg": "user not exist" 
  	}
	}


### 返回字段说明

字段名  |类型  |说明  
-------|------ | -------
status  | string|响应状态标志，1为请求成功,-1为有异常
data   | dict| 响应返回数据
.token|string|token
.is_exp_user|boolean|是否是体验用户    
.uid|int|用户id





