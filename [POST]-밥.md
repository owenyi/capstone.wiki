**URL**

/api/diets/postRiceDiets


**REQUEST**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|users_age|int|||
|expectedDate|**str**|||
|swipeRice|**arr**|||

**REQUEST BODY**

```
{
    "users_age" : 25,
    "expectedDate" : "2021-09-06T00:00:00.000Z",
    "swipeRice" : [] 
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
    "res_msg": "밥 데이터를 가져왔습니다.",
    "res_data": {
        "Rice": {
            "_id": "603f3e22b1f563498e76d059",
            "idx": 137,
            "dietName": "오곡밥",
            "group": "밥",
            "classification": "쌀밥.잡곡밥류",
            "serving": 200,
            "kcal": 311.0528,
            "protein": 9.5616,
            "calcium": 22.056,
            "ferrum": 0,
            "phosphorus": 147.1328,
            "zinc": 1.6,
            "selenium": 3.2,
            "vitamin_B1": 0.0944,
            "vitamin_B2": 0.0296,
            "folate": 31.296,
            "vitamin__C": 0
        }
    }
}
```


