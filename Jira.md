# Jira Documentation

A practical reference covering the fundamentals of Jira and everything an engineer should know to work effectively with it.

---

# Overview

## Introduction

Jira is a work management and issue tracking platform developed by Atlassian. It started as a bug tracker and evolved into a flexible system used for software development, IT service management, business workflows, and project tracking in general.

Jira lets teams:

- Capture and organize work as issues
- Plan work using backlogs, sprints, and roadmaps
- Track progress through customizable workflows
- Report on delivery metrics
- Connect work to code, builds, deployments, and documentation
- Automate repetitive process steps

## Core Philosophy

- Everything is an issue: a bug, a story, a task, an epic, or a service request is a unit of work with fields, a status, and a history
- Process is configurable: workflows, fields, screens, and permissions can be adapted to the team
- Visibility is the goal: anyone should be able to see what is being worked on, by whom, and what state it is in
- Traceability matters: work items link to commits, pull requests, builds, releases, and documents

## Jira Product Family

### Jira (Software)

Built for software teams. Provides Scrum and Kanban boards, backlogs, sprints, roadmaps, releases, and development tool integration.

### Jira Service Management

Built for IT, support, and operations teams. Provides request portals, queues, SLAs, incident, problem, and change management, and an asset and configuration database.

### Jira Work Management

Built for business teams such as marketing, HR, and finance. Provides list, board, calendar, and timeline views with simpler configuration. In current Atlassian packaging this is largely folded into the core Jira experience.

### Jira Product Discovery

Built for product managers to collect ideas, prioritize them, and build roadmaps that link to delivery work in Jira.

### Related Atlassian Products

- Confluence: documentation and knowledge base
- Bitbucket: Git hosting and CI/CD
- Trello: lightweight card-based boards
- Compass: developer portal and service catalog
- Atlas: goals and project updates
- Opsgenie and Statuspage: on-call alerting and public status communication

## Deployment Options

### Cloud

- Hosted and maintained by Atlassian
- Automatic upgrades and continuous feature delivery
- Subscription based, per user
- Accessed through a URL such as `yourcompany.atlassian.net`
- Primary focus of new Atlassian development

### Data Center

- Self-hosted on your own infrastructure or private cloud
- Clustered for high availability and scale
- Greater control over upgrades, data residency, and network placement
- Intended for large enterprises with specific compliance or scale needs

### Server

- Older self-hosted offering that has reached end of life
- Organizations still on it should plan migration to Cloud or Data Center

---

# Core Concepts

## Site and Organization

- A site is a Jira instance with its own URL, users, and products
- An organization groups one or more sites under centralized identity, billing, and security management

## Projects

A project is a container for related issues. Each project has its own key, configuration or shared configuration, members, boards, and settings.

### Project Key

- A short uppercase prefix, for example `PAY`, `WEB`, or `INFRA`
- Combined with a sequential number to form an issue key such as `PAY-482`
- Appears in URLs, branch names, commits, and pull requests
- Choose carefully because renaming keys later is possible but disruptive

### Project Types

#### Team-Managed Projects

- Configuration lives inside the project
- Project admins can change issue types, fields, and workflows without a site admin
- Simpler and faster to set up
- Limited sharing of configuration across projects
- Good for autonomous teams

#### Company-Managed Projects

- Configuration is shared through schemes managed by Jira administrators
- Highly customizable and consistent across many projects
- Better suited to enterprise governance and standardized reporting
- More complex to administer

### Project Categories

Projects can be grouped into categories such as Engineering, Marketing, or Internal Tools to simplify filtering and permissions.

## Issues

An issue is the basic unit of work in Jira.

### Anatomy of an Issue

- Key: unique identifier such as `PAY-482`
- Summary: short title
- Description: full details of the work
- Issue type: the kind of work
- Status: the position in the workflow
- Priority: urgency or importance
- Assignee: the person currently responsible
- Reporter: the person who created it
- Labels, components, versions: classification fields
- Dates: created, updated, due, resolved
- Estimates: story points or time tracking fields
- Links: relationships to other issues and external resources
- Attachments: files and screenshots
- Comments: discussion and decisions
- History: a full audit trail of field changes
- Development panel: branches, commits, pull requests, builds, and deployments

### Standard Issue Types

#### Epic

A large body of work that can be broken down into smaller issues. Usually spans multiple sprints.

#### Story

A user-facing requirement written from the perspective of a user or stakeholder.

#### Task

A piece of work that does not need to be framed as a user story, such as a technical chore.

#### Bug

A defect in existing functionality.

#### Subtask

A child of another issue used to break work into smaller pieces. Subtasks cannot exist on their own and cannot have their own subtasks.

#### Spike

A time-boxed investigation. Often implemented as a task with a label or custom type.

### Issue Hierarchy

The default hierarchy is:

- Epic at the top
- Story, Task, and Bug beneath an epic
- Subtask beneath a standard issue

