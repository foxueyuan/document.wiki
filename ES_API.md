### 接口定义

***

* **请求方式：**

`POST（**HTTP**）`

* **请求地址：**

`http://server.localdomain/es/query`

* **Header：**

| 参数 | 是否必须 | 值 |
| --- | ------- | -- |
|Content-Type | 是 | application/json |

* **请求参数：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |
| intents | 是 | array | 检索（意图、特征词）关键字列表 |
| slots | 是 | array | 词槽列表 |
| domain | 是 | string | 领域名 |

返回示例：

```json
{
   "errcode" : 0,
   "errmsg" : "ok",
   "data" : [
        {
            "content" : "",
            "confidence" : 0.9
        },
        {
            "content" : "",
            "confidence" : 0.8
        },
        {
            "content" : "",
            "confidence" : 0.7
        }
    ]
}
```

* **返回参数：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |
| errcode | 是 | int | 有结果返回0，非0则没有结果返回 |
| errmsg | 是 | string | errcode为0时返回ok，其他情况返回异常信息 |
| data | 否 | array | errcode为0时返回查询结果 |

* **data说明：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |
| content | 是 | string | 返回结果 |
| confidence | 是 | float | 结果置信度 |