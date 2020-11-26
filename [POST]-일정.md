**URL**

api/calendars/postCalendars


**REQUEST**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|id|str|아이디||
|date|str|날짜||
|content|str|내용||

**REQUEST BODY**

```
{
    "users_id" : "chlrkdgml11@naver.com",
    "date" : "2020-12-11T00:00:00.000Z",
    "content" : "수빈이 종강"
}
```


**RESPONSE BODY**
성공


``````
{
    "res_state": "success",
    "res_msg": "일정을 등록하였습니다."
}

``````