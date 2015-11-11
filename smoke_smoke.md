## api/decide/smoke/smoke/


###  功能说明

> 抽一支烟(仅为控烟时有效)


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
	    "smoked_cnt": 1,
	    "rest_cnt": 19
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
.smoked_cnt|int|今天已抽烟支数    
.rest_cnt|int|今天所剩抽烟支数 













