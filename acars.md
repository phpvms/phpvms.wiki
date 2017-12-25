The procedure for ACARS applications has changed in this version of phpVMS. The reason for the changes brings several new features:

* All ACARS data is now tied to a PIREP
* Any updates provided by an ACARS application are all saved as history, viewable with a PIREP
* ACARS data can be retrieved

All ACARS API calls are done with the user's API key ([see the REST Interface page](https://github.com/nabeelio/phpvms/wiki/REST-Interface)) The procedure for ACARS roughly is:

1. `POST` the `/api/pireps/prefile` with some of the PIREP planned information. It will return a `pirep_id`
1. `POST` ACARS data updates to `/api/pireps/{PIREP_ID}/acars`.
1. When the PIREP is ready to be filed, POST to `/api/pireps/{PIREP_ID}/file`, passing in any of the PIREP information to be updated

## 1. Prefile step

Example:

```php
$response = $this->httpClient->post('/api/pirep/prefile', [
    'json' => [
        'airline_id'            => '{THE AIRLINE ID FOR THE FLIGHT}',
        'aircraft_id'           => '{THE AIRCRAFT ID FOR THE FLIGHT}',
        'flight_id'             => '{THE ID OF THE FLIGHT}',
        'dpt_airport'           => '{ICAO OF THE DEPARTURE AIRPORT}',
        'arr_airport'           => '{ICAO OF THE ARRIVAL AIRPORT}',
        'altitude'              => '{PLANNED ALTITUDE}',
        'planned_flight_time'   => '{ESTIMATED FLIGHT TIME IN MINUTES}',
        'route'                 => '{PLANNED FLIGHT ROUTE}',
    ]
]);

$body = \json_decode($response->getBody()->getContents());
return $body->id; // THIS IS THE PIREP ID
```