Higher levels above epics, such as Initiative or Theme, are available in higher-tier plans and are commonly used for portfolio-level planning.

### Issue Keys and URLs

- Every issue has a stable URL such as `https://yourcompany.atlassian.net/browse/PAY-482`
- Moving an issue to another project changes the key but the old key continues to redirect

## Fields

### System Fields

Built in and always present, such as summary, description, assignee, reporter, status, resolution, and created date.

### Custom Fields

Created by administrators to capture additional information. Common types include:

- Text field (single line or multi line)
- Number
- Date and date time
- Single select, multi select, radio buttons, checkboxes
- Cascading select
- User picker and group picker
- Labels
- URL
- Version picker and project picker

### Priority

Typical default values:

- Highest
- High
- Medium
- Low
- Lowest

Teams should define what each level means, for example in terms of customer impact or response time.

### Resolution

Indicates why an issue was closed. Common values include Done, Won't Do, Duplicate, Cannot Reproduce, and Declined. An issue with a resolution set is treated as resolved, while an issue with an empty resolution is considered open.

### Labels

Free-form tags used for ad hoc grouping. They are flexible but easily become inconsistent, so agree on naming conventions.

### Components

Structured subdivisions of a project, usually mapped to a service, module, or area of ownership. Components can have a default assignee or component lead, which helps with automatic routing.

### Versions

Used to represent releases.

- Affects version: where a bug was found
- Fix version: where the work will be or was delivered

### Story Points and Estimates

- Story points are a relative measure of effort, complexity, and uncertainty
- Original estimate, remaining estimate, and time spent belong to time tracking

## Workflows

### What a Workflow Is

A workflow defines the lifecycle of an issue as a set of statuses connected by transitions.

### Statuses

A status represents a state, such as To Do, In Progress, In Review, or Done.

### Status Categories

Every status belongs to one of three categories, which Jira uses to drive boards and reports:

- To Do
- In Progress
- Done

### Transitions

A transition moves an issue from one status to another. Transitions can have:

- Conditions: control who can see or perform the transition
- Validators: check input before the transition runs
- Post functions: actions performed after the transition, such as setting a field or triggering an event
- Screens: prompts shown to collect information during the transition, such as a resolution

### Example Engineering Workflow

- To Do
- In Progress
- In Review
- In QA
- Ready for Release
- Done

### Workflow Design Principles

- Keep it as simple as the process allows
- Every status should answer a real question about where work stands
- Avoid statuses that represent waiting for a specific person, because that belongs in assignment
- Prefer one workflow per team style rather than per project
- Make the done state unambiguous

---

# Agile in Jira

## Agile Fundamentals

### Scrum

A framework with fixed-length iterations called sprints, defined roles, and recurring ceremonies.

#### Scrum Roles

- Product Owner: owns the backlog and priorities
- Scrum Master: facilitates the process and removes blockers
- Development Team: delivers the increment

#### Scrum Events

- Sprint planning
- Daily standup
- Sprint review
- Sprint retrospective
- Backlog refinement

### Kanban

A continuous flow method focused on visualizing work, limiting work in progress, and optimizing flow.

#### Kanban Principles

- Visualize the workflow
- Limit work in progress
- Manage flow
- Make policies explicit
- Improve collaboratively

## Boards

A board is a visual representation of issues, built on top of a saved filter.

### Scrum Board

- Contains a backlog and an active sprint view
- Columns map to workflow statuses
- Supports sprint planning, estimation, and sprint reports

### Kanban Board

- Continuous flow without sprints
- Supports work in progress limits per column
- Optional backlog depending on configuration

### Board Configuration

- Filter: defines which issues appear
- Columns and statuses: map workflow statuses to board columns
- Swimlanes: group cards by assignee, epic, query, or story
- Quick filters: toggle common subsets of issues
- Card layout: choose which fields appear on cards
- Card colors: color by priority, issue type, or query
- Estimation: choose story points or time
- Working days and sprint settings

### Work in Progress Limits

Minimum and maximum limits on a column highlight when too much work is in flight. They are a core Kanban tool and also useful in Scrum.

## Backlog

### Purpose

An ordered list of work not yet scheduled. The top items are the most important and best understood.

### Backlog Refinement

- Break epics into stories
- Clarify acceptance criteria
- Estimate
- Reorder by priority and value
- Remove or close stale items

### Definition of Ready

A shared checklist indicating an issue can enter a sprint. Typical items include clear description, acceptance criteria, estimate, and no unresolved blockers.

## Sprints

### Sprint Lifecycle

- Create the sprint
- Add issues from the backlog
- Start the sprint with a name, duration, and goal
- Work through the sprint on the board
- Complete the sprint

### Sprint Goal

A short statement describing what the sprint intends to achieve. It guides trade-off decisions during the sprint.

### Completing a Sprint

