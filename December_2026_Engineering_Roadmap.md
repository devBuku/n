# December 2026 Engineering Roadmap

> **Main objective:** Build, understand, test, deploy, and document
> Pulse Check and Excalidraw. By December 31, be able to explain the
> important engineering decisions, implementation details, failure
> modes, and deployment process of both projects.

**Planning window:** December 4--31, 2026\
**Working principle:** Understand → Design → Implement → Test → Debug →
Document.

------------------------------------------------------------------------

## 1. December priorities

### P0 --- Must finish

-   [ ] Complete and deploy a usable Excalidraw clone.
-   [ ] Complete and deploy a usable Pulse Check MVP.
-   [ ] Add meaningful automated tests for critical workflows.
-   [ ] Complete the Codecrafters Redis challenge before December 31.
-   [ ] Write project READMEs and architecture documentation.
-   [ ] Prepare accurate resume descriptions and interview explanations.
- Portfolio with proper details (please do not skip these)


### P1 --- Important

-   [ ] Watch the Codewise microservices video and relate it to Pulse
    Check.
-   [ ] Watch the relevant Harkirat Redis and deployment videos.
-   [ ] Document important architecture decisions (ADRs).
-   [ ] Test production deployments and failure scenarios.

### P2 --- Only if P0 is on track

-   [ ] Add advanced features.
-   [ ] Optimize performance without evidence of a bottleneck.
-   [ ] Extract additional microservices.
-   [ ] Implement complex distributed-system patterns.

**Priority rule:** A reliable, tested, deployed MVP is more valuable
than an unfinished application with many advanced features.

------------------------------------------------------------------------

## 2. Weekly roadmap

## Week 1 --- December 4--8: Testing foundations

**Primary outcome:** Be able to write and run automated tests for
important application behavior instead of repeatedly testing everything
manually through Postman or the browser.

### Learn

-   [ ] Unit testing: testing a small unit of logic.
-   [ ] Integration testing: testing how modules or services work
    together.
-   [ ] End-to-end testing: testing a complete user workflow.
-   [ ] Assertions and test structure.
-   [ ] Test setup and teardown.
-   [ ] Mocking and stubbing: when and why to isolate dependencies.
-   [ ] Test databases and test data.
-   [ ] What code coverage measures and what it does not prove.

Use a TypeScript-compatible framework such as Vitest or Jest. Prefer the
framework that fits the existing project tooling; do not waste time
switching tools without a reason.

### Apply to Pulse Check

-   [ ] Test URL validation.
-   [ ] Test website creation rules.
-   [ ] Test authentication middleware.
-   [ ] Test monitoring result processing.
-   [ ] Test timeout and unavailable-website behavior.

### Apply to Excalidraw

-   [ ] Test room creation logic.
-   [ ] Test room authorization.
-   [ ] Test WebSocket message validation.
-   [ ] Test user joining and leaving room logic.

### Week 1 acceptance criteria

-   [ ] Test framework configured.
-   [ ] At least 10 meaningful tests across the projects.
-   [ ] At least one integration test for a real workflow.
-   [ ] Can explain unit vs integration vs end-to-end tests.
-   [ ] Can explain what should be mocked and what should remain real.
-   [ ] Can run the tests with a documented command.

**Definition of done:** I can make a change and run automated tests to
verify important behavior without manually repeating every basic check.

------------------------------------------------------------------------

## Week 2 --- December 9--15: Pulse Check and microservices

**Primary outcome:** A working, tested Pulse Check MVP with a documented
architecture and a clear understanding of its monitoring pipeline.

### Step 1: Understand the existing application

-   [ ] Trace user registration and authentication.
-   [ ] Trace how a user adds a website.
-   [ ] Identify what schedules or initiates monitoring work.
-   [ ] Identify which component performs the HTTP check.
-   [ ] Identify where status and latency results are stored.
-   [ ] Identify how the dashboard retrieves historical results.
-   [ ] Identify how failures and notifications are handled.
-   [ ] Draw the current architecture before changing it.

### Step 2: Complete the core workflow

