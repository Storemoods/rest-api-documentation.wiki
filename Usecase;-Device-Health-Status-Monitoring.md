A common use-case is incorporating the device health status to a NOC centre. Ideally, as an admin, I would like to have a list with 2 columns. The first column would indicate the location, the second column the device serial number and the third column the health status.


### First things first,
I would need to request a NOC user and [issue an API token](https://staging-portal.storemoods.com/my/tokens) - alternatively, I can always issue an API token for my normal user however that would allow anyone who has access to that token to abuse it.


### Locations Listing
First I need to acquire a list of the locations using the [Location Listing API call](https://github.com/Storemoods/rest-api-documentation/wiki/Location-Listing). From the `JSON` response I am interested in generating a `hash-map` where the KEY is the location id and the value is the location name.

```
# here's some pseudo code
var locationsMap = []
forEach(branch in jsonResult) {
    locationsMap[branch.id] = branch.name
}
```

### Device Health Status Listing
The next step is to query for the health status of all my devices. I do that using the [Device Health Status API](https://github.com/Storemoods/rest-api-documentation/wiki/Device-Health-Status). I iterate over the returned `JSON` result list to generate my health status snapshot list.

```
# here's some pseudo code
var healthStatus = []
forEach(status in jsonResult) {
    HealthStatus[] = [
        'device_id' = status.device_id
        'branch' = locationsMap[status.branch_id]
        'severity' = status.status
        'message' = status.message
    ]
}
```


### Final thoughts
So at this point we have a healthStatus array that we can render as a nice table utilizing the NOC platform of choice. Storing the statuses in my servers I can also generate a nice chart so I can visually detect patterns.


### Going the Extra-Mile, Pins on a Map
Besides the usual dull table-like view I can also put the locations with pins on a map so I can actually also see geographical clusters that can be helpful in problem-solving. For that I need the coordinates of the locations. If I don't already have them, I can also get them from the API. All I need to do is adjust the locationsMap building code a bit as the coordinates are included in the location listing.


```
# create a location mapping (this I can always cache, no need to pull from the API all the time). Refreshing once a day should be more than sufficient.
var locationsMap = []
forEach(branch in jsonResult) {
    locationsMap[branch.id] = [
        'name' = branch.name
        'lng' = branch.lng
        'lat' = branch.lat
    ]
}


# Adding the lng and lat coords for every device (as per location) in the healthStatus array
var healthStatus = []
forEach(status in jsonResult) {
    HealthStatus[] = [
        'device_id' = status.device_id
        'branch' = locationsMap[status.branch_id].name
        'lng' = locationsMap[status.branch_id].lng
        'lat' = locationsMap[status.branch_id].lat
        'severity' = status.status
        'message' = status.message
    ]
}
```