- Done issues are counted as completed
- Unfinished issues are moved to the next sprint, back to the backlog, or to a new sprint
- A sprint report is generated

### Definition of Done

A shared standard for when work is truly complete. Common elements include code reviewed, tests passing, documentation updated, deployed to the target environment, and acceptance criteria verified.

## Estimation

### Story Points

- Relative sizing, often using a Fibonacci-like scale such as 1, 2, 3, 5, 8, 13
- Reflect effort, complexity, and risk rather than hours
- Meaningful only within a team and consistent over time

### Time Estimates

- Original estimate in days, hours, or minutes
- Remaining estimate updates as work is logged
- Used for time tracking and capacity planning

### Velocity

The amount of work a team completes per sprint, measured in the team's estimation unit. It is used for forecasting, not as a performance target for individuals.

## Epics and Roadmaps

### Epics

- Group related stories and tasks
- Have their own progress indicator based on child issues
- Should represent a coherent outcome rather than a permanent bucket

### Timeline (Roadmap)

- A Gantt-style view of epics and issues over time
- Shows dependencies, sprints, and releases
- Useful for communicating plans to stakeholders

### Releases

- Group issues by fix version
- Track release progress
- Generate release notes from issues in a version

## Reports

### Scrum Reports

- Sprint report: summary of what was completed, removed, and added
- Burndown chart: remaining work over time within a sprint
- Burnup chart: completed work against total scope
- Velocity chart: committed versus completed per sprint
- Epic report and release report: progress at higher levels
- Sprint retrospective data: insight to inform improvements

### Kanban Reports

- Cumulative flow diagram: volume of work in each status over time, useful for spotting bottlenecks
- Control chart: cycle time and lead time distribution
- Throughput measures: how many issues finish per period

### Key Flow Metrics

- Lead time: from creation or request to completion
- Cycle time: from start of work to completion
- Throughput: number of items completed per time period
- Work in progress: number of items currently active
- Work item age: how long an item has been in progress

---

# Working with Issues Day to Day

## Creating Issues

### Fields to Always Fill

- Clear summary
- Meaningful description
- Correct issue type
- Priority
- Component or team where relevant
- Parent epic or initiative where relevant

### Writing a Good Summary

- Concise and specific
- Describes the outcome or the problem, not the activity
- Searchable by someone who has never seen the work

### Writing a Good Description

A well-structured description often includes:

- Context and background
- Problem or goal
- Scope and non-goals
- Acceptance criteria
- Links to designs, documents, and related issues
- Technical notes or constraints

### Bug Report Template

```text
Summary: Short statement of the failure

Environment: Browser, OS, app version, backend version, region

Steps to reproduce:
- Action one
- Action two
- Action three

Expected result:
What should have happened

Actual result:
What happened instead

Evidence:
Logs, screenshots, request IDs, stack traces

Impact:
Who is affected and how severely

Workaround:
If one exists
```

### User Story Template

```text
As a [type of user]
I want [capability]
So that [benefit]

Acceptance criteria:
- Given [context], when [action], then [outcome]
- Given [context], when [action], then [outcome]
```

### Acceptance Criteria

- Testable and unambiguous
- Written from the perspective of observable behavior
- Cover edge cases and failure paths where important

## Assigning and Ownership

- The assignee is the person currently responsible for moving the issue forward
- Use the reporter field to track who raised it
- Avoid leaving in-progress work unassigned
- Reassign explicitly when handing off

## Updating Status

- Move issues as soon as reality changes, not at the end of the day
- A board that lies is worse than no board
- Add a comment when moving backwards or blocking

## Comments and Collaboration

- Use `@mentions` to notify specific people
- Keep decisions and rationale in comments so they are not lost in chat
- Use internal comments for sensitive discussion in service projects
- Use formatting such as code blocks for logs and snippets

## Linking Issues

### Common Link Types

- Blocks and is blocked by
- Relates to
- Duplicates and is duplicated by
- Clones and is cloned by
- Causes and is caused by

### Remote Links

Issues can link to external resources such as Confluence pages, pull requests, design files, and monitoring dashboards.

### Dependencies

Use blocking links and flagged status to make dependencies visible. Review them in planning and in daily standups.

## Flags and Blockers

- Flag an issue to indicate it is impeded
- Always add a comment explaining the blocker and who can resolve it
- Remove the flag as soon as the blocker is cleared

## Watchers and Voters

- Watchers receive notifications on changes
- Voters indicate interest, commonly used for feature requests

## Time Tracking and Work Logs

- Log time spent against issues if your organization requires it
- Update the remaining estimate to keep reports accurate
- Many teams skip time logging and rely on story points

## Attachments

- Attach screenshots, logs, and recordings
- Prefer links for large files
- Do not attach secrets, credentials, or personal data

## Issue History and Audit

Every change to a field is recorded in the History tab, including who changed it and when. It is useful for debugging process problems and answering questions about when something changed.

