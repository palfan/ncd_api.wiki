## api/patient/add/


###  功能说明

> 真正添加用户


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
phone|true|string|病患手机号
id_number|true|string|病患身份证号
appellation|true|string|称呼 可选self, sid, friend, dp, other,分别代表自己,亲属,朋友,医患,其他
name|true|string|病患姓名
gender|true|int|性别 1男 2女
birth|true|string|生日
address|false|string|地址
weight|true|string|体重(kg)
height|true|string|身高(cm)



### 请求实例

	{
	    "token": "13e75f4f43da11e594114437e62d3a05",
	    "appellation": "sid",
	    "id_number": "44090119840325427X",
	    "phone": "13077777777",
	    "name": "wangwu",
	    "gender": "1",
	    "birth": "1440151417",
	    "address": "bjs",
		"weight": "66.5",
		"height": "187"
	}	



### 返回结果

	实例
	
	成功
	{
	  "status": 1,
	  "data": {}
	}


	失败
	{
	    "status": -1, 
	    "data": {
	        "error_code": -20109, 
	        "error_msg": "invalid id_number"
	    }
	}			


### 返回字段说明

字段名  |类型  |说明  
-------|------ | -------
status  | string|响应状态标志，1为请求成功,-1为有异常


