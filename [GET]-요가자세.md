**URL**

:/api/yogas/getYogas?trimester=1st

**RESPONSE**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|pose|str|||
|path|str|이미지 url||

**RESPONSE BODY**

```
{
    "res_state": "success_get_yoga_list",
    "res_msg": "요가 목록을 성공적으로 가져왔습니다.",
    "res_data": [
        {
            "_id": "5fc09e73e96cc49a948bedc8",
            "pose": "나무자세",
            "path": "http://d1uvffxkvz3i4v.cloudfront.net/1st/yoga1.png"
        },
        {
            "_id": "5fc09e73e96cc49a948bedc9",
            "pose": "옆구리 늘이기",
            "path": "http://d1uvffxkvz3i4v.cloudfront.net/1st/yoga2.png"
        }
    ]
}
```
