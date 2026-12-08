# Product Requirements Document — Cromakod Learn

**Version:** 1.0  
**Date:** 8 December 2026  
**Status:** Proposed baseline for approval

## 1. Product summary

Cromakod Learn is a private learning management system (LMS) for Cromakod Academy. It will deliver structured programmes and courses, support instructor-led cohorts with flexible student pacing, provide assessments and submissions, and make learner progress visible to authorised staff.

The first release serves Cromakod Academy. Its domain model should leave room for other institutions and programmes, but the MVP is not a public marketplace or a self-service multi-tenant SaaS product.

The LMS is more than a document repository. Its primary learning unit is a structured lesson containing instructional content and learning activities, with assessments and progress recorded against a student's enrolment.

## 2. Product decisions

| Area | Decision | Product implication |
|---|---|---|
| Backend | ASP.NET Core Web API, .NET 10 LTS | Business rules and data access live in the .NET application |
| Frontend | Next.js, React, TypeScript | Responsive student, instructor and admin experiences |
| Database | PostgreSQL + EF Core | Relational data and transactional consistency |
| Content delivery | Hybrid | Lessons are consumed online; approved resources can be downloaded |
| Learning pace | Mixed | Cohort schedule and deadlines coexist with student-controlled progress |
| Assessment | Both | Objective questions can be auto-graded; written/project work is instructor-graded |
| Initial content | Admin-authored | Staff create and publish course content through the LMS; no document-import pipeline in MVP |
| Access | Private | Invitation/enrolment and server-side authorization required |
| Product strategy | Academy-first, reusable later | Institution boundary exists in the model; onboarding/billing are deferred |

## 3. Context and curriculum basis

Two Academy curriculum documents define the initial content context:

### 3.1 J-2TAP Foundation Class

The supplied Foundation Class curriculum describes a one-week introduction for all 300 participants before track placement. It assumes no prior technical knowledge and covers:

- Module 0: Digital Essentials
- Module 1: Web Development Foundations
- Module 2: UI/UX Design Foundations
- Module 3: Networking, Hardware & IoT Foundations
- Module 4: DevOps Foundations
- Day 5 aptitude test: 80 multiple-choice questions, 20 per track section

The document specifies a four-day taught programme and a Friday aptitude test. It is an introductory shared programme, not the same thing as the 16-week Web Development curriculum.

### 3.2 Web Development Curriculum

The supplied 2026 Web Development curriculum is a 16-week programme in four modules:

1. Frontend Foundations (Weeks 1–4)
2. Frontend Advanced (Weeks 5–8)
3. Backend Foundations (Weeks 9–12)
4. Full-Stack Integration & Capstone (Weeks 13–16)

Its stated outcome is the ability to build, style and deploy a full-stack web application with a functional backend and database integration. It contains alternative teaching technologies in the backend portion; these must remain explicit curriculum variants until the Academy selects a route.

The LMS should represent these as separate programmes/learning paths with shared reusable courses where appropriate. The Foundation Class should not be silently merged into the 16-week Web Development course.

## 4. Goals

1. Give enrolled students one reliable place to access their programme, courses, lessons and learning resources.
2. Convert curriculum outlines into structured, teachable lessons with exercises and assessments.
3. Support cohorts with scheduled start/end dates and deadlines without forcing every student to move at exactly the same pace.
4. Support both auto-graded and instructor-graded assessments.
5. Give instructors a focused workspace for cohort visibility, submissions and grading.
6. Give administrators control over users, programmes, cohorts, enrolments, publishing and staff assignments.
7. Record meaningful learning progress, not just page views.
8. Keep content reusable so a course can be assigned to more than one programme or cohort in the future.

## 5. Non-goals for MVP

- Public course marketplace or anonymous course access
- Self-service tenant registration, subscription billing or revenue sharing
- Native Android/iOS applications
- Live video conferencing or live classroom streaming
- Full offline learning with background progress synchronisation
- Arbitrary code execution or an online IDE/code runner
- AI tutor, AI grading or AI-generated course authoring
- Social network, chat or discussion forum
- Complex gamification, leaderboards or badges
- Automated import/conversion of DOCX/PDF curricula
- Advanced certificate verification
- Complex SCORM/xAPI/LTI interoperability

## 6. Users and permissions

