## CMS API
### 接口定义
**content management system api**

***
***添加问题***

* **请求方式：**

`POST`

* **请求地址：**

`http://server.localdomain/cms/v1/questions`


* **Header：**

| 参数 | 是否必须 | 值 |
| --- | ------- | -- |
|Content-Type | 是 | application/json |

* **请求参数：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |
| topic | 是 | string | 问题领域 |
| title | 是  | string | 问题标题 |
| question | 是  | string | 问题 |
| answer | 是  | string | 答案 |

请求示例：

```json
{
    "questions": [
        {
            "topic": "刑事辩护",
            "title": "故意杀人罪.我想知道他们能判多少年？",
            "question": "我的朋友几个人喝了酒打架把人打死现在自首一个被抓一个其他都在逃，我想知道他们能判多少年？",
            "answer": "故意杀人的，处死刑、无期徒刑或者十年以上有期徒刑；情节较轻的，处三年以上十年以下有期徒刑"  
        },
        {
            "topic": "刑事辩护",
            "title": "盗窃罪五万左右判多久",
            "question": "盗窃罪五万左右判多久",
            "answer": "再无其他犯罪情形的情况下，三年以上七年以下，五万元当在5-6年左右。"  
        }
    ]
}
```



***
***查询问题***

* **请求方式：**

`GET`

* **请求地址：**

`http://server.localdomain/cms/v1/questions?topic=<topic_string>&scroll_id=<scroll_id>`
* **说明**
分页为深分页，由于条数过多浅分页会造成OOM，深分页不能回退。分页参数scroll_id,默认分页是20，目前不开放修改

* **Header：**

| 参数 | 是否必须 | 值 |
| --- | ------- | -- |
|Content-Type | 是 | application/json |

* **请求参数：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |
| topic | 否 | string | 问题类型 |
| scroll_id | 否 | string | 用作ES分页，第一次请求时不需要加此参数，下一页开始每次都需要加上该属性|

请求示例：

1.初始化：
`http://server.localdomain/cms/v1/questions?topic=刑事辩护`

返回示例：

```json
{
    "questions": [
        {
            "_id": "AWIyyRtn7YT7ZlJSzG5h",
            "topic": "刑事辩护",
            "title": "故意杀人罪.我想知道他们能判多少年？",
            "question": "我的朋友几个人喝了酒打架把人打死现在自首一个被抓一个其他都在逃，我想知道他们能判多少年？",
            "answer": "故意杀人的，处死刑、无期徒刑或者十年以上有期徒刑；情节较轻的，处三年以上十年以下有期徒刑"  
        },
        {
            "_id": "AWIyyRtn7YT7ZlJSzG5m",
            "topic": "刑事辩护",
            "title": "盗窃罪五万左右判多久",
            "question": "盗窃罪五万左右判多久",
            "answer": "再无其他犯罪情形的情况下，三年以上七年以下，五万元当在5-6年左右。"  
        }
    ],
    "scroll_id": "DnF1ZXJ5VGhlbkZldGNoBgAAAAAAAt15FlpGLTNzQlNEVFUtRWJ6Y1BrakRqVUEAAAAAAALdehZaRi0zc0JTRFRVLUViemNQa2pEalVBAAAAAAAC3XsWWkYtM3NCU0RUVS1FYnpjUGtqRGpVQQAAAAAAAt18FlpGLTNzQlNEVFUtRWJ6Y1BrakRqVUEAAAAAAALdfRZaRi0zc0JTRFRVLUViemNQa2pEalVBAAAAAAAC3X4WWkYtM3NCU0RUVS1FYnpjUGtqRGpVQQ==",
    "total": 8058
}
```
2.下一页：
`http://server.localdomain/cms/v1/questions?topic=刑事辩护&scroll_id=DnF1ZXJ5VGhlbkZldGNoBgAAAAAAAt15FlpGLTNzQlNEVFUtRWJ6Y1BrakRqVUEAAAAAAALdehZaRi0zc0JTRFRVLUViemNQa2pEalVBAAAAAAAC3XsWWkYtM3NCU0RUVS1FYnpjUGtqRGpVQQAAAAAAAt18FlpGLTNzQlNEVFUtRWJ6Y1BrakRqVUEAAAAAAALdfRZaRi0zc0JTRFRVLUViemNQa2pEalVBAAAAAAAC3X4WWkYtM3NCU0RUVS1FYnpjUGtqRGpVQQ==`

返回示例：

