# Storemoods REST API

These REST API endpoints are suitable for NOC integration. All REST API calls adhere to the following rules. All API calls are served from `https://api.storemoods.com/graph/`



All our API calls unless stated otherwise support the following headers.

### Headers

* **Content-Type** the following response content types are supported
  * **`application/json`**
* **X-Auth-Token** a JWT signed token issued by the platform
  * You can generate tokens at [https://portal.storemoods.com/my/tokens](https://staging-portal.storemoods.com/my/tokens)
  * The tokens have the access rights of the user generating them.
  * As per the best security practices, it is strongly recommended that you request a new user account for exclusive API access purposes that can have the permissions fine-tuned to the needs of the API.
* **X-Locale** the desired locale.
  * possible values: `en-US`, `de-DE`.