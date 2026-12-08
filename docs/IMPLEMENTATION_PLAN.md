# Implementation Plan — Cromakod Learn

**Version:** 1.0  
**Date:** 8 December 2026  
**Delivery approach:** vertical slices, private pilot first

## 1. Delivery strategy

Build the smallest complete learning workflow before expanding the platform. Do not build every admin screen, every report or every domain entity before a student can complete a lesson and an instructor can review work.

The first technical milestone is a thin end-to-end slice:
- An admin creates/publishes a course and lesson.
- A student is enrolled and can access it.
- The student completes a simple activity.
- Progress is recorded and visible.
- Authorization prevents access by unrelated users.

Then add cohort scheduling and assessment/grading.

## 2. Phase 0 — Product and technical decisions

**Outputs**
- Approved PRD and architecture baseline.
- Confirmed first pilot programme/cohort.
- Confirmed staff roles and who may author/publish.
- Confirmed authentication/invitation approach.
- Confirmed hosting environment and object-storage provider.
- Confirmed initial curriculum teaching choices where the source offers alternatives.

**Exit criteria**
- Academy owner approves MVP scope.
- At least one content owner and one instructor are named.
- Pilot acceptance scenario is agreed.

## 3. Phase 1 — Repository and platform foundation

**Build**
- Repository structure and coding standards.
- .NET 10 Web API solution.
- Next.js + TypeScript frontend.
- PostgreSQL and EF Core migrations.
- Local development environment via Docker Compose.
- Health checks, structured logging and configuration.
- OpenAPI contract.
- ASP.NET Core Identity and secure session.
- Role and institution membership model.
- Protected frontend layouts and backend authorization policies.

**Tests**
- User can sign in/out.
- Unauthenticated requests are rejected.
- Student cannot access admin endpoints.
- Institution scope is enforced.
- Cookie/CSRF behavior is tested in a browser-level flow.

**Exit criteria**
- A staff user can sign in and reach a protected admin shell.
- A student cannot reach staff-only APIs by direct request.

## 4. Phase 2 — Programme, cohort and enrolment

**Build**
- Programme CRUD.
- Cohort CRUD with start/end dates and timezone.
- Student invitation and cohort enrolment.
- Instructor assignment.
- Basic student and instructor dashboards.

**Tests**
- Enrolment uniqueness and status transitions.
- Instructor assignment scope.
- Cross-cohort access denial.
- Invitation expiry and single-use behavior.

**Exit criteria**
- Admin can create a pilot cohort, invite students and assign an instructor.

## 5. Phase 3 — Course authoring and lesson delivery

**Build**
- Learning path and course management.
- Course/module/lesson ordering.
- Structured lesson editor using typed blocks.
- Draft, preview and publish workflow.
- Lesson resource metadata and private download flow.
- Student course navigation.
- Explicit lesson completion action/rule.

**Tests**
- Draft content invisible to students.
- Published content visible only to eligible students.
- Publishing creates a stable version.
- Resource downloads require authorization.
- Unsafe lesson block payloads are rejected/sanitized.

**Exit criteria**
- Admin publishes one complete course.
- Enrolled student can study its lessons and download a permitted file.

## 6. Phase 4 — Mixed-pace scheduling and progress

**Build**
- Cohort schedule items.
- Release dates and due dates.
- Student-facing upcoming/overdue work.
- Work-ahead behavior for released units.
- Learner-specific extensions.
- Lesson/activity progress and course progress summary.

**Tests**
- Locked content remains unavailable before release.
- Released content is available to eligible learners.
- Due-date calculations respect cohort timezone.
- Extensions override the original due date for the intended learner only.
- Progress percentages use required learning units, not page views.

**Exit criteria**
- An instructor/admin can configure a cohort schedule and students see accurate release/deadline states.

## 7. Phase 5 — Assessment, submission and grading

**Build**
- Objective assessment authoring.
- Single-choice, multiple-select and true/false questions.
- Assessment versioning and attempt limits.
- Server-side auto-grading.
- Written/project submissions with link and file support.
- Instructor grading and feedback.
- Grade release and learner result view.

