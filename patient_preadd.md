## api/patient/preadd/


###  功能说明

> 预添加病患(对应界面上初步填写病患信息)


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
id_number|true|string|病患身份证号



### 请求实例

	{"token":"13e75f4f43da11e594114437e62d3a05", "id_number":"440901197709194316"}



### 返回结果

	实例
	
	成功
		有三种情况	

	
		1 病患不存在
			{
	  "status": 1,
	  "data": {
	    "is_exist": 0
	  }
	}

		2 病患存在并且在该用户的管理之下
		{
	  "status": 1,
	  "data": {
	    "under_manage": 1,
	    "is_exist": 1
	  }
	}		




		3 病患存在并且不再该用户的管理之下,则返回该病患现在所有管理员
		{
	  "status": 1,
	  "data": {
	    "under_manage": 0,
	    "managers": [
	      {
	        "role_name": "super",
	        "account_name": "zhagnsan"
	      }
	    ],
	    "is_exist": 1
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
.is_exist|int|该病患是否已存在
.under_manage|int|该病患是不是已经在用户的管理之下,可能没有该字段
.managers|list|该病患的管理者列表,可能没有该字段










