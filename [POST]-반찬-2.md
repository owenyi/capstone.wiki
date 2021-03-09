**URL**

/api/diets/postSideDiets2


**REQUEST**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|users_idx|int|||
|users_age|int|||
|expectedDate|**str**|||
|riceDietName|**str**|||
|soupDietName|**str**|||
|sideDietName|**str**|||
|swipeSide|**arr**|||

**REQUEST BODY**

```
{
    "users_idx" : 4,
    "users_age" : 25,
    "expectedDate" : "2021-09-06T00:00:00.000Z",
    "riceDietName" : "오곡밥",
    "soupDietName" : "김치국",
    "sideDietName" : "김무침",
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
            "_id": "603f3dffb1f563498e76ce01",
            "idx": 1,
            "dietName": "꿩불고기",
            "group": "반찬",
            "classification": "육류구이",
            "serving": 50,
            "kcal": 36.88,
            "protein": 3.35,
            "calcium": 10.561,
            "ferrum": 0,
            "phosphorus": 45.805,
            "zinc": 0.399,
            "selenium": 4.755,
            "vitamin_B1": 0,
            "vitamin_B2": 0.033,
            "folate": 6.313,
            "vitamin__C": 0.299,
            "priority": 1
        },
        {
            "_id": "603f3dffb1f563498e76ce02",
            "idx": 2,
            "dietName": "닭갈비",
            "group": "반찬",
            "classification": "육류구이",
            "serving": 50,
            "kcal": 74.45125,
            "protein": 5.7375,
            "calcium": 12.33,
            "ferrum": 0,
            "phosphorus": 63.15625,
            "zinc": 0.44375,
            "selenium": 7.195,
            "vitamin_B1": 0.03,
            "vitamin_B2": 0.04625,
            "folate": 13.51625,
            "vitamin__C": 0.6925,
            "priority": 1
        },
```