```json
{
    "questions": [
        {
            "_id": "AWIyyRtn7YT7ZlJSzG5h",
            "topic": "刑事辩护",
            "title": "故意杀人罪.我想知道他们能判多少年？",
            "question": "我的朋友几个人喝了酒打架把人打死现在自首一个被抓一个其他都在逃，我想知道他们能判多少年？",
            "answer": "故意杀人的，处死刑、无期徒刑或者十年以上有期徒刑；情节较轻的，处三年以上十年以下有期徒刑"  
        },
        {
            "_id": "AWIyyRtn7YT7ZlJSzG5m",
            "topic": "刑事辩护",
            "title": "盗窃罪五万左右判多久",
            "question": "盗窃罪五万左右判多久",
            "answer": "再无其他犯罪情形的情况下，三年以上七年以下，五万元当在5-6年左右。"  
        }
    ],
    "scroll_id": "DnF1ZXJ5VGhlbkZldGNoBgAAAAAAAt15FlpGLTNzQlNEVFUtRWJ6Y1BrakRqVUEAAAAAAALdehZaRi0zc0JTRFRVLUViemNQa2pEalVBAAAAAAAC3XsWWkYtM3NCU0RUVS1FYnpjUGtqRGpVQQAAAAAAAt18FlpGLTNzQlNEVFUtRWJ6Y1BrakRqVUEAAAAAAALdfRZaRi0zc0JTRFRVLUViemNQa2pEalVBAAAAAAAC3X4WWkYtM3NCU0RUVS1FYnpjUGtqRGpVQQ==",
    "total": 8058
}
```

***
***查询问题领域***
* **请求方式：**

`GET`

* **请求地址：**

`http://server.localdomain/cms/v1/topics`

* **Header：**

| 参数 | 是否必须 | 值 |
| --- | ------- | -- |
|Content-Type | 是 | application/json |

* **请求参数：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |

请求示例：http://server.localdomain/cms/v1/topics
返回示例：
```json
[
"劳动纠纷",
"婚姻家庭"
]
```

***
***修改问题***
* **请求方式：**

`POST（**HTTPS**）`

* **请求地址：**

`http://server.localdomain/cms/v1/questions/<_id>`

* **Header：**

| 参数 | 是否必须 | 值 |
| --- | ------- | -- |
|Content-Type | 是 | application/json |

* **body：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |
| topic | 否 | string | 问题领域 |
| title | 否 | string | 问题标题 |
| question | 否 | string | 问题 |
| answer | 否 | string | 答案 |

请求示例：
http://server.localdomain/cms/v1/questions/AWIyuqeG7YT7ZlJSzFnD
```json
{
      "answer": "根据合同约定处理，发生争议不能协商解决，可以申请劳动仲裁。"
}
```

***
***增加法律问题***

* **请求方式：**

`POST`

* **请求地址：**

`http://server.localdomain/cms/v1/laws`


* **Header：**

| 参数 | 是否必须 | 值 |
| --- | ------- | -- |
|Content-Type | 是 | application/json |

* **请求参数：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |
| topic | 是 | string | 问题领域 |
| question | 是  | string | 问题 |
| answer | 是  | string | 答案 |

请求示例：

```json
{
    "questions": [
        {
            "topic": "刑事辩护",
            "question": "我的朋友几个人喝了酒打架把人打死现在自首一个被抓一个其他都在逃，我想知道他们能判多少年？",
            "answer": "故意杀人的，处死刑、无期徒刑或者十年以上有期徒刑；情节较轻的，处三年以上十年以下有期徒刑"  
        },
        {
            "topic": "刑事辩护",
            "question": "盗窃罪五万左右判多久",
            "answer": "再无其他犯罪情形的情况下，三年以上七年以下，五万元当在5-6年左右。"  
        }
    ]
}
```



***
***查询问题***

* **请求方式：**

`GET`

* **请求地址：**

`http://server.localdomain/cms/v1/laws?topic=<topic_string>&scroll_id=<scroll_id>`
* **说明**
分页为深分页，由于条数过多浅分页会造成OOM，深分页不能回退。分页参数scroll_id,默认分页是20，目前不开放修改

* **Header：**

| 参数 | 是否必须 | 值 |
| --- | ------- | -- |
|Content-Type | 是 | application/json |

* **请求参数：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |
| topic | 否 | string | 问题类型 |
| scroll_id | 否 | string | 用作ES分页，第一次请求时不需要加此参数，下一页开始每次都需要加上该属性|

请求示例：

1.初始化：
`http://server.localdomain/cms/v1/laws?topic=刑事辩护`

返回示例：