-   [ ] Authentication works.
-   [ ] Users can add and remove websites.
-   [ ] Monitoring checks execute automatically.
-   [ ] HTTP status and response latency are recorded.
-   [ ] Historical results can be queried.
-   [ ] Dashboard displays useful status and history.
-   [ ] Failure and recovery conditions are handled.
-   [ ] Notifications work for the MVP's supported scenarios.

Prioritize a reliable monitoring pipeline before polishing the
dashboard.

### Step 3: Learn and use Redis deliberately

Understand: - \[ \] What Redis is and how it stores data. - \[ \] Redis
data structures relevant to the project. - \[ \] TTL and key
expiration. - \[ \] Caching and cache invalidation basics. - \[ \]
Queues and job processing concepts. - \[ \] Retry behavior and failure
handling. - \[ \] What happens when Redis is unavailable.

Possible project uses include caching, temporary state, job queues,
retries, or coordination. Choose only the use case that solves a real
problem in the current design. Do not add Redis just to list it on the
resume.

### Step 4: Codewise microservices video

Watch: https://www.youtube.com/watch?v=8qN7rMFsd3g

Do this alongside Pulse Check, after starting testing.

-   [ ] Understand monoliths and microservices.
-   [ ] Understand service boundaries and ownership.
-   [ ] Compare synchronous and asynchronous communication.
-   [ ] Understand message queues.
-   [ ] Understand failure isolation and retries.
-   [ ] Understand service-to-service communication.
-   [ ] Understand the operational costs of distributed systems.
-   [ ] Write an ADR: Should Pulse Check remain a modular monolith or
    separate any components?

Do not convert Pulse Check into microservices merely because the video
discusses them. A modular monolith is a valid architecture.

### Week 2 acceptance criteria

-   [ ] A user can add a website and see monitoring results.
-   [ ] Monitoring runs without manually triggering every check.
-   [ ] Results are stored and shown in the dashboard.
-   [ ] Failure scenarios have been tested.
-   [ ] Redis has a documented, justified purpose if integrated.
-   [ ] Critical Pulse Check workflows have automated tests.
-   [ ] Architecture diagram reflects the actual implementation.
-   [ ] Microservices notes and architecture decision are documented.

**Definition of done:** I can trace a monitoring check from the user's
action through scheduling, execution, result storage, and dashboard
display. I can explain what happens when the check or a dependency
fails.

------------------------------------------------------------------------

## Week 3 --- December 16--22: Excalidraw completion

**Primary outcome:** Complete the independent implementation and
understand the end-to-end real-time collaboration lifecycle.

The AI-generated Git branch is a reference implementation only. Build on
the learning branch independently. Do not merge or copy large chunks
just to finish faster.

### Step 1: Monorepo and backend

-   [ ] Understand the Turborepo workspace configuration.
-   [ ] Understand how applications import shared packages.
-   [ ] Verify TypeScript and lint configuration.
-   [ ] Validate environment variables in the correct packages.
-   [ ] Understand the Prisma database package and client lifecycle.
-   [ ] Verify database models and relationships.
-   [ ] Complete HTTP backend routes and validation.
-   [ ] Complete registration, login, and authentication.
-   [ ] Complete room creation and joining.
-   [ ] Verify room authorization.

### Step 2: WebSocket server

-   [ ] Understand the HTTP Upgrade handshake.
-   [ ] Understand the WebSocket connection lifecycle.
-   [ ] Authenticate connections.
-   [ ] Validate room access before joining.
-   [ ] Maintain room-to-connection/user mappings.
-   [ ] Validate incoming messages.
-   [ ] Broadcast events to the correct room members.
-   [ ] Handle disconnects and cleanup.
-   [ ] Understand what happens when the server restarts.

### Step 3: Real-time synchronization

Test these scenarios: - \[ \] Two users draw simultaneously. - \[ \] A
third user joins an existing room. - \[ \] A user disconnects
unexpectedly. - \[ \] A user reconnects. - \[ \] An unauthorized user
attempts to join. - \[ \] A client sends an invalid message. - \[ \] The
WebSocket server restarts. - \[ \] Room state is loaded or restored as
intended.

Do not rush into CRDTs or operational transformation. First make the
basic collaboration model correct and understand its consistency
limitations.

### Step 4: Frontend completion

