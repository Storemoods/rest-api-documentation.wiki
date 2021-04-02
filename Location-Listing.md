## Location Listing

Retrieve a list of all locations this token has access to.



### Endpoint

`GET https://api.storemoods.com/graph/branch`



### Parameters

* **account_id** `int` *optional* filter for specific account



### Response

The response contains a list of `Branch` structures

* **id** `int` the id of the location.
* **account_id** `int` the id of the account this location belongs to.
* **country_id** `int` country of the location.
* **name** `string` the registered location name as seen at the portal.
* **post_code** `string` the postcode of the location.
* **city** `string` the city of the location.
* **street** `string` the address street of the location.
* **street_nr** `string` the address street number of the location.
* **timezone** `string` the timezone of the location.
* **lng** `string` the longitude of the location
* **lat** `string` the latitude of the location
* **weather** `string` latest reported weather at the location
* **temperature** `string` the latest reported temperature at the location
* **status** `string` location status in the platform.

### Example Response

```json
[
  {
    "id": 36,
    "account_id": 18,
    "country_id": 1,
    "name": "Shop 1",
    "post_code": "12459",
    "city": "Berlin",
    "street": "Wonderstr",
    "street_nr": "18",
    "timezone": "Europe/Berlin",
    "lng": "14.539161",
    "lat": "58.457065",
    "weather": "Clouded",
    "temperature": "0.00",
    "status": "verified"
  },
  {
    "id": 37,
    "account_id": 18,
    "country_id": 1,
    "name": "Shop 2",
    "post_code": "12057",
    "city": "Munich",
    "street": "Wonderstr",
    "street_nr": "634",
    "timezone": "Europe/Berlin",
    "lng": "18.458782",
    "lat": "59.473107",
    "weather": "ClearSky",
    "temperature": "8.00",
    "status": "verified"
  }
]
```







### Example call with CURL

```
curl "https://api.storemoods.com/graph/branch" \
     -H 'Content-Type: application/json' \
     -H 'X-Auth-Token: <token-here>'
```