```json
{
    "questions": [
        {
            "_id": "AWIyyRtn7YT7ZlJSzG5h",
            "topic": "刑事辩护",
            "title": "故意杀人罪.我想知道他们能判多少年？",
            "question": "我的朋友几个人喝了酒打架把人打死现在自首一个被抓一个其他都在逃，我想知道他们能判多少年？",
            "answer": "故意杀人的，处死刑、无期徒刑或者十年以上有期徒刑；情节较轻的，处三年以上十年以下有期徒刑"  
        },
        {
            "_id": "AWIyyRtn7YT7ZlJSzG5m",
            "topic": "刑事辩护",
            "title": "盗窃罪五万左右判多久",
            "question": "盗窃罪五万左右判多久",
            "answer": "再无其他犯罪情形的情况下，三年以上七年以下，五万元当在5-6年左右。"  
        }
    ],
    "scroll_id": "DnF1ZXJ5VGhlbkZldGNoBgAAAAAAAt15FlpGLTNzQlNEVFUtRWJ6Y1BrakRqVUEAAAAAAALdehZaRi0zc0JTRFRVLUViemNQa2pEalVBAAAAAAAC3XsWWkYtM3NCU0RUVS1FYnpjUGtqRGpVQQAAAAAAAt18FlpGLTNzQlNEVFUtRWJ6Y1BrakRqVUEAAAAAAALdfRZaRi0zc0JTRFRVLUViemNQa2pEalVBAAAAAAAC3X4WWkYtM3NCU0RUVS1FYnpjUGtqRGpVQQ==",
    "total": 8058
}
```
2.下一页：
`http://server.localdomain/cms/v1/laws?topic=刑事辩护&scroll_id=DnF1ZXJ5VGhlbkZldGNoBgAAAAAAAt15FlpGLTNzQlNEVFUtRWJ6Y1BrakRqVUEAAAAAAALdehZaRi0zc0JTRFRVLUViemNQa2pEalVBAAAAAAAC3XsWWkYtM3NCU0RUVS1FYnpjUGtqRGpVQQAAAAAAAt18FlpGLTNzQlNEVFUtRWJ6Y1BrakRqVUEAAAAAAALdfRZaRi0zc0JTRFRVLUViemNQa2pEalVBAAAAAAAC3X4WWkYtM3NCU0RUVS1FYnpjUGtqRGpVQQ==`

返回示例：

```json
{
    "questions": [
        {
            "_id": "AWIyyRtn7YT7ZlJSzG5h",
            "topic": "刑事辩护",
            "title": "故意杀人罪.我想知道他们能判多少年？",
            "question": "我的朋友几个人喝了酒打架把人打死现在自首一个被抓一个其他都在逃，我想知道他们能判多少年？",
            "answer": "故意杀人的，处死刑、无期徒刑或者十年以上有期徒刑；情节较轻的，处三年以上十年以下有期徒刑"  
        },
        {
            "_id": "AWIyyRtn7YT7ZlJSzG5m",
            "topic": "刑事辩护",
            "title": "盗窃罪五万左右判多久",
            "question": "盗窃罪五万左右判多久",
            "answer": "再无其他犯罪情形的情况下，三年以上七年以下，五万元当在5-6年左右。"  
        }
    ],
    "scroll_id": "DnF1ZXJ5VGhlbkZldGNoBgAAAAAAAt15FlpGLTNzQlNEVFUtRWJ6Y1BrakRqVUEAAAAAAALdehZaRi0zc0JTRFRVLUViemNQa2pEalVBAAAAAAAC3XsWWkYtM3NCU0RUVS1FYnpjUGtqRGpVQQAAAAAAAt18FlpGLTNzQlNEVFUtRWJ6Y1BrakRqVUEAAAAAAALdfRZaRi0zc0JTRFRVLUViemNQa2pEalVBAAAAAAAC3X4WWkYtM3NCU0RUVS1FYnpjUGtqRGpVQQ==",
    "total": 8058
}
```

***
***查询问题领域***
* **请求方式：**

`GET`

* **请求地址：**

`http://server.localdomain/cms/v1/topics`

* **Header：**

| 参数 | 是否必须 | 值 |
| --- | ------- | -- |
|Content-Type | 是 | application/json |

* **请求参数：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |

请求示例：http://server.localdomain/cms/v1/laws_categories
返回示例：
```json
[
"劳动纠纷",
"婚姻家庭"
]
```

***
***修改法律条文***
* **请求方式：**

`POST（**HTTPS**）`

* **请求地址：**

`http://server.localdomain/cms/v1/laws/<_id>`

* **Header：**

| 参数 | 是否必须 | 值 |
| --- | ------- | -- |
|Content-Type | 是 | application/json |

* **body：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |
| topic | 否 | string | 问题领域 |
| title | 否 | string | 问题标题 |
| question | 否 | string | 问题 |
| answer | 否 | string | 答案 |

请求示例：
http://server.localdomain/cms/v1/questions/AWIyuqeG7YT7ZlJSzFnD
```json
{
      "answer": "根据合同约定处理，发生争议不能协商解决，可以申请劳动仲裁。"
}
```

