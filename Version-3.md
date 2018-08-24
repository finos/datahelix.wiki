## Sample File
```XML
{
    "schemaVersion": "v3",
	"fields": [
		{ "name": "id" },
		{ "name": "time" },
		{ "name": "country" },
		{ "name": "tariff" },
		{ "name": "low_price" },
		{ "name": "high_price" }
	],
	"rules": [
        {
            "rule": "id is a non-nullable string",
            "constraints":
            [
                { "field": "id", "is": "ofType", "value": "string" },
		        { "not": { "field": "id", "is": "null" } }
            ]
        },

        {
            "rule": "low_price is a non-nullable positive integer",
            "constraints": [
                { "field": "low_price", "is": "ofType", "value": "numeric" },
                { "not": { "field": "low_price", "is": "null" } },
                { "field": "low_price", "is": "greaterThanOrEqualTo", "value": 0 }
			]
		},

		{ "field": "country", "is": "inSet", "values": [ "USA", "GB", "FRANCE" ] },

		{
			"if": {
				"anyOf": [
					{ "field": "type", "is": "equalTo", "value": "USA" },
					{ "field": "type", "is": "null" }
				]
			},
			"then": {
			    "allOf": [
			        { "field": "tariff", "is": "null" },
			        { "field": "time", "is": "greaterThan", "value": "2014-01-01" }
			    ]
			},
			"else": { "not": { "field": "tariff", "is": "null" } }
		}
	]
}
```

## Constituent objects

### Profile
`"fields"`: a set of `Field` objects
`"rules"`: A set of objects, each either a `Rule` object or a `Constraint` object. If a `Constraint` object is supplied, it is implicitly interpreted as a `Rule`, with a description automatically generated from the constraint itself.

### Field
`"name"`: A textual name of the field - these will be used as column headers in our output. Should be unique, as constraints will reference fields by name.

### Rule
A named collection of constraints. Test case generation revolves around rules, in that the generator will output a separate dataset for each rule, wherein each row violates the rule in a different way.
- `"rule"`: A textual description of the rule
- `"constraints"`: A set of constraints composing this rule

## Constraint
One of:
- An intersection of constraints:
  - `"allOf"`: A set of `Constraints`. This constraint is satisfied if all of the set are satisfied.
- A union of constraints:
  - `"anyOf"`: A set of `Constraints`. This constraint is satified if any of the set is satified.
- A negation of a constraint:
  - `"not"`: A `Constraint`. This constraint is satisfied if the wrapped constraint is not.
- A conditional constraint:
  - `"if"`: A `Constraint`.
  - `"then"`: A `Constraint `that must hold if the if constraint holds.
  - `"else"` _(optional)_: A `Constraint` that must hold if the if constraint does not hold.
- An [atomic contraint](Version-3#atomic-constraint-types)

While it's not prohibited, wrapping conditional constraints in any other kind of constraint (eg, a not) may cause unintuitive results.

## Atomic constraint types
This list is not fixed. We expect to add constraint types frequently.

- `equalTo`
  - `{ "field": "type", "is": "equalTo", "value": "X_092" }`
- `inSet`
  - `{ "field": "type", "is": "inSet", "values": [ "X_092", "X_094" ] }`
- `matchingRegex`
  - `{ "field": "type", "is": "matchingRegex", "value": "X_0\d+" }`
- `greaterThan`
  - `{ "field": "price", "is": "greaterThan", "value": "0" }`
- `greaterThanOrEqualTo`
  - `{ "field": "price", "is": "greaterThanOrEqualTo", "value": "0" }`
- `null`
  - `{ "field": "price", "is": "null" }`
- `ofType`
  - `{ "field": "price", "is": "ofType", "value": "string" }`
  - valid values: `numeric` / `string` / `temporal`