-   [ ] Drawing tools work.
-   [ ] Shapes render and can be manipulated.
-   [ ] Canvas interactions work.
-   [ ] Users can create and share rooms.
-   [ ] Real-time changes are visible to collaborators.
-   [ ] Loading and error states are handled.
-   [ ] The core experience works at common screen sizes.

### Week 3 acceptance criteria

-   [ ] Independent implementation is feature-complete for the chosen
    MVP scope.
-   [ ] Two or more users can collaborate in a room.
-   [ ] Authentication and room authorization work.
-   [ ] Disconnect and reconnect behavior is handled.
-   [ ] Room persistence works as designed.
-   [ ] Important HTTP and WebSocket logic has automated tests.
-   [ ] README explains the architecture and setup.
-   [ ] I can explain how a drawing event travels from one browser to
    another.

**Definition of done:** I can trace a drawing event from the frontend,
through the WebSocket server, to other connected clients, and explain
validation, authorization, broadcasting, persistence, and failure
handling.

------------------------------------------------------------------------

## Week 4 --- December 23--27: Deployment and production engineering

**Primary outcome:** Both applications run reliably in production, with
secure configuration and verified user workflows.

### Learn the deployment fundamentals

-   [ ] Linux processes, ports, permissions, and logs.
-   [ ] DNS and domain configuration.
-   [ ] TCP and HTTP request flow.
-   [ ] HTTPS and TLS certificates.
-   [ ] Reverse proxies and why Nginx is used.
-   [ ] Environment variables and secret management.
-   [ ] Process management and restart behavior.
-   [ ] Database migrations in production.
-   [ ] Logging and production debugging.
-   [ ] WebSocket proxy upgrade configuration.
-   [ ] Build and deployment workflow.
-   [ ] Basic rollback and recovery thinking.

### Excalidraw deployment

-   [ ] Deploy Next.js frontend.
-   [ ] Deploy HTTP backend.
-   [ ] Deploy WebSocket backend.
-   [ ] Configure production PostgreSQL.
-   [ ] Configure environment variables and secrets.
-   [ ] Configure reverse proxy.
-   [ ] Enable HTTPS.
-   [ ] Verify WebSocket connections over HTTPS.
-   [ ] Test collaboration from different browsers or devices.
-   [ ] Verify logs and restart behavior.

### Pulse Check deployment

-   [ ] Deploy frontend.
-   [ ] Deploy backend.
-   [ ] Deploy poller/worker if it is a separate process.
-   [ ] Configure Redis securely.
-   [ ] Configure PostgreSQL.
-   [ ] Configure environment variables and secrets.
-   [ ] Verify monitoring works in production.
-   [ ] Verify failure and recovery handling.
-   [ ] Verify notifications for supported scenarios.
-   [ ] Verify worker restart behavior.

Security checklist: - \[ \] Do not expose Redis or PostgreSQL directly
to the public internet. - \[ \] Do not commit secrets. - \[ \] Use
separate development and production configuration. - \[ \] Apply
database migrations intentionally. - \[ \] Verify authentication and
authorization in production.

### Week 4 acceptance criteria

-   [ ] Both applications have public URLs.
-   [ ] HTTPS works.
-   [ ] Excalidraw WebSocket connections work in production.
-   [ ] Production databases are configured.
-   [ ] Pulse Check monitoring continues without manual intervention.
-   [ ] Logs are accessible and useful.
-   [ ] A basic production failure can be diagnosed.
-   [ ] Deployment steps are documented.

**Definition of done:** I can explain how a request reaches each
deployed application, how its services communicate, where data is
stored, and how I would investigate a production failure.

------------------------------------------------------------------------

## December 28--31: Redis, documentation, and resume

**Primary outcome:** Finish the time-limited Redis challenge and turn
both projects into documented, explainable portfolio pieces.

### Codecrafters Redis

Access expires December 31.

-   [ ] Complete the remaining Codecrafters stages.
-   [ ] Understand the RESP protocol.
-   [ ] Understand TCP client connections.
-   [ ] Understand command parsing and responses.
-   [ ] Understand the data structures implemented.
-   [ ] Understand TTL and expiration if included in the challenge.
-   [ ] Understand persistence if included in the challenge.
-   [ ] Document what I implemented and what I learned.

