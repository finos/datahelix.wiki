# This document is a work in progress

## Branching
Branches should be created with the following format:

>   `IssueId-ShortDescription`

Where
- `Id` is the number of the issue
- `ShortDescription` is a short description of the feature

For example

>  `123-feature-abcd`

Branches should be short lived and focused to, ideally, one change at a time. Where multiple changes/issues are referenced, the primary/initial ticket reference should be included in the branch name.

All branches should be merged (non fast forward) to the parent branch, then deleted.

Branches can be rebased by the author if only used by the author. Branches should not be rebased once shared unless all parties are agreed and aware of the rebase event.

## Pull requests
Pull requests should be created once the author is ready for reviews from other contributors.

Pull requests should be closed or merged promptly. Branches should be deleted as the pull request is merged. If the pull request is closed the branch should be deleted if the changes are refused or being discarded for any reason.

Pull requests should be reviewed for correctness, quality, and performance considerations. The solution should be built and all tests should be run, if either fails in part or in whole the PR should not be merged until the issues are resolved.

The description should mention:
- A description of what the purpose of the changes are
- At a conceptual level what has been changed
- What tests or other quality aspects have been reviewed and addressed
- Which issue/s are being resolved or are related to the changes.

A good example is:

> #### Description
> Update generator to do XXX
> 
> #### Changes
> Refactored XXX
> Introduced YYY
> Changed ZZZ to behave differently
> 
> #### Issues
> Resolves #123
> Relates to #456
> 
> #### Quality review
> - [x] Scenario XX, tests created
> - [x] Scenario YY, tested manually
> - [ ] Scenario YY

## Issues
All issues are recorded in the [GitHub issues log](https://github.com/ScottLogic/datahelix/issues), each issue should adhere by the instructions in the [[Submitting Bugs and Suggestions]] page.

Issues will be categorised as follows:

| label | meaning |
| ---- | ---- |
| bug | Something is supposed to work given the documentation, or did work, and now doesn't |
| enhancement | Some changes that would improve the usability, functionality or appeal of the product |
| refactoring | Some changes to improve the quality of the codebase, for maintainability or future features |
| ux | Some changes to improve the user experience when using or understanding the product |

In addition the following labels will be used to clarify the importance or status of the issue:

| label | meaning |
| ---- | ---- |
| blocked | Work cannot progress on this ticket at present, something else must be completed first |
| duplicate | This issue is identical to another issue, the tickets will be referenced and this one should be closed |
| for-discussion | This issue requires discussion before it can be moved on, it may be closed as part of the discussion |
| high-priority | During backlog review it was decided this issue should be addressed ASAP |
| medium-priority | During backlog review it was decided this issue should be addressed soon |
| low-priority | During backlog review it was decided this issue should be addressed when time allows |
| requires-triage | During backlog review it was difficult to understand or prioritise the issue and further information is required, i.e. proving the issue is still relevant |

Issues can have the medium-priority label and one other priority label to provide a greater detail on the importance of the issue (i.e. medium-priority & low-priority implies that its more important than a low-priority ticket).

## Workflow
## Responsibilities
TODO: testing/verifying/quality of outcome
TODO: updating documentation
TODO: quality of codebase