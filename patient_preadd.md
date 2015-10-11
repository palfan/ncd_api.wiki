## api/patient/preadd/


###  功能说明

> 预添加病患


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
phone|true|string|病患手机号



### 请求实例

	{
	    "token":"72b51130700311e598c24437e62d3a05",
	    "phone":"18810603152",
	    "id_number":"130528198105134881"
 	}



### 返回结果

	实例
	
	成功
		有三种情况	

	
		1 病患不存在
		{
		  "status": 1,
		  "data": {
		    "code": "937519",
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

		3 病患存在并且不在该用户的管理之下,则返回该病患信息和管理员列表
		{
		  "status": 1,
		  "data": {
		    "under_manage": 0,
		    "patient": {
		      "name": "lisi200",
		      "gender": 1,
		      "phone": 18810603153,
		      "birth": 1439654400,
		      "address": "sh"
		    },
		    "is_exist": 1,
		    "code": "992566",
		    "managers": [
		      {
		        "role_name": "super",
		        "account_name": "lisi4"
		      }
		    ]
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
.under_manage|int|该病患是否已经在用户的管理之下
.managers|list|该病患的管理者列表
.patient|dict|病患详情
.code|string|发往病患手机的验证码,在正式环境中是不返回该字段的,前端应该直接取用户输入的,这里提供的原因是方便前端测试。