## Cloning, Moving, and Converting

- Clone: create a copy of an issue with an optional link back
- Move: change project or issue type, which may require mapping fields and statuses
- Convert: promote a subtask to a standard issue or the reverse

## Bulk Operations

From search results, bulk change can:

- Edit fields on many issues
- Transition issues
- Move issues
- Delete issues
- Watch or stop watching issues

Use bulk operations carefully and review the preview before confirming.

---

# Searching and Filtering

## Quick Search

- Press `/` to focus the search box
- Search by key, text, or recent items

## Issue Navigator

- Access via the Filters menu and the issues search view
- Switch between basic search and JQL
- Save results as filters
- Choose list or detail layout and configure columns

## Jira Query Language

JQL is the structured query language used to search Jira.

### Structure

A JQL query is composed of:

- Field
- Operator
- Value
- Keywords to combine clauses
- Optional ORDER BY

```text
project = PAY AND status = "In Progress" AND assignee = currentUser() ORDER BY priority DESC
```

### Operators

| Operator | Meaning |
|----------|---------|
| `=` | Equals |
| `!=` | Not equals |
| `>` `>=` `<` `<=` | Comparison, mainly for numbers and dates |
| `IN` | Matches any value in a list |
| `NOT IN` | Matches none of the listed values |
| `~` | Contains text (fuzzy text match) |
| `!~` | Does not contain text |
| `IS` | Used with EMPTY or NULL |
| `IS NOT` | Used with EMPTY or NULL |
| `WAS` | Matched a value at some point in history |
| `WAS IN` | Matched any listed value in history |
| `WAS NOT` | Never had the value |
| `CHANGED` | Field changed, optionally with qualifiers |

### Keywords

- `AND`, `OR`, `NOT`
- `EMPTY`, `NULL`
- `ORDER BY` with `ASC` or `DESC`

### Commonly Used Fields

- `project`
- `issuetype`
- `status`
- `statusCategory`
- `assignee`
- `reporter`
- `priority`
- `resolution`
- `labels`
- `component`
- `fixVersion`
- `affectedVersion`
- `sprint`
- `parent`
- `created`
- `updated`
- `resolved`
- `duedate`
- `text`
- `summary`
- `description`
- `comment`

### Functions

| Function | Purpose |
|----------|---------|
| `currentUser()` | The logged-in user |
| `membersOf("group")` | Users in a group |
| `openSprints()` | Sprints currently active |
| `closedSprints()` | Completed sprints |
| `futureSprints()` | Planned sprints |
| `startOfDay()` `endOfDay()` | Day boundaries |
| `startOfWeek()` `endOfWeek()` | Week boundaries |
| `startOfMonth()` `endOfMonth()` | Month boundaries |
| `now()` | Current date and time |
| `releasedVersions()` | Released versions |
| `unreleasedVersions()` | Unreleased versions |
| `earliestUnreleasedVersion()` | Next version to release |

### Relative Dates

Use offsets such as `-7d`, `-2w`, `1M`, or `-1h`.

```text
created >= -7d
updated <= -30d
duedate < now()
```

### Useful Query Examples

My open work:

```text
assignee = currentUser() AND statusCategory != Done ORDER BY priority DESC, updated DESC
```

Current sprint for a project:

```text
project = PAY AND sprint in openSprints()
```

Unassigned high priority bugs:

```text
project = PAY AND issuetype = Bug AND priority in (Highest, High) AND assignee is EMPTY AND resolution is EMPTY
```

Recently created bugs:

```text
issuetype = Bug AND created >= -14d ORDER BY created DESC
```

Stale in-progress work:

```text
status = "In Progress" AND updated <= -7d
```

Issues due this week:

```text
duedate >= startOfWeek() AND duedate <= endOfWeek() AND statusCategory != Done
```

Issues that moved to Done recently:

```text
status changed to Done after -7d
```

Issues that were ever blocked:

```text
status was Blocked
```

Text search:

```text
project = PAY AND text ~ "timeout"
```

Children of an epic:

```text
parent = PAY-100
```

Issues in a release:

```text
fixVersion = "2.4.0" ORDER BY issuetype
```

Without a fix version after resolution:

```text
project = PAY AND resolution is not EMPTY AND fixVersion is EMPTY
```

### JQL Tips

- Quote values that contain spaces
- Prefer IDs or exact names over free text where possible
- Use `statusCategory` rather than listing every done status
- Keep ORDER BY at the end
- Use the autocomplete suggestions in the editor to avoid typos

## Filters

### Saved Filters

- Save any JQL query as a named filter
- Share with users, groups, projects, or everyone
- Subscribe to receive results by email on a schedule
- Boards, dashboards, and automation rules can use filters

### Filter Hygiene

- Use clear names such as `PAY - Open Bugs - Triage`
- Retire filters that are no longer used
- Remember that editing a shared filter affects every board and dashboard using it

