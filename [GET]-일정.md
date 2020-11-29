**URL**

/api/calendars/getCalendars?users_id=

**RESPONSE**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|users_id|str|||

users_id = chlrkdgml11@naver.com


**RESPONSE BODY**

```
{
    "res_state": "success",
    "res_msg": "일정을 가져왔습니다.",
    "res_data": [
        {
            "_id": "5fbfa9d8fc4d7fa47df24870",
            "users_id": "chlrkdgml11@naver.com",
            "date": "2021-06-18T00:00:00.000Z",
            "content": "병원가기"
        }
    ]
}
```