Do not claim to have built Redis itself. Describe the implementation
accurately as a Redis-compatible server or the specific subset supported
by the challenge, if appropriate.

### Harkirat videos

-   [ ] Watch relevant Redis videos.
-   [ ] Watch relevant deployment videos.
-   [ ] Write down concepts that apply to my projects.
-   [ ] Apply only changes that solve a real problem or improve
    reliability.

### Documentation for both projects

Each project should have: - \[ \] Clear project overview and problem
statement. - \[ \] Feature list. - \[ \] Tech stack with actual usage. -
\[ \] Architecture diagram. - \[ \] Database schema or ER diagram. - \[
\] API documentation or endpoint overview. - \[ \] Local setup
instructions. - \[ \] Environment variable documentation without
secrets. - \[ \] Test instructions. - \[ \] Deployment instructions. -
\[ \] Screenshots and deployed URL. - \[ \] Known limitations and future
improvements.

### Resume and interview preparation

-   [ ] Write accurate resume descriptions for both projects.
-   [ ] Include measurable claims only when actually measured.
-   [ ] Prepare a two-minute explanation of each project.
-   [ ] Prepare an end-to-end architecture explanation.
-   [ ] Prepare to explain the hardest bug in each project.
-   [ ] Prepare to explain one important trade-off in each project.
-   [ ] Practice answering questions without looking at the code.

### Final acceptance criteria

-   [ ] Codecrafters Redis challenge completed.
-   [ ] Both project READMEs are presentable.
-   [ ] Architecture diagrams are accurate.
-   [ ] Deployment documentation is usable.
-   [ ] Resume descriptions are truthful and specific.
-   [ ] I can explain both projects end to end.

------------------------------------------------------------------------

## 3. Definition of Done: Project acceptance criteria

A project is not complete merely because it runs on my machine. Evaluate
it in four dimensions.

### Excalidraw

**Functional** - \[ \] Users can register and log in. - \[ \] Users can
create and join rooms. - \[ \] Users can share room links. - \[ \] Users
can draw and manipulate the supported shapes. - \[ \] Multiple users can
collaborate. - \[ \] Changes synchronize between connected users. - \[
\] Room data is persisted. - \[ \] Disconnections are handled
gracefully.

**Engineering** - \[ \] HTTP and WebSocket inputs are validated. - \[ \]
Authentication and room authorization are enforced. - \[ \] Errors are
handled intentionally. - \[ \] Database schema and queries are
understood. - \[ \] Important business logic has automated tests. - \[
\] No secrets are exposed in the repository.

**Production** - \[ \] Frontend is deployed. - \[ \] HTTP backend is
deployed. - \[ \] WebSocket backend is deployed. - \[ \] HTTPS and
WebSocket upgrade work. - \[ \] Production database is configured. - \[
\] Multiple real clients have been tested.

**Knowledge** - \[ \] I can explain authentication end to end. - \[ \] I
can explain the WebSocket lifecycle. - \[ \] I can explain room
management. - \[ \] I can explain synchronization and persistence. - \[
\] I can debug a failed connection independently.

### Pulse Check

**Functional** - \[ \] User authentication works. - \[ \] Users can add
and remove websites. - \[ \] Monitoring jobs execute automatically. - \[
\] HTTP status and response latency are recorded. - \[ \] Historical
monitoring data is accessible. - \[ \] Dashboard displays monitoring
history. - \[ \] Failure and recovery conditions are handled. - \[ \]
Notifications work for the supported MVP scenarios.

**Engineering** - \[ \] Polling logic is separated from API logic where
appropriate. - \[ \] Redis has a clearly defined purpose, if used. - \[
\] Failed monitoring jobs are handled. - \[ \] Duplicate processing is
considered. - \[ \] Database queries are understood. - \[ \] Critical
business logic is tested. - \[ \] Logs help identify failures.

**Production** - \[ \] Application is deployed. - \[ \] Poller or worker
runs continuously. - \[ \] Redis and PostgreSQL are configured
securely. - \[ \] Monitoring behavior after service restarts is
understood and tested. - \[ \] Dashboard displays actual production
data.

