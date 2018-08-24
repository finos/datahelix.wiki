## Data Generation
Once a profile has been created, it can be used to generate test cases or sample data, by:
- Executing a command line tool
- Calling into a Java library
- Contacting a HTTP web service

In the case of generating test cases through the command line tool, we output:
- Numerous data files, each containing one or more rows
- A manifest file listing the data files. Such a file could resemble the following:

```javascript
[
  {
    "isValidData": true,
    "filepath": "001.csv"
  },
  {
    "isValidData": false,
    "description": "Price field should not accept nulls",
    "filepath": "002.csv"
  }
]
```