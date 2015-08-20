## api/issure/list/


###  功能说明

> 病患管理内容列表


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

	{"token":"13e75f4f43da11e594114437e62d3a05","patient_id":"1"}



### 返回结果

	实例
	
	成功

		{
	  "status": 1,
	  "data": {
	    "issures": {
	      "illness": [
	        {
	          "visit_interval": 7,
	          "latest_visit_date": 1439654400,
	          "patient_id": 1,
	          "issure_id": 8,
	          "issure_category": "stroke",
	          "visit_count": 100,
	          "patient_name": "zhangsan",
	          "latest_interval_decide_date": 1439654400
	        },
	        {
	          "visit_interval": 7,
	          "latest_visit_date": 1439654400,
	          "patient_id": 1,
	          "issure_id": 9,
	          "issure_category": "heart",
	          "visit_count": 100,
	          "patient_name": "zhangsan",
	          "latest_interval_decide_date": 1439654400
	        },
	        {
	          "visit_interval": 7,
	          "latest_visit_date": 1439654400,
	          "patient_id": 1,
	          "issure_id": 10,
	          "issure_category": "ckd",
	          "visit_count": 100,
	          "patient_name": "zhangsan",
	          "latest_interval_decide_date": 1439654400
	        },
	        {
	          "visit_interval": 7,
	          "latest_visit_date": 1439654400,
	          "patient_id": 1,
	          "issure_id": 11,
	          "issure_category": "copd",
	          "visit_count": 100,
	          "patient_name": "zhangsan",
	          "latest_interval_decide_date": 1439654400
	        },
	        {
	          "visit_interval": 7,
	          "latest_visit_date": 1439654400,
	          "patient_id": 1,
	          "issure_id": 12,
	          "issure_category": "sleep",
	          "visit_count": 100,
	          "patient_name": "zhangsan",
	          "latest_interval_decide_date": 1439654400
	        },
	        {
	          "visit_interval": 7,
	          "latest_visit_date": 1439654400,
	          "patient_id": 1,
	          "issure_id": 13,
	          "issure_category": "mentality",
	          "visit_count": 100,
	          "patient_name": "zhangsan",
	          "latest_interval_decide_date": 1439654400
	        }
	      ],
	      "physiology": [
	        {
	          "visit_interval": 7,
	          "latest_visit_date": 1439654400,
	          "patient_id": 1,
	          "issure_id": 5,
	          "issure_category": "bp",
	          "visit_count": 100,
	          "patient_name": "zhangsan",
	          "latest_interval_decide_date": 1439654400
	        },
	        {
	          "visit_interval": 7,
	          "latest_visit_date": 1439654400,
	          "patient_id": 1,
	          "issure_id": 6,
	          "issure_category": "bs",
	          "visit_count": 100,
	          "patient_name": "zhangsan",
	          "latest_interval_decide_date": 1439654400
	        },
	        {
	          "visit_interval": 7,
	          "latest_visit_date": 1439654400,
	          "patient_id": 1,
	          "issure_id": 7,
	          "issure_category": "bf",
	          "visit_count": 100,
	          "patient_name": "zhangsan",
	          "latest_interval_decide_date": 1439654400
	        }
	      ],
	      "habit": [
	        {
	          "visit_interval": 7,
	          "latest_visit_date": 1439395200,
	          "patient_id": 1,
	          "issure_id": 1,
	          "issure_category": "smoke",
	          "visit_count": 0,
	          "patient_name": "zhangsan",
	          "latest_interval_decide_date": 1439222400
	        },
	        {
	          "visit_interval": 7,
	          "latest_visit_date": 1438531200,
	          "patient_id": 1,
	          "issure_id": 2,
	          "issure_category": "activity",
	          "visit_count": 1,
	          "patient_name": "zhangsan",
	          "latest_interval_decide_date": 1439222400
	        },
	        {
	          "visit_interval": 5,
	          "latest_visit_date": 1439481600,
	          "patient_id": 1,
	          "issure_id": 3,
	          "issure_category": "diet",
	          "visit_count": 1,
	          "patient_name": "zhangsan",
	          "latest_interval_decide_date": 1439481600
	        },
	        {
	          "visit_interval": 7,
	          "latest_visit_date": 1439654400,
	          "patient_id": 1,
	          "issure_id": 4,
	          "issure_category": "weight",
	          "visit_count": 100,
	          "patient_name": "zhangsan",
	          "latest_interval_decide_date": 1439654400
	        }
	      ]
	    }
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
issures|list|管理内容列表
.illness|list|身心疾病
.habit|list|生活习惯
.physiology|list|生理指标
..issure_id|int|管理内容id
..issure_category|string|管理内容类别 smoke(吸烟) activity（身体活动） diet（合理膳食） weight(体重) bp（血压） bs（血糖） bf（血脂） stroke（脑卒中） heart（冠心病） ckd（慢性肾病） copd（慢阻肺） sleep（呼吸睡眠暂停） mentality（心理）  
..visit_interval|int|随访周期
..latest_interval_decide_date|string|最近决定随访周期的日期  时间戳形式
..latest_visit_date|string|最近访问日期 时间戳形式
..visit_count|int|访问次数
..patient_id|int|病患id
..patient_name|string|病患姓名












