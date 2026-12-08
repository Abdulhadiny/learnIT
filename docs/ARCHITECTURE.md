# Architecture Baseline — Cromakod Learn

**Version:** 1.0  
**Date:** 8 December 2026  
**Status:** Proposed baseline for implementation

## 1. Architecture decisions at a glance

| Concern | Baseline |
|---|---|
| Frontend | Next.js + React + TypeScript |
| Backend | ASP.NET Core Web API on .NET 10 LTS |
| Persistence | PostgreSQL |
| ORM | Entity Framework Core with Npgsql provider |
| Authentication | ASP.NET Core Identity with secure cookie session |
| API contract | REST + OpenAPI; generate/maintain a typed frontend client |
| File storage | Private S3-compatible object storage |
| Rich content | Structured lesson blocks; Tiptap editor in the frontend |
| Hosting | One web app + one API + managed PostgreSQL + object storage |
| Architecture style | Modular monolith |
| Deployment | Containerised services behind a reverse proxy |
| Background work | Start with hosted services for bounded tasks; add a queue only when justified |

Pin supported package versions during implementation. .NET 10 is selected as the LTS platform target; do not float framework/package versions in production.

## 2. System context

```text
Student / Instructor / Academy Admin
                 |
              Browser
                 |
          HTTPS / Reverse Proxy
             /         \
       Next.js UI     ASP.NET Core API
       (web app)      (application host)
                          |
             +------------+-------------+
             |            |             |
          Identity      Learning     Assessment
             |            |             |
             +------------+-------------+
                          |
                     PostgreSQL
                          |
                 Private Object Storage
```

Recommended deployment routing:
- `/` and application pages → Next.js
- `/api/*` → ASP.NET Core API
- `/health/*` → health endpoints with restricted exposure as appropriate
- Media/download access → authenticated API authorization followed by a short-lived private storage URL, or a controlled streaming endpoint

Prefer a same-site origin/reverse-proxy arrangement for the browser and API. This reduces cross-origin cookie complexity. If separate origins are required, explicitly configure credentialed CORS, cookie domain/SameSite policy and CSRF protections; do not solve authentication by weakening cookie security.

## 3. Why a modular monolith

The first release has one Academy, a limited set of workflows and a small delivery team. Microservices would add deployment, network, observability and data-consistency costs without a demonstrated need.

Use one ASP.NET Core deployable application with clear modules and boundaries:
- Identity and Access
- Institutions
- Programmes and Cohorts
- Learning Paths and Courses
- Lessons and Resources
- Activities and Assessments
- Submissions and Grading
- Enrolment and Progress
- Reporting and Audit

Modules may share one PostgreSQL database, but should not reach into one another's persistence internals indiscriminately. Use application services and explicit interfaces for cross-module operations.

## 4. Backend structure

Suggested solution layout:

```text
src/
  CromakodLearn.Api/
    Endpoints/
    Middleware/
    Configuration/
    Program.cs
  CromakodLearn.Application/
    Identity/
    Programmes/
    Cohorts/
    Learning/
    Assessments/
    Submissions/
    Progress/
    Reporting/
    Abstractions/
  CromakodLearn.Domain/
    Identity/
    Learning/
    Assessment/
    Enrolment/
    Common/
  CromakodLearn.Infrastructure/
    Persistence/
      AppDbContext.cs
      Configurations/
      Migrations/
    Identity/
    Storage/
    Email/
    Time/
tests/
  CromakodLearn.UnitTests/
  CromakodLearn.IntegrationTests/
  CromakodLearn.ApiTests/
```

This is a logical separation, not a demand to create empty projects for every noun. Start with a small number of projects and introduce boundaries as real use cases emerge.

### API layer
- HTTP routing, authentication middleware, authorization policies, request binding and response mapping.
- No complex business rules in controllers/minimal API handlers.
- Consistent validation and problem-details responses.
- OpenAPI documentation.

### Application layer
- Use-case orchestration: publish course, enrol student, submit assessment, grade submission, calculate progress.
- Transaction boundaries.
- Authorization/resource-scope checks where appropriate.
- DTOs and mapping.

### Domain layer
- Core entities, value objects, invariants and domain rules.
- No EF Core dependency in core domain types where practical.
- Keep domain logic testable without a database.

### Infrastructure layer
- EF Core mappings, migrations, storage provider, email provider, clock and external integrations.