### Student
- Access only courses and cohorts in which they are enrolled.
- View published lessons and permitted resources.
- Download downloadable resources while access is valid.
- Complete activities and assessments.
- Submit written/project work and view feedback.
- View personal progress, scores and upcoming deadlines.

### Instructor
- View assigned cohorts/courses and learner progress within that assignment.
- Review, grade and return assigned submissions.
- Provide feedback and record grades.
- View relevant assessment outcomes.
- MVP authoring permission is not implied by the Instructor role; course authoring/publishing is restricted to designated Academy administrators/content managers unless explicitly granted.

### Academy Administrator / Content Manager
- Manage users, roles, programmes, learning paths, cohorts and enrolments.
- Create/edit courses, modules, lessons, activities, assessments and resources.
- Preview and publish content.
- Assign instructors to cohorts/courses.
- Configure cohort schedules, deadlines and assessment policies.
- View Academy-level operational reports.

### Platform Administrator
- Manage platform-level configuration and institution records.
- Grant Academy administrator access.
- Access audit and operational controls.
- This role should be tightly limited.

Authorization must be enforced by the backend for every protected resource and action. Hiding a button in the frontend is not authorization.

## 7. Core learning model

Recommended hierarchy:

`Institution → Programme → Cohort → Learning Path → Course → Module → Lesson → Activity`

Clarifications:
- A programme describes an Academy offering or track.
- A cohort is a group of students following a programme during a particular run.
- A learning path orders courses and may be assigned to a programme/cohort.
- A course is reusable content and can appear in more than one learning path.
- A module groups lessons within a course.
- A lesson contains ordered content blocks and activities.
- An activity is a learner action: quiz, exercise, written submission, project or resource-based task.

A student is enrolled in a cohort/programme and receives course access through that enrolment. Avoid creating duplicate course copies solely because a new cohort starts.

## 8. Functional requirements

### FR-01 — Authentication and access
- Staff can invite users.
- Students can activate an invitation and sign in.
- Users can sign out and recover access through a verified process.
- Users have explicit institution membership and role assignments.
- Private content is inaccessible without an authorised session and valid enrolment/assignment.
- Backend authorization checks role, institution and resource scope.

### FR-02 — Programme and cohort management
- Administrators can create programmes and cohorts.
- A cohort has a name/code, programme, start/end dates, status and schedule configuration.
- Administrators can enrol students and assign instructors.
- Enrolment changes are auditable.
- A student can belong to more than one cohort if Academy policy permits.

### FR-03 — Learning paths and courses
- Administrators can create learning paths and set course ordering.
- Courses can be reused across paths.
- Courses have title, description, objectives, prerequisites, status and version.
- Administrators can create modules and order them.
- Published content is visible to eligible learners; drafts are not.

### FR-04 — Lesson authoring and delivery
- Staff can create lessons with ordered blocks: heading, rich text, code, image, video embed, callout, downloadable resource and activity reference.
- Lessons support preview before publishing.
- Learners can navigate between lessons and see completion requirements.
- Lesson content is responsive and accessible.
- Content is delivered online; attached resources can be made downloadable.

### FR-05 — Activities and assessments
MVP assessment types:
- Single-choice question
- Multiple-select question
- True/false question
- Short-answer question (instructor-graded in MVP unless exact-match auto-grading is deliberately configured)
- Written assignment
- Project submission with links and/or files

Assessment configuration:
- Instructions, availability window, due date, maximum score, passing score and attempt limit.
- Questions and answer keys are stored server-side.
- Correct answers and grading keys must never be sent to learner-facing APIs before an attempt is submitted or where disclosure would compromise the assessment.
- Objective questions are auto-graded on the server.
- Written/project submissions are manually graded by an authorised instructor.
- Grades and feedback are visible to the learner according to release status.

### FR-06 — Mixed-pace cohort scheduling
- A cohort has a schedule with course/module/assessment milestones and due dates.
- Learners may work ahead within published and available content.
- Learners can progress at their own pace between deadlines.
- Content can be released immediately or on a configured date.
- The system distinguishes `not_started`, `in_progress`, `submitted`, `awaiting_review`, `completed`, `overdue` and `locked` states where applicable.
- Late submission policy and grace period are configurable at cohort/assessment level.
- A deadline does not automatically erase learner work or prevent staff from granting an extension.

