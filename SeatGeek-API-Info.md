## Authentication
To use the SeatGeek API, you need a Client ID and a Secret ID. Here's ShowUp's authentication information:

| Name | Value |
| ------------- | ------------- |
| Client ID | MTg3MzUxNzB8MTU3MDE1NTY1OS45MQ |
| Secret ID | c4b725c8a9657755050a1e36548f89dee2666e1b62a14af397e0576162ef0659 |

## Examples
* [Events within 1 mile of ZIP code 11201](https://api.seatgeek.com/2/events?geoip=11201&range=1mi&client_id=MTg3MzUxNzB8MTU3MDE1NTY1OS45MQ)
* [Events within 1 mile of ZIP code 11201, sorted by popularity](https://api.seatgeek.com/2/events?geoip=11201&range=1mi&client_id=MTg3MzUxNzB8MTU3MDE1NTY1OS45MQ&sort=score.desc)
* [Events within 1 mile of ZIP code 11201 with tickets available for less than $15](https://api.seatgeek.com/2/events?geoip=11201&range=1mi&client_id=MTg3MzUxNzB8MTU3MDE1NTY1OS45MQ&sort=score.desc&lowest_price.lt=15)
* [Events at Barclays Center in October 2019](https://api.seatgeek.com/2/events?client_id=MTg3MzUxNzB8MTU3MDE1NTY1OS45MQ&sort=score.desc&venue.id=7546&datetime_utc.gte=2019-10-01&datetime_utc.lte=2019-10-31)

## Notes
* The API does not support searching by genre directly in the URL, but the data does include genre info so we can filter it ourselves.
* The documentation does not mention any limit to how much data you can get from the API.
* Because ShowUp is specifically for finding concerts in NYC, we can use the API to search for concerts within 15 miles of ZIP Code 11201. That gives us this region: ![Search Region](https://i.imgur.com/oPzGD6L.png){:height="30%" width="30%"}


## Documentation
Information about SeatGeek's API and how to use it can be found here: https://platform.seatgeek.com/