## 5. Frontend structure

Suggested Next.js layout:

```text
web/
  app/
    (auth)/
    (student)/
    (instructor)/
    (admin)/
  components/
    ui/
    navigation/
    forms/
    learning/
  features/
    authentication/
    dashboard/
    courses/
    lessons/
    assessments/
    submissions/
    cohorts/
    administration/
  lib/
    api/
    auth/
    validation/
  styles/
```

The frontend is a client of the .NET API. Do not duplicate authoritative business rules in React. Frontend validation is for usability; the API remains authoritative.

Use server rendering where it improves initial delivery and protected-page loading, but ensure user-specific data is fetched only after a validated session. Keep API contracts typed and avoid hand-maintaining duplicate request/response shapes.

## 6. Authentication and authorization

### Authentication
Recommended baseline:
- ASP.NET Core Identity for user and password lifecycle.
- Cookie authentication for browser sessions.
- Cookie flags: `HttpOnly`, `Secure`, appropriate `SameSite`.
- Session expiry and renewal policy defined explicitly.
- CSRF/antiforgery validation on state-changing cookie-authenticated requests.
- No long-lived access tokens in localStorage.
- Password reset and invitation tokens must be single-use and expire.

A BFF-style arrangement can be introduced if the frontend needs to mediate session handling. Avoid introducing a separate identity provider until there is a concrete need.

### Authorization model
Use role-based access control combined with resource scope:
- Platform Administrator
- Institution Administrator / Content Manager
- Instructor
- Student

Examples:
- A student may read a lesson only if the lesson is published, the student has active enrolment/access, the cohort release policy permits it, and the resource belongs to the same institution.
- An instructor may grade only submissions within assigned cohorts/courses.
- An Academy administrator may manage Academy records but must not gain platform-wide control by default.
- Publishing and grade changes require explicit permissions and audit events.

Authorization must be tested at API level, including direct-ID/IDOR attempts.

## 7. Data and persistence

- PostgreSQL is the source of truth for users, courses, schedules, assessments, attempts, grades and progress.
- EF Core migrations are committed to source control.
- Use explicit entity configurations rather than relying on conventions for complex relationships.
- Use UTC timestamps in storage; convert to Academy/user timezone in presentation.
- Use optimistic concurrency tokens for records that can be edited concurrently (e.g. course draft, assessment configuration, grade record) where appropriate.
- Use transactions for operations that must update multiple records atomically, such as assessment submission plus attempt status plus progress event.
- Do not use a generic key-value document as a replacement for relational modelling. Structured lesson blocks can use JSON only where their shape is intentionally flexible and validated.

## 8. Content authoring and versioning

### Content authoring
- Authoring is staff-only.
- Lessons are assembled from ordered typed blocks.
- Activities and assessments are separate domain records referenced from lessons.
- Draft content is not learner-visible.
- Publishing creates an immutable published snapshot/version.
- Editing published content creates a new draft version rather than silently changing the learner's current version.

### Why versioning matters
If a learner starts an assessment against one version and staff edit the questions, the attempt must remain associated with the version it began against. Likewise, progress should reference stable content/version identifiers. MVP can implement simple course/assessment versions without a complex editorial workflow.

### Suggested lesson block types
`rich_text`, `heading`, `code`, `image`, `video_embed`, `callout`, `download`, `activity_embed`.

Validate each block's schema and sanitize rich HTML. Do not allow arbitrary scripts or unsafe embeds.

## 9. Mixed-pace scheduling model

Separate reusable course content from cohort-specific delivery:
- Course/module/lesson = what is taught.
- Cohort schedule = when this cohort is expected to learn it.
- Release rule = when a unit becomes visible.
- Due date = when required work is expected.
- Extension = learner-specific approved deadline adjustment.

A cohort schedule item should reference a course/module/lesson/activity and store release time, due time, required/optional flag and policy. Avoid putting a single due date directly on reusable course content.

Student pacing:
- Students may move ahead when content is released.
- Students may work within a milestone window at their own speed.
- Locked future content remains inaccessible until release.
- Overdue work remains visible and can be submitted if policy allows.
- Staff can grant extensions with an audit record.

The exact release cadence, grace period and late-work policy remain Academy decisions.

## 10. Assessment and grading design

Assessment attempt lifecycle (suggested):

