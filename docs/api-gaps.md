# CodeBac Frontend–Backend API Gaps & Spec Assumptions

**Reference Specification:** `CodeBac_Project_Specification_V4D.md` (Sections 9, 10, 14, 15, 22, 23)  
**Conventions (Section 15.4):** Base path `/api/v1`, JSON camelCase, UUID string IDs, ISO 8601 UTC dates, standard pagination `{ items, page, pageSize, totalCount }`, RFC 7807 Problem Details with `code`, and `Accept-Language: en | ar`.

All items below are mocked in `frontend/src/mocks/proposed/` when `VITE_USE_MOCKS=true`.

---

## 1. Question Bank Listing & Answer Check (S10)

**Gap:** Section 15.5 exposes questions only through quizzes and mock exams; there is no student endpoint to browse/filter standalone practice questions or self-check an answer without creating a graded attempt or awarding points.

### Proposed Endpoints

#### `GET /api/v1/questions`
- **Role:** `Student`
- **Query Params:** `search`, `unitId`, `lessonId`, `difficulty` (`Easy | Medium | Hard`), `type` (`MultipleChoice | TrueFalse`), `page`, `pageSize`
- **Response (`200 OK`):**
```json
{
  "items": [
    {
      "id": "uuid",
      "lessonId": "uuid",
      "lessonTitle": "Loops & Nested Iteration",
      "unitId": "uuid",
      "unitTitle": "Unit 3: Control Flow",
      "questionText": "What is printed by `for i in range(3): print(i)`?",
      "questionType": "MultipleChoice",
      "difficulty": "Easy",
      "textbookReference": "Secondary 1, p. 44",
      "options": [
        { "id": "uuid", "optionText": "0 1 2" },
        { "id": "uuid", "optionText": "1 2 3" }
      ]
    }
  ],
  "page": 1,
  "pageSize": 20,
  "totalCount": 42
}
```

#### `POST /api/v1/questions/{questionId}/check`
- **Role:** `Student`
- **Request:**
```json
{ "selectedOptionId": "uuid" }
```
- **Response (`200 OK`):** *(awards 0 points)*
```json
{
  "questionId": "uuid",
  "selectedOptionId": "uuid",
  "correct": true,
  "correctOptionId": "uuid",
  "explanation": "`range(3)` starts at 0 and stops before 3, producing 0, 1, 2."
}
```

---

## 2. Global Search Across Lessons & Exercises (S15)

**Gap:** Section 15.5 only defines `GET /glossary?search=`. The Global Search overlay (`Ctrl+K` / `/`) groups results across **lessons**, **glossary terms**, and **exercises**.

### Proposed Endpoint

#### `GET /api/v1/search?q=&limit=5`
- **Role:** `Student`
- **Response (`200 OK`):**
```json
{
  "lessons": [
    {
      "id": "uuid",
      "title": "Functions & Scope",
      "unitId": "uuid",
      "unitTitle": "Unit 4: Functions",
      "subjectTitle": "Secondary 1",
      "status": "InProgress"
    }
  ],
  "glossary": [
    {
      "id": "uuid",
      "termEn": "Recursion",
      "termAr": "الاستدعاء الذاتي",
      "definitionEn": "A function calling itself until reaching a base case.",
      "definitionAr": "دالة تستدعي نفسها حتى تصل إلى شرط التوقف."
    }
  ],
  "exercises": [
    {
      "id": "uuid",
      "title": "Trace Recursive Factorial",
      "lessonId": "uuid",
      "lessonTitle": "Recursion Basics",
      "difficulty": "Medium",
      "status": "NotStarted"
    }
  ]
}
```

---

## 3. Admin Dashboard Counts (A1)

**Gap:** Section 15.5 includes `GET /admin/audit-log`, `GET /admin/users`, and `GET /admin/content/{type}`, but no summary counts endpoint for Students, Parents, Pending Revisions, and Community Posts.

### Proposed Endpoint

