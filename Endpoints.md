# Endpoint list

[ip/single route](#the-ipsingle-route)

# The /ip/single route
This is an API route that is designed to take a POST request from the user in a JSON request structured like
```json
{"ip": "127.0.0.1"}
```
and you will get a similar response back with the JSON being structured like
```json
{"ip": "127.0.01", 
"country": "??",
"last_updated": 0,
"amount_checked": 0}
```

The "ip" part of the JSON is going to be the IP that you submitted in the POST request

The "country" part of the JSON is the 2 digit country code which follows the ISO2 standard which can be found described [here](https://www.nationsonline.org/oneworld/country_code_list.htm) or from the JSON I use found [here](http://country.io/names.json)

The "last_updated" part of the JSON is the EPOCH time of when that data was last updated on the server. This is updated on the server when a request is made for that data and the last updated time is greater than 2628288 aka 

> 365 / 12 = 30.42

> 30.42 * 86400 = 2628288

The "amount_checked" part of the JSON is simply a count (including that request's) of the amount of time that IP has been queried.

# Test endpoint