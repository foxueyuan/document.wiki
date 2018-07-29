# CMS API
## 接口定义
**content management system api**

### 法律问题相关API
***
***添加问题***

* **请求方式：**

`POST`

* **请求地址：**

`http://dev-foai.foschool.cn/cms/v1/questions`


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

返回参数：
参数	是否必须	类型	说明
errcode	是	int	有结果返回0，非0则没有结果返回
errmsg	是	string	errcode为0时返回ok，其他情况返回异常信息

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

返回示例：
```json
{
    "errcode": 0,
    "errmsg": "ok"
}
```


***
***查询问题***

* **请求方式：**

`GET`

* **请求地址：**

`http://dev-foai.foschool.cn/cms/v1/questions?topic=<topic_string>&scroll_id=<scroll_id>`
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
`http://dev-foai.foschool.cn/cms/v1/questions?topic=刑事辩护`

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
`http://dev-foai.foschool.cn/cms/v1/questions?topic=刑事辩护&scroll_id=DnF1ZXJ5VGhlbkZldGNoBgAAAAAAAt15FlpGLTNzQlNEVFUtRWJ6Y1BrakRqVUEAAAAAAALdehZaRi0zc0JTRFRVLUViemNQa2pEalVBAAAAAAAC3XsWWkYtM3NCU0RUVS1FYnpjUGtqRGpVQQAAAAAAAt18FlpGLTNzQlNEVFUtRWJ6Y1BrakRqVUEAAAAAAALdfRZaRi0zc0JTRFRVLUViemNQa2pEalVBAAAAAAAC3X4WWkYtM3NCU0RUVS1FYnpjUGtqRGpVQQ==`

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
***列出所有问题主题***
读取时间比较长。建议读取一次，缓存在本地
* **请求方式：**

`GET`

* **请求地址：**

`http://dev-foai.foschool.cn/cms/v1/topics`

* **Header：**

| 参数 | 是否必须 | 值 |
| --- | ------- | -- |
|Content-Type | 是 | application/json |

* **请求参数：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |

请求示例：http://dev-foai.foschool.cn/cms/v1/topics
返回示例：
```json
[
"劳动纠纷",
"婚姻家庭"
]
```

***
***通过ID查询问题***
* **请求方式：**

`GET`

* **请求地址：**

`http://dev-foai.foschool.cn/cms/v1/questions/<_id>`

* **Header：**

| 参数 | 是否必须 | 值 |
| --- | ------- | -- |
|Content-Type | 是 | application/json |

* **请求参数：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |

* **返回参数：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |
| errcode | 是 | int | 有结果返回0，非0则没有结果返回 |
| errmsg | 是 | string | errcode为0时返回ok，其他情况返回异常信息 |
| data | 否 | dict | errcode为0时返回查询结果 |

* **data说明：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |
| _id | 是 | string | 返回结果ID |
| answer | 是 | string | answer |
| question | 是 | string | question |

请求示例：http://dev-foai.foschool.cn/cms/v1/questions/AWTk052eH5zGG77qDcj8
```
```
返回示例：
```json
{
    "data": {
            "_id": "AWThU-NhH5zGG77qCt8W",
            "answer": "可以让对方起诉。",
            "question": "您好！在2011年2月份前妻按揭买了一套新住房，户名是她，首付是岳父给的钱，办理银行贷款时我也签了字。在当年4月份她提出离婚，我同意离了婚，当时在离婚协议书上说明房子是属于她父亲的。就一直没有联系，直到前几天，她说要卖掉房子要我去签字，我没去理她，她就说去法院起诉我。不知道我有没有法律义务去给她卖房签字，如我一直不理睬可要承担什么法律责任？",
            "title": "房产纠纷起诉怎么办？",
            "topic": "房产纠纷"
    },
    "errcode": 0,
    "errmsg": "ok"
}
```

***
***修改问题***
* **请求方式：**

`POST（**HTTPS**）`

* **请求地址：**

`http://dev-foai.foschool.cn/cms/v1/questions/<_id>`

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

* **返回参数：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |
| errcode | 是 | int | 有结果返回0，非0则没有结果返回 |
| errmsg | 是 | string | errcode为0时返回ok，其他情况返回异常信息 |


