This document outlines how the team of developers and testers work with the DataHelix project (including all of its products). 

## Key concepts/decisions
* Sprints, when used are not fixed to a single length. It can vary per sprint goal (e.g. if there is investigatory work, or a bug-fix-sprint)
* Sprints should include test and development effort
* GitHub does not (natively) support pointing of tickets, therefore velocity and sprint 'size' can be more difficult to predict and report on
* A sprint will be expressed as a discrete project in GitHub, the project will describe the goals for the project.
* Only one GitHub project (sprint) will be active at any one time
* Kanban will be used (with retrospectives and milestones) where sprints are deemed inappropriate

Projects will be used to demonstrate to external contributors what is being worked on presently within Scott Logic to aid in clarity and help prevent conflicts when merging changes, or in design approaches.

## Meetings

The following meetings will occur as defined:

| Meeting | Purpose | Duration | When | Attendees |
| ---- | ---- | ---- | ---- | ---- |
| **Daily stand-ups** | Review the progress of tickets on the board, identify blocking/concerns early | &lt; 20 minutes | Daily | Developers, Testers |
| **Planning** | Review the recorded issues that should be addressed in the next sprint/kanban-period [including any not completed previously], what the duration should be and what resources are required to complete it. Devise a goal for the sprint/milestone | 1-2 hours | before the sprint/kanban-period starts | Developers, Testers, [optional: Stakeholders]
| **Retrospective** | Review the sprint/kanban-period, what went well, what could be improved, what was and wasn't achieved. Were the goals of the sprint/milestone met | 1-2 hours | last day of the sprint/kanban-period | Developers, Testers |
| **Backlog grooming** | Review the tickets in the backlog, assign a priority, review complexity, ensure correctness, assign milestone/s. Break ticket down if too complex/broad | 2 hours max | monthly | Developers, Testers, [optional: Stakeholders] |

See [[Contributing guidelines]] for additional information about the process of working on tickets.

### Daily stand-ups
This is where the tickets on the board will be reviewed (normally by walking the In progress and Blocked on the board):
* Status of each task in review
* Progress of each task (identifying any blockers)
* Review of number of not-ready tickets, consider whether a meeting should be setup to review them

### Planning
This is where the following will be assessed and produced:
* Consideration and agreement of the goal for the next period
* Consideration of the tasks required to achieve the goal
* Consideration and agreement of the period required to achieve the goal
* Reconsideration of the goal or duration as appropriate for the other to be achieved
* Project in GitHub created, tickets assigned to the project

### Retrospective
This is the activity where the current sprint/milestone is reviewed, things that went well are identified, and areas for improvement are identified and discussed. Everyone should be given equal say and no area for improvement should be discarded. Actions given areas for improvement should be considered on their merit and assigned an appropriate priority.

* Actions from retrospectives should be created as issues within GitHub for action given the appropriate priority

### Backlog grooming
This is where all tasks that are not on an active board are reviewed and either:
* **Closed** if the issue/request is no longer valid - with some explanation
* **Split** into smaller parts (if simple to achieve in the meeting)
* **Assigned** to someone for further investigation, clarification or to be split into smaller parts
* **Prioritised** and complexity 'score' (High, Medium, Low or combination thereof)

Tasks should be analysed in the following order given the time available:
1. Tasks with **no priority** assigned (new tasks)
1. Tasks with the **high priority** assigned (re-review the priority for them)
1. Tasks with the **high&medium priority** assigned (re-review the priority for them)
1. Tasks with the **medium priority** assigned (re-review the priority for them)
1. Tasks with the **medium&low priority** assigned (re-review the priority for them)
1. Tasks with the **low priority** assigned (re-review the priority for them)

Each task should be reviewed for at most 5 minutes, if it takes longer then either:
* A specific meeting should be scheduled to discuss, OR
* A person should be assigned to split and/or further clarify the task at hand

## The kanban board
The kanban board will have a number of columns with the purposes described below:

| | Not ready | Ready | In progress | Review | Done |
| ---- | ---- | ---- | ---- | ---- | ---- |
| Description | Tickets that are considered in-scope for the milestone but are not ready, according to the [definition of ready](https://github.com/ScottLogic/datahelix/wiki/Contributing-Guidelines#definition-of-ready) | Tickets that are ready to be picked up, according to the [definition of ready](https://github.com/ScottLogic/datahelix/wiki/Contributing-Guidelines#definition-of-ready) | Tickets that are currently in progress | Tickets that are complete but require peer review | Tickets that have been completed, according to the [definition of done](https://github.com/ScottLogic/datahelix/wiki/Contributing-Guidelines#definition-of-done) |
| Maximum | 6 | 15 | | 5 | |
| Notes | | All tickets should have _ready_ label | | | |