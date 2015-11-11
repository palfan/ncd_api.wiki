## api/decide/smoke/stat/


###  功能说明

> 吸烟管理统计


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
	    "has_reduced_num": 0,
	    "praise_times": 9,
	    "lifetime_added": 0,
	    "has_reduced_money": 0,
	    "sign_in_times": 8,
	    "wind_puff_reduced": "100%",
	    "lung_cancer_reduced": "100%",
	    "confess_times": 5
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
.has_reduced_num|int|少吸烟支数    
.praise_times|int|点赞次数    
.confess_times|int|忏悔次数    
.sign_in_times|int|打卡次数    
.lifetime_added|int|已延长生命(min)    
.has_reduced_money|float|节省烟钱(元)    
.wind_puff_reduced|string|肺气肿患病风险降低率    
.lung_cancer_reduced|string|肺癌患病风险降低率













