# Introduction
CLData includes a REST API that can be used by users for programmatic purposes. This API is also used by the CLWeb front-end, and will return the same results. This document will provide an overview and usage guidelines for the CLData API to help you better utilize this data in your scripts and applications.

# APIs
## CLData
### Calc
The Calc API is used to perform statistical calculations on the listing data CLStore has gathered. 
#### Base URL
The API uses the following base URL for access:

`/CLTools/CLData/api/v1/calc/`

#### Parameters
The following parameters can be used when making API requests.

|Parameter Name|Variable|Purpose|Available Values|
|:------------:|:-----------:|:------|:---------------|
|**measurement**|`m`|Set measurement to calculate|`AVG`,`MAX`,`MIN`,`COUNT`|
|**field**|`f`|Listing field to perform calculation on|`location`,`price`,`name`|
|**search query**|`s`|String to use as a search query on the ID, URL, location, and name of all listings|Any strings|
|**result order**|`o`|Results will be listed by `field` in **this** order|`ASC`,`DESC`|
|**max number of results**|`l`|The maximum number of results to list|Any int 0 <|

#### Example Queries
##### Get Average Listing Price
###### Request

```http
GET /CLTools/CLData/api/v1/calc/?m=avg&f=price
```

###### Response

```json
{"success":true,"result":[["1314.3163"]]}
```

##### Get Highest Listing Price
###### Request

```http
GET /CLTools/CLData/api/v1/calc/?m=max&f=price
```

###### Response

```json
{"success":true,"result":[["1500"]]}
```

##### Most Popular Location
###### Request

```http
GET /CLTools/CLData/api/v1/calc/?m=count&f=location&o=desc&l=1
```

###### Response

```json
{"success":true,"result":[["Brighton","120"]]}
```

### Data
The Data API is used to view listing metadata directly. Certain fields can be queried directly, 

#### Base URL
The API uses the following base URL for access:

`/CLTools/CLData/api/v1/data/`

#### Parameters
|Parameter Name|Variable|Purpose|Available Values|
|:------------:|:-----------:|:------|:---------------|
|**listing ID**|`lid`|The listing_id of the listing that should be targeted|Any int 0 <|
|**field**|`f`|Listing field to return|`listing_id`, `post_date`, `url`, `location`, `price`, `name`, `geotag`|
|**field to order results by**|`o`|Field used for sorting listings|`listing_id`, `post_date`, `location`, `price`|
|**result order**|`s`|Results will be listed by `field` in **this** order|`ASC`,`DESC`|
|**max number of results**|`l`|The maximum number of results to list|Any int 0 <|

#### Query Format
The Data API accepts query parameters in the following format:
```
$BASE_URL/<LISTING_ID>/?<ADDL_PARAMS>
```

#### Example Queries

##### Get All Listings
###### Request

```http
GET /CLTools/CLData/api/v1/data/all/
```

###### Response

```json
{"success":true,"data":[{"listing_id":"5779143482","post_date":"2016-09-12 22:02","url":"http:\/\/boston.craigslist.org\/nwb\/nfb\/5779143482.html","location":"Lowell","price":"1475","name":"LOFT in Lowell, High Ceilings, Walk to T! HEAT\/HW INCLUDED! NO FEE!","geotag":"None"},{"listing_id":"5765625460",.......
```

##### Get Price of Listing 5765625460
###### Request

```http
GET /CLTools/CLData/api/v1/data/5765625460/?f=price
```

###### Response

```json
{"success":true,"data":{"listing_id":"5765625460","price":"700"}}
```

#### Get Most Recent Listing
###### Request

```http
GET /CLTools/CLData/api/v1/data/all/?o=post_date&s=desc&l=1
```

###### Response

```json
{"success":true,"data":[{"listing_id":"5886946940","post_date":"2016-11-27 18:27","url":"http:\/\/boston.craigslist.org\/gbs\/nfb\/5886946940.html","location":"Boston","price":"1250","name":"College Student Looking for roommate to share 3BR Apt!!","geotag":"(42.337285, -71.087401)"}]}
```

#### Get 50 Highest Listing Prices
###### Request

```http
GET /CLTools/CLData/api/v1/data/all/?o=price&s=desc&l=1
```

### Metrics
The Metrics API allows a user to gather various metrics on listings.

#### Base URL
The API uses the following base URL for access:

`/CLTools/CLData/api/v1/metrics/`

#### Parameters
|Parameter Name|Variable|Purpose|Available Values|
|:------------:|:-----------:|:------|:---------------|
|**field**|`f`|Listing field to run metrics on|`location`, `price`|
|**timespan**|`t`|Timespan to breakdown metrics by|`daily`, `monthly`, `yearly`|
|**operation**|`o`|Operation to perform on listing data|`COUNT`, `AVG`|

#### Example Queries

##### Get Number of Listings Scraped by Month
###### Request

```http
GET /CLTools/CLData/api/v1/metrics/?t=monthly&o=count
```

###### Response

```json
{"success":true,"result":[["2016-09","107"],["2016-10","384"],["2016-11","429"]]}
```

##### Get Daily Average Price
###### Request

```http
GET /CLTools/CLData/api/v1/metrics/?f=price&t=daily&o=avg
```

###### Response

```json
{"success":true,"result":[["2016-09-12","1352.5385"],["2016-09-13","1287.1124"],["2016-09-20","1237.4000"],["2016-10-12","1478.0000",.....
```