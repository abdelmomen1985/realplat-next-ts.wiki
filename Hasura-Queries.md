## Users sign up
```
mutation sign_up {
  insert_users(objects:[
    {name:" Momen",username:"testing@test.co",passwired:"12345678"}
  ]){
    affected_rows 
  }
}

```

## Get Ranges for compounds
```
query units_aggregate_range_fin_monthly_payment {
  units_aggregate(
    where:{
      compound_id:{_eq:"d7cca695-c424-40f2-b426-88b8d8b90f23"}
    }
  ){
    aggregate {
      max{fin_monthly_payment}
      min{fin_monthly_payment}
    }
  }
}
```