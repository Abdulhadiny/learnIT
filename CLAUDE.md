# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project purpose

Build Cromakod Learn, a private-first LMS for Cromakod Academy. Read `docs/PRD.md`, `docs/ARCHITECTURE.md`, `docs/DOMAIN_MODEL.md`, `docs/CURRICULUM_MAP.md` and `docs/IMPLEMENTATION_PLAN.md` before making architectural changes.

## Repository state (December 2026)

This repository is a planning pack. There is no source code, solution file, `package.json` or build tooling yet. Phase 0 (decisions) of `docs/IMPLEMENTATION_PLAN.md` is in progress; Phase 1 (scaffolding) has not started. The `.pdf` and `.docx` files in `docs/` are the Academy's source curricula and are read-only inputs.

There are therefore no build, lint or test commands to run. When Phase 1 lands, record the real commands here: solution build, `dotnet test` per test project with the filter syntax for a single test, EF Core migration add/apply, Next.js dev/build/lint/test, and Docker Compose start-up.

## Locked stack

- Frontend: Next.js, React and TypeScript.
- Backend: ASP.NET Core Web API on .NET 10 LTS.
- Database: PostgreSQL.
- ORM: Entity Framework Core with Npgsql.
- Authentication: ASP.NET Core Identity with secure cookie sessions.
- API contract: OpenAPI.
- File storage: private S3-compatible object storage.
- Architecture: modular monolith.

Do not substitute Node/Express for the backend or introduce microservices without an explicit decision.

## Architecture in brief

Full detail is in `docs/ARCHITECTURE.md` and `docs/DOMAIN_MODEL.md`. This is the picture to hold before reading them.

Planned layout (a logical separation; start with few projects and split as real use cases appear):

- `src/CromakodLearn.Api`: routing, auth middleware, authorization policies, request binding, Problem Details, OpenAPI. Handlers stay thin.
- `src/CromakodLearn.Application`: use cases (publish course, enrol student, submit assessment, grade, compute progress), transaction boundaries, resource-scope checks, DTOs.
- `src/CromakodLearn.Domain`: entities, value objects and invariants, testable without a database.
- `src/CromakodLearn.Infrastructure`: `AppDbContext`, entity configurations, migrations, storage, email, clock.
- `tests/CromakodLearn.{UnitTests,IntegrationTests,ApiTests}`.
- `web/`: Next.js app with `(auth)`, `(student)`, `(instructor)`, `(admin)` route groups, a `features/` folder per area, and an API client generated from OpenAPI under `lib/api`.

The domain model deliberately keeps three things apart:

1. **Reusable content**: `LearningPath → Course → CourseModule → Lesson → LessonBlock`, plus `Activity` and `Assessment`. Publishing creates immutable `CourseVersion`, `LessonVersion` and `AssessmentVersion` snapshots; editing published content opens a new draft and never mutates a version in use.
2. **Cohort delivery**: `Cohort → CohortScheduleItem` (release time, due time, required flag, late policy per learning unit) and `DeadlineExtension`. A schedule item references content; it never copies it. Due dates do not live on course content.
3. **Learner state**: `Enrolment → LessonProgress / ActivityProgress / ProgressEvent`, `AssessmentAttempt` (pinned to one `AssessmentVersion`), `Submission`, `Grade`. Progress belongs to the enrolment, never to the lesson globally.

Access hierarchy: `Institution → Programme → Cohort → Learning Path → Course → Module → Lesson → Activity`. A student gains course access through cohort enrolment; courses are not duplicated per cohort. Every institution-owned record carries `InstitutionId` even though Cromakod Academy is the only institution today.

Roles: `Student`, `Instructor`, `InstitutionAdministrator`, `PlatformAdministrator`. Instructor does not imply authoring rights; authoring and publishing belong to administrators/content managers unless explicitly granted.

Attempt lifecycle: `not_started → in_progress → submitted → auto_graded | awaiting_review → graded → released`, with `expired`, `returned_for_revision` and `voided` available if policy needs them.

Lesson block types: `rich_text`, `heading`, `code`, `image`, `video_embed`, `callout`, `download`, `activity_embed`. Each block's `PayloadJson` is validated against a per-type schema.

Deployment: one Next.js container, one API container, PostgreSQL and private object storage behind a single reverse proxy. `/api/*` routes to .NET on the same site so cookie auth needs no cross-origin configuration.

## Where to start when coding begins

Follow the first vertical slice in `docs/IMPLEMENTATION_PLAN.md` section 10: institution and staff identity, one programme and cohort, one course/module/lesson authored with heading, text and code blocks, publish, enrol a test student, student completes a defined activity, staff sees the progress, and an unrelated student is proven to be denied. Grow the schema in the order given in `docs/DOMAIN_MODEL.md` section 8. Scheduling (Phase 4) and assessments (Phase 5) come after this slice works end to end.

