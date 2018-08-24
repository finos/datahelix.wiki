`{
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
}`