## Dashboards

### Purpose

A dashboard is a customizable page of gadgets that summarize filters and reports.

### Common Gadgets

- Filter results
- Pie chart
- Two-dimensional filter statistics
- Created versus resolved chart
- Assigned to me
- Activity stream
- Sprint health
- Average age chart
- Heat map

### Dashboard Practices

- Create team dashboards with a clear purpose
- Prefer a few meaningful gadgets over many
- Base gadgets on shared, well-maintained filters

---

# Development Workflow Integration

## Linking Work to Code

### Branch Naming

Include the issue key so Jira can link the branch automatically.

```text
feature/PAY-482-add-refund-endpoint
bugfix/PAY-517-fix-null-currency
```

### Commit Messages

Start or include the issue key.

```text
PAY-482 Add refund endpoint validation
```

### Pull Requests

- Include the issue key in the title
- Describe the change and link to the issue
- The development panel in Jira shows PR status automatically

## Smart Commits

Smart commits let you act on Jira issues from commit messages.

```text
PAY-482 #comment Implemented validation for partial refunds
PAY-482 #time 2h 30m Wrote unit tests
PAY-482 #in-progress
PAY-482 #done
```

Notes:

- Transition commands use the transition name with spaces replaced by hyphens
- The committer email must match a Jira user
- Requires the repository integration to have smart commits enabled

## Source Control Integrations

- Bitbucket Cloud and Data Center
- GitHub and GitHub Enterprise through the Jira app
- GitLab through the Jira integration
- Other Git hosts through apps or API-based integration

## Build and Deployment Tracking

- Jira can display build status and deployments on issues
- CI/CD tools such as Bitbucket Pipelines, GitHub Actions, Jenkins, CircleCI, and others can send build and deployment information
- Deployment data supports release tracking and DORA-style metrics

## Feature Flags and Observability

Jira can surface feature flag and monitoring links against issues through integrations, which helps connect delivery to production behavior.

## Releases and Versions

### Release Management Steps

- Create a version
- Assign issues using the fix version field
- Track progress on the release page
- Release the version, optionally moving unfinished issues
- Generate release notes

### Release Hygiene

- Do not mark a version released with open issues unless intentional
- Use consistent version naming such as semantic versioning

## Confluence Integration

- Link issues to Confluence pages
- Embed Jira issues and queries in Confluence pages
- Create Confluence pages from Jira, such as requirements and retrospectives
- Use Confluence for long-lived documentation and Jira for tracking work

---

# Automation

## Overview

Jira Automation is a no-code rule engine that reduces manual work. Rules are made of a trigger, optional conditions, and actions.

## Rule Anatomy

### Trigger

The event that starts the rule, for example:

- Issue created
- Issue transitioned
- Field value changed
- Scheduled
- Manual trigger
- Incoming webhook
- Pull request created or merged
- Sprint started or completed

### Condition

Narrows when the rule continues. Examples include issue fields condition, JQL condition, user condition, and if/else blocks.

### Branch

Applies actions to related issues such as parent, sub-tasks, linked issues, or issues found by JQL.

### Action

What the rule does, for example:

- Edit issue fields
- Transition issue
- Assign issue
- Add comment
- Create issue or sub-task
- Send email
- Send Slack or Microsoft Teams message
- Send web request
- Log work
- Create a version

## Smart Values

Smart values are placeholders resolved at runtime.

```text
{{issue.key}}
{{issue.summary}}
{{issue.assignee.displayName}}
{{issue.status.name}}
{{issue.fields.priority.name}}
{{now.plusDays(3)}}
{{triggerIssue.key}}
```

## Common Automation Examples

### Auto-Assign by Component

- Trigger: issue created
- Condition: component equals a specific value
- Action: assign to the component lead

### Close Parent When All Subtasks Are Done

- Trigger: issue transitioned to Done
- Condition: issue is a subtask and all siblings are Done
- Action: transition parent to Done

### Stale Issue Reminder

- Trigger: scheduled daily
- Branch: issues found by JQL such as `status = "In Progress" AND updated <= -5d`
- Action: comment and notify the assignee

### Notify Slack on Critical Bug

- Trigger: issue created
- Condition: issue type is Bug and priority is Highest
- Action: send a message to a Slack channel

### Sync Sprint Completion

- Trigger: sprint completed
- Action: create a summary issue or post a report to a channel

## Automation Best Practices

- Name rules clearly and describe their purpose
- Keep rules small and single-purpose
- Prevent loops by checking whether the rule can trigger itself
- Test with the rule audit log
- Review usage limits for your plan
- Assign an owner to each rule

---

# Permissions and Security

## Access Model

Jira controls access through a layered system of users, groups, roles, and schemes.

### Users and Groups

- Users are individual accounts
- Groups are collections of users
- Prefer assigning permissions to groups or roles instead of individuals

### Project Roles