**Tests**
- Correct answers never appear in learner API responses.
- Attempts pin an assessment version.
- Duplicate submit requests do not duplicate attempts.
- Attempt limits and availability windows are enforced.
- Students cannot change scores.
- Instructors cannot grade outside their assignment.
- Grade changes are audited.

**Exit criteria**
- Student completes a quiz and submits a project; instructor grades it; learner sees the released feedback.

## 8. Phase 6 — Academy operations and reporting

**Build**
- Admin management views.
- Cohort learner roster.
- Basic progress and assessment reports.
- Overdue/ungraded work filters.
- Audit log viewer for privileged actions.
- CSV export only for approved operational needs.

**Tests**
- Reports respect institution and assignment scope.
- Exports do not include unrelated personal data.
- Audit records are created for key operations.

**Exit criteria**
- Academy staff can manage the pilot without direct database intervention.

## 9. Phase 7 — Production hardening and pilot

**Build/verify**
- Production environment and deployment pipeline.
- TLS, secrets management and environment separation.
- Backups and restore test.
- Monitoring and error reporting.
- File upload limits and malware scanning.
- Rate limiting.
- Accessibility and mobile testing.
- Load test using a realistic pilot cohort size.
- User guide for students and staff.
- Support and incident procedure.

**Exit criteria**
- Restore drill succeeds.
- Security and authorization tests pass.
- Core workflows work on common mobile and desktop browsers.
- Academy approves private pilot.

## 10. Recommended first vertical slice

Do not start by building a full rich text editor. Begin with a minimal content model and a small set of block types.

1. Create institution and staff identity.
2. Create one programme and one cohort.
3. Create one course, one module and one lesson.
4. Author a lesson with heading, text and code blocks.
5. Publish it.
6. Enrol a test student.
7. Student reads lesson and marks a defined activity complete.
8. Admin/instructor views recorded progress.
9. Prove that an unrelated student cannot access the lesson or progress record.

This validates the architecture before the more complicated assessment and scheduling rules are introduced.

## 11. Initial backlog by domain

### Must-have for pilot
- Authentication, invitations, roles and scope
- Programme/cohort/enrolment
- Course/module/lesson authoring
- Draft/publish
- Student lesson viewer
- Basic resources/download
- Cohort schedule and due dates
- Progress tracking
- Objective quiz and manual project grading
- Instructor assignment and review
- Basic reports and audit
- Backup/restore and production security

### Defer
- Offline sync
- AI features
- Discussion forums/chat
- Live classes
- Code execution
- Certificates
- Payments
- Advanced analytics
- Multi-tenant self-service onboarding
- Complex notification preferences
- Native mobile apps

## 12. Test strategy

### Unit tests
- Domain invariants.
- Grading calculation.
- Progress calculation.
- Release/due-date policy.
- Permission policy helpers.

### Integration tests
- EF Core/PostgreSQL behavior.
- Transactional submission and grading.
- Version pinning.
- Institution and cohort scoping.
- Private resource authorization.

### API tests
- Authentication and authorization.
- Request validation and error contracts.
- Attempt limits, due dates and grade release.

### End-to-end tests
- Admin publishes content.
- Student accesses course.
- Student submits quiz/project.
- Instructor grades.
- Student sees feedback.
- Unauthorized user is denied.

Use a real PostgreSQL test database/container for database-sensitive tests; do not rely exclusively on EF Core's in-memory provider.

## 13. Release gates

A feature is not complete until:
- Acceptance criteria are met.
- Authorization is checked at the API.
- Validation and error states are handled.
- Relevant tests are added.
- Logs are useful but do not leak passwords, tokens or sensitive answer keys.
- UI works on mobile and desktop.
- Database migration is reviewed.
- Documentation is updated.

## 14. Delivery sequencing advice

The highest-risk areas are not CRUD screens. They are:
1. Authorization and private access.
2. Cohort schedule versus reusable content.
3. Assessment versioning and grading integrity.
4. Progress semantics.
5. Secure file delivery.

Build and test these early. Avoid polishing dashboards while these invariants are still uncertain.