`not_started → in_progress → submitted → auto_graded / awaiting_review → graded → released`

Additional states may include `expired`, `returned_for_revision` or `voided` if policy requires them.

Rules:
- Attempt creation snapshots the assessment version and relevant settings.
- Server records start/submission timestamps.
- Auto-grading occurs server-side from server-held answer keys.
- Manual grading records grader, timestamp, score, feedback and optional rubric breakdown.
- Grade changes after release are audited.
- Do not trust client-supplied score, correct answer or completion state.
- Idempotency protection prevents duplicate submissions from network retries.
- Enforce attempt limits and availability windows on the server.

No code execution service is included in MVP. Coding exercises can be submitted as repository links, files or text.

## 11. Hybrid content delivery and file storage

Online-first:
- Lesson content is read in the web application.
- Resource attachments may be downloaded.
- Videos may be hosted or embedded from an approved provider; avoid uploading large video files to the application server.
- Media should be compressed and lazy-loaded.

File storage:
- Keep files in private object storage, not in the web container filesystem.
- Store metadata in PostgreSQL: owner, institution, object key, filename, content type, size, checksum, visibility and lifecycle status.
- Authorize every download before issuing a short-lived signed URL or streaming the file.
- Validate MIME type and extension; enforce size limits.
- Add malware scanning before enabling broad user uploads.
- Do not expose raw permanent object-storage URLs.

Offline synchronisation is explicitly out of MVP. Downloading a PDF or source file does not imply that reading it offline will update LMS progress.

## 12. API design conventions

- REST endpoints grouped by resource and use case.
- Version the public API when breaking changes become necessary; do not prematurely create multiple versions.
- Use request/response DTOs, not EF entities.
- Use pagination for lists.
- Consistent error shape using Problem Details.
- Validate every request server-side.
- Use idempotency keys or operation identifiers for retry-sensitive submissions where needed.
- OpenAPI is the API contract; keep frontend client types generated or synchronised through a controlled process.

Possible endpoint groups:
- `/api/auth/*`
- `/api/me`
- `/api/programmes`
- `/api/cohorts`
- `/api/enrolments`
- `/api/learning-paths`
- `/api/courses`
- `/api/modules`
- `/api/lessons`
- `/api/resources`
- `/api/assessments`
- `/api/attempts`
- `/api/submissions`
- `/api/grading`
- `/api/progress`
- `/api/reports`

Endpoint names are illustrative; final routes should follow consistent REST conventions.

## 13. Deployment and operations

Initial production topology:
- Next.js web container
- ASP.NET Core API container
- PostgreSQL managed database or separately managed database service
- Private object storage
- Reverse proxy / TLS termination
- Centralised application logs and error monitoring
- Automated database backups

Do not introduce Kubernetes, service mesh, Redis or message broker at the start. Add them only when measurable requirements justify them.

Production checklist:
- Separate development/staging/production configuration.
- Secrets outside source control.
- Database migrations run as a controlled deployment step.
- Health/readiness endpoints.
- Structured logs with correlation/request IDs.
- Monitoring for API errors, latency, database health and storage failures.
- Backup retention and a tested restore procedure.
- Rollback plan for application deployments and forward-only database migration strategy.
- Rate limiting and security headers.
- Documented incident and account-recovery process.

## 14. Key architecture risks

| Risk | Mitigation |
|---|---|
| Cookie auth across separate frontend/API origins | Prefer same-site reverse-proxy routing; test CSRF and cookie behavior early |
| Course edits alter active learner work | Published snapshots and assessment version pinning |
| Mixed pace becomes a maze of special cases | Model cohort schedule separately from reusable course content |
| Unauthorized file sharing | Private storage + authorization before short-lived download |
| Incorrect progress percentages | Explicit completion rules and testable calculations |
| Instructor sees unrelated learner records | Assignment-scoped authorization and integration tests |
| Overbuilding for future institutions | Institution boundary now; tenant onboarding/billing later |
| Curriculum alternatives are accidentally collapsed | Represent Python/Java and Django/Spring Boot as explicit variants |

## 15. Architecture decision records to keep

Create an ADR when changing:
1. Authentication/session model
2. Tenant/institution isolation strategy
3. Course and assessment versioning
4. Cohort schedule and late-work policy
5. Object storage provider and upload scanning
6. API hosting/origin topology
7. Any decision to introduce a queue, cache or separate service
