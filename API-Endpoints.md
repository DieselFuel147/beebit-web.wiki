When using the current NodeJS processing server with other front-end user interfaces or when implementing other processing servers for the devices this document can serve as a guide to the current API endpoints saturated by the device and by users. 

*NOTE:* All endpoints are relative to the root of the processing server. Currently an example implementation of a processing server is available at [app.beebithive.com](http://app.beebithive.com).

## List of Endpoints

| API Endpoint | Function | Parameters | Responds With |
| -- | -- | -- | -- |
| **/bee/update/** | Send a device update for a UUID and respond with state changes. | Information available [here](https://github.com/DieselFuel147/beebit-web/wiki/Device-Communication-Protocol) | Detailed [here](https://github.com/DieselFuel147/beebit-web/wiki/Device-Communication-Protocol) |
| **/bee/manufacture/** | Retrieve and register a new device UUID | Requires an *authorization header* in the form 'Bearer {token}' | **200 Response** <br> The registered token |
| **/bee/avg/day/:day** | Get the average detection for all devices (total) on a specific day | **day:** Given in YYYY-mm-dd format | **JSON Response** <br> ```{ 'day':1572169623, 'average': 27.65 }``` |
| **/bee/avg/week/:day** | Get the average detection for all devices (total) for a week before the given day | **day:** Given in YYYY-mm-dd format | **JSON Response** <br> ```{ 'endDate':1572169623, 'average': 27.65 }``` |
| **/bee/status/total** | Total detections for all devices of logged in user | None | **JSON Response** <br> ```{ 'count': 27 }``` |
| **/bee/status** | Get status of all devices for the current user | None | **JSON Response** <br> ```{ 'endDate':1572169623, 'average': 27.65 }``` |