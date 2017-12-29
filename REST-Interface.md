phpVMS has a REST-api for integration with any standalone programs, including any flight simulator addons, or ACARS applications.

# Authentication and Authorization

Each user is given an API key (and can regenerate it) when they register. Requests to a phpVMS API will require an `Authorization` header, with this key. Addons can take advantage of this by adding the middleware to their routes (`TBD`).

```http
Authorization: {user API key}
Accepts: application/json
Content-type: application/json
```

# REST APIs Available

## User

```http
GET /api/user - Returns the user's information, including bids, etc
```

## Airports

```http
GET /api/airports/{ICAO} - Get the details about an airport
```

## Flights

```http
GET /api/flight/{FLIGHT ID} - Return details about a given flight
```

## PIREPs

```http
GET /api/pireps/{PIREP ID} - Retrieve the PIREP information
GET /api/pireps/{PIREP ID}/acars - Get the ACARS data in GeoJSON format
```