## Retrieve health status for devices end-point

Device health status updates on average every 5 minutes. 



### Endpoint

`GET https://api.storemoods.com/graph/device/health`



### Parameters

* account_id (can be an array `account_id[]`)
  * Can be retrieved via [Account Listing](https://github.com/Storemoods/rest-api/wiki/Account-Listing)
* id (can be an array `id[]`)



### Response

The response contains the device `id` and the envelope `status`.

The `status` envelop has 3 fields

* **status** `int` representing the significance of the status message.
  * `0` = STATUS_OK
  * `1` = STATUS_NOTICE
  * `2` = STATUS_WARNING
  * `3` = STATUS_CRITICAL
  * `4` = STATUS_INDIFFERENT
* **status_enum** `string` same information as status only as `enumerated string`
  * `STATUS_OK`
    * The device is in good standing.
  * `STATUS_NOTICE`
    * Reserved but not used yet.
  * `STATUS_WARNING`
    * Requires attention. For example, the device might be having limited connectivity.
  * `STATUS_CRITICAL`
    * Requires immediate attention
  * `STATUS_INDIFFERENT`
    * example; No Heartbeat when the device is not expected to play any content. Might as well be switched off but hence no playback is scheduled for this moment status is **indifferent**.
* **message** `string` a short descriptive message about the health status
  * `Healthy`
    * The device is in good standing.
  * `No Heartbeat`
    * Not receiving heartbeats.
  * `No Playback`
    * Not receiving content playback information.
  * `Limited Connectivity`
    * Some required ports are blocked.
  * `Uninitialized`
    * The device is registered and valid but it has never sent any life-signs.

### Example Response

```json
[
  {
    "id": 1647,
    "status": {
      "status": 3,
      "status_enum": "STATUS_CRITICAL",
      "message": "No Heartbeat"
    }
  },
  {
    "id": 17336,
    "status": {
      "status": 4,
      "status_enum": "STATUS_INDIFFERENT",
      "message": "Uninitialized"
    }
  },
  {
    "id": 17337,
    "status": {
      "status": 4,
      "status_enum": "STATUS_INDIFFERENT",
      "message": "Uninitialized"
    }
  },
  {
    "id": 28601,
    "status": {
      "status": 4,
      "status_enum": "STATUS_INDIFFERENT",
      "message": "Uninitialized"
    }
  },
  {
    "id": 28602,
    "status": {
      "status": 4,
      "status_enum": "STATUS_INDIFFERENT",
      "message": "Uninitialized"
    }
  },
  {
    "id": 30026,
    "status": {
      "status": 0,
      "status_enum": "STATUS_OK",
      "message": "Healthy"
    }
  }
]
```





### Example call with CURL

```
## Health
curl "https://api.storemoods.com/graph/device/health?account_nr%5B%5D=<your-account-number-here>" \
     -H 'Content-Type: application/json' \
     -H 'X-Auth-Token: <token-here>'
```


