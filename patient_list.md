## api/patient/list/


###  功能说明

> 获取用户所管理的病患列表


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



### 请求实例

	{"token":"13e75f4f43da11e594114437e62d3a05"}



### 返回结果

	实例
	
	成功
	{
	  "status": 1,
	  "data": {
	    "patients": [
	      {
	        "patient_name": "zhangsan",
	        "role_name": "super",
	        "is_self": true,
	        "patient_id": 1,
	        "appellation_name": "self"
	      },
	      {
	        "patient_name": "lisi",
	        "role_name": "super",
	        "is_self": true,
	        "patient_id": 2,
	        "appellation_name": "self"
	      },
	      {
	        "patient_name": "addtest1",
	        "role_name": "super",
	        "is_self": true,
	        "patient_id": 3,
	        "appellation_name": "friend"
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
patients   | list| 所管理的病患列表
.patient_name|string|病患姓名
.role_name|string|用户对该病患的角色 super是关键管理员, common是普通管理员
.is_self|boolean|该病患是不是用户本人 true是 false为否
.patient_id|int|病患id
.appellation_name|string|称呼 self:本人 sib:亲属 friend:朋友 dp:医患 other:其他









