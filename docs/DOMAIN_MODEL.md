# Domain Model — Cromakod Learn

**Version:** 1.0  
**Date:** 8 December 2026  
**Status:** Initial conceptual model; refine during vertical-slice implementation

## 1. Modelling principles

1. Separate reusable learning content from cohort delivery and student progress.
2. Every institution-owned record must be scoped to an institution, even though Cromakod Academy is the first institution.
3. A student's progress belongs to an enrolment/access context, not to the lesson globally.
4. Published content and assessment attempts must be version-aware.
5. Store authoritative grades and answer keys on the server.
6. Model schedule and due dates at cohort delivery level, not on reusable course content.
7. Prefer explicit relational records for important business relationships.

## 2. Main aggregates and entities

### Identity and institution
- `Institution`: Academy/organisation boundary.
- `User`: authenticated person.
- `InstitutionMembership`: links a user to an institution and their status.
- `Role`: Student, Instructor, InstitutionAdministrator, PlatformAdministrator.
- `UserRole`: role assignment, scoped to an institution where applicable.
- `Invitation`: invitation/activation workflow.

### Programme and delivery
- `Programme`: Academy offering, e.g. J-2TAP Foundation or Web Development.
- `Cohort`: a particular run/intake of a programme, with dates and status.
- `CohortMembership`: student membership in a cohort.
- `InstructorAssignment`: instructor assigned to a cohort/course scope.
- `LearningPath`: ordered route through courses.
- `LearningPathCourse`: course association and sequence within a path.
- `CohortScheduleItem`: cohort-specific release/due milestone.
- `DeadlineExtension`: approved learner-specific schedule exception.

### Reusable learning content
- `Course`: reusable subject/course container.
- `CourseVersion`: published snapshot/version.
- `CourseModule`: ordered group of lessons.
- `Lesson`: instructional unit.
- `LessonVersion`: published lesson snapshot/version.
- `LessonBlock`: ordered structured content block.
- `Resource`: file or external resource metadata.
- `CoursePrerequisite`: course dependency if required.

### Activities and assessment
- `Activity`: learner task associated with lesson/course.
- `Assessment`: quiz/assignment/project specification.
- `AssessmentVersion`: immutable assessment version used by attempts.
- `Question`: objective or short-answer question.
- `QuestionOption`: selectable option.
- `AssessmentAttempt`: one learner attempt, pinned to assessment version.
- `AssessmentResponse`: learner response to a question.
- `Submission`: written/project work or attachment/link submission.
- `SubmissionAttachment`: file metadata linked to a submission.
- `Grade`: score, feedback, grader and release status.
- `Rubric` / `RubricCriterion`: optional grading criteria; can be deferred if rubric workflow is not needed in first slice.

### Enrolment and progress
- `Enrolment`: learner's access to a programme/cohort and derived course access.
- `LessonProgress`: learner status for a lesson within an enrolment.
- `ActivityProgress`: learner status for an activity.
- `CourseProgress`: optional materialised summary; derive first, optimise later.
- `ProgressEvent`: append-only record of meaningful progress transitions.

### Administration
- `AuditLog`: actor, action, target, timestamp and relevant metadata.
- `Announcement`: cohort/programme communication; can be deferred.
- `Notification`: in-app/email notification record; can be deferred.

## 3. Relationship overview

```text
Institution
  ├── Memberships ── User
  ├── Programmes
  │     └── Cohorts
  │           ├── CohortMembership ── User
  │           ├── InstructorAssignments ── User
  │           ├── CohortScheduleItems ── Learning Unit
  │           └── Enrolments
  └── LearningPaths
         └── LearningPathCourses ── Course
                                  └── CourseVersions
                                        └── Modules
                                             └── Lessons
                                                  ├── LessonVersions
                                                  │     └── LessonBlocks
                                                  ├── Resources
                                                  └── Activities
                                                        └── Assessments
                                                              └── AssessmentVersions
                                                                    ├── Questions
                                                                    └── Attempts
                                                                          ├── Responses
                                                                          └── Grades

Enrolment
  ├── LessonProgress
  ├── ActivityProgress
  └── ProgressEvents
```

## 4. Important cardinalities

- Institution 1 → many memberships, programmes, cohorts, courses and learning paths.
- User many ↔ many institutions through InstitutionMembership.
- Programme 1 → many cohorts.
- Programme many ↔ many learning paths if a programme uses multiple paths.
- LearningPath many ↔ many courses through LearningPathCourse.
- Course 1 → many modules.
- Module 1 → many lessons.
- Lesson 1 → many ordered LessonBlocks and Activities.
- Assessment 1 → many AssessmentVersions.
- AssessmentVersion 1 → many questions.
- AssessmentAttempt belongs to one learner and one assessment version.
- Enrolment 1 → many progress records and attempts/submissions.
- Cohort 1 → many schedule items and enrolments.

## 5. Suggested fields

Fields below are a starting point, not a final migration specification.

### Institution
- `Id`
- `Name`
- `Slug`
- `Status`
- `CreatedAtUtc`

### User
- Identity-managed primary key
- `DisplayName`
- `Email`
- `Status`
- Created/updated timestamps

### InstitutionMembership
- `Id`
- `InstitutionId`
- `UserId`
- `Status`
- `JoinedAtUtc`
- Unique constraint on `(InstitutionId, UserId)`

