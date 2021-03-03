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
            "_id": "5fc4ed521616fe14168eb278",
            "dietName": "보리밥",
            "group": "밥",
            "classification": "쌀밥.잡곡밥류",
            "serving": 200,
            "kcal": 321,
            "protein": 5.8,
            "calcium": 30.02,
            "ferrum": 0.28,
            "phosphorus": 84.8,
            "zinc": 0.46,
            "selenium": 1.52,
            "vitamin_B1": 0.07,
            "vitamin_B2": 0.01,
            "folate": 9.96,
            "vitamin__C": 0.04
        }
    }
}
```


