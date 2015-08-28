## api/decide/weight/pretest/


###  功能说明

> 体重计划测试能否完成目标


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
target   | true | string|减重目标(注意：是减重目标值,而不是减重偏移量)
diet_rate|true|string|饮食所占比重(分数形式,如0.6)
policy|true|dict|具体决策    
.diet|true|dict|饮食计划
.activity|true|dict|运动计划
.diet.lunch|true|string|午饭几成饱
.diet.dinner|true|string|晚餐几成饱
.diet.fat|true|string|与周围人比较，平时饮食油脂摄入情况 0.5 or 0.75 or 1 or 1.5 or 2
.diet.snack|true|string|每周吃花生、瓜子、坚果或糕点等零食的天数    
.activity.light|true|dict|轻度运动状况   
.activity.normal|true|dict|中度运动状况    
.activity.intense|true|dict|强烈运动状况    
.activity.acute|true|dict|剧烈运动状况   
...times|true|string|一周运动次数
...minutes_per_time|true|string|每次运动时间     



### 请求实例    
	    {
	    "token": "03a8e5b04bc711e5ab110800272aae6b",
	    "patient_id": "1",
	    "target": "60",
	    "diet_rate": "0.6",
	    "policy": {
	        "diet": {
	            "lunch": "3",
	            "dinner": "4",
	            "fat": "0.75",
	            "snack": "3"
	        },
	        "activity": {
	            "light": {
	                "times": "5",
	                "minutes_per_time": "20"
	            },
	            "normal": {
	                "times": "5",
	                "minutes_per_time": "20"
	            },
	            "intense": {
	                "times": "5",
	                "minutes_per_time": "20"
	            },
	            "acute": {
	                "times": "5",
	                "minutes_per_time": "20"
	            }
	        }
	    }
	}


### 返回结果

	实例
	
	成功
	{
	  "status": 1,
	  "data": {
	    "is_ok": true,
	    "advice": "----------advice text"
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
.is_ok|boolean|该计划是否可完成目标
.advice|string|对该计划做出的建议

