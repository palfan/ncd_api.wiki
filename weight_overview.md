## api/decide/weight/overview/


###  功能说明

> 体重综述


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




### 请求实例    
	    {
	    "token": "03a8e5b04bc711e5ab110800272aae6b",
	    "patient_id": "1"
	}


### 返回结果

	实例
	
	成功
	{
    "status": 1,
    "data": {
        "target": {
            "diet_rate": "0.6",
            "weight": "60"
        },
        "policy": {
            "diet": {
                "lunch": "3",
                "dinner": "4",
                "snack": "3",
                "fat": "0.75"
            },
            "activity": {
                "light": {
                    "minutes_per_time": "20",
                    "times": "5"
                },
                "normal": {
                    "minutes_per_time": "20",
                    "times": "5"
                },
                "intense": {
                    "minutes_per_time": "20",
                    "times": "5"
                },
                "acute": {
                    "minutes_per_time": "20",
                    "times": "5"
                }
            }
        },
        "current_weight": "71.2",
        "round_assess": "round assess-----",
        "general_assess": "underweight"
    }
}

	失败
	{
  	"status": -1,
  	"data": {
    "error_code": -20104,
    "error_msg": "form error"
  	}
	}


### 返回字段说明

字段名  |类型  |说明  |
-------|------ | --------
status  | string|响应状态标志，1为请求成功,-1为有异常
data   | dict|data
target|dict|减重目标 weight:目标值 diet_rate:饮食所占比例
policy|dict|减重计划
current_weight|string|当前体重
general_assess|string|评价1  对BMI的总评价
round_assess|string|评价2 对round中体重评价
