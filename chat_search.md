## api/chat/search/


###  功能说明

> 聊天时搜索联系人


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
keyword|true|string|关键词（手机号或姓名）



### 请求实例
	{
	    "token": "232a3884a46f11e5a8a1d4ae52cddcab",
	    "keyword":"李四"
	 }

### 返回结果

	实例
	
	成功
	{
	  "status": 1,
	  "data": {
	    "persons": [
	      {
	        "phone": 18810603152,
	        "id": 1,
	        "name": "李四"
	      },
	      {
	        "phone": 18810603153,
	        "id": 2,
	        "name": "李四"
	      }
	    ]
	  }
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
data   | dict|data  
.persons|list|联系人
..phone|string|手机号
..id|string|用户id
..name|string|用户名



