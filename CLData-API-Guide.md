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

#### Base URL

#### Parameters

#### Example Queries


### Metrics

#### Base URL

#### Parameters

#### Example Queries