请求示例：
http://dev-foai.foschool.cn/cms/v1/questions/AWIyuqeG7YT7ZlJSzFnD
```json
{
      "answer": "根据合同约定处理，发生争议不能协商解决，可以申请劳动仲裁。"
}
```
### 知识库相关API

***
***增加法律问题***

* **请求方式：**

`POST`

* **请求地址：**

`http://dev-foai.foschool.cn/cms/v1/laws`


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

* **返回参数：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |
| errcode | 是 | int | 有结果返回0，非0则没有结果返回 |
| errmsg | 是 | string | errcode为0时返回ok，其他情况返回异常信息 |

请求示例：

```json
{
    "questions": [
       {
            "answer": "离婚后，男女双方自愿恢复夫妻关系的，必须到婚姻登记机关进行复婚登记。",
            "question": "你知道婚姻法第三十五条吗"
        },
        {
            "answer": "离婚后，一方抚养的子女，另一方应负担必要的生活费和教育费的一部或全部，负担费用的多少和期限的长短，由双方协议；协议不成时，由人民法院判决。关于子女生活费和教育费的协议或判决，不妨碍子女在必要时向父母任何一方提出超过协议或判决原定数额的合理要求。",
            "question": "我想知道婚姻法第三十七条是什么"
        },
    ]
}
```

返回示例：
```json
{
    "errcode": 0,
    "errmsg": "ok"
}
```



***
***查询法律问题***

* **请求方式：**

`GET`

* **请求地址：**

`http://dev-foai.foschool.cn/cms/v1/laws?question=<question_string>&answer=<answer_string>&scroll_id=<scroll_id>`
* **说明**
分页为深分页，由于条数过多浅分页会造成OOM，深分页不能回退。分页参数scroll_id,默认分页单页条数是50，目前不开放修改

* **Header：**

| 参数 | 是否必须 | 值 |
| --- | ------- | -- |
|Content-Type | 是 | application/json |

* **请求参数：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |
| question | 否 | string | 问题 |
| answer | 否 | string | 答案|
| scroll_id | 否 | string | 用作ES分页，第一次请求时不需要加此参数，下一页开始每次都需要加上该属性|

请求示例：

1.初始化：
`http://dev-foai.foschool.cn/cms/v1/laws?question=婚姻法`

返回示例：

```json
{
    "questions": [
        {
            "_id": "AWTk06DWH5zGG77qDdz5",
            "answer": "夫妻有互相扶养的义务。一方不履行扶养义务时，需要扶养的一方，有要求对方付给扶养费的权利。",
            "question": "讲一下婚姻法第二十条"
        },
        {
            "_id": "AWTk06DWH5zGG77qDd0P",
            "answer": "有负担能力的祖父母、外祖父母，对于父母已经死亡或父母无力抚养的未成年的孙子女、外孙子女，有抚养的义务。有负担能力的孙子女、外孙子女，对于子女已经死亡或子女无力赡养的祖父母、外祖父母，有赡养的义务。",
            "question": "婚姻法第二十八条"
        },
        {
            "_id": "AWTk06DWH5zGG77qDd0X",
            "answer": "子女应当尊重父母的婚姻权利，不得干涉父母再婚以及婚后的生活。子女对父母的赡养义务，不因父母的婚姻关系变化而终止。",
            "question": "讲一下婚姻法第三十条"
        }
    ],
    "scroll_id": "DnF1ZXJ5VGhlbkZldGNoBQAAAAAALpbrFlpGLTNzQlNEVFUtRWJ6Y1BrakRqVUEAAAAAAC6W7RZaRi0zc0JTRFRVLUViemNQa2pEalVBAAAAAAAuluwWWkYtM3NCU0RUVS1FYnpjUGtqRGpVQQAAAAAALpbuFlpGLTNzQlNEVFUtRWJ6Y1BrakRqVUEAAAAAAC6W7xZaRi0zc0JTRFRVLUViemNQa2pEalVB",
    "total": 160
}
```
2.下一页：
`http://dev-foai.foschool.cn/cms/v1/laws?question=婚姻法&scroll_id=DnF1ZXJ5VGhlbkZldGNoBQAAAAAALpbrFlpGLTNzQlNEVFUtRWJ6Y1BrakRqVUEAAAAAAC6W7RZaRi0zc0JTRFRVLUViemNQa2pEalVBAAAAAAAuluwWWkYtM3NCU0RUVS1FYnpjUGtqRGpVQQAAAAAALpbuFlpGLTNzQlNEVFUtRWJ6Y1BrakRqVUEAAAAAAC6W7xZaRi0zc0JTRFRVLUViemNQa2pEalVB`

