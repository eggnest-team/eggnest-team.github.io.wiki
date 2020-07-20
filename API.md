## API

##### Authenticate user
```
curl --location --request POST 'localhost:9000/authenticate' \
--data-raw '{
    "data": {
        "email": "a@a.com",
        "password": "asdqweasdqwe"
    }
}'
```

##### Creation of store
```
AUTHORIZATION Bearer Token

curl --location --request POST 'localhost:9000/stores' \
--data-raw '{
    "data": {
        "name": "AAAA",
        "url": "https://google.com",
        "avatar": "AAAA"
    }
}'
```

##### Creation of store coupon
```
AUTHORIZATION Bearer Token

curl --location --request POST 'localhost:9000/stores/032917ac-c8b8-11ea-bd89-0242ac110003/coupons' \
--data-raw '{
    "data": {
        "code": "A",
        "name": "A",
        "expired_at": "2020-07-19"
    }
}'
```

##### Creation of user
```
curl --location --request POST 'localhost:9000/users' \
--data-raw '{
    "data": {
        "email": "a@b.com",
        "firstname": "AAAA",
        "lastname": "AAAA",
        "password": "asdqweasdqwe"
    }
}'
```

##### Fetching of coupons
```
AUTHORIZATION Bearer Token

curl --location --request GET 'localhost:9000/coupons'
```

##### Fetching of stores
```
AUTHORIZATION Bearer Token

curl --location --request GET 'localhost:9000/stores'
```

##### Fetching of store `:id`
```
AUTHORIZATION Bearer Token

curl --location --request GET 'localhost:9000/stores/9ecc8cfc-c8d5-11ea-bd89-0242ac110003'
```

##### Fetching of coupons for store `:id`
```
AUTHORIZATION Bearer Token

curl --location --request GET 'localhost:9000/stores/032917ac-c8b8-11ea-bd89-0242ac110003/coupons'
```

##### Fetching of coupon `:id` for store `:id`
```
AUTHORIZATION Bearer Token

curl --location --request GET 'localhost:9000/stores/032917ac-c8b8-11ea-bd89-0242ac110003/coupons/68b5acc4-c8c5-11ea-bd89-0242ac110003'
```

##### Fetching of users
```
curl --location --request GET 'localhost:9000/users'
```

##### Fetching of user `:id`
```
curl --location --request GET 'localhost:9000/users/1708f0e8-c83a-11ea-bd89-0242ac110003'
```