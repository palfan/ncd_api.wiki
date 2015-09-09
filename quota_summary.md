## api/quota/summary/


###  功能说明

> 健康指标汇总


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




### 请求实例

	{
		"token":"1579de40548511e5a5184437e62d3a05",
	    "patient_id":"45"  
 	}


### 返回结果

	实例
	
	成功
	{
	  "status": 1,
	  "data": {
	    "bmi": {
	      "measure_time": 1441769342,
	      "value": 28.7,
	      "normal": "18.5-24"
	    }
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
data|dict|data,现在只有bmi指标,之后的以后再添加
.bmi|dict|bmi指标
.bmi.measure_time|int|测量日期
.bmi.value|float|value
.bmi.normal|string|正常范围