返回示例：

```json
{
    "questions": [
        {
            "_id": "AWTk06DWH5zGG77qDd0M",
            "answer": "继父母与继子女间，不得虐待或歧视。继父或继母和受其抚养教育的继子女间的权利和义务，适用本法对父母子女关系的有关规定。",
            "question": "婚姻法第二十七条"
        },
        {
            "_id": "AWTk06DWH5zGG77qDd0b",
            "answer": "男女一方要求离婚的，可由有关部门进行调解或直接向人民法院提出离婚诉讼。人民法院审理离婚案件，应当进行调解；如感情确已破裂，调解无效，应准予离婚。有下列情形之一，调解无效的，应准予离婚：（一）重婚或有配偶者与他人同居的；（二）实施家庭暴力或虐待、遗弃家庭成员的；（三）有赌博、吸毒等恶习屡教不改的；（四）因感情不和分居满二年的；（五）其他导致夫妻感情破裂的情形。一方被宣告失踪，另一方提出离婚诉讼的，应准予离婚。",
            "question": "婚姻法第三十二条"
        }
    ],
    "scroll_id": "DnF1ZXJ5VGhlbkZldGNoBQAAAAAALpbrFlpGLTNzQlNEVFUtRWJ6Y1BrakRqVUEAAAAAAC6W7RZaRi0zc0JTRFRVLUViemNQa2pEalVBAAAAAAAuluwWWkYtM3NCU0RUVS1FYnpjUGtqRGpVQQAAAAAALpbuFlpGLTNzQlNEVFUtRWJ6Y1BrakRqVUEAAAAAAC6W7xZaRi0zc0JTRFRVLUViemNQa2pEalVB",
    "total": 160
}
```

***
***通过ID查询法律问题***
* **请求方式：**

`GET`

* **请求地址：**

`http://dev-foai.foschool.cn/cms/v1/laws/<_id>`

* **Header：**

| 参数 | 是否必须 | 值 |
| --- | ------- | -- |
|Content-Type | 是 | application/json |

* **请求参数：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |

* **返回参数：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |
| errcode | 是 | int | 有结果返回0，非0则没有结果返回 |
| errmsg | 是 | string | errcode为0时返回ok，其他情况返回异常信息 |
| data | 否 | dict | errcode为0时返回查询结果 |

* **data说明：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |
| _id | 是 | string | 返回结果ID |
| answer | 是 | string | answer |
| question | 是 | string | question |

请求示例：http://dev-foai.foschool.cn/cms/v1/laws/AWTk052eH5zGG77qDcj8
```
```
返回示例：
```json
{
    "data": {
        "_id": "AWTk052eH5zGG77qDcj8",
        "answer": "人民法院审理民事案件，必须以事实为根据，以法律为准绳。",
        "question": "民事诉讼法第七条"
    },
    "errcode": 0,
    "errmsg": "ok"
}
```

***
***修改法律条文***
* **请求方式：**

`POST（**HTTPS**）`

* **请求地址：**

`http://dev-foai.foschool.cn/cms/v1/laws/<_id>`

* **Header：**

| 参数 | 是否必须 | 值 |
| --- | ------- | -- |
|Content-Type | 是 | application/json |

* **body：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |
| question | 否 | string | 问题 |
| answer | 否 | string | 答案 |

* **返回参数：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |
| errcode | 是 | int | 有结果返回0，非0则没有结果返回 |
| errmsg | 是 | string | errcode为0时返回ok，其他情况返回异常信息 |


请求示例：
http://dev-foai.foschool.cn/cms/v1/law/AWTk052eH5zGG77qDcj8
```json
{
     "answer": "人民法院审理民事案件，必须以事实为根据，以法律为准绳。",
     "question": "民事诉讼法第七条"
}
```

返回示例：
```json
{
    "errcode": 0,
    "errmsg": "ok"
}
```
