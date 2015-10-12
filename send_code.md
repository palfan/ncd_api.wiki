## api/common/send_code/


###  功能说明

> 发送验证码


### 支持格式

	json

### 请求方式

	post

### 是否需要登录
> 视情况(需要提供token的即是需要登录的)

### 请求参数
几种情况：

1 发送注册验证码

字段名  |是否必须  |类型  |说明 
-------|------ | -------|------
cate|是|string|验证码类型  此时cate为reg
phone|是|string|注册手机号

### 请求实例

	{
	    "cate":"reg",
	    "phone":"18810603152"
 	}


2 发送修改手机验证码

字段名  |是否必须  |类型  |说明 
-------|------ | -------|------
cate|是|string|验证码类型  此时cate为modphone
token  | true | string|token
phone|true|string|目标手机号

### 请求实例

	{
	    "cate":"modphone",
	    "phone":"18810603152",
	    "token":"fewaWGEAWGE"
 	}


3 发送忘记密码时进行重置密码操作的验证码  

字段名  |是否必须  |类型  |说明 
-------|------ | -------|------
cate|是|string|验证码类型  此时cate为fp
phone|是|string|手机号

### 请求实例

	{
	    "cate":"fp",
	    "phone":"18810603152"
 	}

4 发送添加病患验证码

字段名  |是否必须  |类型  |说明 
-------|------ | -------|------
cate|是|string|验证码类型  此时cate为ap
token|是|string|token   
id_number|是|string|病患身份证
phone|是|string|病患手机号

### 请求实例

	{
	    "cate":"ap",
	    "id_number":"350784197804256827",
	    "phone":"18810603152",
	    "token":"93d41621709b11e5827c4437e62d3a05"
 	}




### 返回结果

	实例
	
	成功
	{
	  "status": 1,
	  "data": {
	    "code": "234970"
	  }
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
.code| int|生成的验证码,生产环境中是不返回该字段的，现在返回是为了方便前端测试。

