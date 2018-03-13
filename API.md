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
| sid | 否 | int | 初次会话不用提供 |
| text | 否 | string | 待分析文本 |
| speech | 否 | string  | 16k采样率语音的二进制数据 ，需要进行base64编码。与len参数连一起使用 |
| len | 否 | int | 语音数据的字节数，单位字节 |

`text与speech必须选择一种`

返回示例：

```json
{
   "errcode" : 0,
   "errmsg" : "ok",
   "sid" : "",
   "data" : {}
}
```

data的具体格式参考以下文档。

***

## data类型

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