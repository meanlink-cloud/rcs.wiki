## RCS Interface Description


### 1.1 RCS TEXT sending
> #### 1.1.1 Interface address:
http://ip:port/rcs/basicsend/v3
> #### 1.1.2 Request example:

POST request JSON format

```
{
"spid":"XXX",
"pwd":"XXX",
"phones":"0062862565898,0062862565866",
"message":"48656C6C6F20776F726C64",
"sid":"123",
"timestamp":"1658199144",
"senderid":"UNICO"
}
```


> #### 1.1.3 Request parameters:

| Name| Type| Required| Description|
|---|---|---|---|
| spid |String| yes| sending account|
| pwd |String| Yes| Password, see Special Note 1|
| phones|String | Yes| SMS receiving numbers, up to 1000, separated by commas|		
|message| 	String|Yes|SMS content (UTF-8 encoded and converted to hexadecimal) For example: Hello world, after encoding, it becomes 48656C6C6F20776F726C64|
|timestamp 	|String|Yes|Timestamp|
| sid 	|String|No|Custom serial number (1-24 digits + letters)|
| senderid | 	String|No|Specify senderid to send|


Special Note 1:
Ciphertext transmission encryption rules:
pwd = MD5( spid + fixed string (00000000) + pwd (plain text) + timestamp), please enter the current sending time for timestamp, otherwise it may exceed the validity period and fail the verification.
> #### 1.1.4 Return fields:

|Name| 	Type|Description|
|---|---|---|
| spid 	|String|Sending account|
|status 	|String|Submission status (refer to the submission status error code comparison table)|
|desc 	|String|Status description|
| sid 	|String|Custom serial number|
|results| 	String|Returns the serial number and number comparison set|

results

|Name| 	Type|Description|
|---|---|---|
|phone| 	String|Mobile phone number|
| msgid | 	String|Serial number|

> #### 1.1.5 Return example:

```
{
"results": [
{
"msgid": "5180132024926408402",
"phone": "0062862565898"
},
{
"msgid ": "5180132024926408403",
"phone": "0062862565866"
}
],
"sid": "123",
"spid": "XXX",
"desc": "Sent successfully",
"status": "0"
}
   
```

### 1.2 RCS MEDIA sending
#### 1.2.1 Interface address:
http://ip:port/rcs/send/v3
#### 1.2.2 Request Example:
POST request   JSON format
```
{
 "spid": "XXX",
 "pwd": "XXX",
    "timestamp": "1658199144",
    "tcode":"rcs001",
    "senderid": "1069111",
 "phones": "0062862565898,0062862565866",
 "sid": "123",
    "fback": "rcs fallback SMS successful.". ",
 "cardheader": {
  "title": "hello",
  "description": "",
        "imageurl":"https://sss.com/1.jpg",
        "urlThumbnail": "",
        "link"：{
              "text": "Pidela aqui",
              "texturl": "https://wellxb.com/ig022"
             }
        "horizontal": false
        }
    "cardbody": {
        "cards": [
            {
                "title": "Carousel Test 1",
                "description": "This a carousel",
                "urlImage": "https://rcs.com.mx/upload/2603101-banner1.png",
                "urlThumbnail": "",
                "call": {
                    "text": "Test",
                    "number": "+625549087116"
                }
            },
            {
                "title": "Carousel  Test 2",
                "description": "This is a carousel2",
                "urlImage": "https://rcs.com.mx/upload/26031-banner2.png",
                "urlThumbnail": "",
                "link": {
                    "text": "Test",
                    "url": ""
                }
            }
        ]
    }
 }


```


#### 1.2.3 Request parameters:

| Name | Type | Required | Description |
| -| ---- |--- |----- |
|spid|String	|Yes	|Send account|
|pwd	|String	|Yes	|Password, see Special Note 1|
|timestamp	|String	|Yes|	timestamp|
|tcode|String	|Yes	|Template code|
|phones|String|Yes|Receiving numbers, up to 1000 entries, separated by commas|
|senderid|String	|Yes	|senderid|
|cardheader|JSON	|Yes	|cardheader message content|
|cardbody|JOSN|	No	|cardbody message content|
|fback|String	|Yes|	RCS message is not supported, fallback to SMS content (UTF-8 encoded and converted to hexadecimal) For example: Hello world, after encoding becomes 48656C6C6F20776F726C6D|
|sid|String	|No|	Custom serial number (1-24 digits + letters)|

cardheader
| Name | Type | Required | Description |
| -| ---- |--- |----- |
|title|String	|Yes	|Title|
|description|String	|Yes	|Description|
|urlImage|String|	Yes|	Image path, maximum size. 1440px x 720px|
|urlThumbnail|String	|Yes	|Thumbnail path|
|link|String	|Yes	|Button Component or Telephone component|
|horizontal|String	|Yes	|Whether it is horizontal|



