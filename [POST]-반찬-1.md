**URL**

/api/diets/postSideDiets1


**REQUEST**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|users_idx|int|||
|users_age|int|||
|expectedDate|**str**|||
|riceDietName|**str**|||
|soupDietName|**str**|||
|swipeSide|**arr**|||

**REQUEST BODY**

```
{
    "users_idx" : 4,
    "users_age" : 25,
    "expectedDate" : "2021-09-06T00:00:00.000Z",
    "riceDietName" : "오곡밥",
    "soupDietName" : "김치국",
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
            "_id": "603f3dffb1f563498e76cea6",
            "idx": 6831,
            "dietName": "조미김",
            "group": "반찬",
            "classification": "어패류구이",
            "serving": 50,
            "kcal": 230,
            "protein": 10,
            "calcium": 185.4,
            "ferrum": 5.9,
            "phosphorus": 145.4,
            "zinc": 0.9,
            "selenium": 38.1,
            "vitamin_B1": 0,
            "vitamin_B2": 0,
            "folate": 261.5,
            "vitamin__C": 34.9
        }
    }
}
```


