
## 闲聊API
### 接口定义

***

* **请求方式：**

`GET`

* **请求地址：**

`http://dev-foai.foschool.cn/fo?ask=<question>`

* **Header：**

| 参数 | 是否必须 | 值 |
| --- | ------- | -- |
|Content-Type | 是 | application/json |

* **请求参数：**

| 参数 | 是否必须 | 类型 | 说明 |
| ---- | ------- | --- | ---- |
| ask | 是 | string | 字符小于64|



返回示例：

```text
plain text
```
* **example：**:
http://106.14.107.172:8989/fo?ask=你好

返回示例：

```plain text
你好！
```