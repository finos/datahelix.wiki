The interesting generation mode exists to provide a means of generating smaller sets of data. To illustrate, consider the following profile:

```
{
	"schemaVersion": "v3",
	"fields": [
		{ "name": "field1" }
	],
	"rules": [
		{ 
			"rule": "field1",
			"constraints": [
				{
					"field": "field1",
					"is": "ofType",
					"value": "string"
				},
				{
					"field": "field1",
					"is": "shorterThan",
					"value": 5
				},
				{
					"not": {
						"field": "field2",
						"is": "null"
					}
				}
			]
		}			
	]
}
```

The above describes a data set where there is one field which can emit any string so long as it is shorter than 5 characters.

The generator can emit the following (see [Generation strategies](https://github.com/ScottLogic/datahelix/blob/master/docs/Options/GenerateOptions.md)):

Unicode has 55,411 characters in [the basic multilingual plane](https://en.wikipedia.org/wiki/Plane_(Unicode)) - that the generator will emit characters from. In the table below this number is represented as _#[U](https://en.wikipedia.org/wiki/Universal_set)_.

| mode | what would be emitted | potential number of rows |
| ---- | ---- | ---- |
| full sequential | any string that is empty, 1, 2 or 3 combinations of any unicode characters | _#U_<sup>0</sup> + _#U_<sup>1</sup> + _#U_<sup>2</sup> + _#U_<sup>3</sup> = 170,135,836,825,864 |
| random | an infinite production of random values from full sequential | unlimited |
| interesting | interesting strings that abide by the constraints | 3-4 |
