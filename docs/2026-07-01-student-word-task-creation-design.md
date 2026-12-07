# Student Word Task Creation Design

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Let students create their own word test and word review tasks from the student word pages, while keeping those tasks visible in both the student task list and the teacher-side assignment detail views for the same store.

**Architecture:** Reuse the existing word test and word review task tables, assignment tables, submission flow, and review progress flow. Add student-only creation endpoints that force the assignment target to the current student. Change teacher-side detail queries from "tasks created by this teacher" to "tasks for this teacher's store", and return task source metadata so teacher UI can label teacher-published tasks separately from student-created tasks.

**Tech Stack:** React, TypeScript, Spring Boot, Spring Data JPA, PostgreSQL.

---

## Context

Teacher-side word tests currently use this flow:

- `POST /tests/word-tests/publish`
- create `word_tests`
- create one `test_assignments` row per selected student
- student pages read `/tests/word-tests/student-assignments`
- teacher pages read `/tests/word-tests/teacher-assignments`

Teacher-side word reviews use the matching flow:

- `POST /tests/word-reviews/publish`
- create `word_review_tasks`
- create one `word_review_assignments` row per selected student
- create per-word `word_review_word_progress` rows
- student pages read `/tests/word-reviews/student-assignments`
- teacher pages read `/tests/word-reviews/teacher-assignments`

The current teacher detail query only returns rows where `created_by` equals the current teacher. That cannot show student-created tasks because student users are not bound to a specific teacher; they are only related to teachers through the same store. The confirmed product direction is to make teacher details a store-level view that includes teacher-published and student-created rows, with a visible source label.

## Files

- Modify: `E:/work/zip/dev/backend/test-service/src/main/java/com/kineticscholar/testservice/controller/TestController.java`
- Modify: `E:/work/zip/dev/backend/test-service/src/main/java/com/kineticscholar/testservice/service/TestService.java`
- Modify: `E:/work/zip/dev/backend/test-service/src/main/java/com/kineticscholar/testservice/service/impl/TestServiceImpl.java`
- Modify: `E:/work/zip/dev/backend/test-service/src/main/java/com/kineticscholar/testservice/model/WordTest.java`
- Modify: `E:/work/zip/dev/backend/test-service/src/main/java/com/kineticscholar/testservice/model/WordReviewTask.java`
- Modify: `E:/work/zip/dev/backend/test-service/src/main/java/com/kineticscholar/testservice/repository/WordTestRepository.java`
- Modify: `E:/work/zip/dev/backend/test-service/src/main/java/com/kineticscholar/testservice/repository/WordReviewTaskRepository.java`
- Modify: `E:/work/zip/dev/backend/test-service/src/main/java/com/kineticscholar/testservice/dto/WordTestAssignmentView.java`
- Modify: `E:/work/zip/dev/backend/test-service/src/main/java/com/kineticscholar/testservice/dto/WordReviewAssignmentView.java`
- Modify: `E:/work/zip/dev/backend/test-service/src/main/java/com/kineticscholar/testservice/config/TestServiceScopeSchemaMigrationRunner.java`
- Modify: `E:/work/zip/dev/backend/test-service/src/main/java/com/kineticscholar/testservice/service/TestServiceCurrentUserResolver.java`
- Modify: `E:/work/zip/dev/backend/test-service/src/main/java/com/kineticscholar/testservice/service/impl/TestServiceCurrentUserResolverImpl.java`
- Modify: `E:/work/zip/dev/database/init/01_kineticscholar_init.sql`
- Modify: `E:/work/zip/dev/front/src/lib/auth.ts`
- Modify: `E:/work/zip/dev/front/src/components/teacher/TeacherWordTest.tsx`
- Modify: `E:/work/zip/dev/front/src/components/teacher/TeacherWordReview.tsx`
- Modify: `E:/work/zip/dev/front/src/components/student/WordTestView.tsx`
- Modify: `E:/work/zip/dev/front/src/components/student/WordReviewView.tsx`
- Add: shared frontend word task creation components/helpers under `E:/work/zip/dev/front/src/components/...`

## Data Model

Add explicit source metadata to both task master tables:

- `word_tests.created_role`: `teacher` or `student`
- `word_tests.source_type`: `teacher_publish` or `student_self_created`
- `word_review_tasks.created_role`: `teacher` or `student`
- `word_review_tasks.source_type`: `teacher_publish` or `student_self_created`

Existing rows should default to:

- `created_role = teacher`
- `source_type = teacher_publish`

Student-created rows should use:

- `created_by = current student id`
- `created_role = student`
- `source_type = student_self_created`
- `store_code = current student's resolved store code`

This keeps the existing task ownership value useful, but removes ambiguity for teacher-side filtering and labeling.

`TestServiceCurrentUserResolver` currently returns only the current user's id. Extend it with a current-user profile method or equivalent DTO so the test service can obtain the authenticated student's `storeName` and normalize it with the same store-code rules used by the frontend teacher pages. Student-create endpoints must not rely on a client-provided store code as the source of truth.

## Backend Behavior

### Student Word Test Creation

Add `POST /tests/word-tests/student-create`.