Roles such as Administrator, Developer, and Viewer are mapped to permissions in each project, allowing the same role name to mean different people in different projects.

### Global Permissions

Control site-wide capabilities such as administering Jira, creating shared filters, bulk changes, and browsing users.

## Permission Schemes

A permission scheme assigns project permissions to users, groups, roles, or special entities.

### Typical Project Permissions

- Browse projects
- Create issues
- Edit issues
- Assign issues
- Transition issues
- Resolve issues
- Close issues
- Delete issues
- Add comments and edit comments
- Manage sprints
- Administer projects

### Special Entities

- Project lead
- Current assignee
- Reporter
- Component lead
- Any logged-in user

## Issue Security

Issue security schemes and levels restrict who can see specific issues within a project. They are useful for sensitive work such as security vulnerabilities or HR cases.

## Notifications

### Notification Schemes

Define who is notified for each event such as issue created, updated, commented, assigned, or resolved.

### Personal Notification Settings

- Users can control notifications for their own activity
- Use watching selectively to reduce noise

## Security Practices

- Apply least privilege
- Enforce single sign-on and multi-factor authentication through your identity provider
- Review group membership periodically
- Use API tokens instead of passwords for scripts and rotate them regularly
- Avoid storing secrets in descriptions, comments, or attachments
- Audit apps and their granted scopes
- Review the audit log for sensitive changes

---

# Administration Fundamentals

## Configuration Building Blocks

### Schemes in Company-Managed Projects

- Workflow scheme: maps issue types to workflows
- Issue type scheme: which issue types are available
- Issue type screen scheme: maps issue types to screen schemes
- Screen scheme: maps operations (create, edit, view) to screens
- Field configuration scheme: controls field required status, visibility, and descriptions
- Permission scheme
- Notification scheme
- Issue security scheme

### Screens

Screens define which fields appear when creating, editing, or viewing an issue.

### Field Contexts

A custom field can have different options or defaults depending on project or issue type through contexts.

## Administration Roles

- Organization admin: manages organization-level settings, users, and security
- Site admin: manages products and users on a site
- Jira admin: manages global Jira configuration
- Project admin: manages an individual project

## Governance

- Avoid creating a unique workflow and field set for every project
- Establish naming conventions
- Review and clean up unused custom fields, schemes, and filters
- Keep the number of custom fields manageable to protect performance
- Document the standard process for requesting configuration changes

## Archiving and Deletion

- Archive projects or issues that are no longer active but must be retained
- Deletion is generally permanent, so restrict the permission

## Migration and Import

- Import from CSV for simple cases
- Use the Jira Cloud Migration Assistant to move from Server or Data Center to Cloud
- Validate users, custom fields, apps, and attachments before and after migration

---

# APIs and Extensibility

## REST API

Jira provides a REST API for reading and modifying nearly everything in the product.

### Base URLs

- Cloud: `https://your-domain.atlassian.net/rest/api/3/`
- Agile (boards and sprints): `https://your-domain.atlassian.net/rest/agile/1.0/`

### Authentication

- Basic authentication with account email and an API token for scripts
- OAuth 2.0 (three-legged) for apps acting on behalf of users
- Forge and Connect app authentication for marketplace apps
- Personal access tokens in Data Center

### Common Endpoints

| Purpose | Method and path |
|---------|-----------------|
| Get an issue | `GET /rest/api/3/issue/{issueIdOrKey}` |
| Create an issue | `POST /rest/api/3/issue` |
| Edit an issue | `PUT /rest/api/3/issue/{issueIdOrKey}` |
| Delete an issue | `DELETE /rest/api/3/issue/{issueIdOrKey}` |
| Search with JQL | `GET /rest/api/3/search/jql` |
| Get transitions | `GET /rest/api/3/issue/{issueIdOrKey}/transitions` |
| Perform a transition | `POST /rest/api/3/issue/{issueIdOrKey}/transitions` |
| Add a comment | `POST /rest/api/3/issue/{issueIdOrKey}/comment` |
| Assign an issue | `PUT /rest/api/3/issue/{issueIdOrKey}/assignee` |
| List projects | `GET /rest/api/3/project/search` |
| Get a board's issues | `GET /rest/agile/1.0/board/{boardId}/issue` |
| Get sprint issues | `GET /rest/agile/1.0/sprint/{sprintId}/issue` |

Endpoint details evolve, so always confirm against the current Atlassian developer documentation.

### Example: Get an Issue

```bash
curl --request GET \
  --url "https://your-domain.atlassian.net/rest/api/3/issue/PAY-482" \
  --user "you@example.com:YOUR_API_TOKEN" \
  --header "Accept: application/json"
```

### Example: Create an Issue

