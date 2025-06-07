## UX Design

When it is required to do design tasks, an issue is created in [YDB UI](https://github.com/ydb-platform/ydb-embedded-ui/issues) repo. Issues are labeled with [area/design](https://github.com/ydb-platform/ydb-embedded-ui/issues?q=is%3Aissue%20state%3Aopen%20label%3Aarea%2Fdesign) label.

Design issues are assigned to an iteration in [YDB UI](https://github.com/orgs/ydb-platform/projects/24) project and are discussed during regular daily meetings.

When prototypes are agreed to be good and the design effort is considered to be over, design issue is moved to `Done` column in YDB UI project and is linked with issues for development, assigned to YDB UI project.

When development is done, assignee of design issue reviews the result on UI test environment. 

In order to track design issues ready for review they are added to [YDB UI UX](https://github.com/orgs/ydb-platform/projects/64/views/1) project. This project has columns:

- ToDo – design issues, that are waiting to be done;
- In Progress – design issues in work;
- Ready for dev – issues that are finished from design point of view;
- Design Review – developers who were implementing feature and have done their tasks move linked design issue to Design Review column on [YDB UI UX] project board;
- Done – issues that were reviewed and all found improvements were implemented

In case some development tickets are created as a result of design review, linked design issue is moved to In Progress.

[YDB UI UX](https://github.com/orgs/ydb-platform/projects/64/views/1) project is reviewed during our weekly design review meeting.

## Development

### Roadmap planning

Once a quarter we have a whole roadmap review session with ydb team. Frequently as a result of this meeting we alter [public roadmap](https://github.com/ydb-platform/ydb-embedded-ui/blob/main/ROADMAP.md).

### Weekly

1. Team uses sprints for planning. Every sprint results in a [release](https://github.com/ydb-platform/ydb-embedded-ui/releases).
2. Every week we have one 1-hour meeting internally to discuss current issues and design future tasks.
3. Every week we have one half-hour meeting as a demo for users.

### Daily

Every day team has a half-hour sync similar to daily scrum or stand-up meeting.

### Issue estimation

Team uses t-shirts for estimation.

* [size/s](https://github.com/ydb-platform/ydb-embedded-ui/issues?q=is%3Aissue%20state%3Aopen%20label%3Asize%2Fs) – The minimal change that requires neither development nor test revisions. For example, updating text, refreshing an image, or removing unnecessary code.
* [size/m](https://github.com/ydb-platform/ydb-embedded-ui/issues?q=is%3Aissue%20state%3Aopen%20label%3Asize%2Fm) – The smallest development task. This estimate is assigned to clear tasks that involve modifying one component and its tests. Definitely merged and deployed in one sprint. It's supposed that two such tasks are doable by one developer in a sprint.
* [size/l](https://github.com/ydb-platform/ydb-embedded-ui/issues?q=is%3Aissue%20state%3Aopen%20label%3Asize%2Fl) – A complex development task that may involve modifications in multiple components or in the logic of backend interactions. Typically, it's possible to complete 1 such task in a sprint.
* [size/xl](https://github.com/ydb-platform/ydb-embedded-ui/issues?q=is%3Aissue%20state%3Aopen%20label%3Asize%2Fxl) – An unclear task that obviously hides some complexities; it is not clear at the beginning how to proceed. Usually, it's not possible to complete such a task within a sprint.

### Epic estimation

We use RICE for [roadmap estimation](roadmap-estimation)