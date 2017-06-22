## general definitions and rules:

* ALL times in database are stored in UTC
* durations are stored in seconds. conversions can happen in code
* money amounts are type `DOUBLE(19, 2)`

### field info

* `active` - boolean field for whether a record is active or not
* `price` - unit for profit. `SUM(price)` == revenue.
* `cost` - this is an expense, outgoing cost (`SUM(price) - SUM(cost)` == profit)
* `capacity` - the maximum amount allowed
* `count` - the actual amount
* `_dt` - field is `datetime` type
* `dest` - shorthand for destination
* `dpt` - shorthand for departure
* `arr` - shorthand for arrival

***

# schema

## airlines

* `id`
* `code`
* `name`

## aircraft

* `id`
* `aircraft_class_id`
* `name`
* `icao`
* `airport_id` (current location)
* `registration`
* `tail_number`
* `cargo_capacity`
* `fuel_capacity`
* `notes`
* `active`

## aircraft_class

* `id`
* `code`
* `name`
* `notes`

preload - (H - heavy, M - medium, S - Small, C - Cargo, H - Charter)

## aircraft_fare

* `id`
* `aircraft_id`
* `fare_id`
* `price`
* `cost` (default to 0)
* `capacity`
* `notes`

`price` is optional, pull from parent `fare` record if not specified. allows for aircraft to share fare classes, but charge. for instance, a charter flight and pax flight might share the first class `F` code, but the charter aircraft charges higher per-head

## aircraft_rank

* `id`
* `aircraft_id`
* `rank_id`
* `manual_pay` float, per-hour
* `acars_pay` float, per-hour

can assign different pay-rates depending if the flight is submitted via ACARS or manually

## airports

* `id`
* `icao`
* `name`
* `lat`
* `lng`
* `fuel_cost`
* `active`

## airport_gate

* `id`
* `airport_id`
* `aircraft_class_id`
* `terminal`
* `gate_zone` (e.g: C)
* `count`  (the number of gates in this zone)
* `cost`
* `notes`
* `active`

aircraft of type heavy (`aircraft_class_id`) at `airport_id` has 10 gates (`count`) in zone A, terminal 1, which cost X per gate (do we really care about the number of gates? keep it for potential scheduling purposes later)

## fares

* `id`
* `code`
* `name`
* `price` (selling price, can override)
* `cost`  (what this seat costs the airline per-flight, can override per `flight_fare`). default to 0
* `notes`
* `active`

add defaults of: Y - economy, J - business, F - first, C - Cargo. You can go crazy to assign codes, eg `YLNR` `Y` for economy, `L` for long-haul, `NR` for non-refundable. You can charge separately for these per-flight and it'll be integrated into the financials)

## flights

* `id`
* `airline_id`
* `flight_number`
* `route_code` (multi-leg flights)
* `route_leg` (multi-leg flights)
* `dpt_airport_id`
* `arr_airport_id`
* `alt_airport_id`
* `route`
* `dpt_time`
* `arr_time`
* `notes`
* `active`

(previously called `schedules` in 2.x)

## flight_aircraft

* `id`
* `flight_id`
* `aircraft_id`

## pireps

* `id`
* `user_id`
* `flight_id`
* `aircraft_id` (actual used... UI should flag if the `fare.class` differs!!)
* `flight_time` (duration, seconds)
* `flight_rule` (IFR/VFR)
* `dpt_dt`
* `dpt_gate`
* `arr_dt`
* `arr_gate`
* `level`
* `performance_category`
* `route`
* `notes`
* `raw_data` (json type column?)
* `boarding_dt` (?)
* `crew_on_dt` (?)
* `crew_off_dt` (?)

## pirep_aircraft_fares

* `id`
* `pirep_id`
* `aircraft_fare_id`
* `count` (number of pax within this code)

Each PIREP also has an entry per fare-class, with the actual number of pax who flew. Then we can compare the `count` to `capacity`, and calculate the total revenue cost

## ranks

* `id`
* `name`
* `hours`
* `auto_approve_acars` bool
* `auto_approve_manual` bool
* `auto_promote` bool, only admin can promote to this rank

## users

* `id`
* `email`
* `password`
* `airline_id` their primary airline
* `rank_id`
* `home_airport_id` 
* `current_airport_id` current airport
* `last_pirep_id`
* `flights` total number of flights
* `flight_time` unsigned big int, flight time in seconds
* `balance` pay balance
* `timezone` unsigned tinyint
* `active`



