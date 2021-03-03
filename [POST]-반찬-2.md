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
    "res_msg": "반찬을 가져왔습니다.",
    "res_data": {
        "side": {
            "_id": "603f3dffb1f563498e76ce8f",
            "idx": 6808,
            "dietName": "닭고기대파꼬치구이",
            "group": "반찬",
            "classification": "육류구이",
            "serving": 50,
            "kcal": 122.3529412,
            "protein": 8.911764706,
            "calcium": 8.017647059,
            "ferrum": 0.547058824,
            "phosphorus": 89.84705882,
            "zinc": 1.002941176,
            "selenium": 8.523529412,
            "vitamin_B1": 0,
            "vitamin_B2": 0.088235294,
            "folate": 15.84705882,
            "vitamin__C": 1.141176471
        }
    }
}
```


