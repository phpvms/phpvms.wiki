# tables

Overall schema. ideal state, I guess. Probably will change.

## aircraft

* id
* name
* registration
* fuel_capacity

## aircraft_cabin

* id
* aircraft_id
* cabin_id

## airports

* id
* icao
* name
* lat
* lng
* fuel_cost

## cabin

* id
* name
* cost
* max_count
* fare_class
  * Y - economy 
  * J - business
  * F - first

## flight

* id
* flight_number
* aircraft_id
* departure_airport_id
* arrival_airport_id
* departure_time
* arrival_time
* bag_count_max
* pax_count_max
* revenue




