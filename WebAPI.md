## Ask
### Request
1. Url: /summit
2. Method: POST
3. Parameter:

Name|Type|Require|Illustrate
---|---|---|---
target|String|是|
source|String|否|Require when mode contains replace
modes|List|是|Only fill in replace,enhance
keepFPS|Number|否|Can be filled in when the mode contains replace,0 represents false,1 represents true
skipAudio|Number|否|Can be filled in when the mode contains replace,0 represents false,1 represents true
manyFace|Number|否|0 represents false,1 represents true
### Response
1. Format: JSON.
2. 参数:

名称|类型|说明
---|---|---
code|Integer|
message|String|
data|String|Token
3. 示例:
```json
{
    "code": 200,
    "message": "success",
    "data": "1c40f444-716d-4159-a1f5-063dd0bf3978"
}
```