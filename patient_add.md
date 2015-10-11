## api/patient/add/


###  功能说明

> 真正添加病患


### 支持格式

	json

### 请求方式

	post

### 是否需要登录
> 是

### 请求参数
两种情况：

1 病患不存在

字段名  |是否必须  |类型  |说明 
-------|------ | -------|------
token  | true | string|token
code|true|string|发到病患手机的验证码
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
	    "token":"90ec3ae1700b11e5a7464437e62d3a05",
	    "phone":"18823118143",
	    "code":"228178",
	    "name":"lisi200",
	    "appellation":"sib",
	    "gender":"1",
	    "birth":"1439696911",
	    "id_number":"341300198809183529",
	    "address":"sh",
	    "weight":"110",
	    "height":"182"
 	}


2 病患已存在但不在管理之下


字段名  |是否必须  |类型  |说明 
-------|------ | -------|------
token  | true | string|token
code|true|string|发到病患手机的验证码
appellation|true|string|称呼 可选self, sid, friend, dp, other,分别代表自己,亲属,朋友,医患,其他



### 返回结果

	实例
	
	成功
	{
	  "status": 1,
	  "data": {
	    "patient_id": 43
	  }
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
.patient_id| int|病患id