**Knowledge** - \[ \] I can explain how a monitoring job is created. -
\[ \] I can trace it through the processing pipeline. - \[ \] I can
explain how latency is measured. - \[ \] I can explain how Redis is
used, if applicable. - \[ \] I can explain failure handling and
retries. - \[ \] I can explain why the architecture was chosen.

**Scope control:** Region-specific monitoring, distributed pollers,
advanced notification delivery, and advanced scaling can remain stretch
goals if the reliable MVP is not complete.

------------------------------------------------------------------------

## 4. The engineering workflow for every feature

Follow this cycle for every significant feature:

1.  **Understand:** Research the concept and identify the problem.
2.  **Design:** Write down the expected behavior, data flow, and
    alternatives.
3.  **Implement:** Write the code yourself. Use the AI-generated branch
    as a reference, not as a source to blindly copy.
4.  **Test:** Verify expected behavior and important edge cases.
5.  **Debug:** Find the root cause instead of immediately asking AI to
    fix the issue.
6.  **Document:** Record the implementation, reasoning, trade-offs, and
    lessons learned.

### Example: Monitoring worker

Before implementation, answer: - What is a worker? - How does it receive
work? - How does it know which website to check? - How often should
checks execute? - What happens when a request times out? - What happens
if the worker crashes? - Can the same job execute twice? - How are
results stored?

After implementation: - Test successful requests. - Test timeouts. -
Test invalid URLs. - Test database failures. - Explain the lifecycle
without looking at the code. - Draw the execution flow. - Document the
design decision. - Ask the AI mentor to review the implementation.

------------------------------------------------------------------------

## 5. Architecture Decision Records (ADRs)

Create an ADR for significant decisions. Do not write an ADR for every
tiny implementation detail.

Use this template:

``` md
# ADR-XXX: Decision title

## Status
Proposed / Accepted / Superseded

## Context
What problem or constraint led to this decision?

## Decision
What did I choose?

## Alternatives
What other approaches did I consider?

## Reasoning
Why did I choose this approach?

## Consequences
What becomes easier?
What becomes harder?
What new risks or responsibilities are introduced?

## What I learned
What concept did this decision teach me?
```

Suggested ADR topics: - Why PostgreSQL? - Why Prisma? - Why separate
HTTP and WebSocket servers? - How are users mapped to rooms? - Why use
Redis in Pulse Check? - Why use a worker or queue? - Why use a reverse
proxy? - Why choose a modular monolith or separate services?

------------------------------------------------------------------------

## 6. Engineering journal

At the end of each coding session, record:

``` md
# Daily Engineering Log — YYYY-MM-DD

## What I built
-

## What I learned
-

## Problem encountered
-

## Root cause
-

## How I verified the fix
-

## Important decision
-

## Next session: first task
-
```

Maintain a separate debugging log for difficult or recurring bugs.

------------------------------------------------------------------------

## 7. Skill assessment

Use this scale for each major topic:

  Level              Meaning
  ------------------ ----------------------------------------------
  1 --- Familiar     I have encountered the concept.
  2 --- Understand   I can explain how it works.
  3 --- Implement    I can implement it without copying.
  4 --- Debug        I can identify and fix problems.
  5 --- Design       I can make decisions and explain trade-offs.

December 31 target:

  Topic                               Target
  --------------------------------- --------
  HTTP backend and authentication        5/5
  Database and Prisma                    4/5
  Testing                                4/5
  WebSocket architecture                 4/5
  Redis fundamentals                     3/5
  Deployment and networking              4/5
  Microservices concepts                 3/5

These are learning targets, not certifications. Rate yourself honestly
using practical evidence.

------------------------------------------------------------------------

## 8. Daily operating routine

A reasonable target is approximately 6--6.5 focused hours:

  Activity                                            Time
  -------------------------------------- -----------------
  Main project deep work                           2 hours
  Second project / testing / debugging             2 hours
  Redis or targeted learning                        1 hour
  Documentation and revision                    30 minutes
  Breaks and planning buffer               Additional time

