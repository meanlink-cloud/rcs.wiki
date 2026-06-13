## RCS接口说明

### 1.1 RCS模板发送
> #### 1.1.1 接口地址：
          http://ip:port/rcs/sendtemp/v3
> #### 1.1.2 请求示例：

POST 请求   JSON格式

```
{
    "spid":"XXX",
    "pwd":"XXX",
    "phones":"0062862565898,0062862565866",
    "tcode": 112333,
    "tpram": {
              "custom_param1": "xxxxxxx",
              "custom_param2": "xxxxxxx"
            },
    "sid":"123",
    "timestamp":"1658199144",
    "senderid":"UNICO"
    
}
```


> #### 1.1.3 请求参数：

| 名称  | 类型  | 必填  | 说明  |
|---|---|---|---|
| spid |String| 是  | 发送账号  |
| pwd  |String| 是  | 密码，见特别说明1|
| phones|String| 是|  接收号码,最大1000条,英文逗号分割 |		
|tcode|	String	|是|	模板编码|
|tpram|	String	|否|	模板参数|
|timestamp	|String	|是|	时间戳|
|sid	|String	|否	|自定义流水号（1-24位数字+字母）|
|senderid|	String	|否	|指定senderid发送|
|

特别说明1：
密文传输加密规则：
pwd = MD5(spid + 固定字符串(00000000) + pwd(明文) + timestamp), timestamp请传当前发送时间，否则可能超过有效期，校验不通过。
> #### 1.1.4 返回字段：

|名称|	类型|	必填|说明|
|---|---|---|---|
|spid	|String|是|	发送账号|
|status	|String	|是|提交状态（参考提交状态错误码对照表）|
|desc	|String	|是|状态描述|
|sid	|String	|否|自定义流水号|
|results|	String|是	|返回流水号和号码对照集合|

results

|名称|	类型| 必填|	说明|
|---|---|---|---|
|phone|	String|	是|手机号码|
|msgid|	String|是	|流水号|

> #### 1.1.5 返回示例：

```
{
    "results": [
        {
            "msgid": "5180132024926408402",
            "phone": "0062862565898"
        },
        {
            "msgid": "5180132024926408403",
            "phone": "0062862565866"
        }
    ],
    "sid": "123",
    "spid": "XXX",
    "desc": "发送成功",
 "status": "0"
}
   
```

### 1.2 回执推送

> #### 1.2.1 接口地址：
http://ip:port/rcs/rptrecevie（请接收方提供）
> #### 1.2.2 请求示例：
POST 请求   JSON格式

```
{
    "spid": "XXX",
	"total": "2",
	"rpts": [{
        "channelname": "SMS",
        "evtime": "2026-05-11 23:29:29",
		"errcode": "DELIVRD",
		"msgid": "XXX",
		"phone": "0062862565898",
        "sid": "123"
		}, {
        "channelname": "RCS",
        "evtime": "2026-05-11 23:29:29",
		"errcode": "DELIVRD",
		"msgid": "XXX",
		"phone": "0062862565899",
        "sid": "123"
		}]
}
```



> #### 1.2.3 请求参数：

| 名称  | 类型  | 必填  | 说明  |
|---|---|---|---|
|spid|	String	|是|	发送账号|
|total|	String|	是	|总条数|
|rpts	|JSON|是|	状态明细|

rpts
|名称	|类型	|必填  |说明|
|---|---|---|---|
|msgid	|String|	是	|返回流水号|
|phone	|String|	是	|手机号码|
|sid	|String|	否	|自定义流水号|
|evtime |String|	是	|时间（errcode为action则是点击时间，read是阅读时间，否则为回执时间）|
|errcode|	String|	是	|回执错误码（参考1.4.2回执报告错误码对照表）|


### 1.3 上行推送

> #### 1.3.1 接口地址：
http://ip:port/rcs/morecevie（请接收方提供）
> #### 1.3.2 请求示例：
POST 请求   JSON格式

```
{
	"spid": "XXX",
	"total": "2",
	"mos": [{
		"senderid": "85033",
		"message": "OK",
		"phone": "0062862565898",
        "msgid":"432123432523412"
		}, {
		"senderid": "850331",
		"message": "THANK YOU",
		"phone": "0062862565899",
        "msgid":"432123432523412"
		}]
}

```



> #### 1.3.3 请求参数：

| 名称  | 类型  | 必填  | 说明  |
|---|---|---|---|
|spid|	String	|是|	发送账号|
|total|	String|	是	|总条数|
|mos	|JSON|是|	上行明细|

mos
|名称	|类型	|必填  |说明|
|---|---|---|---|
|msgid	|String|	否	|返回流水号|
|phone	|String|	是	|手机号码|
|senderid	|String|	是	|senderid|
|message|	String|	是	|上行内容|

### 1.4 错误码表

> #### 1.4.1 提交状态错误码对照表

|错误状态	|错误描述|
|---|---|
|0/ACCEPTD	|提交成功|
|-1	|账号或者密码错误|
|-2	|存在非法号码|
|-3	|扣费失败|
|-4	|号码为空|
|-5	|内容为空|
|-6	|未报备签名|
|-7	|通道分配错误|
|-8	|余额不足|
|-9	|号码重复|
|-10	|号码为空|
|-11	|发送次数受限|
|-12	|非法请求IP|
|-13	|命令错误|
|-14	|自定义流水错误（1-24位数字+字母）|
|-15	|时间范围错误|
|-16|	加密密码错误|
|-100|	未知错误|

> #### 1.4.2 回执报告错误码对照表

|错误状态|错误描述|
|---|---|
|DELIVRD	|送到手机|
|UNDELIV	|无法投递|
|UNKNOWN	|发送失败|
|ACTION         |点击|
|READ           |已读|

```
