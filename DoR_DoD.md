# Definition of Ready and Definition of Done

## Definition of Ready (DoR)

A user story may move from the backlog into `To Do` only when all applicable checks pass:

- [ ] The story has one clear user, goal, and value statement in the agreed format.
- [ ] The scope and business value are understood, and a product representative has prioritized it.
- [ ] Acceptance criteria are written in testable Given-When-Then language and cover normal behavior and important failure cases.
- [ ] Dependencies, affected roles, required data, and external services are identified; blocking dependencies are resolved or scheduled.
- [ ] Any required screen flow, field definitions, or content rules are available to the team.
- [ ] The team has estimated the work and agrees that it can be completed within an iteration.
- [ ] Privacy, authorization, and security considerations have been reviewed for the story.

## Definition of Done (DoD)

A user story is complete only when all applicable checks pass:

- [ ] The implementation satisfies every approved acceptance criterion.
- [ ] Code is reviewed and merged into the shared branch.
- [ ] Unit and integration tests pass; acceptance checks pass for the story's normal and edge cases.
- [ ] Role permissions, input validation, and privacy protections behave as specified.
- [ ] Relevant accessibility and supported-browser checks are complete.
- [ ] No unresolved critical or high-severity defect remains; any accepted lower-severity issue is recorded.
- [ ] User and technical documentation are updated where the change affects them.
- [ ] The build is deployed to the test environment, passes a smoke check, and is accepted by the product representative.

