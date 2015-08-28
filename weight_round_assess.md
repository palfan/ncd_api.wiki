## api/decide/weight/round_assess/


###  功能说明

> 体重round评价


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




### 请求实例    
	    {
	    "token": "03a8e5b04bc711e5ab110800272aae6b",
	    "patient_id": "1"
	}


### 返回结果

	实例
	
	成功
	{
	  "status": 1,
	  "data": {
	    "round_assess": "round assess-----"
	  }
	}
### 返回字段说明

字段名  |类型  |说明  |
-------|------ | --------
status  | string|响应状态标志，1为请求成功,-1为有异常
data   | dict|data
round_assess|string|体重round评价
