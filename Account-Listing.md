## Account Listing

Retrieve a list of all accounts this token has access to.



### Endpoint

`GET https://api.storemoods.com/graph/account`



### Parameters

* none



### Response

The response contains a list of `Account` structures

* **id** `int` the id of the account.
  * The account ids are used throught the API
* **package_id** `string` the id of the package.
  * Packages identify the account limitations and capabilities.
* **account_nr** `string` the assigned account number.
* **name** `string` the registered account name
* **status** `string` identifies the status of the account.
* **logo** `structure` with assigned account logo in 3 different sizes.

### Example Response

```json
[
  {
    "id": 18,
    "package_id": "pro",
    "account_nr": "DE-12345",
    "name": "We Care Market Inc.",
    "status": "active",
    "logo": {
      "sm": "https://staging-storage.storemoods.com/account/d1f98aae0faf4cb2ecca443dc27ab0d4c50dc858-sm.jpg",
      "md": "https://staging-storage.storemoods.com/account/d1f98aae0faf4cb2ecca443dc27ab0d4c50dc858-md.jpg",
      "lg": "https://staging-storage.storemoods.com/account/d1f98aae0faf4cb2ecca443dc27ab0d4c50dc858-lg.jpg"
    }
  }
]
```







### Example call with CURL

```
curl "https://staging-api.storemoods.com/graph/account" \
     -H 'Content-Type: application/json' \
     -H 'X-Auth-Token: <token-here>'
```


