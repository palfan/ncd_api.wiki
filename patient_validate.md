## api/patient/validate


###  功能说明

> 用户输入病患手机接到的验证码进行验证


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
code|true|string|病患手机收到的验证码



### 请求实例

	{"token":"13e75f4f43da11e594114437e62d3a05", "id_number":"440901197709194316", "phone":"18810603152", "code":"5454564"}



### 返回结果

	实例
	
	成功

	病患不存在：
	{
	  "status": 1,
	  "data": {
	    "is_exist": 0
	  }
	}

	病患存在


	{
	  "status": 1,
	  "data": {
	    "patient": {
	      "name": "lisi",
	      "address": null
	    },
	    "is_exist": 1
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
is_exist|int|病患是否存在  1存在 0不存在
patient|dict|病患如果存在才返回，病患的姓名和地址信息
.name|string|病患姓名
.address|string|病患地址










