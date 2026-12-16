# Engineering Challenges

## 1. Not counting the same thing twice

**Problem:** a user has standing habits and also logs real bills and flights.

**Approach:** habits are prorated across the days they were in force; a bill replaces one month of its habit component and a flight log replaces the flight habit.

**Trade-off:** the calculation rules are more involved than a simple sum.

**Outcome:** totals stay consistent as real data arrives.

## 2. Reference factors as data

**Problem:** emission factors differ by country and change over time.

**Approach:** factors are bundled as JSON documents; where a user picks Other, the mean of the products it stands for is used and marked as an estimate.

**Trade-off:** figures are estimates, not measurements.

**Outcome:** factors can be reviewed and updated without touching calculation code.

## 3. A calculation core separate from the UI

**Problem:** numbers people act on need to be checkable.

**Approach:** the engine is plain Dart with immutable models and its own tests.

**Trade-off:** code generation is needed for the models.

**Outcome:** behaviour is verified without running a screen.
