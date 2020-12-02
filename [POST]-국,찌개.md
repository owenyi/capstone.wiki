**URL**

/api/diets/postSoupDiets


**REQUEST**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|users_age|int|||
|expectedDate|**str**|||
|riceDietName|**str**|||
|swipeSoup|**arr**|||

**REQUEST BODY**

```
{
    "users_age" : 25,
    "expectedDate" : "2021-09-06T00:00:00.000Z",
    "riceDietName" : "팥밥",
    "swipeSoup" : []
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
    "res_msg": "국을 가져왔습니다.",
    "res_data": {
        "soup": {
            "_id": "5fc0ac2dcc5cdaede562c8b8",
            "dietName": "대구 매운탕",
            "group": "국",
            "classification": "어패류찌개.전골",
            "serving": 600,
            "kcal": 134,
            "protein": 27,
            "calcium": 304.35,
            "ferrum": 1023.97,
            "phosphorus": 419.26,
            "zinc": 789.73,
            "selenium": 54.22,
            "vitamin_B1": 0.51,
            "vitamin_B2": 0.23,
            "folate": 48.5,
            "vitamin__C": 12.01
        }
    }
}
```


