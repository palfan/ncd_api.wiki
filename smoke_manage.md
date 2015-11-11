## api/decide/smoke/manage/


###  功能说明

> 吸烟管理(对应“打卡”页面)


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
	    "policy": {
	      "num_per_day": 20,
	      "create_time": 1446030803,
	      "smoke_type": 2
	    },
	    "praise_cnt": 0,
	    "smoked_cnt": 0,
	    "is_today_signin": true,
	    "rest_cnt": 20,
	    "signin_cnt": 2,
	    "signin_rank": 1,
	    "confess_cnt": 0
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
.policy|dict|当前吸烟策略    
.policy.smoke_type|int|当前策略类型 1为戒烟 2为控烟
.policy.create_time|int|创建时间的时间戳        
.policy.num_per_day|int|每天控烟支数(当策略为2时才有)    
.praise_cnt|int|点赞次数    
.confess_cnt|int|忏悔次数    
.signin_cnt|int|本月打卡次数    
.signin_rank|int|本月打卡次数排行    
.is_today_signin|boolean|今天是否已经打卡
.smoked_cnt|int|今天已吸烟支数(当为控烟时才有)    
.rest_cnt|int|今天剩余吸烟支数(当为控烟时才有)    












