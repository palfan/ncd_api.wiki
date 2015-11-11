## api/decide/smoke/signin/


###  功能说明

> 吸烟管理打卡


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
patient_id|true|string|病患id



### 请求实例

	{
	    "token":"72b51130700311e598c24437e62d3a05",
	    "patient_id":"1"
 	}



### 返回结果

	实例
	
	{
	  "status": 1,
	  "data": {
	    "signin_cnt": 8,
	    "rank": 1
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
.signin_cnt|int|本月打卡次数    
.rank|int|打卡排名    