### FR-07 — Progress tracking
Track:
- Course/cohort enrolment
- Lesson started/completed
- Activity started/submitted/completed
- Assessment attempts, scores and submission status
- Manual grading and feedback status
- Due dates and overdue work

Progress must be derived from defined completion rules. A page view alone must not mark a lesson complete. Course progress should be calculated from required learning units and their completion states, with the rule visible and consistent.

### FR-08 — Instructor workspace
- List assigned cohorts and courses.
- View learners and their progress.
- Filter submissions by cohort, assessment, status and due date.
- Grade written/project submissions with rubric/score and feedback.
- Return work for revision if enabled by the assessment policy.
- View assessment performance summaries.

### FR-09 — Administration and reporting
- Manage users, memberships, roles, programmes, paths, courses, cohorts, enrolments and instructor assignments.
- View basic operational reports: enrolment counts, course completion, overdue submissions, assessment performance and ungraded work.
- Export simple CSV reports only where needed and authorised.
- Record audit events for publishing, role changes, enrolment changes, grade changes and important configuration changes.

### FR-10 — Downloadable resources
- Staff can attach downloadable files to lessons.
- Resource access follows the same enrolment and institution authorization rules as lesson access.
- Downloads should use private object storage and short-lived signed URLs or an authenticated download endpoint.
- File type and size limits, malware scanning and retention policy must be defined before production upload is opened broadly.

## 9. Non-functional requirements

### Security and privacy
- Server-side authorization on every protected API operation.
- Secure, HttpOnly cookies for browser sessions; avoid storing long-lived bearer tokens in localStorage.
- CSRF protection for cookie-authenticated state-changing requests.
- Password hashing and account recovery through established framework components.
- Input validation, output encoding and safe file handling.
- Rate limits on authentication and assessment submission endpoints.
- Audit log for privileged actions and grade changes.
- No cross-institution data leakage as the product expands.

### Performance
- Paginate lists and submissions.
- Avoid loading entire courses or cohort histories in a single response.
- Index common filters and foreign keys.
- Use object storage/CDN for media and downloads.
- Set performance budgets after baseline testing with realistic cohort size.

### Reliability and maintainability
- Database migrations are version-controlled.
- Critical business rules live in application/domain services, not UI components.
- Automated tests cover authorization, grading, scheduling and progress rules.
- Database backups and restore drills are required before production use.

### Accessibility and usability
- Responsive layouts for mobile-first access.
- Keyboard-accessible navigation and forms.
- Clear status, validation and feedback messages.
- Accessible media alternatives and meaningful document titles.
- Design for potentially constrained bandwidth: compressed media, downloadable files and no autoplay by default.

## 10. MVP acceptance criteria

The MVP is ready for a controlled pilot when this end-to-end scenario works:

1. An Academy administrator creates a programme and cohort.
2. The administrator creates a learning path and adds a course.
3. The administrator creates a module, lesson, resource and activity.
4. The administrator previews and publishes the course content.
5. The administrator enrols a student and assigns an instructor.
6. The student signs in and sees only their enrolled learning.
7. The student reads a lesson, downloads an authorised resource and completes an objective quiz.
8. The system records the attempt, server-side score and progress.
9. The student submits a written/project assignment.
10. The instructor sees the assigned submission, grades it and returns feedback.
11. The student sees the released grade and feedback.
12. The administrator sees cohort progress and overdue/ungraded work.
13. Unauthorized users cannot access the same records by changing IDs or calling the API directly.

## 11. Product decisions still requiring Academy confirmation

These are policy decisions, not reasons to block initial architecture:
- Whether the 16-week Web Development cohort has fixed weekly release dates or all content is visible from day one.
- Exact due-date and grace-period policy.
- Whether late work is accepted automatically, accepted with penalty or requires instructor approval.
- Grade scale, pass threshold and reassessment policy.
- Whether students can resubmit after feedback.
- Whether instructors may author/edit content or only grade in the first release.
- Maximum upload size, permitted file types and retention rules.
- Which backend-language route the Web Development programme will teach: Python or Java; Django or Spring Boot.
- Whether the 80-question Foundation aptitude test is delivered in the LMS in the first pilot or remains external.