```bash
curl --request POST \
  --url "https://your-domain.atlassian.net/rest/api/3/issue" \
  --user "you@example.com:YOUR_API_TOKEN" \
  --header "Accept: application/json" \
  --header "Content-Type: application/json" \
  --data '{
    "fields": {
      "project": { "key": "PAY" },
      "summary": "Refund endpoint returns 500 on partial refund",
      "issuetype": { "name": "Bug" },
      "priority": { "name": "High" },
      "description": {
        "type": "doc",
        "version": 1,
        "content": [
          {
            "type": "paragraph",
            "content": [
              { "type": "text", "text": "Steps to reproduce are attached." }
            ]
          }
        ]
      }
    }
  }'
```

### Example: Search with JQL

```bash
curl --request GET \
  --url "https://your-domain.atlassian.net/rest/api/3/search/jql?jql=project%3DPAY%20AND%20statusCategory!%3DDone&fields=summary,status,assignee" \
  --user "you@example.com:YOUR_API_TOKEN" \
  --header "Accept: application/json"
```

### Example: Transition an Issue

```bash
curl --request POST \
  --url "https://your-domain.atlassian.net/rest/api/3/issue/PAY-482/transitions" \
  --user "you@example.com:YOUR_API_TOKEN" \
  --header "Content-Type: application/json" \
  --data '{ "transition": { "id": "31" } }'
```

Retrieve the available transition IDs first using the transitions endpoint, since IDs differ per workflow.

### API Notes

- Rich text fields in the v3 API use Atlassian Document Format rather than plain strings
- Large result sets use pagination, so follow the pagination tokens or offsets returned
- Respect rate limits and handle HTTP 429 responses with backoff
- Request only the fields you need to reduce payload size

## Webhooks

- Send an HTTP request to an external URL when events occur, such as issue created, updated, or deleted
- Can be configured by admins or registered by apps
- Receivers should verify authenticity, respond quickly, and process asynchronously

## Apps and the Marketplace

- The Atlassian Marketplace hosts thousands of apps for reporting, test management, time tracking, diagrams, and more
- Evaluate apps for security, support, cost, and cloud compatibility
- Remove unused apps to reduce risk and clutter

## Building Apps

### Forge

- Atlassian's hosted app platform
- Serverless functions and UI modules running on Atlassian infrastructure
- Built-in security and permission model

### Connect

- Older framework in which apps are hosted externally and communicate through REST and webhooks
- Atlassian is steering developers toward Forge for new development

## Scripting and Tooling

- Scripts in Python, JavaScript, or Bash calling the REST API
- Official and community client libraries
- ScriptRunner and similar apps for advanced logic, especially on Data Center

---

# Best Practices for Engineers

## Personal Habits

- Keep your issues up to date as the work progresses
- Link every pull request to an issue
- Write comments that future readers can understand without context
- Break down work so that most issues can finish within a few days
- Flag blockers early and loudly
- Close the loop by resolving issues with the correct resolution value
- Treat the board as the single source of truth for status

## Team Practices

- Agree on a definition of ready and a definition of done
- Agree on estimation conventions and priority meanings
- Run regular backlog refinement
- Review the board in standups from right to left, prioritizing finishing over starting
- Limit work in progress
- Review metrics for learning, not blame
- Retire stale issues instead of letting the backlog grow indefinitely

## Writing Effective Issues

- One issue should represent one deliverable outcome
- Include enough information that someone else can pick it up
- Specify acceptance criteria
- Link to related design, discussion, and documentation
- Avoid pasting entire chat threads, summarize instead

## Estimating Responsibly

- Estimate collaboratively
- Re-estimate only when understanding changes materially
- Split anything too large to estimate confidently
- Use spikes for high uncertainty

## Bug Triage

- Reproduce and confirm the report
- Assess severity and impact
- Set priority and assign an owner or component
- Link duplicates and close them
- Record root cause after fixing
- Add regression tests and reference them in the issue

## Incident Follow-Up

- Link incident tickets to follow-up action items
- Track postmortem actions as issues with owners and due dates
- Review overdue actions regularly

## Technical Debt

- Create issues for debt so it is visible and plannable
- Label consistently, for example `tech-debt`
- Reserve a share of each sprint for debt reduction

## Working Across Teams

- Use components or team fields to indicate ownership
- Use issue links for dependencies
- Agree on intake processes, such as a request project or queue, rather than relying on direct messages

---

# Anti-Patterns

## Process Anti-Patterns

- Using Jira as a replacement for communication instead of a record of it
- Status updates only at the end of the sprint
- Dozens of custom statuses that nobody understands
- Tickets with no description or acceptance criteria
- Reopening and mutating closed tickets rather than creating new ones for new work
- Using story points as a productivity measure for individuals
- Letting a backlog grow into the thousands without pruning

## Data Quality Anti-Patterns

- Inconsistent labels with near-duplicate names
- Missing assignees on in-progress work
- Closing issues without a resolution
- Putting several unrelated tasks in one ticket
- Using epics as permanent categories rather than finite outcomes

## Administration Anti-Patterns

