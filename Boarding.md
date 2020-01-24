# BOARDING API
>https://api.terminalpulogebang.com/boarding

## GET
Security : **API-KEY**
Description :_ Get boarding list user_

| PARAMETER  | REQUIRED | NOTES |
| ------------ | ------------ |------------ |
|boarding_id|   | Get boarding by id boarding |
|ticket_id |   | Get boarding by id ticket|
|date_of_departure |   | Get boarding by date of departure|
|status_pnp |   | Get status PNP (checkin, gatein, gateout, none)|
|size |   | Set result row|
|page |   |  get result in line - `{(page * size) +1}`|
|   |   | |

Example `NodeJs`
```javascript
var request = require('request');
var options = {
  'method': 'GET',
  'url': 'https://api.terminalpulogebang.com/boarding',
  'headers': {
    'X-TTPG-KEY': 'KEY'
  }
};
request(options, function (error, response) { 
  if (error) throw new Error(error);
  console.log(response.body);
});
```
**Example Result**
```json
[
  {
    "boarding_id": "1",
    "ticket_id": "1243",
    "date_of_departure": "2019-08-12",
    "time_of_departure": "12:00:00",
    "po_id": "PO124",
    "destination_id": "3",
    "destination_name": "Lhokseumawe",
    "po_name": "SLAMET",
    "status": "active",
    "createdAt": "2019-09-20 18:56:25",
    "updatedAt": "2019-09-20 18:56:25"
  }
]
```


## POST

Security : **API-KEY**
Description :_ Get boarding list user_

| PARAMETER  | REQUIRED | NOTES |
| ------------ | ------------ |------------ |
|po_id|   | Get boarding by id boarding |
|ticket_id|   |id ticket/ PNR/Booking id|
|destination_id|   |destination id get from api /tujuan|
|date_of_departure|   |date of departure|
|time_of_departure|   |time of departure|
|name|   |  name of passengger |
|nik|   |  ID Number passengger |
|address|   |	passenger address |
|sex|   | sex of passenger "l/p" |
|city|   |city |
|province|   | 	province|
|telp|   | Passenger telephone number |
|email|   | passenger email |

|   |   | |

Example `NodeJs`
```javascript
var request = require('request');
var options = {
  'method': 'POST',
  'url': 'https://api.terminalpulogebang.com/boarding',
  'headers': {
    'Content-Type': 'application/json',
    'X-TTPG-KEY': 'key'
  },
  body: JSON.stringify({"po_id":"PO124","ticket_id":"1243","date_of_departure":"2019-08-12","time_of_departure":"12:00:00","destination_id":3})

};
request(options, function (error, response) { 
  if (error) throw new Error(error);
  console.log(response.body);
});
```
**Example Result**
```json
{
  "status": true,
  "error": "",
  "data": {
    "boarding_id": "1",
    "ticket_id": "1243",
    "date_of_departure": "2019-08-12",
    "time_of_departure": "12:00:00",
    "po_id": "PO124",
    "destination_id": "3",
    "destination_name": "Lhokseumawe",
    "po_name": "SLAMET",
    "status": "active",
    "owner_id": "1",
    "createdAt": "2019-09-20 18:56:25",
    "updatedAt": "2019-09-20 18:56:25"
  }
}
```

