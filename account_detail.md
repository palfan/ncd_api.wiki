## api/account/detail/


###  功能说明

> 系统帐号详情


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




### 请求实例    
	   {
	    "token": "03a8e5b04bc711e5ab110800272aae6b"
	}


### 返回结果

	实例
	
	成功
	{
	  "status": 1,
	  "data": {
	    "detail": {
	      "name": "lisi",
	      "other_contact": null,
	      "phone": 18810603152,
	      "passwd": "201691",
	      "gender": 0,
	      "is_exp_user": 0,
	      "id_number": "412326198711060312",
	      "create_time": 1440152129,
	      "birth": 1439654400,
	      "address": "bj",
	      "id": 4
	    }
	  }
	}
### 返回字段说明

字段名  |类型  |说明  |
-------|------ | --------
status  | int|响应状态标志，1为请求成功,-1为有异常
data   | dict|data
.detail| dict|帐号详情
..name|string|姓名
..other_contact|string|其他联系方式
..phone|long|手机号
..passwd|string|密码
..gender|int|性别 0为女 1为男
..is_exp_user|int|是否为快速体验用户 0为否 1为是
..id_number|string|身份证号
..create_time|long|创建日期时间戳
..birth|long|生日
..address|string|地址
..id|int|account id