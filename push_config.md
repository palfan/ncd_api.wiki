## api/account/patient/push_config/


###  功能说明

> 修改推送方式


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
patient_id|true|string|病患id
can_phone_push|true|int|是否可手机短信推送
can_app_push|true|int|是否可app推送
can_weixin_push|true|int|是否可微信推送
can_qq_push|true|int|是否可qq推送
can_email_push|true|int|是否可email推送




### 请求实例

	{"token":"a6a6ca4f46e211e5a5d74437e62d3a05", "can_phone_push":"1","can_app_push":"1", "can_weixin_push":"1", "can_qq_push":"1", "can_email_push":"1", "patient_id":3}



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
	    "error_code": -20113,
	    "error_msg": "has no permission"
	  }
	}


### 返回字段说明

字段名  |类型  |说明  
-------|------ | -------
status  | string|响应状态标志，1为请求成功,-1为有异常











