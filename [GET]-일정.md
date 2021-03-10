**URL**

/api/calendars/getCalendars?users_id=

**RESPONSE**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|users_id|str|||

users_id = chlrkdgml1@naver.com


**RESPONSE BODY**

```
{
    "res_state": "success",
    "res_msg": "일정을 가져왔습니다.",
    "res_data": [
        {
            "_id": "604826fb1b61eb18b87a67cd",
            "users_id": "chlrkdgml1@naver.com",
            "date": "2020-12-11T00:00:00.000Z",
            "content": "수빈이 종강"
        }
    ]
}
```
