**URL**

api/users/signin


**REQUEST**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|id|str|아이디||
|pw|str|비밀번호||
|token|str|기기토큰||

**REQUEST BODY**

```
{
    "id" : "chlrkdgml1106@naver.com",
    "pw" : "kanghee11",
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