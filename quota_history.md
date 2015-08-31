## api/quota/history/


###  功能说明

> 各指标历史记录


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




### 请求实例    
	   {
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
	    "histories": [
	      {
	        "measure_time": 1441011144,
	        "weight": "102"
	      },
	      {
	        "measure_time": 1440980503,
	        "weight": "59.8"
	      },
	      {
	        "measure_time": 1440980221,
	        "weight": "59"
	      },
	      {
	        "measure_time": 1440979981,
	        "weight": "102"
	      },
	      {
	        "measure_time": 1440728179,
	        "weight": "85"
	      },
	      {
	        "measure_time": 1440728030,
	        "weight": "59"
	      },
	      {
	        "measure_time": 1440727975,
	        "weight": "59"
	      },
	      {
	        "measure_time": 1440727946,
	        "weight": "59"
	      },
	      {
	        "measure_time": 1440727883,
	        "weight": "59"
	      },
	      {
	        "measure_time": 1440727820,
	        "weight": "59"
	      }
	    ]
	  }
	}
### 返回字段说明

字段名  |类型  |说明  |
-------|------ | --------
status  | int|响应状态标志，1为请求成功,-1为有异常
data   | dict|data
.histories|list|历史记录列表（目前为最近10条记录）
..measure_time|long|测量时间
..weight|string|体重值