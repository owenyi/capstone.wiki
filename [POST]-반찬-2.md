**URL**

/api/diets/postSideDiets2


**REQUEST**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|users_age|int|||
|expectedDate|**str**|||
|riceDietName|**str**|||
|soupDietName|**str**|||
|sideDietName|**str**|||
|swipeSide|**arr**|||

**REQUEST BODY**

```
{
    "users_age" : 25,
    "expectedDate" : "2021-09-06T00:00:00.000Z",
    "riceDietName" : "팥밥",
    "soupDietName" : "올갱이국",
    "sideDietName" : "배추김치",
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
            "_id": "5fc0acd2cc5cdaede562c9dc",
            "dietName": "소시지볶음",
            "group": "반찬",
            "classification": "육류볶음",
            "serving": 200,
            "kcal": 559,
            "protein": 23.9,
            "calcium": 107.1,
            "ferrum": 1.7,
            "phosphorus": 330.32,
            "zinc": 1.85,
            "selenium": 37.39,
            "vitamin_B1": 1.85,
            "vitamin_B2": 0.23,
            "folate": 44.5,
            "vitamin__C": 13.63
        }
    }
}
```


