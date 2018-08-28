This page summarizes the current state of the profiler. It contains design decisions and also an explanation about how we are trying to approach the problem.

## Profiler
The profiler service will take a data set and return:

- Data types for each field (one or more, depending on how confident we are)
- Possible relationships and rules between multiple fields

It will be developed as a console app first (for convenience), and it will end up being a web API.

## Branches
- _profiler/basic-classification_ => Main branch right now. Initial implementation of classifiers, but without facts - implementation
- _profiler/server_ => Branch of the above. Initial API code. Proof of concept web sockets code
- _profiler/poc/trends-experiments_ => Some experimental code to understand if trend detection is possible
- _profiler/poc/akka-http_ => Proof of concept. Profile API written in Scala

## Identifying data types for each field
### Classifiers and facts
`"Classifiers"` will be used to recognise a data type from a single string value.
A `Classifier` will contain the necessary logic to recognise a specific data type.
A `Classifier` will be able to recognise a specific data type thanks to a combination of `"facts"`. 
`Facts` are aspects of the analysed value which will get evaluated, and will be simpler than a `Classifier`.

For example, a decimal type classifier would contain the following facts:
- Not null
- Not empty
- Does not contain letters
- Contains digits
- Contains special character "," or "."

In the future, Classifiers and Facts can be organised in a hierarchy, but in an initial implementation we could run all the classifiers against values.

### Classifier design
Classifiers will implement a simple Scala trait:
```SCALA
trait Classifier {
    val semanticType: SemanticType
    def matches(input: String): Boolean
    def classify ( input : String ) : Option[SemanticType] = {
        if (matches(input)) Some(semanticType) else None
    }
}
```
The trait will have a single method which will return a sequence of matching semantic types.

### Classifiers within project structure
Classifiers can be found in:

    /profiler/src/main/scala/com.scottlogic.deg/classifier/simple_classifier/

The main Classifier, which runs all the simple classifiers, can be found in:

    /profiler/src/main/scala/com.scottlogic.deg/classifier/

Other relevant files:

"DataFrameClassifier", is a class in charge to run the classifier logic against all values from a data set, and returning a data type analysis of that data. This class, along with the classifier trait and the SemanticType definition can be found in the above folder.

### Method for analysing a data set
#### First level analysis ( on single values )
Given a dataset, we will run the classifiers on each value in the dataset. This will result in a new dataset with matching data types for each value of the previous dataset. With these results it is possible to calculate how confident we feel about a certain outcome.

In order to implement this we will use Spark's mapping functions on our data. This is done by getting a Resilient Distributed Dataset (RDD) from our Data Frame, and applying the classifiers logic on each of the values through the Map method.

**Example**

Given the data set:
```XML
213, "Chris"
762, "Richard"
911, "Abigail"`
941, "Lindsey"
```

The types of each value could be detected as:
```
{Integer}, {Male first name}
{Integer), {Male first name}
{Integer}, {Female first name}
{Integer}, {Male first name, Female first name}
```


The detected types for each field and their confidence levels would be something like:
```
{Integer, 100%}
{First name, 90%}, {Male first name 8%}, {Female first name, 2%}
```

#### Second level analysis ( on all of a field's values )
This could also be done with a "classifier" ( or similar ) which takes an array of values, so the design would stay the same as before.
The approach which has been analysed for now is utilizing Spark's aggregation methods to group all the values in the array and get a list containing each unique value. Then if we get, for example, 2 to 10 unique occurrences, the values could be an Enum.
There could be other approaches using facts in the classifier.

#### Third level analysis ( trends, multi variate analysis )
Some further research is required for achieving this. It is necessary to read more about Big Data, Machine Learning, and multi variate analysis.
Some basic analysis has been experimented, which consists on grouping data by pair of columns. By doing that you can count the number of groups, and, if they are not many, a potential relation has been found.
Scala and Spark contain some built in functionality which has already been analysed:

##### FPGrowth and AssociationRules

This method is useful for identifying IF .. THEN .. relationships which have one consequent. First FPGrowth is used to generate a set of frequent items from the data, and then we feed the association rules algorithm with them. After running some test code, the results are data values which are likely to appear together, which is not exactly what we are looking for, since we cannot distinguish one field from the other by just looking at values.

Output example (format: `antecedent => consequent, confidence`):
```
[6]=> [GeForce GTX 1060 6GB],1.0
[GeForce GTX 1080 Ti]=> [11],1.0
[4]=> [GeForce GTX 1050 Ti],0.8571428571428571
[1.61,8]=> [GeForce GTX 1070 Ti],0.8333333333333334
```

##### Linear regression

Only useful for numerical values. Given a set of values X1, X2 and X3, and a fourth value Y, find the set of coefficients (C1,C2,C3) which will satisfy the following function: C1*X1 + C2*X2 + C3*X3 = Y. These coefficients will then allow us to predict ( with a certain level of confidence ) the value of the field Y for any (X1, X2, X3) values (X1, X2 and X3 being values from three different fields).