Rules: - Work on one primary project at a time. - Keep Redis practice
regular because of the December 31 deadline. - Avoid watching tutorials
without applying or documenting the concepts. - Do not start optional
features while critical workflows are broken. - Do not sacrifice sleep
to meet an arbitrary daily target. - End every session with a clear next
task.

------------------------------------------------------------------------

## 9. If the schedule slips

Use this priority order:

1.  Make the core functionality work.
2.  Test critical workflows.
3.  Deploy a usable version.
4.  Document architecture and important decisions.
5.  Finish Codecrafters before December 31.
6.  Add optional features only when the above are on track.

If time becomes limited, reduce feature scope rather than skipping
testing and deployment.

A deployed, tested MVP with known limitations is a valid outcome.

------------------------------------------------------------------------

## 10. December 31 final report card

### Projects

-   [ ] Excalidraw is deployed and usable.
-   [ ] Pulse Check is deployed and usable.
-   [ ] Both have documented setup and deployment instructions.
-   [ ] Both have architecture diagrams.
-   [ ] Both have meaningful automated tests.

### Learning

-   [ ] I can explain the important HTTP backend flows.
-   [ ] I can explain the WebSocket collaboration lifecycle.
-   [ ] I can explain the Pulse Check monitoring pipeline.
-   [ ] I can explain where Redis is useful and where it is unnecessary.
-   [ ] I understand the testing strategy used in both projects.
-   [ ] I understand the deployment path and basic production debugging.
-   [ ] I can explain the trade-offs behind my architectural decisions.

### Career readiness

-   [ ] Both projects have accurate resume descriptions.
-   [ ] I can explain each project in two minutes.
-   [ ] I can draw each architecture without looking at the README.
-   [ ] I can explain the hardest bug I encountered.
-   [ ] I can explain what I would redesign and why.
-   [ ] I can demonstrate the deployed applications.

------------------------------------------------------------------------

## 11. Rules to follow throughout December

1.  **Do not blindly copy the AI-generated implementation.** Predict,
    implement, compare, and learn.
2.  **Do not blindly follow tutorials.** Every learning resource must
    connect to a project problem or a documented concept.
3.  **Do not add technology for resume keywords.** Use technology when
    there is a justified engineering reason.
4.  **Do not hide from difficult bugs.** Debugging is part of
    engineering.
5.  **Do not confuse code volume with progress.** A tested, understood
    feature is better than five copied features.
6.  **Do not claim what you cannot explain.** Resume descriptions must
    reflect actual implementation.
7.  **Deploy before the final day.** Leave time for production bugs.
8.  **Review progress every Sunday.** Adjust scope based on actual
    progress, not wishful estimates.

------------------------------------------------------------------------

# Final objective

By December 31, I want to be able to take someone through either project
and explain:

-   What problem does it solve?
-   How is the system architected?
-   Why were these technologies selected?
-   How does data flow through the application?
-   How are errors and failures handled?
-   How was the application tested?
-   How was it deployed?
-   What are its limitations?
-   What would I improve next?

**The goal is not to become an expert in every technology in one month.
The goal is to become an engineer who can take a project from an idea to
a deployed application and explain the important decisions and
consequences along the way.**

# Daily Routine

| Time              | Activity                         |
| ----------------- | -------------------------------- |
| 4:00–4:30 AM      | Wake up and freshen up           |
| 4:30–7:30 AM      | Deep Work 1 — Project work       |
| 7:30–8:00 AM      | Break                            |
| 8:00–10:15 AM     | Deep Work 2 — Coding and testing |
| 10:15–10:30 AM    | Break                            |
| 10:30 AM–12:30 PM | Project work / revision          |
| 12:30–1:00 PM     | Lunch                            |
| 1:00–2:30 PM      | Light learning / free time       |
| 2:30–5:30 PM      | Sleep                            |
| 5:30–6:00 PM      | Freshen up                       |
| 6:00–9:00 PM      | Study — DSA and CS fundamentals  |
| 9:00–9:30 PM      | Dinner                           |
| 9:30–10:00 PM     | Obsidian notes and plan tomorrow |
| 10:00–11:00 PM    | Relax                            |
| 11:00 PM–4:00 AM  | Sleep                            |

**Total sleep:** 8 hours (3 hours afternoon + 5 hours overnight).