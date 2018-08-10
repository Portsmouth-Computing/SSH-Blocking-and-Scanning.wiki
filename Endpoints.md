# Endpoint list

* [ip/single route](#ipsingle-route)
* [ip/list route](#iplist-endpoint)
* [ip/stats route](#ipstats-endpoint)

# ip/single route
This is an API route that is designed to take a POST request from the user in a JSON request structured that only contains a single IP that looks like
```json
{"ip": "127.0.0.1"}
```
and you will get a similar response back with the JSON being structured like
```json
{"ip": "127.0.0.1", 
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

# ip/list Endpoint

This is an API route that is designed to take a POST request from the user in a JSON request that contains a list structured like
```json
{"ip_list": ["127.0.0.1", "0.0.0.0"]}
```
and you will get a similar response back with the JSON being structured like
```json
{"ip_list": [
{"ip": "127.0.0.1", 
"country": "??",
"last_updated": 0,
"amount_checked": 0},
{"ip": "0.0.0.0", 
"country": "??",
"last_updated": 0,
"amount_checked": 0}]
```

The "ip" part of the JSON is going to be the IP that you submitted in the POST request

The "country" part of the JSON is the 2 digit country code which follows the ISO2 standard which can be found described [here](https://www.nationsonline.org/oneworld/country_code_list.htm) or from the JSON I use found [here](http://country.io/names.json)

The "last_updated" part of the JSON is the EPOCH time of when that data was last updated on the server. This is updated on the server when a request is made for that data and the last updated time is greater than 2628288 aka 

> 365 / 12 = 30.42

> 30.42 * 86400 = 2628288

The "amount_checked" part of the JSON is simply a count (including that request's) of the amount of time that IP has been queried.

# ip/stats Endpoint

This GET based endpoint is based around getting statistics from the database.
If you send a simple GET request to this endpoint you will get a JSON structured like
```json
{"United Kingdom": 1,
"United States": 1}
```
The names are the ISO2 translated versions of what is stored in the database. For that reason, GB is United Kingdom and not the UK.

If you use arguments in the URL such as 
```
ip/stats?country=US
```
Then you will get returned a JSON structured like
```json
{"United States": 180}
```
The name is the ISO2 translated equivalent of what you sent in the argument with the number of IPs that come from that IP stated after.
You can also request multiple countries in one command using
```
ip/stats?country=US&country=FR
```
Which will return a JSON structured like
```json
{"United States": 180, "France": 81}
```