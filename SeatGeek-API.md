## Authentication
To use the SeatGeek API, you need a Client ID and a Secret ID. Here's ShowUp's authentication information:

| Name | Value |
| ------------- | ------------- |
| Client ID | MTg3MzUxNzB8MTU3MDE1NTY1OS45MQ |
| Secret ID | c4b725c8a9657755050a1e36548f89dee2666e1b62a14af397e0576162ef0659 |

## Examples
The search/filtering features of the SeatGeek API that are relevant for ShowUp are location, date/time, performer, and price. Here are some examples of what the API returns with such searches.
* [Events within 1 mile of ZIP code 11201](https://api.seatgeek.com/2/events?geoip=11201&range=1mi&client_id=MTg3MzUxNzB8MTU3MDE1NTY1OS45MQ)
* [Events within 1 mile of ZIP code 11201, sorted by popularity](https://api.seatgeek.com/2/events?geoip=11201&range=1mi&client_id=MTg3MzUxNzB8MTU3MDE1NTY1OS45MQ&sort=score.desc)
* [Events within 1 mile of ZIP code 11201 with tickets available for less than $15](https://api.seatgeek.com/2/events?geoip=11201&range=1mi&client_id=MTg3MzUxNzB8MTU3MDE1NTY1OS45MQ&sort=score.desc&lowest_price.lt=15)
* [Events at Barclays Center in October 2019](https://api.seatgeek.com/2/events?client_id=MTg3MzUxNzB8MTU3MDE1NTY1OS45MQ&sort=score.desc&venue.id=7546&datetime_utc.gte=2019-10-01&datetime_utc.lte=2019-10-31)

## Notes
* The API does not support searching by genre directly in the URL, but the data does include genre info so we can filter it ourselves.
* The documentation does not mention any limit to how much data you can get from the API.
* The API supports geographically searching within a certain radius of certain coordinates. Here are the coordinates and radii for searching within each borough. Keep in mind that with this method, it's impossible to perfectly isolate the boroughs because they're not circular.

| Borough | Latitude | Longitude | Radius | Map |
| ---- | ---- | ---- | ---- | ---- |
| All of NYC | 40.713982 | -73.979996 | 15 miles | [Link](https://www.mapdevelopers.com/draw-circle-tool.php?circles=%5B%5B24140.1%2C40.7139818%2C-73.9799963%2C%22%23AAAAAA%22%2C%22%23000000%22%2C0%5D%5D)
| Manhattan | 40.779527 | -73.966263 | 6 miles | [Link](https://www.mapdevelopers.com/draw-circle-tool.php?circles=%5B%5B9656.04%2C40.7802784%2C-73.9659915%2C%22%23AAAAAA%22%2C%22%23000000%22%2C0.4%5D%5D) |
| Brooklyn | 40.643222 | -73.949258 | 5 miles | [Link](https://www.mapdevelopers.com/draw-circle-tool.php?circles=%5B%5B8060.07%2C40.6432218%2C-73.9492581%2C%22%23AAAAAA%22%2C%22%23000000%22%2C0%5D%5D) |
| Queens | 40.720977 | -73.810735 | 6.5 miles | [Link](https://www.mapdevelopers.com/draw-circle-tool.php?circles=%5B%5B10898.86%2C40.720977%2C-73.8107349%2C%22%23AAAAAA%22%2C%22%23000000%22%2C0%5D%5D) |
| The Bronx | 40.859827 | -73.862867 | 4 miles | [Link](https://www.mapdevelopers.com/draw-circle-tool.php?circles=%5B%5B6438.4%2C40.8598274%2C-73.8628671%2C%22%23AAAAAA%22%2C%22%23000000%22%2C0%5D%5D) |
| Staten Island | 40.573586 | -74.158318 | 5.8 miles | [Link](https://www.mapdevelopers.com/draw-circle-tool.php?circles=%5B%5B9342.99%2C40.5735861%2C-74.1583176%2C%22%23AAAAAA%22%2C%22%23000000%22%2C0%5D%5D) |


## Documentation
Information about SeatGeek's API and how to use it can be found here: https://platform.seatgeek.com/