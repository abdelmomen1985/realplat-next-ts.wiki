```
mutation add_to_wishlist {
  insert_user_wishlist_one(object: {user_id: "ccf5c4ab-9ae9-4536-bfcc-e7559270deaf", unit_id: "9783d42e-ebbc-4fc5-8015-30a96d95e832"}) {
    created_at
  }
}

query user_wishlist {
  user_wishlist_aggregate(where: {user_id: {_eq: "ccf5c4ab-9ae9-4536-bfcc-e7559270deaf"}}) {
    nodes {
      unit {
        id
        media
      }
    }
  }
}

mutation remove_from_wishlist {
  delete_user_wishlist(where: {
    user_id:{_eq: "ccf5c4ab-9ae9-4536-bfcc-e7559270deaf"}
  	unit_id:{_eq:"9783d42e-ebbc-4fc5-8015-30a96d95e832"}
  }){
    affected_rows
  }
}

```