The endpoint must:

- require a student session
- ignore any `studentIds` supplied by the client
- set `studentIds` to only the current student
- require non-empty scopes and items
- validate the same `testType`, `passScore`, and content payload as teacher publishing
- persist to the existing `word_tests` and `test_assignments` tables
- mark the task source as student-created

It may reuse the existing `PublishWordTestRequest` request shape to avoid divergent frontend payloads.

### Student Word Review Creation

Add `POST /tests/word-reviews/student-create`.

The endpoint must:

- require a student session
- ignore any `studentIds` supplied by the client
- set `studentIds` to only the current student
- require non-empty scopes and items
- validate the same quota and mode flags as teacher publishing
- persist to the existing `word_review_tasks`, `word_review_assignments`, and `word_review_word_progress` tables
- mark the task source as student-created

It may reuse the existing `PublishWordReviewRequest` request shape.

### Shared Creation Logic

Refactor the existing service methods internally so both teacher publishing and student creation call one core method per task type:

- word test core creation: creator id, creator role, source type, store code, target student ids, request
- word review core creation: creator id, creator role, source type, store code, target student ids, request

The public teacher methods keep teacher-only authorization. The new student methods keep student-only authorization.

### Teacher Detail Queries

Change teacher detail data retrieval to return rows for the current teacher's store, not just rows created by the current teacher.

For word tests:

- query `word_tests` by `store_code`
- join/load assignments for those tests
- return assignment rows for all tests in that store
- include source metadata in `WordTestAssignmentView`

For word reviews:

- query `word_review_tasks` by `store_code`
- join/load assignments for those tasks
- return assignment rows for all tasks in that store
- include source metadata in `WordReviewAssignmentView`

The current endpoint paths can remain stable:

- `GET /tests/word-tests/teacher-assignments?storeCode=...`
- `GET /tests/word-reviews/teacher-assignments?storeCode=...`

The server should still require a teacher session before returning store-level details.

## Frontend Behavior

### Shared Creation UI

Extract the teacher-side right-panel behavior into reusable pieces:

- title and numeric/mode controls
- textbook tree loading from `lexiconApi.getTextbookScopes`
- unit/group/source selection state
- selected scope parsing
- content item loading and payload construction

The teacher pages keep their current student selector and publish layout. The student pages use only the creation panel inside a modal.

### Student Word Test Page

Add a create button near the student word test list header.

When clicked:

- open a modal
- show the same word/phrase, dictation/translation, pass score, title, and textbook tree selection controls as teacher word test publishing
- omit student selection
- submit to `wordTestApi.createForStudent`
- refresh `wordTestApi.getStudentAssignments`
- close the modal on success

The newly created assignment should appear immediately in the pending list because it uses the existing student assignment endpoint.

### Student Word Review Page

Add a create button near the student word review list header.

When clicked:

- open a modal
- show the same daily quota, spelling toggle, Chinese-to-English toggle, title, and textbook source selection controls as teacher word review publishing
- omit student selection
- submit to `wordReviewApi.createForStudent`
- refresh `wordReviewApi.getStudentAssignments`
- close the modal on success

The newly created review should appear immediately in the pending list because it uses the existing student assignment endpoint.

### Teacher Pages

Teacher detail rows should show a source label:

- teacher-published rows: teacher published
- student-created rows: student created

The existing student name map can still resolve `userId` to display the affected student. Student-created tasks should not be hidden by `createdBy` mismatch.

## Error Handling

- Student create endpoints must reject non-student sessions.
- Teacher publish endpoints must continue rejecting non-teacher sessions.
- Student create endpoints must not trust client-provided `studentIds`.
- Empty scope and empty item payloads return the same validation errors as teacher publish.
- Store code must be resolved from the authenticated student profile on the backend. If the frontend sends `storeCode`, the backend ignores it for student-created tasks.
- Teacher detail endpoints must require teacher authorization even though they query by store.

## Testing

- Backend controller auth tests:
  - student can call student-create
  - teacher cannot call student-create
  - student cannot call teacher publish
- Backend service tests:
  - student word test creation creates one assignment for the current student only
  - student word review creation creates one assignment and progress rows
  - source fields are set correctly for teacher-published and student-created tasks
  - teacher assignment query by store includes student-created rows
- Frontend model/API tests:
  - `wordTestApi.createForStudent` calls the new endpoint
  - `wordReviewApi.createForStudent` calls the new endpoint
  - shared payload builders preserve teacher-side item construction behavior
- Manual local verification:
  - create a student word test, verify it appears on the student word test page
  - complete the test, verify score/status persists
  - create a student word review, verify it appears on the student word review page
  - complete a review session, verify progress persists
  - open teacher word test and word review detail views for the same store, verify the student-created rows appear with source labels

## Self-Review

- The design does not create separate task systems for student-created work.
- The design does not invent a student-to-teacher binding.
- Teacher detail visibility is store-level, matching the confirmed product direction.
- Student-created tasks write to the same database task and assignment tables used by existing student pages.
- Client-provided student IDs are not trusted for student creation.
- Source metadata is explicit and queryable instead of only hidden in JSON.
