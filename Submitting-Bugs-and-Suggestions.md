The DataHelix Project tracks issues and feature requests using the [GitHub issue tracker](https://github.com/ScottLogic/datahelix/issues) for the repository. 

### Before Submitting an Issue
First, please do a search in [open issues](https://github.com/ScottLogic/datahelix/issues) to see if the issue or feature request has already been filed. Use this [#TODO query] to search for the most popular feature requests.

If you find your issue already exists, make relevant comments and add your "+1" comment.

If you cannot find an existing issue that describes your bug or feature, submit an issue using the guidelines below.

## Writing Good Bug Reports and Feature Requests

File a single issue per problem and feature request.

* Do not enumerate multiple bugs or feature requests in the same issue.
* Do not add your issue as a comment to an existing issue unless it's for the identical input. Many issues look similar, but have different causes.

The more information you can provide, the more likely someone will be successful reproducing the issue and finding a fix. 

Please include the **Version of project** with each issue. 

* Reproducible steps (1... 2... 3...) and what you expected versus what you actually saw. 
* Images, animations, or a link to a video. Note that images and animations illustrate repro-steps but *do not* replace them.
* A code snippet that demonstrates the issue or a link to a code repository we can easily pull down onto our machine to recreate the issue. 

> **Note:** Because we need to copy and paste the code snippet, including a code snippet as a media file (i.e. .gif) is not sufficient. 

* Errors in the Dev Tools Console (Help | Toggle Developer Tools)

Please remember to do the following:

* Search the issue repository to see if there exists a duplicate. 
* Simplify your code around the issue so we can better isolate the problem. 

Don't feel bad if we can't reproduce the issue and ask for more information!

## Contributing Fixes
If you are interested in fixing issues and contributing directly to the code base, please see the document [[How to Contribute]].

## Categorisation of 'epics'
An agile epic is a body of work that can be broken down into specific tasks (called “stories,” or “user stories”) based on the needs/requests of customers or end users. [Atlassian](https://www.atlassian.com/agile/project-management/epics)

### Criteria for epics
Issues can be categorised as epics if they meet the following criteria:
- [ ] Change/s is related to a single 'feature' or improvement but is divided into 2+ issues for completion
- [ ] ?

Changes to documentation, introduction/amendment of tests are all considered requirements of each epic-issue, not the epic itself. Each epic-issue should address these points as appropriate as per the [Definition of done](https://github.com/ScottLogic/datahelix/wiki/Contributing-Guidelines#definition-of-done)

### Categorisation
GitHub doesn't support describing grouping of issues together. 
At present the following processes (both together) are being used to identify and group epic's together. One or more may be retired after a trial period - starting 26/02/2019.

For the 'epic' issue
- Attach the 'epic' label
- Attach a custom label (starting with `epic:`) describing the epic, e.g. **epic:json-schema**
- Ensure the summary describes the feature or goal of the epic

For all 'child' tasks
- Attach the custom epic-label, e.g. **epic:json-schema**
- Include the issue reference for the epic in the issue subject, e.g. **35- Validate profile against schema**

