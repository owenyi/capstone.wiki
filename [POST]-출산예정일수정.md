**URL**

api/users/updateExpectedDate


**REQUEST**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|id|str|아이디||
|expectedDate|str|출산예정일||

**REQUEST BODY**

```
{
    "id" : "chlrkdgml11@naver.com",
    "pw" : "rkdgml11",
    "token" : ""
}
```


**RESPONSE BODY**

실패
``````
{
    "res_state": "invalid_data",
    "res_msg": "잘못된 아이디 혹은 잘못된 비밀번호입니다."
}

``````



성공


``````
{
    "res_state": "success",
    "res_msg": "로그인 되었습니다."
}

``````