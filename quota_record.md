## api/quota/record/


###  功能说明

> 增加各指标记录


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
cate|true|string|指标种类 可选 weight:体重 height:身高 bp:血压 bs:血糖 bf:血脂 smoke:吸烟
weight  | false | string|体重值, 当cate为weight时提供，单位为kg, 保留一位小数的浮点值




### 请求实例    
	   {
	    "weight":"59.8",
	    "token": "03a8e5b04bc711e5ab110800272aae6b", 
	    "patient_id": "1",
	    "cate": "weight"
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
status  | int|响应状态标志，1为请求成功,-1为有异常
data   | dict|data
