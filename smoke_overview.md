## api/decide/smoke/overview/


###  功能说明

> 吸烟综述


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
	    "assess": "重度烟草依赖",
	    "policy": {
	      "num_per_day": 20,
	      "create_time": 1446030803,
	      "smoke_type": 2
	    },
	    "smoke_init_info": {
	      "num_per_day": 0,
	      "price_per_packet": 0,
	      "smoke_age": 0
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
.assess|string|烟草依赖评估
.smoke_init_info|dict|病患吸烟档案    
.smoke_init_info.num_per_day|int|每天吸烟支数
.smoke_init_info.price_per_packet|float|每盒烟价钱(元)     
.smoke_init_info.smoke_age|int|烟龄       
.policy|dict|当前吸烟策略    
.policy.smoke_type|int|当前策略类型 1为戒烟 2为控烟
.policy.create_time|int|创建时间的时间戳        
.policy.num_per_day|int|每天控烟支数(当策略为2时才有)    










