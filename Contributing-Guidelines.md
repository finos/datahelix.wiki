This document augments the [CONTRIBUTING.md](https://github.com/ScottLogic/datahelix/blob/master/.github/CONTRIBUTING.md) document in the repository.

## Issues
Issues should be created with:
- A clear objective
- Acceptance criteria (at most 5)
- Links to other related issues, including blockers
- Labels to identify whether it is _blocked_ or _for-discussion_
- Inputs/files required to reproduce or explain the issue 
  - These should be included in-line when shorter than 100 lines, linked to an attachment otherwise 

### Example of a good issue
> ### Description of Problem:
> Description of requirement (the what and why)
> 
> ### Potential Solutions:
> Description of potential solutions (the how)
> 
> ### Acceptance Criteria:
> - [ ] Criteria XX
> - [ ] Criteria YY
> - [ ] Criteria ZZ

### Definition of ready
* Issue will have a defined and limited scope and a clear objective
* Issue will have acceptance criteria
* Issue will not be blocked by any other issues
* Issue is understood, accepted and prioritised by lead developer, at least one (other) developer and at least one tester
   * The impact of the change/s on the product have been considered either for the issue and/or the 'feature' as a whole

### Definition of done
* Code compiles and all automation tests pass
* Issue meets all the recorded acceptance criteria
* Issue has had (unit/integration/cucumber) tests created and/or updated to cover the expected outcome of the changes
* Change/s for the issue have been reviewed by at least one developer or tester
* Any documentation (wiki or repository files) has been updated and/or created regarding the changes as appropriate
* Issues have been raised for additional work/changes, if any is required

## Branching
Branches should be created with the following format:

>   `Id-short-description`

Where
- `Id` is the number of the issue
- `short-description` is a short description of the feature in [kebab-case](https://en.wikipedia.org/wiki/Letter_case#Special_case_styles) (lowercase and hyphenated)

For example

>  `123-feature-abcd`

Branches should be short lived and focused to, ideally, one change at a time. Where multiple changes/issues are referenced, the primary/initial ticket reference should be included in the branch name.

All branches should be merged (non fast forward) to the parent branch, then deleted.

Branches can be rebased by the author if only used by the author. Branches should not be rebased once shared unless all parties are agreed and aware of the rebase event.

Commits should clearly describe the change being applied, ideally one change per commit. See [CONTRIBUTING.md](https://github.com/ScottLogic/datahelix/blob/master/.github/CONTRIBUTING.md#commit-and-pr-messages) for more guidance.

## Pull requests
Pull requests should be created once the author is ready for reviews from other contributors. Each pull request should include the issue number it resolves or relates to in its title.

Pull requests should be closed or merged promptly. Branches should be deleted as the pull request is merged. If the pull request is closed the branch should be deleted if the changes are refused or being discarded for any reason.

Pull requests should be reviewed for correctness, quality, and performance considerations, see responsibilities below. The solution should be built and all tests should be run, if either fails in part or in whole the PR should not be merged until the issues are resolved.

The description should mention:
- A description of what the purpose of the changes are
- At a conceptual level what has been changed
- What tests or other quality aspects have been reviewed and addressed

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
> #### Quality / Acceptance criteria review
> - [x] Scenario XX, tests created
> - [x] Scenario YY, tests updated
> - [ ] Scenario ZZ, tested manually

* The original contributor should request relevant other contributors for review
* The pull request should NOT be assigned to anyone
* The pull request must be approved by at least one other contributor AND successfully build and pass ALL tests before it can be merged
* The pull request should detail which acceptance criteria haven't been met and why (e.g. coming in a later pull-request, or tested manually, etc.)
* Reviewers must review the acceptance criteria on the original ticket
* The original contributor should address any review comments and re-request a review if further changes are made
* The original contributor is responsible for handling any merge conflicts
* The original contributor is responsible for merging the pull request, deleting the branch and ensuring the issue is closed
* Pull requests should not be added to the kanban board
* Pull requests must mention which issue/s are being resolved or have triggered the change

## Workflow
Tickets should follow the following process:
1. Issue created with as much detail as possible - see [[Submitting Bugs and Suggestions]]
1. Issue reviewed as part of the backlog review, a priority (or other category) will be assigned - see below
   * If required further investigation (requires-triage) or discussion (for-discussion) will be undertaken
   * Issues will be added to the "Not ready" column if added to the kanban board, pending review of readiness
   * Once reviewed with the team the ready label will be added if the team agrees [it is ready to be worked on](#definition-of-ready), otherwise it will be either closed or scheduled for further review
1. Issue brought into kanban backlog - see https://github.com/ScottLogic/datahelix/projects
1. Issue is picked-up by a contributor and resolved, tests are added/updated, etc. pull-request is created
   * Issue is moved to the "Review" column when a pull request is raised that will complete the task
1. Pull request is reviewed, tested and quality reviewed, if accepted pull-request is merged, branch deleted and issue is closed. See pull request details above. The [definition of done](#definition-of-ready) should be considered when reviewing changes

New issues may be created to address out-of-scope changes identified during the processing of the original issue, these should follow the above guidelines.

## Categorisation and Prioritisation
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
| has-acceptance-criteria | This issue has a clear explanation of its acceptance criteria, the issue can be picked-up, it shouldn't be picked-up until it has acceptance criteria assigned and agreed. |
| ready | During team review the it was agreed that this issue is ready to be worked on, according to the [definition of ready](https://github.com/ScottLogic/datahelix/wiki/Contributing-Guidelines#definition-of-ready) |

Issues can have the medium-priority label and one other priority label to provide a greater detail on the importance of the issue (i.e. medium-priority & low-priority implies that its more important than a low-priority ticket).

## Responsibilities
All contributors have the following responsibilities when making any change:
* To ensure changes are verified, ideally with automated tests to assert correct behaviour and prevent regression
* To create (if appropriate) or update existing documentation related to how the product has changed
* To ensure a high-grade of quality in the implementation, performance and usability of the product
   * By adopting design patterns where appropriate
   * By clearly laying out and naming methods, types and variables
   * By including comments through the code where it is required to clarify the reason for changes or its behaviour
   * By ensuring code changes are focused on the problem/issue at hand, and making focused and detailed tickets
   * By following the practices set out in [CONTRIBUTING.md](https://github.com/ScottLogic/datahelix/blob/master/.github/CONTRIBUTING.md)
   * By being consistent across the tool in the way things are done
   * Ensuring that design decisions are adhered to, including those mentioned in the [FAQs](https://github.com/ScottLogic/datahelix/blob/master/docs/FrequentlyAskedQuestions.md) regarding workarounds