#### `GET /api/v1/admin/dashboard`
- **Role:** `Admin`
- **Response (`200 OK`):**
```json
{
  "studentsCount": 4820,
  "parentsCount": 1340,
  "pendingRevisionsCount": 7,
  "communityPostsCount": 186,
  "changesRequestedCount": 1,
  "publishedContentCount": 42,
  "pipelineByType": [
    { "type": "lessons", "published": 8, "pending": 1, "changesRequested": 1 }
  ],
  "recentRevisions": [
    {
      "id": "uuid",
      "contentType": "lessons",
      "title": "Recursion Base Cases & Call Stack",
      "parentTitle": "Unit 3",
      "revisionStatus": "ChangesRequested",
      "latestRevisionId": "uuid",
      "isDeleted": false,
      "updatedAt": "2026-12-08T11:20:00Z"
    }
  ]
}
```
*(Optional fields `pipelineByType` and `recentRevisions` power A1's Curriculum Pipeline SVG chart and Revisions Needing Attention queue; omitted values render empty/hidden states cleanly.)*

---

## 4. Mark Best Answer in Community (S14)

**Gap:** Schema Section 14.4 includes `COMMUNITY_ANSWERS.is_best_answer` and Section 14.3 defines the single-best-answer rule, but Section 15.5 lacks an endpoint to mark an answer as best.

### Proposed Endpoint

#### `POST /api/v1/community/posts/{postId}/answers/{answerId}/best`
- **Role:** `Student` (post author only; returns `403` or `404` for non-authors)
- **Request:** empty body
- **Response (`200 OK`):**
```json
{
  "postId": "uuid",
  "bestAnswerId": "uuid",
  "updatedAt": "2026-12-08T10:15:00Z"
}
```
- **Behavior:** Clears `is_best_answer` on any previously pinned answer for the post and sets `is_best_answer = true` on `{answerId}` inside a transaction.

---

## 5. Community Listing for Admin Moderation (A7)

**Gap:** In Section 15.5, `GET /community/posts` and `GET /community/posts/{id}` are restricted to role `S` (`Student`), while `DELETE /community/posts/{id}` and `DELETE /community/answers/{id}` are role `A` (`Admin`). Admin page A7 needs to browse, search, and filter posts and their answers before deleting.

### Proposed Endpoint (or Role Extension)

#### `GET /api/v1/admin/community/posts?lessonId=&search=&page=&pageSize=`
*(Alternatively, grant role `A` read access on `GET /community/posts` and `GET /community/posts/{id}` with `search` query support.)*
- **Role:** `Admin`
- **Response (`200 OK`):** Standard paged list where each post includes `id`, `title`, `content`, `lessonId`, `lessonTitle`, `authorId`, `authorName`, `createdAt`, `answerCount`, `hasBestAnswer`, and `answers[]` (each with `id`, `authorName`, `content`, `isBestAnswer`, `createdAt`).

---

## 6. Reviewer Comment Readable by Admin (A5)

**Gap:** `CONTENT_REVIEWS.feedback` exists in Section 14.4 and `PUT /admin/revisions/{revisionId}` exists in Section 15.5, but there is no `GET /admin/revisions/{revisionId}` endpoint allowing an Admin to inspect the reviewer's comment and submitted JSON snapshot.

### Proposed Endpoint

#### `GET /api/v1/admin/revisions/{revisionId}`
- **Role:** `Admin`
- **Response (`200 OK`):**
```json
{
  "revisionId": "uuid",
  "contentType": "lessons",
  "contentId": "uuid",
  "revisionNumber": 3,
  "status": "ChangesRequested",
  "reviewerFeedback": "Please add a worked trace table and link the Recursion glossary term.",
  "reviewedAt": "2026-12-07T18:40:00Z",
  "createdAt": "2026-12-07T14:20:00Z",
  "contentData": {
    "unitId": "uuid",
    "title": "Recursion Basics",
    "content": "## Base Case\n...",
    "orderNumber": 4,
    "estimatedDuration": 25,
    "textbookReference": "Secondary 2 Part 1, p. 18",
    "glossaryTermIds": ["uuid"]
  }
}
```
- **Also proposed on `GET /admin/content/{type}` items:** include `latestRevisionId`, `revisionStatus` (`Published | PendingReview | ChangesRequested | Deleted`), and `parentTitle` so A3 can link directly to `/admin/revisions/:revisionId` when changes are requested.

---

## 7. AI Knowledge Sources Management (A9)

**Gap:** No table in Section 14.4 or endpoint in Section 15.5 exists for viewing, adding, or removing approved AI knowledge sources and tracking RAG indexing status.

### Proposed Endpoints

#### `GET /api/v1/admin/ai-sources?page=&pageSize=`
- **Role:** `Admin`
- **Response (`200 OK`):**
```json
{
  "items": [
    {
      "id": "uuid",
      "title": "Egyptian Baccalaureate CS Textbook — Secondary 1",
      "sourceType": "Textbook",
      "urlOrReference": "MOE-BAC-CS-S1-2026.pdf",
      "indexingStatus": "Indexed",
      "chunksCount": 148,
      "updatedAt": "2026-12-01T09:00:00Z"
    }
  ],
  "page": 1,
  "pageSize": 20,
  "totalCount": 3
}
```

#### `POST /api/v1/admin/ai-sources`
- **Role:** `Admin`
- **Request:** `{ "title": "...", "sourceType": "Textbook | CurriculumGuide | ApprovedNotes", "urlOrReference": "..." }`
- **Response (`201 Created`):** Created `AiKnowledgeSource` object (`indexingStatus: "Pending"` or `"Indexing"`).

#### `DELETE /api/v1/admin/ai-sources/{sourceId}`
- **Role:** `Admin`
- **Response (`204 No Content`)**

---

## 8. "Last Opened Lesson" for Dashboard (S2)

**Gap:** Section 15.5 `GET /progress/overview` lists overall completion, per-unit progress, points, streak, and badges, but does not define a `lastOpenedLesson` field for the dashboard's "Continue where you left off" card.

### Proposed Field on `GET /api/v1/progress/overview`
```json
{
  "lastOpenedLesson": {
    "lessonId": "uuid",
    "lessonTitle": "Tracing Nested Loops",
    "unitId": "uuid",
    "unitTitle": "Unit 3: Loops & Iteration",
    "subjectTitle": "Secondary 1",
    "completionPercent": 65,
    "lastUpdated": "2026-12-08T08:10:00Z"
  }
}
```
*(Null for brand-new students who have not opened any lesson yet, triggering the "Start your first lesson" empty state.)*

---

## 9. Exercise Full Solution (S5)

**Gap:** Business Rule 9.3 states that after 5 failed submissions (`Attempted`), the full solution unlocks. However, `EXERCISES` in Section 14.4 has no `solution_code` column and `GET /exercises/{id}` / `POST /exercises/{id}/submit` in Section 15.5–15.6 omit `solutionCode`.

### Proposed Contract
- Store `solution_code` on `EXERCISES` (or inside `CONTENT_REVISIONS.content_data`).
- Include `"solutionCode": string | null` in `GET /api/v1/exercises/{id}` and `POST /api/v1/exercises/{id}/submit` **only when** `status === "Attempted"` or `status === "Solved"`. Keep `solutionCode: null` for `NotStarted` or `< 5` unsolved attempts so solutions cannot be inspected early via network payloads.

---

## 10. Flagged Line & Error Explanation in Exercise Submit Response (S5)

**Gap:** Workflow 10.3 step 6 specifies showing the flagged line and a beginner-friendly error explanation when test cases fail, but the `POST /exercises/{id}/submit` contract in Section 15.6 omits these fields.

### Proposed Additions to `POST /api/v1/exercises/{id}/submit` (`201 Created`)
```json
{
  "submissionId": "uuid",
  "attemptNo": 2,
  "attemptsRemaining": 3,
  "status": "Attempted",
  "passedTests": 2,
  "totalTests": 5,
  "visibleResults": [
    { "testCaseId": "uuid", "passed": true, "actualOutput": "120\n" },
    { "testCaseId": "uuid", "passed": false, "actualOutput": "24\n" }
  ],
  "flaggedLine": 4,
  "errorExplanation": "Your loop stops one step too early because `range(1, n)` excludes `n`. Try `range(1, n + 1)`.",
  "pointsAwarded": 0,
  "totalPoints": 130,
  "aiReview": null,
  "solutionCode": null
}
```
- `aiReview` is `{ "status": "pending" }` only when `status === "Solved"` (all tests pass).

---

## 11. Exercise `language` Field & Deferred Language Support (S5 / A4)

**Gap (Section 14.4 & Section 23.2 #10):** The `EXERCISES` table in Section 14.4 has **no `language` column**, and Section 15.8 / 23.1 explicitly keep supported execution languages deferred (`GET /code/languages` is proposed).

### Frontend Implementation & Assumption
- `GET /api/v1/exercises/{id}` includes `"language": "python"` (defaulting to `"python"` if absent).
- The frontend reads `exercise.language` and maps it through a `languageToExtension` registry (`src/lib/code/languages.ts`), currently loading `@codemirror/lang-python` for `"python"` so future languages can be plugged in without UI refactoring.
- **Admin Editor (A4):** Per project decision, **do not** add a `language` input field to the Admin Exercise editor until the database schema and supported languages list are finalized.

---

## 12. Additional V4D Specification Conflicts & Proposed Contracts

| # | Area | Conflict / Gap Found in V4D | Frontend Behavior & Proposed Backend Resolution |
|---|---|---|---|
| 12.1 | **Leaderboard fields (S13 vs. `/`)** | Landing page preview shows `% completed`, whereas V4D 9.8/15.5 + prompt require `rank`, `fullName`, `badgeLevel`, `totalPoints`. | `/` keeps the landing preview visuals; **S13** displays `rank`, `fullName`, `badgeLevel`, `totalPoints` (plus pinned caller row & Cairo Sat–Fri window note). |
| 12.2 | **Lesson video & glossary (S4 / A4)** | `LESSONS` table (14.4) has no `youtube_url` column. | YouTube URLs are stored as `LEARNING_RESOURCES` with `resourceType: "video"`. Lesson `content` is Markdown (raw HTML disabled); glossary terms link via `LESSON_GLOSSARY_TERMS`. |
| 12.3 | **Suspend vs. Ban user (`A2`)** | V4D 23.2 #5 notes `USERS` only has `is_active`, losing the distinction between suspended and banned. | Mock API tracks `accountStatus: "Active" | "Suspended" | "Banned"`; proposes adding a `status` column or Identity lockout tag if Admins need distinct states. |
| 12.4 | **Admin self-protection (`A2`)** | Prompt forbids Admins from suspending or banning themselves; V4D 15.5 omits this error case. | UI disables Suspend/Ban on the current Admin's own row; propose `409 SELF_ACTION_NOT_ALLOWED`. |
| 12.5 | **Single-item Admin content fetch (`A4`)** | Section 15.5 lists `GET /admin/content/{type}` (list) and `PUT /admin/content/{type}/{id}` (update), but no `GET /admin/content/{type}/{id}` for populating edit forms. | Propose `GET /api/v1/admin/content/{type}/{id}` returning the latest published/editable fields, plus `POST /admin/content/{type}` returning `{ revisionId, status }` so A4 can immediately submit for review. |
| 12.6 | **First-login Welcome trigger (`S1`)** | `POST /auth/login` (15.6) returns `user` and `streak`, with no explicit first-login indicator. | Propose `"isFirstLogin": boolean` inside `POST /auth/login` response (`user` or root) to route first-time students to `/app/welcome`. |
| 12.7 | **Quiz & Mock Exam symmetry (`S9`)** | Section 15.5 says mock exams share the same shape as quizzes, omitting `PUT /mock-exams/{id}/attempts/{attemptId}/answers` and `expiresAt`. | Assume `POST /mock-exams/{id}/attempts` returns `{ attemptId, expiresAt, durationMinutes, questions }` and `PUT /mock-exams/{id}/attempts/{attemptId}/answers` persists selections during the timed exam. |
| 12.8 | **Progress history (`S11`)** | `GET /progress/overview` does not explicitly list quiz/mock-exam score history for the S11 chart + table. | Propose `assessmentsHistory: [{ id, kind, title, score, maxScore, countedScore, submittedAt }]` in `GET /progress/overview`. |
| 12.9 | **Additional error codes (`15.4`)** | V4D 15.4 lists 16 error codes, omitting explicit code strings for `429` rate limit, `403` wrong role, `400/410` verify/reset tokens, and AI rate limits. | Frontend maps all 16 V4D codes plus `RATE_LIMITED` (`429`), `AI_RATE_LIMITED` (`429`), `FORBIDDEN` (`403`), and `INVALID_OR_EXPIRED_TOKEN` (`400`/`410`). |
| 12.10 | **Temporary mock verification bypass (`X2`)** | During UI development before connecting the live backend email service, new signups need immediate entry without blocking on an email verification inbox. | Controlled by `env.skipEmailVerification` (`VITE_SKIP_EMAIL_VERIFICATION`, defaulting to match `VITE_USE_MOCKS`). When `true`, mock registrations mark `emailVerified: true` and `/register` immediately signs the student in to `/app/welcome`; switching `VITE_USE_MOCKS=false` (or `VITE_SKIP_EMAIL_VERIFICATION=false`) restores the check-email screen and `/verify-email` flow. |
| 12.11 | **Admin editor reference pickers (`A4` / `A6`)** | Admin Content Editor and AI Draft generator need dropdown options across all content statuses (Subjects, Units, Lessons, Questions, Glossary Terms) rather than student-filtered progress payloads. | Propose `GET /api/v1/admin/references` returning lightweight `{ subjects, units, lessons, questions, glossaryTerms }` lists for Admin editors and pickers. |
| 12.12 | **Admin AI Draft Questions endpoints (`A6`)** | V4D Section 15.7 documents `POST /internal/generate-questions` between Main Backend and AI Service, without exposing corresponding `/api/v1/admin/ai-questions*` routes in Section 15.5. | Propose `GET /api/v1/admin/ai-questions`, `POST /api/v1/admin/ai-questions/generate`, `POST /api/v1/admin/ai-questions/{draftId}/submit`, and `DELETE /api/v1/admin/ai-questions/{draftId}` for reviewing, editing, and queueing generated drafts. |
| 12.13 | **Parent multi-student linking after registration (`Pa`)** | V4D Section 9.9 confirms a Parent can link multiple students using each student's single-use code, while Section 15.5 only exposes `POST /auth/register/parent`. | Propose `POST /api/v1/parent/students/link` (`{ "linkingCode": "CB-..." }`) returning `LinkedStudentSummary` so signed-in Parents can link additional students cleanly. |
| 12.14 | **Reviewer queue & diff payload (`R`)** | V4D Section 15.5 defines `GET /review/revisions?status=pending` and `GET /review/revisions/{id}` without full response schemas. | Frontend expects `{ items, page, pageSize, totalCount, counts: { pending, changesRequested, published }, nextPendingRevisionId }` for queue filtering and `{ contentData, publishedData, diffFields, isNewContent, reviewerFeedback }` for inspection. |
| 12.15 | **First-login student profile setup (`S1`)** | The four-step setup collects avatar, governorate, city, school, grade, and study type; V4D 15.5 only defines `PUT /users/profile` for full name, gender, and student leaderboard opt-in. | The frontend mock accepts and returns these setup fields through `PUT /users/profile`. Extend the real profile contract and user storage before connecting this flow to production. The parent step displays the existing student linking code from `GET /users/me/linking-code`. |
| 12.16 | **Audit Log action & entity localization (`A8` / `A1`)** | `GET /admin/audit-log` returns machine action codes (`REQUEST_CHANGES`, `SUSPEND_USER`, etc.) and entity type slugs (`users`, `lessons`, `ai-sources`). | Keep API `action` and `entityType` as stable machine codes (plus optional `?action=` filter query param, and optional `?resolution=unanswered|resolved` on `GET /admin/community/posts`); the frontend translates them client-side into short localized labels (`src/features/admin/utils/auditLabels.ts`) with safe fallback to the raw code. |
| 12.17 | **Bilingual display fields across Admin / Reviewer / Parent (`A` / `R` / `Pa`)** | Curriculum entities have both English (`title`) and Arabic (`titleAr`) titles, while V4D list DTOs only show `title`. | Mock endpoints include optional `*Ar` fields (`titleAr`, `parentTitleAr`, `subjectTitleAr`, `unitTitleAr`, `lessonTitleAr`, `entityTitleAr`, `reviewerFeedbackAr`) resolved client-side via `pickLocalized(en, ar, i18n.language)` so switching `AR ↔ EN` updates immediately without refetching. |
| 12.18 | **Role-aware Notifications list (`S` / `R` / `A` / `Pa`)** | V4D Section 15 does not yet define in-app notification feed endpoints. | Propose `GET /api/v1/notifications?unreadOnly=&category=&page=&pageSize=` returning `{ items, unreadCount, totalCount }`, `POST /api/v1/notifications/{id}/read`, and `POST /api/v1/notifications/read-all`, with role-scoped items (Student, Reviewer, Admin, Parent) and optional `titleAr`/`bodyAr` fields. |
| 12.19 | **Social Q&A feed previews, discovery summary, filters & helpful likes (`S14`)** | V4D `GET /community/posts` returns only title/metadata without body excerpt, code preview, likes, discovery summary, or status/sort filters. | Propose optional fields on `CommunityPostSummary` (`contentExcerpt`, `codeSnippet`, `likesCount`, `likedByMe`, `bestAnswerPreview`, `lessonTitleAr`), optional `summary: { totalQuestions, solvedQuestions, topHelpers }` on `GET /community/posts`, optional `?status=all\|unanswered\|solved&sort=latest\|popular` query params, and `POST /community/posts/{postId}/like` + `POST /community/posts/{postId}/answers/{answerId}/like`. All new fields are optional so the UI degrades cleanly with a minimal V4D backend (hiding Top Helpers when empty); bookmarks (`Saved`) are persisted client-side in `localStorage`. |
| 12.20 | **Community author edit/delete & student violation reporting (`S14` / `5.11` / `16.6`)** | V4D 15.5 restricts `DELETE /community/posts/{id}` and `/answers/{id}` to Admin only, and has no author-edit or report endpoint. | Propose `PUT /api/v1/community/posts/{postId}` (author-only edit; `403` otherwise), dual-role `DELETE /api/v1/community/posts/{postId}` (Admin any post, or Student own post only), `DELETE /api/v1/community/posts/{postId}/answers/{answerId}` (author-only), and `POST /api/v1/community/posts/{postId}/report` (`{ reason, answerId? }`, returning `201`). |
| 12.21 | **Assessment previous attempts list (`S8` / `S9`)** | `GET /quizzes/{id}` & `GET /mock-exams/{id}` report `attemptsUsed` and `countedScore` without listing individual past attempts for comparison. | Propose optional `attemptsHistory?: [{ attemptId, attemptNo, score, maxScore, submittedAt }]` on `AssessmentDetail` so students can open any attempt result directly. |
| 12.22 | **AI Tutor Socratic mode (`S4` / `13.11`)** | V4D 13.11 describes Socratic step-by-step problem solving, while `POST /ai/tutor` has no mode flag. | Propose optional `mode?: "default" | "socratic"` in `POST /api/v1/ai/tutor` request body. |
| 12.23 | **Cross-type Admin revisions queue (`A1` / `A5`)** | V4D 15.5 exposes per-type `GET /admin/content/{type}` only, so the Admin dashboard cannot link to a single queue of pending or change-requested revisions across all 10 content types. | Propose `GET /api/v1/admin/revisions?status=Attention\|PendingReview\|ChangesRequested\|Published\|All&type=&search=&page=&pageSize=` returning `{ items, page, pageSize, totalCount, counts: { pending, changesRequested, published } }`. |
| 12.24 | **Admin community reports queue, dismiss & moderator reply (`A7` / `5.11`)** | V4D 5.11 describes moderation of reported content and moderator replies, without corresponding Admin endpoints in 15.5. | Propose `?resolution=reported` filter and `reportedCount` + per-post `reports[]` / `reportsCount` / `authorStatus` / `authorRole` on `GET /api/v1/admin/community/posts`, plus `POST /api/v1/admin/community/posts/{postId}/reply` (`201`, `isModeratorReply: true`) and `POST /api/v1/admin/community/posts/{postId}/reports/dismiss` (`200`). |
| 12.25 | **Admin user details drawer & password reset (`A2`)** | Section 15.5 lists `GET /admin/users` without a single-user inspection endpoint (linked students, progress summary, review stats, recent audit logs) or an admin-triggered password reset email. | Propose `GET /api/v1/admin/users/{userId}` returning `AdminUserDetail` and `POST /api/v1/admin/users/{userId}/reset-password` returning `{ sent, email }` and logging `TRIGGER_PASSWORD_RESET`. |
| 12.26 | **Global AI knowledge sources summary & re-index (`A9`)** | Per-page stats on `GET /admin/ai-sources` miss totals on other pages, and failed/pending sources lack a retry/re-index action. | Propose optional `summary: { indexedCount, pendingCount, failedCount, totalChunks }` on `GET /api/v1/admin/ai-sources` and `POST /api/v1/admin/ai-sources/{sourceId}/reindex` returning the updated source (`200`). |
| 12.27 | **Admin dashboard analytics & audit log date range (`A1` / `A8`)** | Section 15.5 has no Admin learning analytics series or date-range filter parameters on `GET /admin/audit-log`. | Propose optional `dailyActiveStudents` and `weakestTopics` on `GET /api/v1/admin/dashboard`, plus optional `?dateFrom=YYYY-MM-DD&dateTo=YYYY-MM-DD` query params on `GET /api/v1/admin/audit-log`. |
| 12.28 | **Parent unlink student, activity history & weekly report (`Pa` / `5.12` / `16.3`)** | V4D Section 5.12 requires showing completed lessons and activity without exposing source code/AI chats, and parents need an unlink flow + weekly printable report. | Propose `DELETE /api/v1/parent/students/{studentId}` (`204`), plus optional `lastActiveAt`, `completedLessons[]`, `exerciseProgress[]` (status-only: `Solved \| Attempted \| NotStarted`, zero code), and `weeklySummary` on `GET /api/v1/parent/students/{studentId}/dashboard`. |
| 12.29 | **Reviewer history, productivity stats, next-pending & decision history (`R`)** | V4D 15.5 omits a reviewer history query, productivity stats, sequential `nextPendingRevisionId`, and revision decision history on `GET /review/revisions/{id}`. | Propose `?status=Reviewed` filter and `stats: { reviewedToday, reviewedThisWeek }` on `GET /api/v1/review/revisions`, plus `nextPendingRevisionId` (on detail/approve/request-changes) and `decisionHistory[]` on `GET /api/v1/review/revisions/{revisionId}`. |

