# Timer Websocket Documentation
This is to simplify the creation of clients for the fallow time dental timer.

## Things to note 📝

* Expires_At times are based in milliseconds
* The Length property of a timer tells the system how far forward to put the Expires_At property.
* The Length property is in SECONDS.
* Timers can now expire at NULL. This means that the timer is zeroed. 
* When creating a timer, you can leave the expires_at null and it will stay zeroed.
* It may be benificial/more practical to calculate the offset between the computers time and the server time and append the offset to your results.

## Events 📣
The difference between the V1 api and the V2 api is that instead of sending out all of the timers every time the dataset is updated, instead we only send the required data. While more complicated this is more efficient and saves a lot of money on Azure.

### time-sync
Data Type: Integer
Description: This will send the current servers time to assist in syncing the clients clock with the server. It would be best to store this time and update it dynamically when comparing times.
Example: `1599626020000`

### timers
Data Type: Array of Objects
Description: This event is sent to a client upon connection. It will provide all of the timers in the database along with their length and expire time.
Example:
```json
[
  {
    "id": "20bf7a13-d058-4763-80ca-1ec856bbcc1e",
    "name": "Test Timer 4",
    "length": "30",
    "expires_at": "1599626020000",
    "_rid": "ryokAJMhfUIDAAAAAAAAAA==",
    "_self": "dbs/ryokAA==/colls/ryokAJMhfUI=/docs/ryokAJMhfUIDAAAAAAAAAA==/",
    "_etag": "\"010020b1-0000-0a00-0000-5f585af60000\"",
    "_attachments": "attachments/",
    "_ts": 1599625974
  },
  {
    "id": "29a04b55-04f6-488b-af33-b5e076d55f2b",
    "name": "Test",
    "length": "30",
     "expires_at": "1439625020000",
    "_rid": "ryokAJMhfUIEAAAAAAAAAA==",
    "_self": "dbs/ryokAA==/colls/ryokAJMhfUI=/docs/ryokAJMhfUIEAAAAAAAAAA==/",
    "_etag": "\"010038b1-0000-0a00-0000-5f585d7e0000\"",
    "_attachments": "attachments/",
    "_ts": 1599626622
  }
]
```

### timer-update
Data Type: Object
Description: This event is broadcasted to all clients when a timer is updated. The only case for this is when a timer's expire time is created/updated/reset/zeroed. 
Example: 
```json
 {
    "id": "29a04b55-04f6-488b-af33-b5e076d55f2b",
    "name": "Timer that was just reset",
    "length": "120",
    "expires_at": "1599626020000",
    "_rid": "ryokAJMhfUIEAAAAAAAAAA==",
    "_self": "dbs/ryokAA==/colls/ryokAJMhfUI=/docs/ryokAJMhfUIEAAAAAAAAAA==/",
    "_etag": "\"010038b1-0000-0a00-0000-5f585d7e0000\"",
    "_attachments": "attachments/",
    "_ts": 1599626622
  }
```


### timer-remove
Data Type: String/UUIDV4
Description:  This event is broadcasted to clients when a timer is deleted. It contains the ID of the timer and that's it.
Example: `29a04b55-04f6-488b-af33-b5e076d55f2b`

## Methods 📞
Most methods are the same but some have been renamed to maintain a sorta-naming convention in the code. Below are the documented websocket methods.

### reset-timer
Expects: String (UUIDV4)
Description: Reset the timer to it's set amount. (ie: 30 seconds, 5 minutes etc)
Example: `29a04b55-04f6-488b-af33-b5e076d55f2b`
Side-Effects: This will trigger a timer-update to be broadcasted to all clients with the new timer time.

### zero-timer
Expects: String (UUIDV4)
Description: Sets the timer to expire at NULL.
Example: `29a04b55-04f6-488b-af33-b5e076d55f2b`
Side-Effects: This will trigger a timer-update to be broadcasted to all clients. ⚠️ *The new timer will NOT contain an expires_at attribute and will be broadcasted as such.*

### delete-timer
Expects: String (UUIDV4)
Description: Removes a timer from the database. 
Example: `29a04b55-04f6-488b-af33-b5e076d55f2b`
Side-Effects: This will trigger a timer-remove.

### get-time
Expects: Nothing
Description: Will privately send your client a *time-sync* event. This is good for periodic synchronization of the clocks and testing.
Side-Effects: Replies to the client privately with a time-sync event.

### create-timer
Expects: Timer Object
Description: This will create a timer in the database. You can set the expires_at on creation but are not required. The Expires_At parameter is in SECONDS.
Example: 
```javascript
{
  "name":"Apple Pie Timer",
  "length": 300, //(5 mins in SECONDS)
  "expires_at": 1599627963000 //(OPTIONAL)
}

```
Side-Effects: This will trigger a timer-update to be broadcasted to all clients with the new timers data. Those clients should realize this is a new timer and append it to their local display.


