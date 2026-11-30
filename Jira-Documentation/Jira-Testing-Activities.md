# Jira Testing Activities – SauceDemo QA Testing

## Project setup
- **Jira project / space:** SauceDemo QA Testing
- **Project key:** `SAUCEQA`
- **Workflow statuses practised:** To Do, In Progress, In Review, Done
- **Work item types used:** Bug, Task, and subtasks

## Work items documented
| Key | Type | Summary / purpose |
|---|---|---|
| SAUCEQA-1 | Bug | Simulated Remove from Cart defect for Jira workflow practice |
| SAUCEQA-2 | Task | Perform regression testing on the shopping cart module |
| SAUCEQA-3 | Subtask | Verify Add to Cart functionality |
| SAUCEQA-4 | Subtask | Verify Cart Details |
| SAUCEQA-5 | Subtask | Verify Remove from Cart functionality |
| SAUCEQA-6 | Subtask | Verify Cart Functionality During Checkout |
| SAUCEQA-7 | Task | Execute manual test cases for SauceDemo application |

All seven work items were moved to Done during the practice workflow. The simulated nature of `SAUCEQA-1` was clarified in its issue comments.

## Jira skills practised
- Creating and updating work items
- Adding descriptions, comments, labels, and priorities
- Creating subtasks and linking related work items
- Moving work items through workflow statuses
- Attaching the Excel testing workbook
- Creating a dashboard with status, priority, all-work, activity, and custom chart widgets
- Running JQL queries and saving reusable filters

## Examples of JQL queries practised

```jql
project = SAUCEQA AND issuetype = Bug
project = SAUCEQA AND status = Done
project = SAUCEQA AND priority = High
project = SAUCEQA AND resolution = Done
project = SAUCEQA AND assignee IS EMPTY
project = SAUCEQA AND issuetype in subtaskIssueTypes()
project = SAUCEQA AND reporter = currentUser()
project = SAUCEQA ORDER BY created DESC
project = SAUCEQA AND summary ~ "cart"
project = SAUCEQA AND labels = "manual-testing"
project = SAUCEQA AND updated >= -7d
project = SAUCEQA AND status != Done
```

## Saved filters
The following saved filters were created and verified during practice:
- SauceDemo – Bug Tracking
- SauceDemo – Completed Work
- SauceDemo – High Priority Issues
- SauceDemo – Resolved Bugs
- SauceDemo – High Priority Bugs
- SauceDemo – Recently Created Bugs
- SauceDemo – Unassigned Work Items

A personal subscription was also created for the Bug Tracking filter.

## Evidence
Add genuine screenshots of the Jira project, work items, dashboard, saved filters, and subscription in the `Screenshots/` folder if you want visual evidence in the public repository. Hide personal email addresses or other private account information before publishing.
