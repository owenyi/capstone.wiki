**URL**

api/diets/patchSelectedDietsRatingsInit


**REQUEST**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|users_idx|int|||
|diets_idx|int|||

**REQUEST BODY**

```
{
    "users_idx" : 4,
    "diets_idx" : [1,2,3,4,5,6,7,8,9,10]
}
```


**RESPONSE BODY**
성공


``````
{
    "res_state": "success",
    "res_msg": "식단을 선택했습니다.!"
}

``````