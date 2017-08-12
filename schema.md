## general definitions and rules:

* ALL times in database are stored in UTC
* durations are stored in seconds. conversions can happen in code (there is a facade for this `\App\Facades\Utils::secondsToTime()`)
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
* `subfleet_id`
* `airport_id` (current location)
* `name`
* `registration`
* `tail_number`
* `notes`
* `active`

## airports

* `id`
* `icao`
* `name`
* `lat`
* `lng`
* `fuel_100ll_cost`
* `fuel_jeta_cost`
* `fuel_mogas_cost`
* `active`

## fares

* `id`
* `code`
* `name`
* `price` (selling price, can override)
* `cost`  (what this seat costs the airline per-flight, can override per `flight_fare`). default to 0
* `notes`
* `active`

#### notes

add defaults of: Y - economy, J - business, F - first, C - Cargo. You can go crazy to assign codes, eg `YLNR` `Y` for economy, `L` for long-haul, `NR` for non-refundable. You can charge separately for these per-flight and it'll be integrated into the financials)

## flights

* `id` (uuid)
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

#### notes

(previously called `schedules` in 2.x)

## pireps

* `id` (uuid)
* `user_id`
* `flight_id` (uuid)
* `aircraft_id` 
* `route_code` (multi-leg flights)
* `route_leg` (multi-leg flights)
* `dpt_airport_id`
* `arr_airport_id`
* `flight_time` (duration, seconds)
* `gross_weight`
* `starting_fuel`
* `landing_fuel`
* `level`
* `route`
* `notes`
* `status` (`-1` = rejected, `0` = pending, `1' = accepted)
* `raw_data` (json type column?)

#### notes

`aircraft_id` should be actual used... UI should flag if the aircraft assigned is not within the subgroup assigned to the flight

## pirep_expenses

* `id`
* `pirep_id`
* `name`
* `value`

Line items for expenses, e.g, fuel costs, landing fees, etc.

## pirep_fields

* `id`
* `name`
* `required` (indicates required on manual)

## pirep_field_values

* `pirep_id` (primary)
* `field_name` (primary)
* `value`

#### notes

Hold any optional fields for a PIREP, eg, `level`. Copy the field names over, instead of referencing the `pirep_fields` table... the fields in that table are the fields for manually filing. If a 3rd party application wants to file a PIREP, they can just write the fields, instead of having to write to the fields table and potentially creating a mess of fields.

## pirep_fares

* `pirep_id` (uuid, pk)
* `fare_id` (pk)
* `count` (number of pax within this code)

#### notes

Each PIREP also has an entry per fare-class, with the actual number of pax who flew. Then we can compare the `count` to `capacity`, and calculate the total revenue cost.

Fields get loaded via AJAX when an aircraft is selected.

## ranks

* `id`
* `name`
* `hours`
* `auto_approve_acars` bool
* `auto_approve_manual` bool
* `auto_promote` bool, only admin can promote to this rank

## subfleets

* `id`
* `airline_id`
* `name`
* `type`
* `fuel_type` (ENUM)
* `cargo_capacity`
* `fuel_capacity`
* `gross_weight`

## subfleet_expenses

* `subfleet_id` (pk)
* `name` (pk)
* `cost`

## subfleet_flight

* `subfleet_id`
* `flight_id` (uuid)

## subfleet_rank

* `subfleet_id`
* `rank_id`
* `manual_pay` float, per-hour
* `acars_pay` float, per-hour

#### notes

can assign different pay-rates depending if the flight is submitted via ACARS or manually

## users

* `id`
* `email`
* `password`
* `airline_id` their primary airline
* `rank_id`
* `home_airport_id` 
* `current_airport_id` current airport
* `last_pirep_id` (uuid)
* `flights` total number of flights
* `flight_time` unsigned big int, flight time in seconds
* `balance` pay balance
* `timezone` unsigned tinyint
* `active`

## user_assignments

* `id`
* `user_id`
* `flight_id`

Admin/someone can assign flights to users

