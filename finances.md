TBD

## Merging flight fares

If this setting is set to `true`, the fares assigned to a flight are merged with the fares assigned to a subfleet. To explain the behavior, let's have the following:

- First Class, code A, with a price of 800
- Economy Class, code Y, with a price of 200
- 1 subfleet, with both fares assigned,  with the first class fare overridden to 1000.
- 1 flight, with the subfleet assigned to it.
  - You assign the "Economy" class to the flight, with a price of 300

If merging fares is set to `true, then you assign a fare to the flight, it will merge with the subfleet. So if a PIREP is filed with this flight:

- Merge checked (default):
  - "First Class" is used, with the overridden price of 1000
  - "Economy" is used, with the overridden price of 300
- Merge unchecked:
  - Only "Economy" is used, with the price of 300.