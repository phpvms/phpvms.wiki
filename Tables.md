# tables

Overall schema. ideal state, I guess. Probably will change.

## aircraft

* id
* name
* registration
* aircraft_class_id
* cargo_capacity
* fuel_capacity

## aircraft_class

* id
* class (1 letter)
* name

preload - (H - heavy, M - medium, S - Small, C - Cargo, H - Charter)

## aircraft_fares

* id
* aircraft_id
* fare_id
* cost 
* capacity

`cost` is optional, pull from parent `fare` record if not specified. allows for aircraft to share fare classes, but charge. for instance, a charter flight and pax flight might share the first class `F` code, but the charter aircraft charges higher per-head

## airports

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
* terminal
* gate_zone (e.g: C)
* count  (the number of gates in this zone)
* cost

aircraft of type heavy (`aircraft_class_id`) at `airport_id` has 10 gates (`count`) in zone A, terminal 1, which cost X per gate (do we really care about the number of gates? keep it for potential scheduling purposes later)

## fares

* id
* code (1 letter)
* name
* cost  (base per unit, can override per `aircraft_fare`)

add defaults of: Y - economy, J - business, F - first, C - Cargo

## flights

* id
* flight_number
* aircraft_id
* departure_airport_id
* arrival_airport_id
* boarding_time (optional)
* departure_time
* arrival_time
* service_type (P: pax, C: Cargo, H: Charter)
* crew_cost_additional (static $ per-flight for cost of crew added to pilot cost)

(previously called `schedules` in 2.x)

> should `service_type` be derived from the `aircraft`?

