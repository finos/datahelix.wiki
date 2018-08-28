So Who do we see engaging with the Data Generator ...

| ![](https://github.com/ScottLogic/data-engineering-generator/blob/master/wikiimages/Persona_Man_Beard.png) | Name: Chris Delphi<br/><br/>Role: Tester for Metal Market Trading<br/><br/> "_I want to generate a data set of test cases to prove a &nbsp; &nbsp; &nbsp; &nbsp; <br/> system's validation capability_" |
|----------------------------------|:----------------------------------------|
| **Using Product Functionality**  | `WEB UI` `GENERATOR`                    |
| **JSON Profile Source**          | `WEB UI` `MANUAL` `3RD PARTY TRANSFORM` |
| **Output**                       | Data `MATCHING` and `VIOLATING` Profile |
| **As Input For**                 | System validation capability testing    |

<BR/>

| ![](https://github.com/ScottLogic/data-engineering-generator/blob/master/wikiimages/Persona_Woman_Big_Hair.png) | Name: Isabella Triest<br/><br/>Role: Performance/Load Tester for Rarinson Graphic Cards<br/><br/> "_I want to Load test my system with an arbitrarily large <br/> input data set to test non-functional requirements_"|
|----------------------------------|:----------------------------------------|
| **Using Product Functionality**  | `WEB UI` `GENERATOR`                    |
| **JSON Profile Source**          | `WEB UI` `MANUAL` `3RD PARTY TRANSFORM` |
| **Output**                       | Data `MATCHING` Profile                 |
| **As Input For**                 | System performance/load testing         |

<BR/>

| ![](https://github.com/ScottLogic/data-engineering-generator/blob/master/wikiimages/Persona_Woman_Red_Hair.png) | Name: Natalie Hellmans<br/><br/>Role: Sales Person for Dansun Dry Goods<br/><br/> "_I want sample data to document our API responses &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <BR/> allowing format to be confirmed by existing users or <BR/> potential users in the sales pipeline_"|
|----------------------------------|:----------------------------------------|
| **Using Product Functionality**  | `PROFILER` `WEB UI` `GENERATOR`         |
| **JSON Profile Source**          | `PROFILER` `WEB UI` `MANUAL` `3RD PARTY TRANSFORM` |
| **Output**                       | Data `MATCHING` Profile                 |
| **As Input For**                 | Public facing API, for documenting mock response data <BR/> and sales pipeline samples for potential client users. |

<BR/>

| ![](https://github.com/ScottLogic/data-engineering-generator/blob/master/wikiimages/Persona_Woman_Glasses.png) | Name: Susan Gurr<br/><br/>Role: Developer at Atrium Financial Services<br/><br/> "_I want sample data I can return from a non-production &nbsp; &nbsp; <br/> version of an  API_"|
|----------------------------------|:----------------------------------------|
| **Using Product Functionality**  | `WEB UI` `GENERATOR`         |
| **JSON Profile Source**          | `WEB UI` `MANUAL` `3RD PARTY TRANSFORM` |
| **Output**                       | Data `MATCHING` Profile                 |
| **As Input For**                 | Variety of mock responses for API method calls. |

<BR/>

| ![](https://github.com/ScottLogic/data-engineering-generator/blob/master/wikiimages/Persona_Man_Chinstrap_Beard.png) | Name: Trevor Isieke<br/><br/>Role: Analyst Developer for Premium Market Insights<br/><br/> "_I want to validate data against known third party <br/> specifications_"|
|----------------------------------|:----------------------------------------|
| **Using Product Functionality**  | `WEB UI` `GENERATOR` `VALIDATOR`        |
| **JSON Profile Source**          | `WEB UI` `MANUAL` `3RD PARTY TRANSFORM` |
| **Output**                       | Data `MATCHING` Profile `RULES` only. No interest in `TRENDS` |
| **As Input For**                 | System testing using third party aggregated data in specific <br/> formats. |

<BR/>

| ![](https://github.com/ScottLogic/data-engineering-generator/blob/master/wikiimages/Persona_Man_Dodgy_Beard.PNG) | Name: Pavel Danse<br/><br/>Role: Tester at Callum End Private Bank<br/><br/> "_I want to generate a combinatorically exhaustive <br/> set of data, for testing an API's robustness for my risk <br/> intolerant bank_"|
|----------------------------------|:----------------------------------------|
| **Using Product Functionality**  | `WEB UI` `GENERATOR` `VALIDATOR`        |
| **JSON Profile Source**          | `WEB UI` `MANUAL` `3RD PARTY TRANSFORM` |
| **Output**                       | Data `MATCHING` Profile, all possible combinations with no <br/> data set size limitation set. |
| **As Input For**                 | Deep Dive Critical System Testing where there is little to no &nbsp; <br/> appetite for risk. |

<BR/>

| ![](https://github.com/ScottLogic/data-engineering-generator/blob/master/wikiimages/Persona_Woman_Black_Hair.png) | Name: Sabine Crest<br/><br/>Role: Tester for Student Results Ltd<br/><br/> "_I want to measure my existing test data's coverage against <br/> the range of possible data_" |
|----------------------------------|:----------------------------------------|
| **Using Product Functionality**  | `PROFILER` `WEB UI` `VALIDATOR`        |
| **JSON Profile Source**          | `WEB UI` `MANUAL` `3RD PARTY TRANSFORM` |
| **Output**                       | Data `MATCHING` Profile, only where there are test coverage <br/> gaps  in existing source data. |
| **As Input For**                 | System Testing where some test data and rules exist, but <br/> there is uncertainty as to whether all test cases are covered. |