cardbody
| Name | Type | Required | Description |
| -| ---- |--- |----- |
|title|String	|Yes	|Title|
|description|String	|Yes	|Description|
|urlImage|String|	Yes|	Image path, maximum size. 960px x 720px|
|urlThumbnail|String	|Yes	|Thumbnail path|
|call|String	|Yes	|Telephone component or Button component|


link
| Name | Type | Required | Description |
| -| ---- |--- |----- |
|text|String	|Yes	|Title|
|url|String	|Yes	|Jump link|


call
| Name | Type | Required | Description |
| -| ---- |--- |----- |
|text|String	|Yes	|Title|
|number|String	|Yes	|Number|


Special note 1:
Ciphertext transmission encryption rule:
pwd = MD5(spid + fixed string (00000000) + pwd(plaintext) + timestamp), please pass the current sending time for timestamp, otherwise it may exceed the validity period and fail the verification.

#### 1.2.4 Returned fields:

|Name	|Type	|Description|
| ------- | ------- |------- |
|spid|	String	|Sending account|
|status	|String	|Submission status (refer to the submission status error code mapping table)|
|sid|String	|Custom serial number|
|desc|String	|Description|
|results|String	|Returns a set of serial numbers and corresponding codes|

#### 1.2.5 Return example:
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
    "desc": "Sent successfully",
    "status": "0"
}

```
### 1.3 Acknowledgment Push

> #### 1.3.1 Interface address:
http://ip:port/rcs/rptrecevie (please provide by the receiver)
> #### 1.3.2 Request Example:
POST request   JSON format

```
{
    "spid": "XXX",
 "total": "2",
 "rpts": [{
  "channelname": "SMS",
  "evtime": "2026-05-11 23:23:29",
  "errcode": "DELIVRD",
  "msgid": "XXX",
  "phone": "0062862565898",
        "sid": "123"
  }, {
  "channelname": "RCS",
  "evtime": "2026-05-11 23:23:29",
  "errcode": "DELIVRD",
  "msgid": "XXX",
  "phone": "0062862565899",
        "sid": "123"
  }]
}
```



> #### 1.3.3 Request parameters:

| Name  | Type  | Required  | Description  |
|---|---|---|---|
|spid|	String	|Yes|	Send account|
|total|	String|	Yes	|Total entries|
|rpts	|JSON|Yes|	Status Details|

rpts
|Name	|Type	|Required  |Description|
|---|---|---|---|
|msgid	|String|	Yes	|Return serial number|
|phone	|String|	Yes	|Mobile phone number|
|channelname|String|	No	|channel name|
|sid	|String|	No	|Custom serial number|
|evtime |String| Yes |Time (if errcode is action, it is the click time; if read, it is the reading time; otherwise, it is the receipt time)|
|errcode|	String|	Yes	|Acknowledgement error code (refer to 1.5.2 the Acknowledgement Report Error Code Comparison Table)|


### 1.4 Upstream Push

> #### 1.4.1 Interface address:
http://ip:port/rcs/morecevie (please provide by the recipient)
> #### 1.4.2 Request Example:
POST request   JSON format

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



> #### 1.4.3 Request parameters:

| Name | Type | Required | Description |
|---|---|---|---|
|spid|	String	|Yes|	Send account|
|total|	String|	Yes	|Total number of entries|
|mos	|JSON|Yes|	mo details|

mos
|Name	|Type	|Required  |Description|
|---|---|---|---|
|msgid	|String|	No	|Return serial number|
|phone	|String|	Yes	|Mobile phone number|
|senderid	|String|	Yes	|senderid|
|message|	String|	Yes	|Upstream content|

### 1.5 Error Code Table

> #### 1.5.1 Comparison table of submission status error codes

|Error Status	|Error Description|
|---|---|
|0/ACCEPTD	|Submission successful|
|-1	|Incorrect account or password|
|-2	|Invalid number exists|
|-3	|Deduction failed|
|-4	|Number is empty|
|-5	|Content is empty|
|-6	|Signature not reported|
|-7	|Channel allocation error|
|-8	|Insufficient balance|
|-9	|Number duplication|
|-10	|Number is empty|
|-11	|Limited sending attempts|
|-12	|Illegal request IP|
|-13	|Command error|
|-14	|Customized serial number error (1-24 digits + letters)|
|-15	|Time range error|
|-16| Encrypted password error|
|-100|	Unknown error|

> #### 1.5.2 Acknowledgement Report Error Code Comparison Table

|Error Status|Error Description|
|---|---|
|DELIVRD	|Delivered to mobile phone|
|UNDELIV	|Undeliverable|
|UNKNOWN	|Status unknown|
|ACTION        | clicked|
|READ          |  readed|

```