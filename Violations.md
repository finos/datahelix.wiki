## What it currently does
`generateTestCases`, the command to produce violating data currently:

1. Reads the profile
1. Per rule in the profile, negates each constraint and tries to generate _n_ rows of data for the rule.
   1. Each violated constraint will be OR'd together to ensure they are all violated in-turn. Data for all constraints will be emiteed to a single file, with the ordinal number of the rule, e.g. `001.csv` for the first rule, and so-on.
   1. Optionally includes a trace file that contains details of which constraints/rules have been violated, or not, to produce each value in the row
   1. Emits a 'manifest' file which describes (in JSON format) the rule violated to produce each data file. 

### Known potential issues (to be discussed further)
1. The process would be expected to return vast quantities of data, as the single constraint `foo inSet [a, b, c]` when violated returns all data except [a, b, c] from the universal set. Whilst logically correct, could result in a unusable tool/data-set due to its time to create, or eventual size.
1. The process of violating constraints also violates the type for fields, e.g. `foo ofType string` will be negated to `not(foo ofType string)`. This itself could be useful for the user to test, but could also render the data unusable (e.g. if the consumer requires the 'schema' to be adhered to)
1. The process of violating constraints also violates the nullability for fields, e.g. `foo not(is null)` will be negated to `foo is null`. This itself could be useful for the user to test, but could render the data unusable (e.g. if the consumer requires non-null values for field `foo`).
1. Implied/default rules are not negated, therefore as every field is implied/defaulted to allowing nulls, the method of violation currently doesn't prevent null from being emitted when violating. This means that nulls can appear in both normal data generation mode AND violating data generation mode.

## Proposal, what it could/should do

### Regardless of approach (do for any selected option):
1. Change the violation data production to emit all data to one file together with a trace file which can detail which field, rule and constraint has been violated (to be confirmed)
1. Ensure the manifest file is created first, so the user can see what will be produced and 'see' progress.

### Option (a) Brute-force violation
1. Update the process to calculate _n_ rows of valid data for the given profile. For each row:
   1. For each field in the profile:
      1. For each constraint in the profile for the current field:
         1. Produce a violated piece of data for the current field and emit the row with this value for the current field (instead of the originally created value)
         1. Ensure the detail is appended to the trace file

#### Known potential issues
1. The value (or absence/presence) for a field in the violated file would not impact how other fields should react, as such other fields may be 'violated' unintentionally
1. The value (or absence/presence) of another field may remove this field from needing to or be violated given its absence/presence/value
1. Would require all data to be emitted to one single file, as the constraints would not be grouped by rule. 

#### Benefits
1. Should produce less rows of data in a more timely fashion
1. Generates 1 file rather than 1 per rule, with less detail about which file relates to which rule
1. Simpler to understand, and closer to what you might expect a person to do if they were achieving the process manually

### Option (b) Profile-lead violation
1. For each rule in the profile:
   1. Violate each constraint and OR them together (as at present). Emit all data for the constraints in the rule to the same file (as at present).
   1. Ensure that constraints that become contradictory are detected early to prevent excessive back-tracking or generation attempts.

#### Known potential issues
1. Can create contradictions in the data generation that cannot be overcome
1. Can project a profile that can cause the generation of vast amounts of data (e.g. `violate(equalTo 1)`, is every value in the universal set, except the value `1`)
1. Very much more difficult to implement and at greater risk of issues

#### Benefits
1. Ensures that data generated reacts appropriately according to changes in other fields

## Proposal and actions

**Proposal** use Option (b) 'profile-lead violation' as this is more logically correct and produce a wider range or accurate data.

### Actions
1. Documentation regarding the new strategy and its benefits and drawbacks _(publish the above)_
1. Update `generateTestCases` to emit one file of data and produce the trace file by default _(to be confirmed)_
1. Develop changes to cucumber testing framework to permit testing of violated data - [#426](https://github.com/ScottLogic/data-engineering-generator/issues/426)
1. Eliminate contradictions as early as possible to prevent excessive back-tracking

## Implications for test

* Cucumber tests will need to be created to assert violations work as expected. Framework doesn't support switching to this mode yet, see  - [#426](https://github.com/ScottLogic/data-engineering-generator/issues/426).

## Implications for users
* Documentation required, explanation of use cases

## Further phases/changes/proposals
* None documented at present