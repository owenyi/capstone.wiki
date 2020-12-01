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
            "_id": "5fc1081525bbb45c7fb14483",
            "dietName": "현미밥",
            "group": "밥",
            "classification": "쌀밥.잡곡밥류",
            "serving": 230,
            "kcal": 396,
            "protein": 7.1,
            "calcium": 11.41,
            "ferrum": 0.49,
            "phosphorus": 130.53,
            "zinc": 1.99,
            "selenium": 3.12,
            "vitamin_B1": 0.17,
            "vitamin_B2": 0.03,
            "folate": 40.47,
            "vitamin__C": 1.85
        }
    }
}
```


