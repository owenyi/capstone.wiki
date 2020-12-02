**URL**

/api/diets/postSideDiets1


**REQUEST**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|users_age|int|||
|expectedDate|**str**|||
|riceDietName|**str**|||
|soupDietName|**str**|||
|swipeSide|**arr**|||

**REQUEST BODY**

```
{
    "users_age" : 25,
    "expectedDate" : "2021-09-06T00:00:00.000Z",
    "riceDietName" : "팥밥",
    "soupDietName" : "대구 매운탕",
    "swipeSide" : []
}
```


**RESPONSE BODY**

실패
```
{
    returnJson.res_state = "sql_error";
    returnJson.res_msg = "잠시 후에 시도해주세요.";
}
```

성공
```
{
    "res_state": "success",
    "res_msg": "반찬을 가져왔습니다.",
    "res_data": {
        "side": {
            "_id": "5fc0acd2cc5cdaede562c967",
            "dietName": "고등어구이",
            "group": "반찬",
            "classification": "어패류구이",
            "serving": 200,
            "kcal": 551,
            "protein": 47.7,
            "calcium": 260.01,
            "ferrum": 2.59,
            "phosphorus": 680.11,
            "zinc": 2.13,
            "selenium": 635.97,
            "vitamin_B1": 0.31,
            "vitamin_B2": 0.62,
            "folate": 53.66,
            "vitamin__C": 0.97
        }
    }
}
```


