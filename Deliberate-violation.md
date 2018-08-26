In the case of generating test cases through the command line tool, we output:
- Numerous data files, each containing one or more entries
- A manifest file listing the data files

## Manifest format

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