### Programme
- `Id`
- `InstitutionId`
- `Code`
- `Title`
- `Description`
- `Status`

### Cohort
- `Id`
- `InstitutionId`
- `ProgrammeId`
- `Name`
- `Code`
- `StartsAtUtc`
- `EndsAtUtc`
- `Status`
- `TimeZoneId`

### LearningPath / LearningPathCourse
- `LearningPath`: institution, title, description, status
- `LearningPathCourse`: path, course, sequence, required flag

### Course
- `Id`
- `InstitutionId`
- `Title`
- `Slug`
- `Summary`
- `Status`
- `CurrentPublishedVersionId`

### CourseModule
- `Id`
- `CourseId`
- `Title`
- `Description`
- `Sequence`

### Lesson
- `Id`
- `ModuleId`
- `Title`
- `Slug`
- `Sequence`
- `Status`

### LessonBlock
- `Id`
- `LessonVersionId`
- `Type`
- `Sequence`
- `PayloadJson`
- `CreatedAtUtc`

`PayloadJson` must be validated against a schema per block type. Do not permit arbitrary script execution or raw untrusted HTML.

### CohortScheduleItem
- `Id`
- `CohortId`
- `LearningUnitType`
- `LearningUnitId`
- `ReleaseAtUtc` (nullable for immediately available)
- `DueAtUtc` (nullable)
- `IsRequired`
- `LateSubmissionPolicy`
- `GracePeriodMinutes`
- `Sequence`

### AssessmentVersion
- `Id`
- `AssessmentId`
- `VersionNumber`
- `ConfigurationJson` or explicit columns for attempt limit, duration, passing score and availability
- `PublishedAtUtc`

### AssessmentAttempt
- `Id`
- `AssessmentVersionId`
- `EnrolmentId`
- `StartedAtUtc`
- `SubmittedAtUtc`
- `Status`
- `Score`
- `MaximumScore`
- `IdempotencyKey`

### Submission / Grade
- `Submission`: activity/assessment version, enrolment, submitted timestamp, text/link and status.
- `Grade`: submission/attempt, grader user, score, feedback, released timestamp, updated timestamp.

### Progress
- `LessonProgress`: enrolment, lesson version, status, started/completed timestamps.
- `ActivityProgress`: enrolment, activity, status, submitted/completed timestamps.
- `ProgressEvent`: enrolment, event type, target reference, occurred timestamp, metadata.

## 6. Invariants and business rules

### Institution isolation
- Every institution-owned query is scoped by the caller's authorised institution.
- Never rely on client-supplied institution IDs without checking membership and permissions.
- Cross-institution references are invalid unless explicitly supported by a platform-level operation.

### Publishing
- Learners can see only published versions that are released to their cohort.
- Draft content is staff-only.
- Publishing creates a version/snapshot.
- Editing published content creates a new draft; it does not mutate the version already referenced by active attempts.

### Scheduling
- Schedule items belong to a cohort.
- A schedule item references reusable content; it does not own a copied lesson.
- Release and due dates are stored in UTC, with cohort timezone used for display and authoring.
- A deadline extension is learner-specific and audited.
- Overdue status is computed from due date and submission/completion state, not from a destructive background job.

### Assessment
- Correct answers and grading rules remain server-side.
- Attempt creation pins the assessment version.
- Server validates availability, attempt limit and enrolment.
- Auto-grading is deterministic and server-side.
- Manual grade records include grader identity and audit history.
- Duplicate submission retries must not create duplicate attempts or grades.

### Progress
- Progress belongs to an enrolment.
- Page views alone do not satisfy completion.
- Completion rules are explicit per lesson/activity.
- A course summary is derived from required learning units and their states.
- Progress history should be traceable for support and disputes.

### Authorization
- Students can only access their own enrolments, attempts, submissions, grades and progress.
- Instructors can access only their assigned cohort/course scope.
- Only authorised staff can publish or change assessment configuration.
- Grade changes and publication events are audited.

## 7. Suggested indexes and constraints

- Unique `(InstitutionId, UserId)` on InstitutionMembership.
- Unique `(InstitutionId, Code)` on Programme and Cohort where codes are required.
- Unique `(CourseId, Sequence)` on modules.
- Unique `(ModuleId, Sequence)` on lessons.
- Unique `(LessonVersionId, Sequence)` on lesson blocks.
- Index all foreign keys used for joins and filters.
- Index cohort schedule by `(CohortId, ReleaseAtUtc, DueAtUtc)`.
- Index submissions by `(CohortId, Status, SubmittedAtUtc)` through appropriate relational paths or denormalised scope columns if justified.
- Unique `(EnrolmentId, AssessmentVersionId, AttemptNumber)`.
- Use concurrency tokens for concurrently edited drafts and grades where appropriate.

## 8. Build order: do not create the entire schema up front

Start with the minimum schema needed for the first end-to-end slice:
1. Institution, User/Identity, Membership and role.
2. Programme, Cohort, CohortMembership and InstructorAssignment.
3. Course, Module, Lesson, LessonBlock and publish version.
4. Enrolment and basic lesson progress.
5. Activity, Assessment, Question, Attempt and Response.
6. Submission and Grade.
7. CohortScheduleItem and DeadlineExtension.
8. Reporting and audit refinements.

Add entities only when a real use case needs them. In particular, do not prematurely build a generic notification engine, rubric builder or complex event-sourcing system.
