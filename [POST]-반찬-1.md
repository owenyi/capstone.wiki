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
    "res_msg": "반찬 데이터를 가져왔습니다.",
    "res_data": [
        {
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
            "vitamin__C": 34.9,
            "priority": 2
        },
        {
            "_id": "603f3dffb1f563498e76cee7",
            "idx": 7032,
            "dietName": "꽈리고추멸치볶음",
            "group": "반찬",
            "classification": "어패류볶음",
            "serving": 50,
            "kcal": 126,
            "protein": 11.8,
            "calcium": 275.45,
            "ferrum": 4.43,
            "phosphorus": 273.52,
            "zinc": 1.01,
            "selenium": 57.43,
            "vitamin_B1": 0,
            "vitamin_B2": 0.06,
            "folate": 15.87,
            "vitamin__C": 0,
            "priority": 4
        },
```


