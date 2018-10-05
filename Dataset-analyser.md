The *dataset analyser* would measure how comprehensively a dataset reflects the range of possible values allowed by a profile, in ways such as:

* Checking whether all possible values of a set-constrained field are populated
* Checking whether boundary cases are represented (eg, for `X >= 5`, we should expect 5 to appear at least once)
* Checking whether all logical branches are explored (eg, given an `OR` constraint, we should expect all options to be satisfied at least once)

For the latter, we can take a similar approach to the [[validator]], but record which constraint nodes were satisfied throughout the dataset.