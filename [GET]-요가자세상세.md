**URL**

:/api/yogas/getYogas?trimester=1st&pose=나무자세

**RESPONSE**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|trimester|str|3기||
|pose|str|||
|description|str|||
|path|str|이미지 url||

**RESPONSE BODY**

```
{
    "res_state": "success_get_yoga_list",
    "res_msg": "요가 목록을 성공적으로 가져왔습니다.",
    "res_data": [
        {
            "_id": "5fc09e73e96cc49a948bedc8",
            "trimester": "1st",
            "pose": "나무자세",
            "description": "발 사이를 골반 너비만큼 벌리고 땅에 단단히 붙입니다. 손을 심장의 중심에 가져다 놓습니다. 한 쪽 발을 들어 종아리 또는 허벅지에 놓습니다(발을 무릎에 올리지 않음). 그대로 숨을 내쉽니다.",
            "path": "http://d1uvffxkvz3i4v.cloudfront.net/1st/yoga1.png"
        }
    ]
}
```
