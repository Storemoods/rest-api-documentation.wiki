## Overview

* Can anonymously **subscribe** to `storemoods/#`
  * MQTT Port: 1883 `mqtt://storemoods.local:1883` (can test using `mosquitto_sub`)
  * MQTT websocket Port: 8083 `wb://storemoods.local:8083` (Can test using [HiveMQ WebSockets Tester](http://www.hivemq.com/demos/websocket-client/))
* Next promo playback is announced at `storemoods/radio/next_promo`
* Next track (any type of track) is announced at `storemoods/radio/next_track`
* Next music track playback is announced at `storemoods/radio/next_music`
* Local Tags are announced at `storemoods/radio/tags` every 10 seconds

## Messages

All messages wrapped in JWT and are signed. Verifying the JWT is not required but it's a good practice. The JWT
can be verified using the key provided at the HTTP /pubkey url of the device.

```bash
curl http://storemoods.local/pubkey
```

JWT has the following claims

* **iss** radio.storemoods.com
* **aud** storemoods.com
* **sub** UUID of the device
* **iat** UNIX timestamp in seconds when the message was issued
* **exp** UNIX timestamp in seconds when the message expires
* **radio.storemoods.com** the JSON structure containing the actual storemoods message

## NEXT_PROMO

The claim `radio.storemoods.com` contains the following structure

```json
{
  "@type": "next_promo",
  "@ts": "1599585831607",
  "starts_at": "1599585846059",
  "session_uuid": "9d89dba2-380c-5c3a-97ee-f5d7e021f86d",
  "id": 6346,
  "title": "Sausages Special Day Discount",
  "playlist_id": "5687",
  "identifier": "SKU2357123",
  "length": 22000
}
```

* **@type** always contains the value next_promo
* **@ts** UNIX timestamp in milliseconds when the message was issued (iat in milliseconds accuracy). It is provided as a **string** to enable devices with 32bit only support to process it. 64bit devices can simply cast it to an integer.
* **starts_at** UNIX timestamp in milliseconds when the promo will start playing. It is provided as a **string** to enable devices with 32bit only support to process it. 64bit devices can simply cast it to an integer.
* **session_uuid** the UUID of the player (not to be confused with the UUID of the device as a device might be running multiple players)
* **id** the system assigned id of the promo clip.
* **title** the title that was set for that MP3 (any user defined string)
* **playlist_id** the system assigned id to the promo_group the clip is assigned to.
* **identifier** a user defined "trigger" code as set at the portal
* **length** of the promo in milliseconds format (accuracy in seconds - 22000ms = 22sec)

### Custom Data
When the promo clip custom user data announcement is enabled for the account you will receive additionally
the following data.

This data can be added at the portal at each individual promo clips. Any text saved there will be delivered as
string over the `next_promo` MQTT event. The limit for this field is 5000 characters.

```json
{
  "custom_data": "....."
}
```

* **custom_data** the custom data as provided for each individual promo clip (always a string)

## Example

Copy-paste the following JWT to [jwt.io](https://jwt.io/) to see what the JWT looks like once decoded. You can also copy-paste the public key provided below to have the signature verified.

**JWT**

```text
eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzUxMiJ9.eyJpc3MiOiJyYWRpby5zdG9yZW1vb2RzLmNvbSIsImF1ZCI6InN0b3JlbW9vZHMuY29tIiwic3ViIjoiMGJkYjBlOTUtYjQ5Mi01OTdmLWE3MjctN2UxOGMxN2JhZmEzIiwiaWF0IjoxNTk1OTM2NTk1LCJleHAiOjE1OTU5MzY2MTAsInJhZGlvLnN0b3JlbW9vZHMuY29tIjoie1wiQHR5cGVcIjpcIm5leHRfcHJvbW9cIixcInN0YXJ0c19hdFwiOlwiMTU5NTkzNjYxMDE1NFwiLFwic2Vzc2lvbl91dWlkXCI6XCIxMWM0NGE2Ni02NmM5LTVkMmUtOWU0My1jZTM0MDhhZDhjNTlcIixcImlkXCI6MzY4LFwidGl0bGVcIjpcIjFfMVwiLFwicGxheWxpc3RfaWRcIjpcIjExNC0xMTZcIixcImlkZW50aWZpZXJcIjpcIlNLVV8xXzFcIn0ifQ.sDEuOD3ylYBhnhXvXMRaPjwJOk1LAnkOLFcNmreMHr5VM6PuRUZg-6324n8Hild4agqQPvQWbwd6lkRzbuPZi_RAOwZILqtsTxg5VuCpA2tfyRAA-61lEm3LvWJN27DKN7LEej3oF8H9jE3WXdJtQ3ygxpxE5XP_Js16nbMVo7hCIXihesuRUtvVfkRKR4E_X3twPK94NHbqJ6dv1vf6O5MHsWLQBTpj5N8j_WX9D8m1E2u7Hgf58oV9t-m-Q5hXCsZ_I2yq2QrACgS3TUEn_1ZA3zwe0RKrQATiwm4LJafx1H8CyNGXBa4SatJsJR0OFvedWpHYgUpnaMRjhZ6V4Umjk2-ilPrkO61HH2FQfaOY6xQXF2JJwVSdkW5ydpXtJWKf1Ix9-FVhnONnxTY95iyyHRInCm8YKcAaOq0pIAO-XkRma3SG9kfU2vFqL8qQlJzVxlINUT6ljBFsazTcQxJQO-RiWn_65KlhrtnJgXqOpODkCHhvihGSUavVB1pHt8h7hqpPZF2shyK8cemiO4wO7RE1gLI-9OaDwK8K9WMDUKtw5WgYnA68jQ-g-RmLUkbtAlSLkbugfNqm3qkK9WdrdFk13_PpJXxkz2p-ZQOyDLu9WLj-ZJzR_2G9uLCbRLB_M9y4IXwYhQ68Zz9ZdiuBMcko4_7Elw_GKCNnXRs
```

**PUB_KEY**

```text
-----BEGIN PUBLIC KEY----- MIICIjANBgkqhkiG9w0BAQEFAAOCAg8AMIICCgKCAgEAtChYIr3FyR/acKLJGdUQ C6vJl0o2W6ttwc6JGOULM4bAE4SWNDvQzfbmyKMEzvcL1pB3lP4UMBPOLUKo6qL7 IeTTOKgONCsP2x5QE6ZOfw+uj5Y06y26sMQUpaJgyAV/0PrS+Ma3anS8dDIsUmOK vc1ZNinbVvMXGukh3JfQA2Q0EihbBGaNjzZnKlSnHRAL0pIaoCcU6FPrzUJB6bCn ZBDfvI53ohI/stfpIKXrI4Z2zvTfZsF9m8TWR5Di4iS5/Ltq3z7dmzSjDS9ilMh0 zeGDa5Dk8UcpM25WiS+4iwXeBspuHIDj1B5VHG3nWuWcc0RVj6wksb05RsBWBHvS 6I1DEq3wfkBv3jOYRZA8bSm5ktk3+4q5uwd73XI+HT5zSkBAQWzY9WJH+RCQVK7g TeOGw5muo+YBbAsNmml06ZAKXxqG9D9YPxRKpEUHS+xPYx9IT3oE9hVx0UA67X1q laJiN9U2tsgLUfVElmUsp4mH6Q+rm2HiOSphGM/uu2fyh9bIUf7tLFrJ1FZLQNt5 BE6YPKNrCAo3Xi/hUb/o1psrDkN/Dw4zoChFtMj2z05wt3ED2Txp9+BZ6uCrVOEE CWZUMldV28vstM9E0xXIZe3IYPhYxx5M5VnDxsSkDBkrnhCIkpLkxuvR7GE3Rvsb 9HtIKSMLXaBwQkJ4QCJbqNECAwEAAQ== -----END PUBLIC KEY-----
```



## NEXT_TRACK

The claim `radio.storemoods.com` contains the following structure

```json
{
  "@type": "next_track",
  "class": "PROMO"
  "@ts": "1599585831607",
  "starts_at": "1599585846059",
  "session_uuid": "9d89dba2-380c-5c3a-97ee-f5d7e021f86d",
  "length": 224000
}
```

* **@type** always contains the value next_track
* **class** identifies the classification of the track. The possible values are
  * PROMO
  * MUSIC
* **@ts** UNIX timestamp in milliseconds when the message was issued (iat in milliseconds accuracy). It is provided as a **string** to enable devices with 32bit only support to process it. 64bit devices can simply cast it to an integer.
* **starts_at** UNIX timestamp in milliseconds when the next audio track will start playing. It is provided as a **string** to enable devices with 32bit only support to process it. 64bit devices can simply cast it to an integer.
* **session_uuid** the UUID of the player (not to be confused with the UUID of the device as a device might be running multiple players)
* **length** of the promo in milliseconds format (accuracy in seconds - 224000ms = 224sec)



## NEXT_MUSIC

The claim `radio.storemoods.com` contains the following structure

```json
{
  "@type": "next_music",
  "@ts": "1599585831607",
  "starts_at": "1599585846059",
  "session_uuid": "9d89dba2-380c-5c3a-97ee-f5d7e021f86d",
  "length": 224000
}
```
* **@type** always contains the value next_music
* **@ts** UNIX timestamp in milliseconds when the message was issued (iat in milliseconds accuracy). It is provided as a **string** to enable devices with 32bit only support to process it. 64bit devices can simply cast it to an integer.
* **starts_at** UNIX timestamp in milliseconds when the next music track will start playing. It is provided as a **string** to enable devices with 32bit only support to process it. 64bit devices can simply cast it to an integer.
* **session_uuid** the UUID of the player (not to be confused with the UUID of the device as a device might be running multiple players)
* **length** of the music track in milliseconds format (accuracy in seconds - 224000ms = 224sec)

### Extended Mode
In the extended mode and only when this is activated in the Admin for a particular device the **next_music** record **additionally** includes the following structure
```json
{
  "title": "Still of the night",
  "artist": "Whitesnake",
  "genre": "Rock",
  "lang": "en",
  "bpm": 115
}
```
* **title** the song title
* **artist** the artist of the song
* **genre** the genre of the song
* **lang** the dominant language in the song
* **bpm** the dominant beats per minute of the song
