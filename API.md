### 接口定义

***

* **请求方式：**

`POST（**HTTPS**）`

* **请求地址：**

`https://server/nlp/v1/chatbot`

* **Header：**

| 参数 | 是否必须 | 值 |
| --- | ------- | -- |
|Content-Type | 是 | application/json |

* **请求参数：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |
| sid | 否 | int | 初次会话不用提供，默认-1 |
| text | 否 | string | 待分析文本 |
| speech | 否 | string  | 16k采样率语音的二进制数据 ，需要进行base64编码。与len参数连一起使用 |
| len | 否 | int | 语音数据的字节数，单位字节 |

`text与speech必须选择一种`

返回示例：

```json
{
   "errcode" : 0,
   "errmsg" : "ok",
   "sid" : -1,
   "data" : {}
}
```

data的具体格式参考以下文档。

***

### 指令消息

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | -------- | ---- | ---- |
| msgtype | 是 | string | 消息类型，此时固定为：instruction |
| instruction | 是 | int | 指令ID |

```json
{
   "msgtype" : "instruction",
   "instruction" : ""
}
```

### 文本消息

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | -------- | ---- | ---- |
| msgtype | 是 | string | 消息类型，此时固定为：text |
| content | 是 | string | 消息内容，最长不超过2048个字节 |

```json
{
   "msgtype" : "text",
   "content" : ""
}
```

### 语音消息

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | -------- | ---- | ---- |
| msgtype | 是 | string | 消息类型，此时固定为：voice |
| voiceurl | 是 | string | 语音链接 |

```json
{
   "msgtype" : "voice",
   "voiceurl" : ""
}
```

### 视频消息

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | -------- | ---- | ---- |
| msgtype | 是 | string | 消息类型，此时固定为：video |
| title | 否 | string | 视频消息的标题，不超过128个字节，超过会自动截断 |
| description | 否 | string | 视频消息的描述，不超过512个字节，超过会自动截断 |
| picurl | 否 | string | 视频封面图片链接 |
| url | 是 | string | 视频链接 |

```json
{
   "msgtype" : "video",
   "video" : {
        "url" : "",
        "picurl" : "",
        "title" : "",
        "description" : ""
   }
}
```

### 图文消息

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | -------- | ---- | ---- |
| msgtype | 是 | string | 消息类型，此时固定为：news |
| articles | 是 | string | 图文消息，一个图文消息支持1到8条图文 |
| title | 是 | string | 标题，不超过128个字节，超过会自动截断 |
| description | 否 | string | 描述，不超过512个字节，超过会自动截断 |
| url | 是 | string | 点击后跳转的链接 |
| picurl | 否 | string | 图文消息的图片链接 |
| btntxt | 否 | string | 按钮文字，仅在图文数为1条时才生效。 默认为“阅读全文” |

```json
{
   "msgtype" : "news",
   "agentid" : 1,
   "news" : {
       "articles" : [
           {
               "title" : "",
               "description" : "",
               "url" : "",
               "picurl" : "",
               "btntxt":"更多"
           }
        ]
   }
}
```


### 接口定义
**content management system api**

***

* **请求方式：**

`GET（**HTTPS**）`

* **请求地址：**

`https://server/cms/v1/questions?tag=<tag_string>&reviewed=true`
* **说明**
如果律师review过后，增加reviewed字段，查询逻辑会过滤掉reviewed=true的问题

* **Header：**

| 参数 | 是否必须 | 值 |
| --- | ------- | -- |
|Content-Type | 是 | application/json |

* **请求参数：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |
| tag | 否 | string | 问题类型 |
| reviewed | 否 | boolean | 是否评论过 |

返回示例：

```json
[{
"_id":"AWIyuqeG7YT7ZlJSzFnD",
"title": "劳动合同期限内员工基本工资是每月固定的吗？",
"question": "入职时劳动合同约定试用期基本工资工资为转正后工资80%，人事出具的工资条试用期的基本工资 = 电话补助+绩效考核+餐补+交通补助 等等。这样一来所谓的基本工资就被定性成包含人为可调减得项目！这样符合劳动法么？难道不是电话补助、餐补、交通补助 本应是在基本工资之外的额外补助么？！",
"answers": ["根据合同约定处理，发生争议不能协商解决，可以申请劳动仲裁。","您好，根据合同约定处理，发生争议不能协商解决，可以申请劳动仲裁。","需要根据你们的合同约定来确定，发生争议不能协商解决，可以申请劳动仲裁。"],
"tag": "劳动纠纷"
},
{
"_id": "AWIyuqeG7YT7ZlJSzFmw",
"title": "孩子父母离婚，孩子跟父亲，离婚时未判定抚养费，现在孩子父亲入狱",
"url": "http://www.110.com/ask/question-12610662.html",
"question": "孩子父母离婚，孩子跟父亲，离婚时未判定抚养费，现在孩子父亲入狱，孩子跟奶奶过，母亲是否该负抚养责任？",
"answers": ["可要求支付抚养费","有责任的","母亲是要负责的，这法定的义务来的","需要的抚养费","应该负抚养责任。","母亲有抚养孩子的义务","孩子母亲有抚养的责任。","当然要承担抚养的重任"],
"tag": "婚姻家庭"
}
]
```

***

* **请求方式：**

`GET（**HTTPS**）`

* **请求地址：**

`https://server/cms/v1/tags`

* **Header：**

| 参数 | 是否必须 | 值 |
| --- | ------- | -- |
|Content-Type | 是 | application/json |

* **请求参数：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |

请求示例：https://server/cms/v1/tags
返回示例：
```json
[
"劳动纠纷",
"婚姻家庭"
]
```

***

* **请求方式：**

`POST（**HTTPS**）`

* **请求地址：**

`https://server/cms/v1/questions/<_id>`

* **Header：**

| 参数 | 是否必须 | 值 |
| --- | ------- | -- |
|Content-Type | 是 | application/json |

* **body：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |
| final_answer | 是 | string | 律师给出的最终答案 |
| reviewed | 是 | boolean | 是否评论过 |
| updated_tag | 否 | string | 修改后的tag |

请求示例：
https://server/cms/v1/questions/AWIyuqeG7YT7ZlJSzFnD
```json
{
"final_answer": "根据合同约定处理，发生争议不能协商解决，可以申请劳动仲裁。",
"reviewed": true,
"updated_tag": "劳动纠纷--可以为空"
}
```