The curricula define two separate programmes: J-2TAP Foundation Class (one week, Modules 0 to 4, an 80-question aptitude test) and J-2TAP Web Development (16 weeks, four modules). Model them as distinct programmes and learning paths; do not merge the Foundation Class into the Web Development course.

## Decisions still open

These do not block architecture, but do not assume answers (`docs/PRD.md` section 11, `docs/IMPLEMENTATION_PLAN.md` Phase 0): release cadence, late-work and grace-period policy, grade scale and resubmission, whether instructors may author, upload limits and file types, the Python/Java and Django/Spring Boot teaching route, whether the aptitude test runs in the LMS, hosting and object-storage provider, and the invitation approach. Record an ADR when changing anything listed in `docs/ARCHITECTURE.md` section 15.

## Product constraints

- Initial deployment is private and serves enrolled students and authorised staff.
- Build for Cromakod Academy first, but keep institution ownership boundaries in the domain model.
- Hybrid delivery means online lessons plus authorised downloadable resources. It does not mean offline progress synchronisation in MVP.
- Mixed pace means cohort schedules and deadlines with controlled student flexibility.
- Assessments include both server-side auto-grading and instructor grading.
- Initial curriculum content is manually authored by authorised staff. Do not build an import pipeline unless asked.
- The curriculum's Python-or-Java and Django-or-Spring Boot choices are teaching alternatives. They do not alter the LMS backend stack. Do not silently choose one.

## Engineering rules

1. Implement one vertical slice at a time. Do not scaffold every planned feature in advance.
2. Before coding, state the user story, acceptance criteria, domain rules and files likely to change.
3. Keep HTTP handlers thin. Put use-case logic in application services and invariants in domain logic.
4. Keep EF Core and infrastructure concerns out of core domain rules where practical.
5. Use DTOs, not EF entities, as API contracts.
6. Validate every request on the server. Frontend validation is supplementary.
7. Enforce authorization at the API/resource level. Never rely on hidden UI controls.
8. Scope institution-owned data by the authenticated user's authorised institution.
9. Students can access only their own enrolments, attempts, submissions, grades and progress.
10. Instructors can access only assigned cohorts/courses.
11. Never return answer keys or correct answers in learner-facing API responses.
12. Pin assessment attempts to an immutable assessment version.
13. Keep cohort schedules separate from reusable course content.
14. Keep files in private object storage; authorize before issuing a short-lived download URL.
15. Store timestamps in UTC and apply the configured timezone only for presentation and schedule input.
16. Use database transactions for multi-record operations that must be atomic.
17. Make retry-sensitive submission operations idempotent.
18. Add audit records for publishing, role changes, enrolment changes and grade changes.
19. Do not add Redis, Kubernetes, a message broker, microservices or a code execution sandbox without a measured need and explicit approval.
20. Avoid generic abstractions until at least two real use cases require them.

## Security requirements

- Use secure, HttpOnly cookies; do not put long-lived tokens in localStorage.
- Protect cookie-authenticated state-changing requests against CSRF.
- Use established password hashing and token lifecycle mechanisms.
- Never commit secrets or production credentials.
- Sanitize rich text and validate typed lesson block payloads.
- Validate uploaded file size, type and ownership.
- Avoid logging passwords, tokens, answer keys or unnecessary personal data.
- Test IDOR and cross-institution access attempts.

## Database rules

- Commit EF Core migrations.
- Review generated migrations before applying them.
- Add foreign keys, unique constraints and indexes intentionally.
- Use explicit entity configurations for non-trivial mappings.
- Do not use EF Core InMemory as the only test of relational behavior.
- Do not create the entire future schema before a feature needs it.
- Prefer explicit status enums/state transitions over loosely related booleans.

## Frontend rules

- The Next.js app is a client of the .NET API; it is not a second business backend.
- Keep API types aligned with OpenAPI.
- Handle loading, empty, validation, permission-denied and server-error states.
- Build responsive, keyboard-accessible interfaces.
- Do not expose secrets or answer keys in client bundles.
- Keep forms and interaction flows clear for learners with limited bandwidth.

## Testing expectations

For each meaningful feature:
- Unit tests for domain rules.
- Integration tests for database behavior and transaction boundaries.
- API tests for validation and authorization.
- End-to-end tests for critical user journeys.

Prioritise tests for:
- institution and cohort scoping,
- publish visibility,
- cohort release and due dates,
- progress calculation,
- attempt limits,
- server-side auto-grading,
- assessment version pinning,
- instructor grading scope,
- grade release and audit history,
- resource download authorization.

## Working protocol

For each task:
1. Inspect existing code and current project conventions.
2. Summarise the implementation plan before making broad changes.
3. Implement the smallest coherent slice.
4. Run relevant tests, formatting and build checks.
5. Report changed files, behavior, tests run, known limitations and next recommended task.
6. Do not claim tests passed unless they were actually run.

If a requirement conflicts with these documents, stop and explain the conflict before silently changing the architecture. Update the relevant planning document when an approved decision changes.
