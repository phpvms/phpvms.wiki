# tables

Overall schema. ideal state, I guess. Probably will change.

## aircraft

* id
* name
* registration
* aircraft_class_id
* fuel_capacity

## aircraft_class

* id
* class (1 letter)
* name

preload - (H - heavy, M - medium, S - Small)

## aircraft_fares

* id
* aircraft_id
* fare_id
* cost (optional, pull from `fares` table otherwise)
* capacity

## airport

* id
* icao
* name
* lat
* lng
* fuel_cost

## airport_gate

* id
* airport_id
* aircraft_class_id
* capacity
* cost

## fares

* id
* code (1 letter)
* name
* cost  (base per unit, can override per `aircraft_fare`)

add defaults of: Y - economy, J - business, F - first, C - Cargo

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
* service_type (P: pax, C: cargo, H: Charter)




