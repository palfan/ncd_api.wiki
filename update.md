## api/account/update/


###  功能说明

> 完善账户信息接口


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
name   | true | string|姓名
gender | true | string | 性别 1为男 2为女
birth | true | string |生日(时间戳整数)
id_number|true|string|身份证号
address|false|string|地址
contact|false|string|其他联系方式
weight|true|string|体重(kg)
height|true|string|身高(cm)


### 请求实例

	{
     "token":"13e75f4f43da11e594114437e62d3a05",
     "name":"lisi",
     "gender":"1",
     "birth":"1439696911",
     "id_number":"412326198711060312",
     "address":"bj",
     "contact":"---",
	 "weight":"110",
	 "height":"184"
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
    "error_code": -20105,
    "error_msg": "user not exist"
  	}
	}


### 返回字段说明

字段名  |类型  |说明  
-------|------ | -------
status  | string|响应状态标志，1为请求成功,-1为有异常
data   | dict| 无数据或错误信息  



