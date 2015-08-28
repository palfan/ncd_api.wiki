## api/decide/history/


###  功能说明

> 各管理内容计划历史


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
cate  | true | string|类型  可选smoke(吸烟) activity（身体活动） diet（合理膳食） weight(体重) bp（血压） bs（血糖） bf（血脂） stroke（脑卒中） heart（冠心病） ckd（慢性肾病） copd（慢阻肺） sleep（呼吸睡眠暂停） mentality（心理）




### 请求实例    
	   {
	    "cate":"weight",
	    "token": "03a8e5b04bc711e5ab110800272aae6b", 
	    "patient_id": "1"
	}


### 返回结果

	实例
	
	成功
	{
    "status": 1,
    "data": {
        "decisions": [
            {
                "status": "已完成",
                "target": "60",
                "end_date": "2015-09-03",
                "start_date": "2015-08-28"
            },
            {
                "status": "已放弃",
                "target": "60",
                "end_date": "2015-08-28",
                "start_date": "2015-08-28"
            },
            {
                "status": "已放弃",
                "target": "60",
                "end_date": "2015-08-28",
                "start_date": "2015-08-28"
            },
            {
                "status": "已放弃",
                "target": "60",
                "end_date": "2015-08-28",
                "start_date": "2015-08-28"
            },
            {
                "status": "已放弃",
                "target": "60",
                "end_date": "2015-08-28",
                "start_date": "2015-08-28"
            },
            {
                "status": "执行中",
                "target": "60",
                "end_date": "2015-09-03",
                "start_date": "2015-08-28"
            },
            {
                "status": "执行中",
                "target": "60",
                "end_date": null,
                "start_date": "2015-08-27"
            },
            {
                "status": "执行中",
                "target": "60",
                "end_date": null,
                "start_date": "2015-08-27"
            },
            {
                "status": "执行中",
                "target": "60",
                "end_date": null,
                "start_date": "2015-08-27"
            },
            {
                "status": "执行中",
                "target": "60",
                "end_date": null,
                "start_date": "2015-08-27"
            },
            {
                "status": "执行中",
                "target": "60",
                "end_date": null,
                "start_date": "2015-08-27"
            },
            {
                "status": "执行中",
                "target": "60",
                "end_date": null,
                "start_date": "2015-08-27"
            },
            {
                "status": "执行中",
                "target": "60",
                "end_date": null,
                "start_date": "2015-08-27"
            },
            {
                "status": "执行中",
                "target": "60",
                "end_date": null,
                "start_date": "2015-08-27"
            },
            {
                "status": "执行中",
                "target": "60",
                "end_date": null,
                "start_date": "2015-08-27"
            },
            {
                "status": "执行中",
                "target": "60",
                "end_date": null,
                "start_date": "2015-08-27"
            },
            {
                "status": "执行中",
                "target": "60",
                "end_date": null,
                "start_date": "2015-08-27"
            }
        ]
    }
}
### 返回字段说明

字段名  |类型  |说明  |
-------|------ | --------
status  | string|响应状态标志，1为请求成功,-1为有异常
data   | dict|data
decisions|list|计划历史列表
.start_date|string|计划开始日期
.end_date|string|计划结束日期
.target|string|目标
.status|string|该计划目前状态