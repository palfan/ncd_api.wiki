## api/quota/weight/record/


###  功能说明

> 增加体重记录


### 支持格式

	json

### 请求方式

	post

### 是否需要登录
> 是

### 请求参数

字段名  |是否必须  |类型  |说明  |
--------|----- | --------|-----
token|true|string|token
patient_id  | true | string|病患id
weight  | true | string|体重值




### 请求实例    
	   {
	    "weight":"59",
	    "token": "03a8e5b04bc711e5ab110800272aae6b", 
	    "patient_id": "1"
	}


### 返回结果

	实例
	
	成功
	{
	  "status": 1,
	  "data": {
	    
	  }
	}
### 返回字段说明

字段名  |类型  |说明  |
-------|------ | --------
status  | string|响应状态标志，1为请求成功,-1为有异常
data   | dict|data
