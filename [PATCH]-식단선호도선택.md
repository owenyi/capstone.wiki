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
    "users_idx" : 1,
    "diets_idx" : 1
}
```


**RESPONSE BODY**
성공


``````
{
    "res_state": "success",
    "res_msg": "일정을 등록하였습니다."
}

``````