- Unique workflow and screen configuration per project without justification
- Excessive custom fields that slow down the instance
- Granting broad admin permissions
- Automation rules with no owner or documentation

---

# Keyboard Shortcuts

Keyboard shortcuts must be enabled in personal settings in some versions. Common examples:

| Shortcut | Action |
|----------|--------|
| `c` | Create an issue |
| `/` | Focus search |
| `.` | Open the operations dialog |
| `e` | Edit the issue |
| `m` | Comment on the issue |
| `a` | Assign the issue |
| `i` | Assign the issue to yourself |
| `l` | Edit labels |
| `g` then `d` | Go to dashboards |
| `g` then `i` | Go to the issue navigator |
| `g` then `b` | Go to boards |

Open the keyboard shortcut help dialog in your instance to see the full and current list.

---

# Troubleshooting

## Cannot See an Issue or Project

- Check that you have Browse permission in the project
- Check issue security level if the project uses it
- Confirm you are logged in to the correct site

## Cannot Transition an Issue

- Verify the workflow allows the transition from the current status
- Check transition conditions, such as role or field requirements
- Look for required fields that must be filled in a transition screen

## Issue Missing from the Board

- The board filter may exclude it
- The status may not be mapped to a board column
- The issue may be in a different project or have a different issue type than the filter allows
- The board may have a sub-filter or quick filter active

## Issue Not Appearing in a Sprint

- Confirm the issue is in the board's project and matches the board filter
- Check that it is not already completed and in a closed sprint

## Smart Commit Not Working

- The committer email must match a Jira user
- The issue key must be correct and exist
- The repository integration must be connected and smart commits enabled
- The transition name must match, with spaces replaced by hyphens

## Development Panel Empty

- Check that the repository is connected to the Jira site
- Verify the issue key appears in the branch name, commit, or pull request
- Ensure the integration has permission to the repository

## Automation Rule Did Not Run

- Review the rule audit log
- Confirm the trigger and conditions were satisfied
- Check that the rule is enabled and actor permissions are sufficient
- Review limits on your plan

## Search Returns Unexpected Results

- Use quotes for values with spaces
- Check the difference between text search with `~` and exact matching with `=`
- Verify the field name, since custom fields may require their name or `cf[id]` form
- Remember that permissions limit what the search can show

---

# Glossary

| Term | Definition |
|------|------------|
| Acceptance criteria | Conditions an issue must satisfy to be accepted as complete |
| Backlog | Ordered list of work not yet scheduled |
| Board | Visual view of issues, based on a filter |
| Burndown | Chart of remaining work over time |
| Component | Subdivision of a project, often tied to ownership |
| Cycle time | Time from work starting to completion |
| Definition of done | Shared quality bar for finished work |
| Epic | Large body of work composed of smaller issues |
| Fix version | Release in which the work is delivered |
| Issue | Basic unit of work in Jira |
| Issue key | Unique identifier, such as `PAY-482` |
| JQL | Jira Query Language |
| Kanban | Continuous flow method with work in progress limits |
| Label | Free-form tag on an issue |
| Lead time | Time from request to completion |
| Resolution | Reason an issue was closed |
| Scrum | Iterative framework using sprints |
| Smart commit | Commit message commands that update Jira issues |
| Sprint | Fixed-length iteration of work |
| Story | Requirement expressed from a user perspective |
| Story points | Relative measure of effort and complexity |
| Subtask | Child unit of work under a standard issue |
| Transition | Movement of an issue between statuses |
| Velocity | Amount of work completed per sprint |
| Workflow | Set of statuses and transitions describing an issue lifecycle |
| WIP limit | Cap on the number of items in a column or in progress |

---

# Quick Reference

## Daily Checklist for Engineers

- Review your assigned issues and the board
- Update statuses to match reality
- Comment on blockers and mention the right people
- Link branches and pull requests using the issue key
- Move completed work through review and into Done
- Log time if required

## Pull Request Checklist

- Issue key in the branch name and PR title
- Description links back to the issue
- Acceptance criteria verified
- Tests added or updated
- Issue moved to the review status

## Done Checklist

- Code merged and deployed to the agreed environment
- Tests passing
- Documentation updated
- Acceptance criteria confirmed
- Resolution set and fix version assigned where applicable

## Useful JQL Snippets

```text
assignee = currentUser() AND statusCategory != Done
project = PAY AND sprint in openSprints() AND statusCategory != Done
reporter = currentUser() AND created >= -30d
issuetype = Bug AND priority in (Highest, High) AND resolution is EMPTY
status changed to "In Review" during (-7d, now())
labels = tech-debt AND statusCategory != Done
```

---

# Further Resources

- Atlassian Support documentation for Jira
- Atlassian Developer documentation for REST APIs, Forge, and webhooks
- Atlassian Community for questions and shared practices
- Atlassian University for training courses
- The Agile Manifesto and the Scrum Guide for process foundations
