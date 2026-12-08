# CodeBac — Project Specification

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Users](#2-users)
3. [Project Objectives](#3-project-objectives)
4. [Project Scope](#4-project-scope)
5. [Functional Requirements](#5-functional-requirements)
6. [Non-Functional Requirements](#6-non-functional-requirements)
7. [System Features](#7-system-features)
8. [User Roles & Permissions](#8-user-roles--permissions)
9. [Business Rules](#9-business-rules)
10. [System Workflows](#10-system-workflows)
11. [System Architecture](#11-system-architecture)
12. [Technology Stack](#12-technology-stack)
13. [AI Architecture](#13-ai-architecture)
14. [Database Overview](#14-database-overview)
15. [API Overview](#15-api-overview)
16. [Security Requirements](#16-security-requirements)
17. [Quality Requirements](#17-quality-requirements)
18. [Project Constraints](#18-project-constraints)
19. [Assumptions & Dependencies](#19-assumptions--dependencies)
20. [Development Methodology](#20-development-methodology)
21. [Documentation Structure](#21-documentation-structure)
22. [Current Project Decisions](#22-current-project-decisions)
23. [Open Questions / Decisions Pending](#23-open-questions--decisions-pending)
24. [Change Log](#24-change-log)

---

## AI Instructions

You are assisting the development team of **CodeBac**.

This document is the **single source of truth** for the CodeBac project. Use it as the primary reference when answering questions, generating code, designing system components, creating diagrams, or making technical recommendations related to the project.

### 1. Source of Truth

- Treat the information explicitly defined in this document as the current project truth.
- Do not invent features, requirements, technologies, actors, business rules, APIs, database entities, or architectural decisions.
- Do not assume that a feature exists simply because it would be common or useful for a platform like CodeBac.
- If information is missing, state clearly that it is **not defined in the project specification**.
- If a requested decision has not been made yet, do not present a suggestion as an existing project decision.

### 2. Distinguish Facts from Suggestions

Always distinguish between:

- **Confirmed** — explicitly approved project decisions.
- **Planned** — intended project features or work.
- **Pending** — decisions that have not been finalized.
- **Proposed** — new ideas suggested during discussion.

When proposing something new, explicitly label it as a **Proposal** and do not treat it as part of the existing system.

### 3. Consistency

Follow the terminology used in this specification. Keep feature names, user roles, architecture, technology choices, and database entities consistent. If two sections conflict, identify the conflict, do not silently choose one, and ask for clarification.

### 4. Requirements

Do not convert suggestions into requirements automatically. Preserve the distinction between Functional and Non-Functional Requirements. Every requirement should be specific, clear, and testable where possible.

### 5. Architecture

Follow the architecture documented in this specification. Respect the responsibilities of each component. Do not move responsibilities between Frontend, Backend, AI Service, Database, or External Services without explicitly stating the change.

### 6. AI Features

Treat the documented curriculum as the primary knowledge source. Do not assume the AI should answer questions outside the defined scope. Preserve the documented AI grounding and safety requirements.

### 7. Database

Use the documented entities and relationships as the source of truth. Any new entity, relationship, attribute, or constraint must be identified as a proposal.

### 8. API

Follow the documented backend architecture. Keep authentication and authorization consistent. Clearly distinguish between existing and proposed APIs.

### 9. Diagrams

Base diagrams on the documented requirements and scope. Do not add undocumented functionality. Keep terminology consistent.

### 10. Code Generation

Follow the project's documented technology stack and architecture. Do not introduce unnecessary libraries, frameworks, or patterns.

### 11. Handling Missing Information

If the specification does not contain enough information to answer confidently, say what is missing. Do not fill the gap with assumptions. Provide a clearly labeled proposal if useful.

### 12. Scope Control

Do not expand the project scope automatically. State that a feature is outside scope, and offer it as a **Proposal** only.

### 13. Response Style

Be precise and practical. Prefer project-specific answers. Clearly separate facts, analysis, and proposals. When there are multiple valid options, explain the trade-offs.

### 14. Priority Rule

1. Confirmed project decisions
2. Project requirements and scope
3. Project architecture and technical documentation
4. Documented assumptions and constraints
5. Clearly labeled proposals
6. General software engineering knowledge

Never present levels 5 or 6 as established CodeBac decisions.

------------------------------------------------------------------------

> **Status:** V4 - Draft  
> **Project:** CodeBac  
> **Domain:** Egypt's Baccalaureate Programming Curriculum  
> **Prepared:** November 2026  
> **Source Basis:** CodeBac Project Proposal and all confirmed project decisions through V3  
> **V4 changes:** The deferred technical sections are now specified in detail: ORM and data access (14.5), full REST API endpoint catalog and conventions (Section 15), internal AI Service API (15.6), AI model strategy (13.1), RAG design (13.2), Code Runner contract (11.6), service resilience (11.7), and the technology stack (Section 12). **Every technical item added in V4 is labeled Proposed until approved. Nothing in V4 changes a Confirmed product decision.** The gaps and risks found while writing V4 are listed in Section 23.2. See the Change Log (Section 24).

------------------------------------------------------------------------

## 1. Project Overview

### 1.1 Project Name

**CodeBac**

### 1.2 Project Description

CodeBac is a specialized digital learning platform designed around Egypt's official Baccalaureate Computer Science and Programming curriculum.

The platform provides students with a structured learning journey that connects:

- Official curriculum content
- Interactive lessons
- Practical coding
- Assessments
- Progress tracking
- AI-powered learning assistance

CodeBac is focused on the specific Baccalaureate curriculum rather than acting as a general-purpose learning platform.

### 1.3 Vision

> **To become the trusted digital study companion for Egypt's Baccalaureate Computer Science and Programming curriculum.**

### 1.4 Problem Statement

The introduction of Computer Science and Programming into the Baccalaureate system creates several challenges for students:

- The subject is new and unfamiliar to many students.
- The official curriculum is large and technically dense.
- Students may have limited guided practice material.
- There is a gap between learning programming theory and actually writing and testing code.
- Existing learning platforms are generally not designed around the specific Egyptian Baccalaureate syllabus.
- Students may struggle to understand what they have completed, what they should study next, and which topics need more revision.

### 1.5 Main Goal

The main goal of CodeBac is to provide a curriculum-aligned learning environment where Baccalaureate students can understand theoretical concepts, practice programming, assess their knowledge, receive AI-assisted guidance, and track their learning progress.

------------------------------------------------------------------------

## 2. Users

### 2.1 Baccalaureate Students

Students are the primary users of CodeBac.

They should be able to:

- Browse the official curriculum.
- Study lessons.
- Use visual learning materials.
- Practice programming through the web-based code editor.
- Solve coding exercises.
- Take quizzes.
- Practice exam-style questions.
- Take mock exams.
- Ask the AI Tutor for help.
- Receive AI-generated practice.
- Review their performance.
- Track their progress.
- Earn points and badges.
- Maintain a study streak.
- Update their profile.
- Participate in community activities when available.

### 2.2 Parents

Parents have a monitoring role.

They should be able to:

- Access a linked student's progress.
- View completed lessons.
- View quiz performance.
- View study activity and related progress information.
- Monitor the student's learning without modifying the student's academic data.

The parent dashboard is intended to be read-only.

A parent can be linked to more than one student (see Section 9.9).

### 2.3 Admins

Admins are responsible for managing and maintaining the platform's educational content and administrative functions.

**Confirmed (V2) — Admin permissions:**

- Manage curriculum content (Subjects, Units, Lessons, Exercises, Questions, Quizzes, Mock Exams, Glossary Terms, Learning Resources, Summaries).
- Manage users: view all student accounts and profiles; suspend or ban any user account (Student, Parent, or Reviewer).
- Promote/assign the Reviewer role to a user.
- Manage community content: view all community posts and delete any post.
- Manage platform-level settings.
- Manage approved AI knowledge sources.
- Restore soft-deleted content.

### 2.4 Reviewers

Reviewers are a separate user role responsible for approving educational content before it is published (see Section 10.10).

They should be able to:

- View content revisions submitted for review.
- Approve a revision.
- Request changes on a revision with comments.

Reviewers cannot directly modify educational content.

Reviewer accounts are created through the same administrative process as Admin accounts (not through public registration).

------------------------------------------------------------------------

## 3. Project Objectives

The main objectives of CodeBac are:

1. Provide a structured learning platform aligned with the official Baccalaureate curriculum.
2. Reduce the gap between theoretical programming concepts and practical coding.
3. Give students a clear view of the curriculum and their learning progress.
4. Provide interactive coding practice without requiring local development setup.
5. Provide assessments that help students measure their understanding.
6. Help students identify weak topics and areas that require revision.
7. Provide AI-powered educational assistance during the learning process.
8. Support exam preparation through question banks and mock exams.
9. Provide parents with visibility into their child's academic progress.
10. Improve student engagement through controlled gamification features.

------------------------------------------------------------------------

## 4. Project Scope

### 4.1 In Scope

The planned platform scope includes:

- Curriculum map
- Curriculum-aligned lessons
- Text-based educational content
- Visual learning materials
- Official textbook cross-references
- Bilingual glossary
- In-browser code editor
- Coding exercises
- Automatic exercise checking
- Progressive hints
- Beginner-friendly coding error explanations
- Post-lesson quizzes
- Exam-style question bank
- Mock exams
- Student performance dashboard
- AI Tutor
- AI Code Review
- AI Question Generator
- Personalized learning recommendations
- AI lesson summaries
- Step-by-step problem solving
- Points and badges
- Leaderboard
- Daily streak
- Community Q&A
- Inter-community challenges (last Sprint)
- Parent dashboard
- Smart search
- User profile management

### 4.2 Scope Principle

The project should prioritize the features that directly support the core learning journey:

> **Curriculum → Lesson → Practice → Assessment → Feedback → Progress**

------------------------------------------------------------------------

## 5. Functional Requirements

### 5.1 Authentication and Accounts

The system shall:

- Allow users to register.
- Allow users to log in.
- Allow users to log out.
- Allow users to update their profile.
- Identify the user's role (Student, Parent, Admin, or Reviewer).
- Restrict role-specific functionality according to permissions.

Authentication details are defined in Sections 11.6 and 16.1.

### 5.2 Curriculum

The system shall:

- Display the official curriculum structure.
- Organize curriculum content into appropriate units and lessons.
- Allow students to open lessons directly from the curriculum map.
- Display lesson progress.
- Provide curriculum-aligned learning content based on the official Baccalaureate Computer Science and Programming curriculum.

### 5.3 Lessons

The system shall:

- Provide curriculum-aligned lessons.
- Support text-based lesson content.
- Support visual explanations where available.
- Track lesson progress.
- Allow students to mark or reach lesson completion according to defined business rules.

### 5.4 Glossary

The system shall:

- Identify supported technical terms.
- Provide definitions for technical terms.
- Support simple Arabic and English definitions.
- Display glossary information without requiring the student to leave the lesson.

### 5.5 Code Editor

The system shall:

- Provide an in-browser code editor.
- Support the programming language used by the official curriculum.
- Allow students to write code.
- Allow students to run code.
- Display program output.
- Provide starter code where applicable.

**Observation (from the curriculum maps, not a decision):** The Secondary 1 curriculum map lists Python in Unit 12 (Programming) and HTML, CSS, and JavaScript in Unit 13 (Generative AI & Web Application Development). The Secondary 2 maps cover web architecture, data, and AI concepts. The supported languages are deferred to the design phase (Section 23.1). Running HTML/CSS/JavaScript pages may need a different mechanism than running Python scripts.

### 5.6 Coding Exercises

The system shall:

- Provide coding exercises related to lessons.
- Allow students to submit solutions.
- Automatically evaluate supported exercises.
- Provide immediate feedback.
- Indicate whether a solution is correct or needs fixing.
- Provide progressive hints (2 hints per exercise).
- Restrict full solutions according to defined business rules (Section 9.3).

### 5.7 Assessment

The system shall support:

- Post-lesson quizzes.
- Multiple-choice questions.
- True/false questions.
- Exam-style questions.
- Question filtering by relevant criteria.
- Timed mock exams.
- Automatic grading where applicable.
- Performance reporting.

### 5.8 Progress Tracking

The system shall track relevant learning activity, including:

- Lesson completion.
- Quiz results.
- Coding exercise performance.
- Mock exam performance.
- Weak topics.
- Study activity.
- Gamification progress.

### 5.9 AI Features

The system shall provide AI-assisted learning features, including:

- AI Tutor.
- AI Code Review.
- AI Question Generator.
- Personalized learning recommendations.
- Lesson summarization.
- Step-by-step problem solving.

AI behavior and limitations are defined in Section 13.

### 5.10 Gamification

The system provides:

- Points.
- Badges.
- Leaderboards (total and weekly).
- Daily streaks.

Scoring rules are defined in Sections 9.5 to 9.8.

### 5.11 Community

The system provides:

- Q&A discussions with lesson tagging.
- Answers from students or moderators.
- Best-answer marking.
- Inter-School Challenges (built in the last Sprint).

Admin moderation covers all community posts and violations.

### 5.12 Parent Features

The system shall provide a parent dashboard where parents can:

- View the linked student's progress.
- View completed lessons.
- View quiz scores.
- View relevant study activity.

Parent access is read-only.

### 5.13 Search

The system provides global search across:

- Lessons.
- Technical terms.
- Exercises.
- Other approved learning content.

------------------------------------------------------------------------

## 6. Non-Functional Requirements

### 6.1 Usability

The platform should:

- Be simple enough for beginner programming students.
- Use clear language.
- Provide understandable feedback.
- Keep the learning journey easy to navigate.

### 6.2 Performance

**Confirmed:** pages load in under 3 seconds and API calls respond in under 1 second. AI responses take under 10 seconds. Free-tier service sleep is a known limitation for the first request after idle time.

### 6.3 Reliability

The system should:

- Preserve important student progress.
- Avoid losing assessment results.
- Handle normal failures gracefully.
- Provide meaningful error messages.

### 6.4 Security

The system should:

- Protect user accounts.
- Enforce role-based access.
- Protect student information.
- Secure communication between system components.
- Isolate code execution from the main application environment.

Detailed security requirements are defined in Section 16.

### 6.5 Scalability

The system architecture should allow the platform to support an increasing number of students and educational activities.

### 6.6 Maintainability

The system should be structured so that educational content, AI functionality, and features can be updated and extended without redesigning the entire system.

### 6.7 Accessibility

**Confirmed:** full right-to-left (RTL) Arabic support and English support, and WCAG 2.1 AA basics.

------------------------------------------------------------------------

## 7. System Features

### 7.1 Curriculum

**Curriculum Map** — An interactive representation of the official syllabus, organized into units and lessons. Students see the status of each lesson: Not Started / In Progress / Completed.

**Official Textbook Cross-Reference** — Lessons reference the corresponding official textbook page or section where applicable.

**Bilingual Glossary** — Technical terms have simple Arabic and English explanations displayed inline without a page reload.

------------------------------------------------------------------------

### 7.2 Lessons

Lessons may contain:

- Short text explanations.
- Visual diagrams.
- Examples.
- Practical coding activities.
- Related exercises.
- Related assessments.

Learning progress is synchronized across supported lesson formats.

------------------------------------------------------------------------

### 7.3 Code Editor

Core capabilities:

- In-browser editing.
- Starter code.
- Code execution.
- Output display.
- Exercise submission.
- Automatic checking against test cases.
- 2 progressive hints per exercise.
- Beginner-friendly error explanations.

------------------------------------------------------------------------

### 7.4 Assessment

**Post-Lesson Quizzes** — Short assessments that test the theoretical material covered in a lesson. Available after the lesson is completed.

**Question Bank** — A searchable collection of real or Ministry-style exam questions.

**Mock Exams** — Timed exams intended to simulate the Baccalaureate examination environment.

**Performance Dashboard** — Shows performance, strong topics, weak topics, and relevant recommendations.

------------------------------------------------------------------------

### 7.5 AI Features

**AI Tutor** — A conversational assistant available inside lessons. Explains concepts in simple language, answers questions about the lesson, supports follow-up questions, and adapts based on the student's weak-topic profile and past AI interactions.

**AI Code Review** — Analyzes submitted code and provides educational feedback beyond a simple correct/incorrect result.

**AI Question Generator** — Generates additional practice questions related to a selected topic.

**Personalized Learning Path** — Uses student performance data and weak-topic profile to recommend what to study next.

**One-Click Lesson Summary** — Produces a short revision-oriented summary of a lesson.

**Step-by-Step Problem Solver** — Guides students through coding problems gradually. Provides 2 progressive hints before near-solution guidance. The full solution is revealed only after the student has made an attempt.

------------------------------------------------------------------------

### 7.6 Progress Tracking

The platform provides students with a clear overview of: completed and in-progress lessons, quiz and coding performance, weak topics, recommended learning activities, and exam performance.

------------------------------------------------------------------------

### 7.7 Gamification

**Points** — Awarded once per item according to the rules in Section 9.5.

**Badges** — Four levels (Bronze, Silver, Gold, Platinum) unlocked by total points.

**Leaderboard** — Opt-in. Platform-wide. Shows rank position, display name, total points, and badge level. Two boards: all-time total points and weekly (Saturday–Friday, Cairo UTC+2).

**Daily Streak** — Tracks consecutive days on which the student logs in to the platform. Streak trigger is login only (Section 9.7).

------------------------------------------------------------------------

### 7.8 Community

**Q&A Forum** — Students ask questions, tag them to lessons, receive answers, and mark the best answer. Admins moderate all posts and handle violations.

**Inter-School Challenges** — Timed coding competitions between classes or schools. Built in the last Sprint.

------------------------------------------------------------------------

### 7.9 Parent Features

**Parent Dashboard** — Read-only overview of the linked student's lesson progress, quiz results, study activity, and other approved progress indicators.

------------------------------------------------------------------------

## 8. User Roles & Permissions

| Role | Main Responsibilities | Access |
| --- | --- | --- |
| Student | Learn, practice, assess, use AI, track progress | Student learning features |
| Parent | Monitor linked students' progress | Read-only student progress |
| Admin | Manage content, users, community, platform settings, AI sources | Full administrative features (Section 2.3) |
| Reviewer | Approve or request changes on content revisions | Review actions only; no direct content editing |

The AI Service and the Code Runner are system components, not user roles.

------------------------------------------------------------------------

## 9. Business Rules

### 9.1 Lesson Completion

**Confirmed:**

- A lesson that has **no exercises** is completed when the student marks it complete manually.
- A lesson that **has exercises** is completed only after the student finishes all its exercises. Marking it manually is not enough.
- An exercise counts as finished when it is Solved, or Attempted (all 5 submissions used, Section 9.3).
- When a lesson is completed, its progress is set to Completed and the lesson quiz becomes available.

### 9.2 Quiz Attempts

**Confirmed:**

- Each Quiz and each Mock Exam allows **3 attempts**.
- The score policy (Highest or Latest) is configured per quiz and per mock exam when it is created.
- Every attempt is stored.
- Points are awarded based on the quiz's configured score policy: if Highest, points are calculated from the best attempt; if Latest, from the last attempt (Section 9.5).

### 9.3 Coding Attempts

**Confirmed:**

- A student can make at most **5 submissions** per exercise. Every submission is stored.
- The first correct submission marks the exercise **Solved**. It stays Solved; later submissions do not change that result.
- Until a correct submission, the result is the latest submission.
- If all 5 submissions are used without a correct solution, the exercise is marked **Attempted**, the full solution is unlocked, and no points are awarded. The lesson can still be completed (Section 9.1).

### 9.4 Hints

**Confirmed:**

- Each exercise has **2 progressive hints**: a nudge hint (Hint 1) and a near-solution hint (Hint 2).
- The full solution is unlocked only when an exercise becomes Attempted (Section 9.3) or after the Socratic AI guide reaches that step.

### 9.5 Gamification Points

**Confirmed:** points are awarded **once per item** regardless of retakes.

| Action | Points |
| --- | --- |
| Complete a lesson | 10 |
| Solve an exercise correctly | 20 |
| Quiz correct answer | 5 per correct answer |
| Mock exam correct answer | 5 per correct answer |

- An exercise that ends as Attempted awards no points.
- Quiz points are awarded based on the quiz's score policy (Section 9.2): calculated from the best or last attempt, once only.
- Mock exam points follow the same rule as quiz points.

### 9.6 Badges

**Confirmed:** four badge levels unlocked by total accumulated points.

| Level | Total points required |
| --- | --- |
| Bronze | 100 |
| Silver | 500 |
| Gold | 1 500 |
| Platinum | 3 000 |

### 9.7 Streak

**Confirmed:** the streak is updated only at login. The system records the last login date on the Streak entity. Consecutive daily logins increase the streak; missing a day resets it.

### 9.8 Leaderboard

**Confirmed:**

- Participation is **opt-in**. The default is not participating.
- **Two boards:** all-time total points and weekly.
- **Weekly definition:** Saturday 00:00 to Friday 23:59 Cairo time (UTC+2).
- **Scope:** platform-wide.
- **Visible fields:** rank position, display name, total points, and badge level.
- The leaderboard is derived from student points, not a stored entity.

### 9.9 Parent Linking

- The student generates a unique linking code at registration.
- The code does not expire and can be used only once.
- A parent can link to more than one student by entering each student's code. **(Confirmed)**
- A student can be linked to only one parent. **(Confirmed)**

### 9.10 AI Usage

The platform ensures that AI-generated educational content remains aligned with approved curriculum material. Detailed rules are defined in Section 13.

------------------------------------------------------------------------

## 10. System Workflows

### 10.1 Registration

1. User opens the registration page.
2. User provides: Full Name, Email Address, Password, Confirm Password, Account Role (Student or Parent).
3. The system validates the registration data.
4. The system verifies the user's email address.
5. The system creates the account after successful validation and verification.
6. The system assigns the appropriate role.

If validation or email verification fails, the system returns an error and the account is not created.

**Note:** Gender (Male or Female) is an optional attribute on the user. It is not collected at registration and can be added later in the user's profile.

**Student Registration:**

7. The system generates a unique Parent Linking Code for the student.
8. The system displays the code to the student.
9. The student can access the platform.

**Parent Registration:**

10. The parent selects the Parent role and provides the Parent Linking Code.
11. The system validates the code. An invalid or already-used code returns an error.
12. If the code is valid, the system creates the parent account, links it to the student account, and marks the code as used.
13. The parent can access the platform in read-only mode.

**Admin and Reviewer Account Creation:** Created through an administrative process, not through public registration.

### 10.2 Learning a Lesson

1. Student opens the curriculum map and selects a lesson.
2. System displays the lesson content.
3. Student studies the material, may use the glossary, ask the AI Tutor, or access coding activities.
4. Student completes the lesson according to the defined completion rule (Section 9.1).
5. Progress is updated, saved, and displayed.

### 10.3 Solving a Coding Exercise

1. Student opens an exercise. Starter code is displayed where applicable.
2. Student writes code and runs it.
3. Student submits the solution.
4. The Main Backend loads the exercise test cases and sends the code to the Code Runner once for each test case.
5. If all test cases pass: the submission is saved as correct, points are added, and the AI Code Review is requested (Section 10.7). The student sees the result, suggestions, and points.
6. If some test cases fail: the submission is saved as Needs Fixing, and the student sees the flagged line and a beginner-friendly error explanation.
7. Student may request hints (up to 2).
8. After 5 failed submissions, the exercise is marked Attempted, the solution unlocks, and no points are awarded.
9. Progress is updated according to the result.

The streak is not updated by this workflow; it is updated at login only (Section 9.7).

### 10.4 Taking a Quiz

1. After the lesson is completed, the quiz becomes available.
2. System displays the quiz.
3. Student answers and submits.
4. The Main Backend compares answers, calculates the score, and saves the attempt and answers.
5. Points and badges are updated based on the quiz's score policy (Section 9.2).
6. The Main Backend computes the weak-topic profile by query (Question → Lesson → Unit) and sends it with the attempt history to the AI Service, which returns recommended lessons. The recommendations are saved.
7. The student sees the score, breakdown, and "Recommended for you".

### 10.5 Taking a Mock Exam

1. Student selects a mock exam. The exam timer starts.
2. Student answers and submits, or the timer expires.
3. System grades the exam, displays the result, and provides topic-level performance information.
4. Student receives relevant revision recommendations.

### 10.6 Asking the AI Tutor

1. Student opens the AI Tutor inside a lesson.
2. Student asks a question or highlights confusing content.
3. The Main Backend loads the lesson content, the student's weak-topic profile, and the chat history from the database.
4. The Main Backend sends the AI Service a prompt containing the system rules, the lesson context, the weak-topic profile, the chat history, and the question.
5. The AI generates a simplified, curriculum-aligned explanation adapted to the student's profile.
6. The Main Backend saves both messages and returns the answer.
7. The student may ask follow-up questions.

How RAG fits into this workflow is deferred to the design phase (Section 23.1).

### 10.7 AI Code Review

1. The exercise is evaluated first (Section 10.3). The review is requested only when the submission is correct.
2. The Main Backend sends the code and relevant lesson context to the AI Service.
3. The AI analyzes the code and returns educational feedback (improvement suggestions).
4. The Main Backend saves the feedback in the AI feedback column of ExerciseSubmission.
5. The student reviews the suggestions.

### 10.8 Tracking Progress

1. Student performs learning activities.
2. The system records relevant activity.
3. Progress metrics are updated and the dashboard is refreshed.
4. Weak topics may be identified and recommendations updated.

### 10.9 Parent Monitoring

1. Parent logs in. System identifies the linked student(s).
2. Parent opens the dashboard.
3. System displays approved progress information.
4. Parent cannot modify the student's learning data.

### 10.10 Admin Content Management

**Purpose:** Allow the Admin to manage educational content while ensuring that all published content is reviewed and approved.

**Workflow:**

1. Admin authenticates and accesses the Admin Dashboard.
2. Admin creates new content or modifies existing content.
3. The system validates the required fields. If invalid, returns validation errors and saves nothing.
4. The system saves the changes as a pending revision.
5. The system submits the revision to a Reviewer for approval.
6. The Reviewer approves it or requests changes with comments.
7. If changes are requested, the Admin updates and resubmits.
8. Once approved, the revision becomes the published version.
9. If an existing published item is modified, students continue to see the previously published version until the new revision is approved.
10. When the Admin deletes content, the system performs a soft delete.

**Content Types Managed:** Subjects, Units, Lessons, Questions and Answers, Visual Learning Resources, Summaries, Exercises (with hints and test cases), Quizzes, Mock Exams, and Glossary Terms.

**Business Rules:**

- Only Admins can create, modify, publish through approval, or delete educational content.
- A separate Reviewer is responsible for approving content revisions.
- Content must pass validation before it can be submitted for review.
- New content remains unavailable to students until approved.
- Changes to published content require re-approval before replacing the current version.
- Reviewers can approve or request changes; they cannot directly modify content.
- Soft-deleted content is excluded from student-facing views and can be restored by an Admin.
- The system maintains content revision history. An Audit Log entity stores administrative and review actions.
- Each revision stores a JSON snapshot of the content. New content has no content record until its first revision is approved.
- All content types listed above go through this review process.

### 10.11 Login

1. User enters email and password and clicks Login.
2. The Main Backend verifies the credentials.
3. If valid: login succeeds, the user is redirected to the Dashboard, the last-login timestamp on User is updated, and the Streak's last login date is updated.
4. If not valid: the system returns 401 Unauthorized.

### 10.12 Profile Management

1. The user (any role) updates profile information and saves.
2. The Main Backend validates the request data and the JWT token.
3. If valid: user details are updated and the updated profile is returned.
4. If not valid: the system returns 401 or 422.

**Confirmed:** all four roles (Student, Parent, Admin, Reviewer) can edit their profile. The editable fields are full name, optional gender, and password change. Changing the email address is not part of the MVP.

------------------------------------------------------------------------

## 11. System Architecture

### 11.1 High-Level Architecture

The CodeBac platform follows a three-tier application architecture with a separate AI service.

**Architecture Components:**

1. **Frontend — React** — User interface for all roles. Proposed hosting: Vercel Free.
2. **Main Backend — ASP.NET Core Web API** — Application business logic, authentication, authorization, and orchestration. Proposed hosting: Render Free.
3. **Database — PostgreSQL** — All persistent application data. Proposed hosting: Neon Free.
4. **AI Service — FastAPI** — AI-powered features. Proposed hosting: Render Free.
5. **AI Model and Retrieval Sources** — The AI Service integrates with the selected model and RAG sources. Direction Proposed in Sections 13.1 and 13.2; open items in Section 23.1.
6. **Code Runner** — Runs student code in an isolated environment. The Main Backend calls it for each test case. Engine deferred to the design phase (Section 23.1).

**Request Flow:**

- Frontend → Main Backend → Database (always).
- Main Backend → AI Service → AI Model + RAG Sources (for AI features).
- Main Backend → Code Runner (for exercise submission).

```text
+-------------------------+
|        Frontend         |
|          React          |
|      Vercel Free        |
+------------+------------+
             |
             v
+-------------------------+
|      ASP.NET Core API   |
|      Main Backend       |
|      Render Free        |
+------------+------------+
             |
   +---------+---------+----------------+
   |                   |                |
   v                   v                v
+-------------+  +-----------------+  +-------------+
| PostgreSQL  |  |   AI Service    |  | Code Runner |
|  Neon Free  |  |     FastAPI     |  |     TBD     |
+-------------+  |   Render Free   |  +-------------+
                 +--------+--------+
                          |
                          v
                 +-----------------+
                 | AI Model and    |
                 | RAG Sources     |
                 +-----------------+
```

**Hosting Constraints:** All services must remain within ongoing free tiers until paid hosting is explicitly approved.

**Architectural Rules:** The Frontend communicates with the Main Backend through APIs. The Main Backend is responsible for application business logic and access control. The AI Service is a system component, not a user role.

### 11.2 Frontend

**Technology:** React

Responsibilities: user interface, curriculum navigation, lesson presentation, code editor interface, assessments, progress dashboard, AI interaction, parent dashboard, gamification interfaces.

### 11.3 Backend

**Technology:** ASP.NET Core Web API

Responsibilities: application business logic, authentication and authorization, curriculum operations, learning progress, assessment operations, user management, communication with the AI Service and Code Runner.

**Proposed (V4) — structure:** a single deployable Web API with a layered structure inside it:

| Layer | Responsibility |
| --- | --- |
| Controllers (API) | HTTP routing, request/response DTOs, role authorization attributes. No business logic. |
| Services (Application) | Business rules from Section 9 (lesson completion, attempts, points, badges, streak, leaderboard, content revision workflow). One service per API module (Section 15.1). |
| Data (Infrastructure) | EF Core `AppDbContext`, entity configurations, migrations. |
| Integrations | Typed HTTP clients: `IAiServiceClient`, `ICodeRunner` (Section 11.6). |

Rules: controllers call services only; services use `AppDbContext` directly (no generic repository layer, to avoid unnecessary abstraction); DTOs are separate from entities; every state-changing operation that touches several tables (submit exercise, submit quiz, approve revision) runs in one database transaction.

### 11.4 AI Service

**Technology:** FastAPI

Responsibilities: AI Tutor requests (with student profile context), code review, question generation, summarization, personalized recommendations (receives the weak-topic profile from the Main Backend and returns recommended lessons), step-by-step problem solving, RAG-related operations.

### 11.5 Database

**Technology:** PostgreSQL

The full entity list, relationships, and logical schema are defined in ERD V3 and Schema V2 (37 tables). Physical definitions are implemented with EF Core code-first migrations (Section 14.5). V4 makes no changes to it (Section 14.6).

### 11.6 External Services

**1. Authentication**
- ASP.NET Core Identity in the Main Backend. JWT issued by the Main Backend. Users stored in PostgreSQL.
- Google OAuth as optional social sign-in, delivered in a later Sprint. Facebook sign-in is not included.
- Access token (JWT) lifetime: 30 minutes. Refresh token lifetime: 7 days.
- Password reset by email link. Email verification is required.
- **Proposed (V4):** transactional email (verification and reset links) is sent through an SMTP/email-API provider on a free tier. The provider is not yet chosen (Section 23.2).

**2. Video and Educational Content**
- Lesson videos are delivered as unlisted YouTube embeds.

**3. Code Execution**
- Student code runs in an isolated and secure Code Runner. **The execution engine and supported languages remain deferred (decision: keep deferred).**
- **Proposed (V4) — engine-independent contract**, so the rest of the system can be built now. The Main Backend depends only on `ICodeRunner`:

```text
ICodeRunner.RunAsync(RunRequest) -> RunResult

RunRequest : language, sourceCode, stdin, timeLimitMs, memoryLimitKb
RunResult  : status (Accepted | CompileError | RuntimeError | TimeLimit | MemoryLimit | InternalError),
             stdout, stderr, exitCode, timeMs, memoryKb
```

- Exercise grading (Section 10.3): the Main Backend calls `RunAsync` once per `ExerciseTestCase` (stdin = test input) and compares `stdout` to the expected output (trimmed, line-ending-normalized). Hidden test cases are never returned to the student.
- A free run from the editor (no submission) calls the same interface and is not stored and not counted.
- **An `InternalError` or a timeout from the runner is never counted as a student submission** (it does not consume one of the 5 submissions, Section 9.3). The student sees a retry message.
- Constraint to respect when the engine is chosen: Render Free cannot host a privileged sandbox, so the engine must be external to the Main Backend host.

**4. File/Media Storage**
- **Proposed:** Cloudinary Free for images and diagrams used in lessons. Videos are on YouTube, so no video storage is needed. PDFs are not stored: textbook cross-references are text (page/section) on the lesson, per Section 7.1.

**5. Cost Constraints**
- All external services must use ongoing free tiers. No paid service or automatic upgrade is permitted without explicit approval.

### 11.7 Service Resilience (Proposed, V4)

Closes the deferred "service failures / exhausted quotas" item.

| Failure | Behavior |
| --- | --- |
| AI Service or model unavailable, slow (over the 10 s budget), or quota exhausted | The Main Backend times out at 10 s and returns HTTP 503 with code `AI_UNAVAILABLE`. The lesson, exercises, and quizzes keep working. The student sees "The AI assistant is busy, try again soon". AI Code Review is skipped and can be requested again later; the exercise result and points are not affected. |
| Code Runner unavailable or timed out | HTTP 503 with code `RUNNER_UNAVAILABLE`. The submission is not stored and not counted (Section 11.6). |
| Free-tier cold start (first request after idle time) | Known limitation (Section 6.2). The frontend shows a loading state; an external uptime pinger may call `GET /health` periodically to reduce sleeps. |
| Transient network failure to AI Service or Code Runner | Retry once with a short delay, then fail as above. Use the built-in resilience handlers of `Microsoft.Extensions.Http.Resilience` (retry, timeout, circuit breaker). |
| Database unavailable | HTTP 503; no partial writes, because multi-table operations are transactional. |

Every integration call logs a correlation ID that is passed in the `X-Correlation-Id` header to the AI Service.

## 12. Technology Stack

| Layer | Technology | Status |
| --- | --- | --- |
| Frontend | React | Selected |
| Main Backend | ASP.NET Core Web API | Selected |
| AI Service | FastAPI | Selected |
| Database | PostgreSQL | Selected |
| Authentication | ASP.NET Core Identity (JWT) | Selected |
| Social Sign-in | Google OAuth (later Sprint) | Selected |
| Video Delivery | YouTube (unlisted embeds) | Selected |
| ORM / Data Access | EF Core with the Npgsql provider (code-first migrations) | Proposed (V4) |
| API Style | REST over HTTPS, JSON, URL versioning `/api/v1` | Proposed (V4) |
| RAG Vector Store | pgvector extension in the same PostgreSQL (Neon) | Proposed (V4) |
| Embedding Model | Multilingual (Arabic + English) open embedding model | Proposed (V4), model to be selected by evaluation |
| AI Model | Own fine-tuned open-weights model behind a provider-agnostic adapter | Proposed (V4), hosting open |
| Code Execution | In-browser editor + isolated Code Runner behind `ICodeRunner` | Engine deferred; contract Proposed (V4) |
| Hosting | Vercel Free (Frontend) / Render Free (Main Backend, AI Service) / Neon Free (PostgreSQL) | Proposed |
| Storage | Cloudinary Free | Proposed |
| Email | Transactional email on a free tier | Proposed (V4), provider not chosen |
| Resilience | `Microsoft.Extensions.Http.Resilience` (retry, timeout, circuit breaker) | Proposed (V4) |
| API Documentation | OpenAPI/Swagger generated by the Main Backend | Proposed (V4) |

------------------------------------------------------------------------

## 13. AI Architecture

**ALL THESE DETAILS ARE CLAUDE'S RECOMMENDED OPTION**
**ALL THESE DETAILS ARE CLAUDE'S RECOMMENDED OPTION**
**ALL THESE DETAILS ARE CLAUDE'S RECOMMENDED OPTION**
**ALL THESE DETAILS ARE CLAUDE'S RECOMMENDED OPTION**
**ALL THESE DETAILS ARE CLAUDE'S RECOMMENDED OPTION**
**ALL THESE DETAILS ARE CLAUDE'S RECOMMENDED OPTION**
**ALL THESE DETAILS ARE CLAUDE'S RECOMMENDED OPTION**
**ALL THESE DETAILS ARE CLAUDE'S RECOMMENDED OPTION**
**ALL THESE DETAILS ARE CLAUDE'S RECOMMENDED OPTION**
**ALL THESE DETAILS ARE CLAUDE'S RECOMMENDED OPTION**

### 13.1 AI Model

**Direction (Proposed, V4):** use an **own fine-tuned open-weights model**, not a paid commercial API. The decision was made by the project owner as a direction; the exact base model is chosen by evaluation.

**Provider-agnostic adapter.** The AI Service never calls a model directly from feature code. All features (Tutor, Code Review, Question Generation, Recommendation text) call one `LlmClient` interface:

```text
LlmClient.generate(messages, max_tokens, temperature, response_format?) -> text | json
```

Implementations (swappable by configuration): `SelfHostedLlmClient` (the fine-tuned model) and, if needed during development or as a fallback, a free-tier hosted open model. Prompts are stored as versioned templates, separate from code.

**Selection criteria (unchanged):** educational response quality, code understanding, Arabic and English support, context length, latency (AI target under 10 s), availability, privacy.

**Fine-tuning plan (Proposed):**

| Item | Proposal |
| --- | --- |
| Base model | A small instruction-tuned open model with good Arabic and code ability (about 3B–8B parameters, quantized). Candidates are compared on a CodeBac test set before one is chosen. |
| Method | Parameter-efficient fine-tuning (LoRA/QLoRA), so training fits on free GPU quotas. |
| Training data | Approved CodeBac content only: lessons, glossary, approved exercises and exam-style questions, written Socratic hint dialogues, and code-review examples written or reviewed by the content team. No student data is used for training. |
| Evaluation | A fixed set of curriculum questions (Arabic and English) checked manually by the content team, consistent with the confirmed hallucination spot-check rule (Section 13.10). |

**Risks (must be accepted by the project owner):**

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Render Free has no GPU and too little RAM to serve a model | The model cannot run on the proposed backend host | Serve the model separately (free GPU notebook/space, a local machine for demo, or a free hosted inference tier). Hosting is **still open** (Section 23.1). |
| Free GPU quotas are limited and unreliable | Slow or unavailable answers | Service resilience policy (Section 11.7); the adapter allows a fallback implementation. |
| Fine-tuning needs a curated dataset and many iterations | Schedule risk against the May 2027 deadline | Fix a "model freeze" milestone; until then use a hosted open model through the same adapter so other work is not blocked. |
| Small models hallucinate more | Wrong curriculum answers | RAG grounding (13.2), out-of-scope refusal, source references, spot-checks. |

### 13.2 RAG

**Decision (Proposed, V4):** the AI Service uses RAG for every curriculum-related answer. Embeddings are stored with **pgvector** in the same Neon PostgreSQL database (no extra service, no extra cost).

**Indexing pipeline:**

1. Source: only **published** content (approved revisions). Soft-deleted or pending content is never indexed.
2. Chunking: one chunk per logical unit (a lesson section, a glossary term, a summary, an exercise statement), about 200–500 tokens, with the lesson title and unit as metadata. Arabic and English are kept in the same chunk when the lesson is bilingual.
3. Embedding: multilingual embedding model; the vector dimension is fixed once the model is selected.
4. Re-index: when a revision is approved (Section 10.10), the Main Backend marks the item for re-indexing and the AI Service replaces that item's chunks. A full re-index command exists for model changes.

**Storage (Proposed):**

| Table | Columns |
| --- | --- |
| `knowledge_chunks` | id, source_type (Lesson, Glossary, Summary, Exercise, Question), source_id, lesson_id (nullable), revision_id, language, chunk_text, embedding (vector), created_at |

Index: HNSW (or IVFFlat) on `embedding` with cosine distance. This is an infrastructure table outside the ERD (Section 14.6), owned by the AI Service pipeline and created by an EF Core migration so there is one migration history.

**Retrieval:** top-k (start with k = 5) by cosine similarity, optionally filtered by `lesson_id`/unit when the question comes from a lesson page. If the best similarity is below a threshold, the AI answers that the topic is not found in the approved material (out-of-scope rule, Section 13.10).

**Source references:** each answer includes the sources used as `{sourceType, sourceId, title}`; the frontend renders them as links to the lesson, glossary term, etc.

**Free-tier limit:** Neon Free storage is limited, so the corpus size is estimated before indexing (the curriculum maps cover three textbooks, a small corpus).

------------------------------------------------------------------------

### 13.3 Knowledge Sources

Potential approved sources:

- Official Baccalaureate curriculum.
- Official textbook.
- CodeBac lesson content.
- CodeBac glossary.
- Approved exercises.
- Approved exam-style questions.
- Other officially approved educational material.

### 13.4 AI Responsibilities

1. Curriculum-aligned tutoring.
2. Code review.
3. Additional question generation.
4. Personalized study recommendations.
5. Lesson summarization.
6. Step-by-step problem solving.

### 13.5 AI Tutor

The AI Tutor should:

- Explain concepts clearly in simple language appropriate for students.
- Remain connected to the current lesson.
- Answer follow-up questions.
- **Confirmed (V2):** Adapt its explanations based on the student's weak-topic profile and past AI interactions with that student.
- Prefer curriculum-supported explanations.

### 13.6 AI Code Review

- Analyze student code.
- Explain potential improvements.
- Help students understand better coding practices.
- Does not replace the normal exercise evaluation system.

### 13.7 AI Question Generation

Generated questions should:

- Be related to the requested topic.
- Match an appropriate difficulty level.
- Follow the curriculum scope.
- Avoid introducing unsupported curriculum concepts.

### 13.8 Personalized Learning

The AI uses:

- The student's weak-topic profile (computed by the Main Backend from quiz and mock exam answers).
- Past AI interaction history.

To recommend: lessons to review, topics to practice, additional questions, and relevant exercises.

### 13.9 AI Limitations

The AI should avoid:

- Presenting unsupported information as official curriculum content.
- Inventing textbook references.
- Introducing unrelated advanced concepts without a learning reason.
- Giving misleading confidence when source information is insufficient.

### 13.10 Hallucination Handling

**Handling Rules:**

1. **Grounded Responses:** Curriculum-related answers must be based on approved curriculum sources whenever possible.
2. **Insufficient Evidence:** The AI must clearly communicate uncertainty rather than present unsupported claims as facts.
3. **Out-of-Scope Questions:** The AI politely declines questions outside the supported curriculum scope.
4. **Source References:** Answers show the supporting source (lesson title or textbook page) by default.
5. **No Fabricated References:** The AI must not invent curriculum citations.

**Evaluation:** Periodic manual spot-checks by the content team against the curriculum. No user-facing feedback button for hallucination reporting.

**Proposed Approach:** Retrieval-Augmented Generation (RAG) with approved curriculum materials (deferred to design phase).

### 13.11 Socratic Problem Solving

The AI guides students through problem-solving progressively.

**Guidance Rules:**

1. Help the student identify the requirements and available information.
2. Ask guiding questions that help the student choose an approach.
3. Provide **2 progressive hints** (nudge → near-solution) based on the student's responses.
4. Analyze the student's reasoning or code and identify mistakes without immediately revealing the complete solution.
5. Reveal the complete solution and explanation only **after the student has made an attempt**.

The AI adapts hint complexity based on problem difficulty and the student's responses.

------------------------------------------------------------------------

## 14. Database Overview

Entities, relationships, and columns are defined in ERD V3 and Schema V2 (37 tables). Physical definitions (PostgreSQL data types, indexes) are implemented during the development phase.

### 14.1 Main Entities

| Group | Entities |
| --- | --- |
| Identity | User, StudentProfile, ParentLinkingCode, ParentStudentRelationship |
| Curriculum & Content | Subject, Unit, Lesson, LearningResource, GlossaryTerm, LessonGlossaryTerm (junction), Summary |
| Coding | Exercise, ExerciseTestCase, Hint, ExerciseSubmission |
| Assessment | Question, AnswerOption, Quiz, QuizQuestion (junction), QuizAttempt, QuizAnswer, MockExam, MockExamQuestion (junction), MockExamAttempt, MockExamAnswer |
| Progress | Progress, LearningRecommendation |
| Gamification | Badge, StudentBadge (junction), PointsTransaction, Streak |
| Community | CommunityPost, CommunityAnswer |
| AI | AIInteraction |
| Content Management | ContentRevision, ContentReview, AuditLog |

**Mapping notes:**

- Curriculum → Subject and Unit. Curriculum Mapping: Subject = grade/term textbook; Unit = Unit or Chapter; Lesson = Topic or Lesson.
- User → implemented with ASP.NET Core Identity, extended with full name, optional gender, active status, and last-login timestamp. Role stored through Identity roles.
- Leaderboard → derived, not stored. Derived from `StudentProfile.total_points` for opted-in students.
- Weak topics → derived, not stored. Computed by the Main Backend by query from quiz and mock exam answers through Question → Lesson → Unit.

Content entities that support soft delete: Subject, Unit, Lesson, LearningResource, GlossaryTerm, Summary, Exercise, Question, Quiz, MockExam.

**Notable columns in Schema V2:**

- Quiz and MockExam: maximum attempts (3) and score policy (Highest or Latest, configurable per quiz/exam).
- Streak: current streak, longest streak, and last login date.
- Progress: status and completion percentage per student and lesson.
- ExerciseSubmission: includes an AI feedback column.
- User: includes a last-login timestamp column.
- ExerciseTestCase: input, expected output, and a hidden flag.
- ContentRevision: content type, nullable content reference, revision number, JSON content data, and status.

### 14.2 Relationships

Key relationships:

- A User with the Student role has one StudentProfile, one ParentLinkingCode, and at most one Streak.
- A parent User can be linked to many students; a student can be linked to only one parent (ParentStudentRelationship).
- Subject contains Units; Unit contains Lessons.
- A Lesson has LearningResources, Summaries, Exercises, Quizzes, and Questions, and is linked to GlossaryTerms.
- A Question has AnswerOptions and belongs to a Lesson.
- A Quiz includes many Questions; a MockExam includes many Questions through MockExamQuestion.
- A student's QuizAttempt contains QuizAnswers; a MockExamAttempt contains MockExamAnswers.
- A student has Progress per Lesson, receives LearningRecommendations, earns Badges (StudentBadge), and receives PointsTransactions.
- A CommunityPost (optionally tagged to a Lesson) contains CommunityAnswers.
- A ContentRevision is reviewed through one or more ContentReviews made by a Reviewer.

### 14.3 Database Rules

- Educational content is soft-deleted, not permanently removed, and can be restored by an Admin.
- A Parent Linking Code does not expire and can be used only once.
- A student can be linked to only one parent.
- Every quiz, mock exam, and exercise attempt is stored.
- Content revisions store JSON snapshots; for new content the reference to the content record is empty until the first revision is published.
- At most one answer per community post is marked as best answer.

### 14.4 Schema

This is the database specification for CodeBac. It was derived from `CodeBac_Schema_V3.mmd` (the physical schema, 37 tables). `CodeBac_ERD_V3.mmd` is the same model without the `ai_feedback` column. The Schema file is treated as correct. The two `.mmd` files are read-only references and are not modified. EF Core migrations are generated from this section (Section 14.5).

**Total:** 37 tables in 9 groups.

#### Identity

**`USERS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `user_id` | uuid | PK | — |
| `full_name` | varchar | — | — |
| `email` | varchar | UK | — |
| `gender` | gender_type | — | nullable |
| `role` | user_role | — | — |
| `email_verified` | boolean | — | — |
| `is_active` | boolean | — | — |
| `created_at` | timestamp | — | — |

**`STUDENT_PROFILES`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `profile_id` | uuid | PK | — |
| `student_id` | uuid | FK | unique |
| `total_points` | int | — | — |
| `leaderboard_opt_in` | boolean | — | — |

**`PARENT_LINKING_CODES`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `code_id` | uuid | PK | — |
| `student_id` | uuid | FK | unique |
| `code` | varchar | UK | — |
| `is_used` | boolean | — | — |
| `used_at` | timestamp | — | — |
| `created_at` | timestamp | — | — |

**`PARENT_STUDENT_RELATIONSHIPS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `relationship_id` | uuid | PK | — |
| `parent_id` | uuid | FK | — |
| `student_id` | uuid | FK | unique |
| `linked_at` | timestamp | — | — |

#### Curriculum and Content

**`SUBJECTS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `subject_id` | uuid | PK | — |
| `title` | varchar | — | — |
| `description` | text | — | — |
| `is_deleted` | boolean | — | — |
| `deleted_at` | timestamp | — | — |
| `deleted_by` | uuid | FK | — |

**`UNITS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `unit_id` | uuid | PK | — |
| `subject_id` | uuid | FK | — |
| `title` | varchar | — | — |
| `description` | text | — | — |
| `order_number` | int | — | — |
| `is_deleted` | boolean | — | — |
| `deleted_at` | timestamp | — | — |
| `deleted_by` | uuid | FK | — |

**`LESSONS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `lesson_id` | uuid | PK | — |
| `unit_id` | uuid | FK | — |
| `title` | varchar | — | — |
| `content` | text | — | — |
| `order_number` | int | — | — |
| `estimated_duration` | int | — | — |
| `textbook_reference` | varchar | — | — |
| `is_deleted` | boolean | — | — |
| `deleted_at` | timestamp | — | — |
| `deleted_by` | uuid | FK | — |

**`LEARNING_RESOURCES`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `resource_id` | uuid | PK | — |
| `lesson_id` | uuid | FK | — |
| `title` | varchar | — | — |
| `resource_type` | varchar | — | — |
| `url` | varchar | — | — |
| `is_deleted` | boolean | — | — |
| `deleted_at` | timestamp | — | — |
| `deleted_by` | uuid | FK | — |

**`GLOSSARY_TERMS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `term_id` | uuid | PK | — |
| `term_en` | varchar | — | — |
| `term_ar` | varchar | — | — |
| `definition_en` | text | — | — |
| `definition_ar` | text | — | — |
| `is_deleted` | boolean | — | — |
| `deleted_at` | timestamp | — | — |
| `deleted_by` | uuid | FK | — |

**`LESSON_GLOSSARY_TERMS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `lesson_id` | uuid | PK, FK | — |
| `term_id` | uuid | PK, FK | — |

**`SUMMARIES`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `summary_id` | uuid | PK | — |
| `scope` | summary_scope | — | — |
| `lesson_id` | uuid | FK | nullable |
| `unit_id` | uuid | FK | nullable |
| `content` | text | — | — |
| `is_deleted` | boolean | — | — |
| `deleted_at` | timestamp | — | — |
| `deleted_by` | uuid | FK | — |

#### Coding

**`EXERCISES`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `exercise_id` | uuid | PK | — |
| `lesson_id` | uuid | FK | — |
| `title` | varchar | — | — |
| `description` | text | — | — |
| `starter_code` | text | — | — |
| `difficulty` | varchar | — | — |
| `is_deleted` | boolean | — | — |
| `deleted_at` | timestamp | — | — |
| `deleted_by` | uuid | FK | — |

**`EXERCISE_TEST_CASES`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `test_case_id` | uuid | PK | — |
| `exercise_id` | uuid | FK | — |
| `input` | text | — | — |
| `expected_output` | text | — | — |
| `is_hidden` | boolean | — | — |

**`HINTS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `hint_id` | uuid | PK | — |
| `exercise_id` | uuid | FK | — |
| `hint_order` | int | — | — |
| `content` | text | — | — |

**`EXERCISE_SUBMISSIONS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `submission_id` | uuid | PK | — |
| `student_id` | uuid | FK | — |
| `exercise_id` | uuid | FK | — |
| `submitted_code` | text | — | — |
| `execution_output` | text | — | — |
| `is_correct` | boolean | — | — |
| `ai_feedback` | text | — | nullable |
| `submitted_at` | timestamp | — | — |

#### Assessment

**`QUESTIONS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `question_id` | uuid | PK | — |
| `lesson_id` | uuid | FK | — |
| `question_text` | text | — | — |
| `question_type` | varchar | — | — |
| `difficulty` | varchar | — | — |
| `textbook_reference` | varchar | — | — |
| `explanation` | text | — | — |
| `is_deleted` | boolean | — | — |
| `deleted_at` | timestamp | — | — |
| `deleted_by` | uuid | FK | — |

**`ANSWER_OPTIONS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `option_id` | uuid | PK | — |
| `question_id` | uuid | FK | — |
| `option_text` | varchar | — | — |
| `is_correct` | boolean | — | — |

**`QUIZZES`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `quiz_id` | uuid | PK | — |
| `lesson_id` | uuid | FK | — |
| `title` | varchar | — | — |
| `max_attempts` | int | — | nullable = unlimited |
| `score_policy` | varchar | — | HIGHEST or LATEST |
| `is_deleted` | boolean | — | — |
| `deleted_at` | timestamp | — | — |
| `deleted_by` | uuid | FK | — |

**`QUIZ_QUESTIONS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `quiz_id` | uuid | PK, FK | — |
| `question_id` | uuid | PK, FK | — |
| `order_number` | int | — | — |

**`QUIZ_ATTEMPTS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `attempt_id` | uuid | PK | — |
| `student_id` | uuid | FK | — |
| `quiz_id` | uuid | FK | — |
| `score` | decimal | — | — |
| `started_at` | timestamp | — | — |
| `submitted_at` | timestamp | — | — |

**`QUIZ_ANSWERS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `answer_id` | uuid | PK | — |
| `attempt_id` | uuid | FK | — |
| `question_id` | uuid | FK | — |
| `selected_option_id` | uuid | FK | nullable |
| `is_correct` | boolean | — | — |

**`MOCK_EXAMS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `exam_id` | uuid | PK | — |
| `title` | varchar | — | — |
| `duration_minutes` | int | — | — |
| `max_attempts` | int | — | nullable = unlimited |
| `score_policy` | varchar | — | HIGHEST or LATEST |
| `is_deleted` | boolean | — | — |
| `deleted_at` | timestamp | — | — |
| `deleted_by` | uuid | FK | — |

**`MOCK_EXAM_QUESTIONS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `exam_id` | uuid | PK, FK | — |
| `question_id` | uuid | PK, FK | — |
| `order_number` | int | — | — |

**`MOCK_EXAM_ATTEMPTS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `attempt_id` | uuid | PK | — |
| `student_id` | uuid | FK | — |
| `exam_id` | uuid | FK | — |
| `score` | decimal | — | — |
| `started_at` | timestamp | — | — |
| `submitted_at` | timestamp | — | — |

**`MOCK_EXAM_ANSWERS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `answer_id` | uuid | PK | — |
| `attempt_id` | uuid | FK | — |
| `question_id` | uuid | FK | — |
| `selected_option_id` | uuid | FK | nullable |
| `is_correct` | boolean | — | — |

#### Progress

**`PROGRESS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `progress_id` | uuid | PK | — |
| `student_id` | uuid | FK | — |
| `lesson_id` | uuid | FK | — |
| `status` | progress_status | — | — |
| `completion_percentage` | decimal | — | — |
| `last_updated` | timestamp | — | — |

**`LEARNING_RECOMMENDATIONS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `recommendation_id` | uuid | PK | — |
| `student_id` | uuid | FK | — |
| `recommended_lesson_id` | uuid | FK | — |
| `reason` | varchar | — | — |
| `created_at` | timestamp | — | — |

#### Gamification

**`BADGES`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `badge_id` | uuid | PK | — |
| `name` | varchar | — | — |
| `description` | text | — | — |
| `level` | badge_level | — | — |
| `required_points` | int | — | — |

**`STUDENT_BADGES`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `student_id` | uuid | PK, FK | — |
| `badge_id` | uuid | PK, FK | — |
| `earned_at` | timestamp | — | — |

**`POINTS_TRANSACTIONS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `transaction_id` | uuid | PK | — |
| `student_id` | uuid | FK | — |
| `points` | int | — | — |
| `reason` | varchar | — | — |
| `created_at` | timestamp | — | — |

**`STREAKS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `streak_id` | uuid | PK | — |
| `student_id` | uuid | FK | unique |
| `current_streak` | int | — | — |
| `longest_streak` | int | — | — |
| `last_login_date` | date | — | — |

#### Community

**`COMMUNITY_POSTS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `post_id` | uuid | PK | — |
| `author_id` | uuid | FK | — |
| `lesson_id` | uuid | FK | nullable |
| `title` | varchar | — | — |
| `content` | text | — | — |
| `created_at` | timestamp | — | — |

**`COMMUNITY_ANSWERS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `answer_id` | uuid | PK | — |
| `post_id` | uuid | FK | — |
| `author_id` | uuid | FK | — |
| `content` | text | — | — |
| `is_best_answer` | boolean | — | — |
| `created_at` | timestamp | — | — |

#### AI

**`AI_INTERACTIONS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `interaction_id` | uuid | PK | — |
| `student_id` | uuid | FK | — |
| `lesson_id` | uuid | FK | nullable |
| `feature_type` | varchar | — | — |
| `prompt` | text | — | — |
| `response` | text | — | — |
| `created_at` | timestamp | — | — |

#### Content Management

**`CONTENT_REVISIONS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `revision_id` | uuid | PK | — |
| `content_type` | varchar | — | — |
| `content_id` | uuid | — | nullable, no FK |
| `revision_number` | int | — | — |
| `content_data` | jsonb | — | — |
| `status` | revision_status | — | — |
| `created_by` | uuid | FK | — |
| `created_at` | timestamp | — | — |

**`CONTENT_REVIEWS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `review_id` | uuid | PK | — |
| `revision_id` | uuid | FK | — |
| `reviewer_id` | uuid | FK | — |
| `decision` | review_decision | — | — |
| `feedback` | text | — | — |
| `reviewed_at` | timestamp | — | — |

**`AUDIT_LOGS`**

| Column | Type | Key / Constraint | Notes |
| --- | --- | --- | --- |
| `log_id` | uuid | PK | — |
| `actor_id` | uuid | FK | — |
| `action` | varchar | — | — |
| `entity_type` | varchar | — | — |
| `entity_id` | uuid | — | — |
| `logged_at` | timestamp | — | — |

#### Relationships

| Parent | Child | Cardinality | Meaning |
| --- | --- | --- | --- |
| `USERS` | `STUDENT_PROFILES` | exactly one USERS to zero or one STUDENT_PROFILES | has profile |
| `USERS` | `PARENT_LINKING_CODES` | exactly one USERS to zero or one PARENT_LINKING_CODES | generates |
| `USERS` | `PARENT_STUDENT_RELATIONSHIPS` | exactly one USERS to zero or many PARENT_STUDENT_RELATIONSHIPS | parent in |
| `USERS` | `PARENT_STUDENT_RELATIONSHIPS` | exactly one USERS to zero or one PARENT_STUDENT_RELATIONSHIPS | student in |
| `SUBJECTS` | `UNITS` | exactly one SUBJECTS to zero or many UNITS | contains |
| `UNITS` | `LESSONS` | exactly one UNITS to zero or many LESSONS | contains |
| `LESSONS` | `LEARNING_RESOURCES` | exactly one LESSONS to zero or many LEARNING_RESOURCES | has |
| `LESSONS` | `LESSON_GLOSSARY_TERMS` | exactly one LESSONS to zero or many LESSON_GLOSSARY_TERMS | uses |
| `GLOSSARY_TERMS` | `LESSON_GLOSSARY_TERMS` | exactly one GLOSSARY_TERMS to zero or many LESSON_GLOSSARY_TERMS | used in |
| `LESSONS` | `SUMMARIES` | zero or one LESSONS to zero or many SUMMARIES | summarized in |
| `UNITS` | `SUMMARIES` | zero or one UNITS to zero or many SUMMARIES | summarized in |
| `LESSONS` | `EXERCISES` | exactly one LESSONS to zero or many EXERCISES | includes |
| `EXERCISES` | `EXERCISE_TEST_CASES` | exactly one EXERCISES to zero or many EXERCISE_TEST_CASES | checked by |
| `EXERCISES` | `HINTS` | exactly one EXERCISES to zero or many HINTS | has |
| `EXERCISES` | `EXERCISE_SUBMISSIONS` | exactly one EXERCISES to zero or many EXERCISE_SUBMISSIONS | receives |
| `USERS` | `EXERCISE_SUBMISSIONS` | exactly one USERS to zero or many EXERCISE_SUBMISSIONS | submits |
| `LESSONS` | `QUESTIONS` | exactly one LESSONS to zero or many QUESTIONS | covered by |
| `QUESTIONS` | `ANSWER_OPTIONS` | exactly one QUESTIONS to one or many ANSWER_OPTIONS | has |
| `LESSONS` | `QUIZZES` | exactly one LESSONS to zero or many QUIZZES | assessed by |
| `QUIZZES` | `QUIZ_QUESTIONS` | exactly one QUIZZES to zero or many QUIZ_QUESTIONS | includes |
| `QUESTIONS` | `QUIZ_QUESTIONS` | exactly one QUESTIONS to zero or many QUIZ_QUESTIONS | used in |
| `QUIZZES` | `QUIZ_ATTEMPTS` | exactly one QUIZZES to zero or many QUIZ_ATTEMPTS | attempted as |
| `USERS` | `QUIZ_ATTEMPTS` | exactly one USERS to zero or many QUIZ_ATTEMPTS | takes |
| `QUIZ_ATTEMPTS` | `QUIZ_ANSWERS` | exactly one QUIZ_ATTEMPTS to zero or many QUIZ_ANSWERS | contains |
| `QUESTIONS` | `QUIZ_ANSWERS` | exactly one QUESTIONS to zero or many QUIZ_ANSWERS | answered in |
| `ANSWER_OPTIONS` | `QUIZ_ANSWERS` | zero or one ANSWER_OPTIONS to zero or many QUIZ_ANSWERS | selected in |
| `MOCK_EXAMS` | `MOCK_EXAM_QUESTIONS` | exactly one MOCK_EXAMS to zero or many MOCK_EXAM_QUESTIONS | composed of |
| `QUESTIONS` | `MOCK_EXAM_QUESTIONS` | exactly one QUESTIONS to zero or many MOCK_EXAM_QUESTIONS | used in |
| `MOCK_EXAMS` | `MOCK_EXAM_ATTEMPTS` | exactly one MOCK_EXAMS to zero or many MOCK_EXAM_ATTEMPTS | attempted as |
| `USERS` | `MOCK_EXAM_ATTEMPTS` | exactly one USERS to zero or many MOCK_EXAM_ATTEMPTS | takes |
| `MOCK_EXAM_ATTEMPTS` | `MOCK_EXAM_ANSWERS` | exactly one MOCK_EXAM_ATTEMPTS to zero or many MOCK_EXAM_ANSWERS | contains |
| `QUESTIONS` | `MOCK_EXAM_ANSWERS` | exactly one QUESTIONS to zero or many MOCK_EXAM_ANSWERS | answered in |
| `ANSWER_OPTIONS` | `MOCK_EXAM_ANSWERS` | zero or one ANSWER_OPTIONS to zero or many MOCK_EXAM_ANSWERS | selected in |
| `USERS` | `PROGRESS` | exactly one USERS to zero or many PROGRESS | tracked by |
| `LESSONS` | `PROGRESS` | exactly one LESSONS to zero or many PROGRESS | tracked in |
| `USERS` | `LEARNING_RECOMMENDATIONS` | exactly one USERS to zero or many LEARNING_RECOMMENDATIONS | receives |
| `LESSONS` | `LEARNING_RECOMMENDATIONS` | exactly one LESSONS to zero or many LEARNING_RECOMMENDATIONS | recommended in |
| `BADGES` | `STUDENT_BADGES` | exactly one BADGES to zero or many STUDENT_BADGES | awarded as |
| `USERS` | `STUDENT_BADGES` | exactly one USERS to zero or many STUDENT_BADGES | earns |
| `USERS` | `POINTS_TRANSACTIONS` | exactly one USERS to zero or many POINTS_TRANSACTIONS | receives |
| `USERS` | `STREAKS` | exactly one USERS to zero or one STREAKS | maintains |
| `USERS` | `COMMUNITY_POSTS` | exactly one USERS to zero or many COMMUNITY_POSTS | writes |
| `LESSONS` | `COMMUNITY_POSTS` | zero or one LESSONS to zero or many COMMUNITY_POSTS | tagged to |
| `COMMUNITY_POSTS` | `COMMUNITY_ANSWERS` | exactly one COMMUNITY_POSTS to zero or many COMMUNITY_ANSWERS | has |
| `USERS` | `COMMUNITY_ANSWERS` | exactly one USERS to zero or many COMMUNITY_ANSWERS | writes |
| `USERS` | `AI_INTERACTIONS` | exactly one USERS to zero or many AI_INTERACTIONS | uses AI |
| `LESSONS` | `AI_INTERACTIONS` | zero or one LESSONS to zero or many AI_INTERACTIONS | context of |
| `USERS` | `CONTENT_REVISIONS` | exactly one USERS to zero or many CONTENT_REVISIONS | creates |
| `CONTENT_REVISIONS` | `CONTENT_REVIEWS` | exactly one CONTENT_REVISIONS to zero or many CONTENT_REVIEWS | reviewed through |
| `USERS` | `CONTENT_REVIEWS` | exactly one USERS to zero or many CONTENT_REVIEWS | reviews |
| `USERS` | `AUDIT_LOGS` | exactly one USERS to zero or many AUDIT_LOGS | performs |

### 14.5 ORM / Data Access (Proposed, V4)

**Decision:** **EF Core** with the **Npgsql** provider, code-first.

**Why:** it is the standard ORM for ASP.NET Core, integrates with ASP.NET Core Identity (which already uses EF Core), supports PostgreSQL features (JSONB, pgvector through `Pgvector.EntityFrameworkCore`), and has built-in migrations. Alternatives considered: Dapper (faster, but manual SQL and no migrations; not worth it for this load) and a hybrid approach. Dapper may still be used for a few heavy read-only queries (leaderboard, weak topics) if profiling shows a need.

| Topic | Proposed rule |
| --- | --- |
| DbContext | One `AppDbContext` that inherits `IdentityDbContext<User, IdentityRole<Guid>, Guid>`. Entity configuration with `IEntityTypeConfiguration<T>` classes (Fluent API), not attributes. |
| Pattern | Services use `AppDbContext` directly. No generic repository and no separate unit-of-work class (`DbContext` already is both). |
| Naming | PostgreSQL snake_case via `UseSnakeCaseNamingConvention()`. Primary keys are `uuid`. |
| Migrations | Code-first. One migration per change, committed to the repository, applied by a pipeline step on deploy (not automatically at app start in production). |
| Soft delete | `is_deleted`, `deleted_at`, `deleted_by` on the content entities listed in 14.1. A global query filter hides deleted rows from student-facing queries; Admin endpoints use `IgnoreQueryFilters()` to list and restore. |
| Published vs. pending | Student-facing queries read only the published content record. Pending revisions live in `ContentRevision` (JSONB `content_data`). |
| Transactions | Multi-table operations (submit exercise: submission + progress + points + badge check; submit quiz/mock exam; approve revision) run in one explicit transaction. |
| Once-per-item points | No new columns. "Awarded once per item" (Section 9.5) is checked from existing data inside the transaction: lesson 10 pts only when `PROGRESS.status` changes to Completed for the first time; exercise 20 pts only if the student has no earlier `EXERCISE_SUBMISSIONS` row with `is_correct = true`; quiz/mock exam 5 pts per question only if the student has no earlier correct `QUIZ_ANSWERS`/`MOCK_EXAM_ANSWERS` row for that question. `POINTS_TRANSACTIONS.reason` carries a readable convention such as `LESSON_COMPLETED:{lessonId}`. |

| Concurrency | `xmin` (a PostgreSQL system column, no schema change) as the optimistic concurrency token on `StudentProfile` (total points) and `ContentRevision` (status changes). Retry once on `DbUpdateConcurrencyException`. |
| Attempt limits | No `attempt_no` column. The attempt number is **derived** as COUNT of the student's existing rows + 1. To stop a double-click from exceeding the limit, the count and the insert run in one transaction that first locks the student's `STUDENT_PROFILES` row (`SELECT … FOR UPDATE`, via `FromSqlRaw` or `ExecuteSqlRaw`). Limits: 5 submissions per exercise; `QUIZZES.max_attempts` / `MOCK_EXAMS.max_attempts` (value 3 per the confirmed rule). |

| Queries | `AsNoTracking()` for read endpoints; DTO projection with `Select`, never return entities. Pagination is always applied to lists. |
| Derived data | Leaderboard and weak topics are computed by query (Section 14.1), not stored. Weekly leaderboard sums `PointsTransaction` within the Saturday–Friday window in Africa/Cairo time. |
| Time | All timestamps stored as UTC (`timestamptz`); the Cairo week boundary is applied only when computing the weekly leaderboard. |
| Seeding | Roles, badge definitions (Bronze 100, Silver 500, Gold 1500, Platinum 3000), and the first Admin account are seeded by migration/seed code (secrets from configuration). |
| AI Service access | The AI Service does **not** connect to the main tables. It receives the data it needs in the request body (profile, history) from the Main Backend. The only table it touches is `knowledge_chunk` (Section 13.2), through its own restricted database role. |
| Free-tier limits | Neon Free has limited storage and compute that suspends when idle; connection pooling (the Neon pooled connection string) is used, and the first query after idle may be slow (Section 11.7). |

### 14.6 Relationship to Schema V3 and ERD V3 (No Changes)

**V4 does not change the ERD or the Schema.** The 37 tables, columns, and relationships in `CodeBac_Schema_V3.mmd` and `CodeBac_ERD_V3.mmd` stay exactly as approved. Every V4 rule above is designed to work with them as they are.

Only two kinds of tables exist **outside** the ERD, the same way ASP.NET Core Identity creates its own tables (`AspNetUsers`, roles, …). They are infrastructure, not domain entities, and need your approval:

| Infrastructure table (Proposed) | Purpose |
| --- | --- |
| `refresh_tokens` | Hashed refresh tokens with rotation and revocation (15.2). Alternative: store them in Identity's built-in user-token table, which needs no new table. |
| `knowledge_chunks` | Vector chunks for RAG (13.2), owned by the AI Service. |

Account suspension uses Identity's built-in lockout and `USERS.is_active`; last login uses `STREAKS.last_login_date`.

------------------------------------------------------------------------

## 15. API Overview

**Status of Section 15:** Everything in 15.1–15.8 is **Proposed (V4)**, derived from the workflows in Section 10 and the business rules in Section 9. The endpoints and field names are the proposed contract for the development team; they become Confirmed after approval.

### 15.1 Main API Modules

| Module | Base path | Workflow source |
| --- | --- | --- |
| Authentication | `/auth` | 10.1, 10.11 |
| Users | `/users` | 10.12 |
| Curriculum | `/subjects`, `/units` | 10.2 |
| Lessons | `/lessons` | 10.2 |
| Glossary | `/glossary` | 10.2 |
| Exercises | `/exercises` | 10.3 |
| Code Execution | `/code/run` | 10.3 |
| Assessments (Quizzes) | `/quizzes` | 10.4 |
| Mock Exams | `/mock-exams` | 10.5 |
| Progress | `/progress`, `/recommendations` | 10.8 |
| AI | `/ai` | 10.6, 10.7 |
| Gamification | `/gamification` | 9.5–9.8 |
| Community | `/community` | Section 4/5 community features |
| Parent | `/parent` | 10.9 |
| Administration | `/admin` | 10.10 |
| Content Review | `/review` | 10.10 |

### 15.2 Authentication

The Main Backend authenticates users with ASP.NET Core Identity and issues a JWT. Access token: 30 minutes. Refresh token: 7 days.

**Proposed details:** the JWT is sent as `Authorization: Bearer <token>` and carries `sub` (user id) and `role`. The refresh token is opaque, stored hashed in the database, **rotated on every refresh** (the old one is invalidated), and revoked on logout and on password change. The frontend keeps the refresh token in an `HttpOnly; Secure; SameSite=None` cookie scoped to `/api/v1/auth` (the frontend and backend are on different domains) and the access token in memory only. Login is rate-limited and an account is temporarily locked after repeated failures (Section 16.1).

### 15.3 Authorization

Role-based. System distinguishes: Student, Parent, Admin, and Reviewer. The AI Service and Code Runner are system components, not roles.

**Proposed:** controllers use `[Authorize(Roles = "...")]`. Ownership is enforced in the service layer: a Student reads and writes only their own data; a Parent reads only data of linked students and never writes learning data; a Reviewer cannot edit content. A request for another user's resource returns `404` (not `403`) so ids cannot be probed.

### 15.4 API Conventions

| Topic | Rule |
| --- | --- |
| Style | REST, JSON, UTF-8. Base URL `/api/v1`. Breaking changes create `/api/v2`. |
| Naming | Plural nouns, kebab-case paths, camelCase JSON. Ids are UUID strings. |
| Methods | `GET` read, `POST` create/action, `PUT` replace profile-like resources, `PATCH` partial update, `DELETE` soft delete (content) or remove. |
| Dates | ISO 8601 UTC, e.g. `2026-11-03T10:00:00Z`. |
| Language | Content responses include Arabic and English fields where both exist; the UI language comes from `Accept-Language` (`ar` or `en`) for system messages. |
| Pagination | `?page=1&pageSize=20` (max 100). Response: `{ "items": [], "page": 1, "pageSize": 20, "totalCount": 0 }`. |
| Idempotency | Actions that create attempts or points accept an optional `Idempotency-Key` header; repeated keys return the original result. |
| Rate limiting | ASP.NET Core rate limiter: stricter on `/auth/*`, `/ai/*`, and `/code/run`. Exceeding returns `429` with `Retry-After`. |
| Correlation | Every response includes `X-Correlation-Id`. |
| CORS | Only the Vercel frontend origin(s) are allowed. |
| Health | `GET /health` (public, no data) for uptime checks. |

**Standard error body** (RFC 7807 Problem Details):

```json
{
  "type": "about:blank",
  "title": "Submission limit reached",
  "status": 409,
  "code": "SUBMISSION_LIMIT_REACHED",
  "detail": "You have used all 5 submissions for this exercise.",
  "errors": { "email": ["Email is already registered"] },
  "correlationId": "..."
}
```

**Status codes:** `200` OK, `201` created, `204` no content, `400` validation, `401` not authenticated, `403` wrong role, `404` not found or not yours, `409` business-rule conflict, `422` semantic error, `429` rate limit, `503` AI or runner unavailable.

**Error codes (Proposed):**

| Code | Status | Meaning |
| --- | --- | --- |
| `VALIDATION_FAILED` | 400 | Field validation errors in `errors`. |
| `INVALID_CREDENTIALS` | 401 | Wrong email or password. |
| `EMAIL_NOT_VERIFIED` | 403 | Login before email verification. |
| `ACCOUNT_SUSPENDED` | 403 | Admin suspended or banned the account (`is_active = false`). |
| `ACCOUNT_LOCKED` | 429 | Too many failed logins. |
| `INVALID_LINK_CODE` | 400 | Parent code invalid or already used (Section 10.1). |
| `EMAIL_ALREADY_REGISTERED` | 409 | |
| `SUBMISSION_LIMIT_REACHED` | 409 | 5 submissions per exercise used. |
| `HINT_LIMIT_REACHED` | 409 | 2 hints per exercise used. |
| `ATTEMPT_LIMIT_REACHED` | 409 | 3 quiz or mock-exam attempts used. |
| `ATTEMPT_ALREADY_SUBMITTED` / `ATTEMPT_EXPIRED` | 409 | Attempt closed or timer expired. |
| `CONTENT_NOT_PUBLISHED` | 404 | Item not yet approved or soft-deleted. |
| `REVISION_NOT_PENDING` | 409 | Review action on a revision that is not pending. |
| `AI_UNAVAILABLE` / `RUNNER_UNAVAILABLE` | 503 | Section 11.7. |
| `AI_OUT_OF_SCOPE` | 200 | Not an error: the reply is a polite decline (field `outOfScope: true`). |

### 15.5 Endpoint Catalog

Roles: **P** = public, **S** = Student, **Pa** = Parent, **A** = Admin, **R** = Reviewer, **Any** = any authenticated user.

**Authentication** (`/auth`)

| Method & path | Role | Purpose | Notes |
| --- | --- | --- | --- |
| `POST /auth/register/student` | P | Register a student | Returns `201`; sends verification email; the linking code is shown after first login or verification. |
| `POST /auth/register/parent` | P | Register a parent with a linking code | Validates code, links student, marks code used (single-use). |
| `POST /auth/verify-email` | P | Confirm email with token | |
| `POST /auth/resend-verification` | P | Resend the verification email | Rate-limited. |
| `POST /auth/login` | P | Log in | Updates last-login and streak (Section 9.7). Returns access token + user summary; sets refresh cookie. |
| `POST /auth/refresh` | P | New access token | Rotates the refresh token. |
| `POST /auth/logout` | Any | Revoke refresh token | |
| `POST /auth/forgot-password` | P | Send reset link | Always returns `204` (no account enumeration). |
| `POST /auth/reset-password` | P | Set a new password with token | Revokes all refresh tokens. |
| `POST /auth/change-password` | Any | Change password | Requires current password. |
| `GET /auth/google` + callback | P | Google sign-in | Later Sprint. |

**Users** (`/users`)

| Method & path | Role | Purpose |
| --- | --- | --- |
| `GET /users/me` | Any | Own profile and role. |
| `PUT /users/profile` | Any | Update profile (full name, optional gender). Students also: leaderboard opt-in. |
| `GET /users/me/linking-code` | S | Show the student's current linking code and whether it is used. |
| `DELETE /users/me` | Any | Account deletion/anonymization (Section 16.3). |

**Curriculum, Lessons, Glossary** (read-only for users)

| Method & path | Role | Purpose |
| --- | --- | --- |
| `GET /subjects` | S, Pa | Textbooks (grade/term) with progress summary for students. |
| `GET /subjects/{id}/units` | S, Pa | Units with lessons and per-lesson status. |
| `GET /lessons/{id}` | S | Lesson content: text, summary, visual resources, video embed, textbook reference, related glossary terms, exercises. Published version only. |
| `PATCH /lessons/{id}/progress` | S | Update lesson progress (`status`, `completionPercent`). On first completion awards 10 points once (Section 9.1, 9.5). |
| `GET /lessons/{id}/summary` | S | Lesson summary. |
| `GET /glossary?search=&lessonId=&page=` | S | Search glossary terms. |
| `GET /glossary/{id}` | S | One term. |

**Exercises and Code Execution**

| Method & path | Role | Purpose |
| --- | --- | --- |
| `GET /exercises/{id}` | S | Statement, language, starter code, visible test cases only, own status (`NotStarted`/`Attempted`/`Solved`), submissions used (x of 5), hints used (x of 2). |
| `POST /code/run` | S | Free run in the editor (not stored, not counted). Body: `language`, `sourceCode`, `stdin`. Uses `ICodeRunner`. |
| `POST /exercises/{id}/submit` | S | Submit code. Runs all test cases (including hidden), stores the submission, updates status, awards 20 points once on first solve, triggers AI Code Review. Returns `409 SUBMISSION_LIMIT_REACHED` after 5. |
| `GET /exercises/{id}/submissions` | S | Own submission history. |
| `POST /exercises/{id}/hints` | S | Request the next hint (AI, progressive, max 2). Calls the AI Service. |

**Assessments** (`/quizzes`, `/mock-exams`; same shape)

| Method & path | Role | Purpose |
| --- | --- | --- |
| `GET /quizzes?lessonId=&unitId=` | S | List published quizzes with attempts used (x of 3) and best/latest score. |
| `GET /quizzes/{id}` | S | Quiz details (no answers). |
| `POST /quizzes/{id}/attempts` | S | Start an attempt. Returns questions **without** correct answers. `409` after 3 attempts. |
| `PUT /quizzes/{id}/attempts/{attemptId}/answers` | S | Optional: save answers while in progress. |
| `POST /quizzes/{id}/attempts/{attemptId}/submit` | S | Submit; the server grades, applies the quiz's score policy (Highest/Latest), awards 5 points per correct answer once per question, builds topic-level weak areas, and requests recommendations. |
| `GET /quizzes/{id}/attempts/{attemptId}` | S | Result: score, per-question correctness and explanations, topic breakdown. |
| `GET /mock-exams`, `GET /mock-exams/{id}` | S | As quizzes. |
| `POST /mock-exams/{id}/attempts` | S | Start; the server stores `started_at`; `expiresAt = started_at + duration_minutes` is enforced server-side. |
| `POST /mock-exams/{id}/attempts/{attemptId}/submit` | S | Submit, or auto-submit on timer expiry; same grading and recommendation flow. |
| `GET /mock-exams/{id}/attempts/{attemptId}` | S | Result. |

**Progress and Recommendations**

| Method & path | Role | Purpose |
| --- | --- | --- |
| `GET /progress/overview` | S | Overall completion, per-unit progress, points, streak, badges. |
| `GET /progress/weak-topics` | S | Weak topics computed by the Main Backend (Question → Lesson → Unit). |
| `GET /recommendations` | S | Latest recommended lessons (from the AI Service) with reasons. |

**AI** (`/ai`)

| Method & path | Role | Purpose |
| --- | --- | --- |
| `POST /ai/tutor` | S | Ask the AI Tutor. Body: `message`, optional `lessonId`. The Main Backend loads chat history and the weak-topic profile, calls the AI Service, stores the interaction. Response includes `answer`, `sources[]`, `outOfScope`. |
| `GET /ai/tutor/history?lessonId=&page=` | S | Own tutor history (paged), optionally for one lesson. |
| `GET /exercises/{id}/submissions/{submissionId}/review` | S | AI Code Review result for a submission (may be `pending` or `unavailable`). |

**Gamification** (`/gamification`)

| Method & path | Role | Purpose |
| --- | --- | --- |
| `GET /gamification/me` | S | Total points, badge level, next threshold, streak (current/longest). |
| `GET /gamification/points-history` | S | Paged `PointsTransaction` list. |
| `GET /gamification/badges` | S | Badge definitions and the ones earned. |
| `GET /gamification/leaderboard?board=allTime` or `weekly` | S | Opted-in students only. Fields: rank, display name (`full_name`), total points, badge level. Also returns the caller's own rank. Weekly window is Saturday–Friday, Cairo time. |

**Community** (`/community`)

| Method & path | Role | Purpose |
| --- | --- | --- |
| `GET /community/posts?lessonId=&page=` | S | List posts. |
| `POST /community/posts` | S | Create a post. |
| `GET /community/posts/{id}` | S | Post with answers. |
| `POST /community/posts/{id}/answers` | S | Answer a post. |
| `DELETE /community/posts/{id}` and `/answers/{id}` | A | Admin removes inappropriate content (confirmed Admin permission); the row is deleted. |

**Parent** (`/parent`)

| Method & path | Role | Purpose |
| --- | --- | --- |
| `GET /parent/students` | Pa | Linked students (one parent can link several students). |
| `GET /parent/students/{studentId}/dashboard` | Pa | Read-only approved progress: completion, scores, streak, points, weak topics. Never exposes AI chat messages or code (Section 16.3). |

**Administration** (`/admin`, role A)

| Method & path | Purpose |
| --- | --- |
| `GET /admin/users?role=&search=&page=` | View users. |
| `POST /admin/users/{id}/suspend`, `/ban`, `/reactivate` | Suspend/ban/restore an account (confirmed Admin permission); both set `is_active = false` unless a ban/suspend distinction is added later. |
| `POST /admin/users/{id}/promote-reviewer` | Promote a user to Reviewer. |
| `POST /admin/reviewers` | Create a Reviewer account (administrative process, Section 10.1). |
| `GET /admin/content/{type}?status=&page=` | List content of a type incl. pending and deleted. `{type}` = subjects, units, lessons, questions, resources, summaries, exercises, quizzes, mock-exams, glossary. |
| `POST /admin/content/{type}` | Create content: validates and creates a **pending revision** (no content record yet). |
| `PUT /admin/content/{type}/{id}` | Modify existing: creates a pending revision; students still see the published version. |
| `POST /admin/revisions/{revisionId}/submit` | Submit a revision to review. |
| `PUT /admin/revisions/{revisionId}` | Update after changes were requested, then resubmit. |
| `DELETE /admin/content/{type}/{id}` | Soft delete. |
| `POST /admin/content/{type}/{id}/restore` | Restore. |
| `GET /admin/audit-log?page=` | Audit log. |

**Content Review** (`/review`, role R)

| Method & path | Purpose |
| --- | --- |
| `GET /review/revisions?status=pending` | Queue of revisions awaiting review. |
| `GET /review/revisions/{id}` | Revision JSON, and diff against the published version. |
| `POST /review/revisions/{id}/approve` | Approve → becomes the published version (creates/updates the content record in one transaction, re-indexes RAG, writes AuditLog). |
| `POST /review/revisions/{id}/request-changes` | Body: `comment` (required). |

### 15.6 Key Request/Response Contracts

**`POST /auth/login`**

```json
// request
{ "email": "student@example.com", "password": "..." }
// 200 response
{ "accessToken": "<jwt>", "expiresIn": 1800,
  "user": { "id": "uuid", "fullName": "…", "role": "Student" },
  "streak": { "current": 4, "longest": 9 } }
```

**`POST /auth/register/student`**

```json
{ "fullName": "…", "email": "…", "password": "…", "confirmPassword": "…" }
```

**`POST /auth/register/parent`**

```json
{ "fullName": "…", "email": "…", "password": "…", "confirmPassword": "…", "linkingCode": "ABCD-1234" }
```

**`PATCH /lessons/{id}/progress`**

```json
// request
{ "status": "Completed", "completionPercent": 100 }
// 200 response
{ "status": "Completed", "completionPercent": 100,
  "pointsAwarded": 10, "totalPoints": 130, "newBadge": null }
```

**`POST /exercises/{id}/submit`**

```json
// request
{ "language": "python", "sourceCode": "print(1)" }
// 201 response
{ "submissionId": "uuid", "attemptNo": 2, "attemptsRemaining": 3,
  "status": "Attempted",            // or "Solved"
  "passedTests": 3, "totalTests": 5,
  "visibleResults": [ { "testCaseId": "uuid", "passed": true } ],
  "pointsAwarded": 0, "totalPoints": 130,
  "aiReview": { "status": "pending" } }
```

Hidden test cases return only pass/fail counts, never their inputs or expected outputs.

**`POST /quizzes/{id}/attempts/{attemptId}/submit`**

```json
// request
{ "answers": [ { "questionId": "uuid", "selectedOptionId": "uuid" } ] }
// 200 response
{ "score": 8, "maxScore": 10, "countedScore": 8, "scorePolicy": "Highest",
  "attemptNo": 1, "attemptsRemaining": 2,
  "pointsAwarded": 40, "totalPoints": 170,
  "questions": [ { "questionId": "uuid", "correct": true, "explanation": "…" } ],
  "weakTopics": [ { "unitId": "uuid", "lessonId": "uuid", "title": "…" } ],
  "recommendations": [ { "lessonId": "uuid", "reason": "…" } ] }
```

If the AI Service is unavailable, the quiz result is still returned and `recommendations` is empty with `recommendationsStatus: "unavailable"`.

**`POST /ai/tutor`**

```json
// request
{ "message": "…", "lessonId": "uuid|null" }
// 200 response
{ "answer": "…", "outOfScope": false,
  "sources": [ { "sourceType": "Lesson", "sourceId": "uuid", "title": "…" } ] }
```

**`POST /code/run`**

```json
// request
{ "language": "python", "sourceCode": "…", "stdin": "" }
// 200 response
{ "status": "Accepted", "stdout": "…", "stderr": "", "timeMs": 40 }
```

**`POST /review/revisions/{id}/request-changes`**

```json
{ "comment": "Fix question 3: two correct options." }
```

### 15.7 Internal AI Service API (Main Backend → AI Service)

Not public. The AI Service accepts only requests from the Main Backend, authenticated with a shared secret in the `X-Internal-Key` header (stored in environment variables) and a network allow-list where the host supports it. The AI Service is stateless: the Main Backend sends all context.

| Endpoint | Purpose | Request (summary) | Response (summary) |
| --- | --- | --- | --- |
| `POST /internal/tutor` | Tutor answer with RAG | `message`, `history[]` (recent interactions), `weakTopics[]`, `lessonId?`, `language` | `answer`, `sources[]`, `outOfScope` |
| `POST /internal/code-review` | Review a submission | `exerciseStatement`, `language`, `sourceCode`, `testResults` | `feedback` (what is good, what to improve, hint-style, no full solution) |
| `POST /internal/hint` | Next progressive hint (Socratic) | `exerciseStatement`, `sourceCode?`, `hintNumber` (1–2), `language` | `hint` |
| `POST /internal/recommendations` | Recommend lessons from the weak-topic profile | `weakTopics[]`, `candidateLessons[]` | `recommendations[{lessonId, reason}]` |
| `POST /internal/generate-questions` | Draft questions (for Admin, goes through review) | `lessonId`, `count`, `difficulty` | `questions[]` (always saved as a **pending revision**, never published directly) |
| `POST /internal/index` | (Re)index published content | `sourceType`, `sourceId`, `text`, `metadata` | `chunksIndexed` |
| `GET /internal/health` | Liveness | | `ok` |

Timeouts: 10 s for tutor/hint/review calls (the AI performance target). Errors use the same Problem Details shape. Admin endpoint `POST /admin/ai/generate-questions` wraps `/internal/generate-questions`.

### 15.8 Code Runner Contract

See Section 11.6 (`ICodeRunner`). The Main Backend is the **only** caller; the browser never talks to the runner. The runner is stateless and returns a `RunResult` per call. The engine and the language list stay deferred; supporting a language later means only adding it to the allowed-language list returned by `GET /code/languages` (Proposed, role S), which the editor uses to fill its language selector.

------------------------------------------------------------------------

## 16. Security Requirements

### 16.1 Authentication Security

**Confirmed:**

- ASP.NET Core Identity in the Main Backend with JWT.
- Google OAuth as optional social sign-in (later Sprint).
- Access token: 30 minutes. Refresh token: 7 days.
- Password reset by email link. Email verification required.
- **Password rules:** minimum 8 characters, must contain at least one uppercase letter, one lowercase letter, one number, and one special character. Must not contain Arabic characters or be a common password.

### 16.2 Authorization

The system shall:

- Enforce role-based access.
- Prevent students from accessing administrative functions.
- Prevent parents from modifying student academic data.
- Prevent reviewers from directly modifying educational content.
- Restrict users to data they are authorized to access.

### 16.3 Student Data Protection

The system protects: account information, learning progress, assessment results, coding submissions, and stored AI Tutor messages.

### 16.4 Code Execution Security

Student code must run in a Code Runner isolated from the core application. The execution environment must prevent student code from accessing the host system, unauthorized files, internal services, or consuming uncontrolled resources. Sandboxing is implemented server-side with high backend constraints. The execution engine remains deferred (Section 23.1).

**Proposed (V4) — requirements any chosen engine must meet:**

- No network access from student code.
- Per-run limits: CPU time, wall time, memory, process count, output size, and source size (the limits are passed in `RunRequest`).
- Read-only filesystem except a temporary working directory deleted after each run.
- A fresh, disposable environment for each run (no state between runs or between students).
- Not hosted on the same host as the Main Backend or the database; no database credentials or internal keys are ever present in the runner environment.
- The runner accepts calls only from the Main Backend (secret key or network rule) and `/code/run` and `/exercises/{id}/submit` are rate-limited per user.
- Only languages in the allowed list can be run.

### 16.5 AI Security

The AI service shall: avoid exposing private user information, validate the context supplied to the model, restrict access to protected data, and apply appropriate input and output controls.


**Proposed (V4) additions:** the AI Service is reachable only from the Main Backend (`X-Internal-Key`); user messages are treated as untrusted input (prompt-injection: system instructions are never overridden by user text, and retrieved text is passed as data); the AI never receives emails or other personal data, only the learning context it needs; generated questions are never published without review.

### 16.6 Community Security

Admins handle all community posts and violations.

------------------------------------------------------------------------

## 17. Quality Requirements

### 17.1 Educational Quality

Content remains aligned with the official curriculum. The platform avoids unnecessary deviation from the intended syllabus.

### 17.2 Usability Quality

The platform is beginner-friendly, clear, consistent, easy to navigate, and suitable for students with limited programming experience.

### 17.3 Content Quality

Educational content is curriculum-aligned, structured, understandable, and consistent across lessons and assessments.

### 17.4 AI Quality

AI responses are relevant, understandable, curriculum-aware, and educational rather than simply answer-oriented.

### 17.5 Performance Quality

Pages load in under 3 seconds. API calls respond in under 1 second. AI responses complete in under 10 seconds.

### 17.6 Reliability Quality

Important student progress and assessment information must not be lost during normal operation.

### 17.7 Maintainability

The system supports future changes to curriculum content, AI models, learning features, assessment features, user roles, and external services.

------------------------------------------------------------------------

## 18. Project Constraints

| Constraint | Detail |
| --- | --- |
| Curriculum | Specifically focused on Egypt's Baccalaureate Programming curriculum |
| Deadline | 7 months from now (May 2027) |
| Technology | React, ASP.NET Core Web API, FastAPI |
| AI | Model must support Arabic, English, and code; free tier preferred |
| Code Execution | Requires a secure isolated execution environment |
| Content | Depends on access to accurate and approved curriculum material |
| Budget | Free-tier services only until further notice |

------------------------------------------------------------------------

## 19. Assumptions & Dependencies

### 19.1 Assumptions

- Students have access to an internet-connected device with a modern web browser.
- The official curriculum and related educational material are available.
- AI services can be accessed when required.
- Code execution can be provided through a secure environment.

### 19.2 Dependencies

- Official Ministry curriculum and textbooks.
- AI model and embedding infrastructure.
- Code execution environment.
- ASP.NET Core Identity for authentication.
- Hosting infrastructure (Vercel, Render, Neon Free).
- Media storage service.
- YouTube for video delivery.

------------------------------------------------------------------------

## 20. Development Methodology

### 20.1 Methodology

**Agile using the Scrum framework.** Development is organized into iterative Sprints.

**Key Practices:** Sprint Planning, Incremental Development, Sprint Review, Sprint Retrospective, and Backlog Management.

### 20.2 Development Process

```text
Requirements & Backlog
         ↓
Sprint Planning
         ↓
Design & Development
         ↓
Integration & Testing
         ↓
Sprint Review
         ↓
Retrospective & Backlog Refinement
         ↓
Next Sprint
```

------------------------------------------------------------------------

## 21. Documentation Structure

- Plan & Goal
- Requirements
- Methodology
- Use Case
- Class Diagram
- Sequence Diagram
- ERD
- Schema

### 21.1 Document Set Status

| Document | Version | Alignment with V4 |
| --- | --- | --- |
| Plan & Goal | V1 | Needs update: does not reflect all V2 confirmed decisions. |
| Requirements | V1 | Needs update: missing Admin permissions, attempt rules, points, badge thresholds, leaderboard fields, AI personalization, and hallucination evaluation. |
| Methodology | V1 | Needs update: Agile/Scrum and PostgreSQL are now Confirmed. |
| Use Case Diagram | — | Needs update: add Reviewer actor; Login/Logout for all roles; Profile Management for all four roles. |
| Class Diagram | Class Model v2 | Check against Schema V2 and V3 rules (per-exercise submission limit, Solved/Attempted status, weekly leaderboard). |
| Sequence Diagrams | 9 diagrams | Need edits: Submit Exercise (5-submission limit, Solved/Attempted), Take Quiz (weak topics in Main Backend; AI uses profile), Profile Management (all four roles), AI Tutor (profile context in prompt). |
| ERD | V3 | Aligned. Unchanged. V4 works with it as is (Section 14.6). |
| Schema | V3 | Aligned: includes AI feedback and last-login columns. Unchanged; V4 works with it as is. |
| API Contracts | V4 (Section 15) | New: Proposed endpoint catalog; to be exported as OpenAPI once approved. Sequence diagrams should use these paths. |

------------------------------------------------------------------------

## 22. Current Project Decisions

### 22.1 Confirmed Decisions

| Area | Decision |
| --- | --- |
| Frontend | React |
| Main Backend | ASP.NET Core Web API |
| AI Service | FastAPI |
| Database | PostgreSQL |
| Parent–Student Linking | Student-Generated Linking Code |
| Parent–Student Cardinality | A parent can link more than one student; a student can link only one parent |
| User Roles | Student, Parent, Admin, and Reviewer (Reviewer is a separate role) |
| User Attribute | Gender (Male/Female) is optional; not collected at registration |
| Authentication | ASP.NET Core Identity, JWT, email verification required |
| Token Lifetimes and Recovery | JWT 30 min, refresh token 7 days, password reset by email link |
| Password Rules | Min 8 chars, uppercase, lowercase, number, special char; no Arabic chars or common passwords |
| Social Sign-in | Google only, in a later Sprint |
| Content Revisions | JSON snapshot per revision; new content has no record until first revision is approved |
| Content Review Scope | All educational content types go through Reviewer approval |
| Admin Permissions | View all users; suspend/ban users; promote/assign Reviewer role; view and delete any community post; full content management |
| Reviewer Actions | Approve or request changes with comments; no content editing |
| Reviewer Account Creation | Through administrative process, same as Admin |
| Logical Database Design | ERD V3 and Schema V2 (37 tables) |
| AI Feedback Storage | AI feedback column on ExerciseSubmission |
| Last Login | Last-login timestamp column on User |
| Streak Trigger | Login only |
| Lesson Completion | Manual for lessons without exercises; exercises required for lessons with exercises (Solved or Attempted) |
| Coding Attempts | 5 submissions per exercise; first correct = Solved; 5 failures = Attempted + solution unlocked |
| Hint Count | 2 progressive hints per exercise (nudge → near-solution) |
| Quiz and Mock Exam Attempts | 3 attempts each; score policy (Highest or Latest) is configurable per quiz/exam |
| Points — Lesson | 10 pts (once) |
| Points — Exercise | 20 pts if Solved (once); 0 if Attempted |
| Points — Quiz | 5 pts per correct answer; awarded based on the quiz's score policy (once) |
| Points — Mock Exam | 5 pts per correct answer; same rule as quiz (once) |
| Badge Thresholds | Bronze 100 / Silver 500 / Gold 1 500 / Platinum 3 000 total points |
| Leaderboard | Opt-in; two boards: all-time total points + weekly; platform-wide; week = Saturday–Friday Cairo time; visible: rank, display name, total points, badge level |
| AI Tutor Personalization | Uses weak-topic profile + past AI interactions for adaptive explanations |
| Socratic Hints | 2 hints before near-solution; full solution only after an attempt |
| Hallucination Evaluation | Periodic manual spot-checks by content team |
| Community | Q&A with best answer, Admin moderation; Inter-School Challenges in last Sprint |
| Curriculum Mapping | Subject = grade/term textbook; Unit = Unit or Chapter; Lesson = Topic or Lesson |
| AI Behavior | Source shown by default; out-of-scope questions politely declined |
| Video Delivery | Unlisted YouTube embeds |
| Performance | Pages < 3 s, APIs < 1 s, AI < 10 s |
| Accessibility | RTL Arabic + English, WCAG 2.1 AA basics |
| MVP Scope | Full scope in phases; Inter-School Challenges in last Sprint |
| Development Methodology | Agile using Scrum |
| Hosting Cost Constraint | Free tiers only until paid usage is explicitly approved |

### 22.2 Proposed Decisions

| Area | Proposed Decision |
| --- | --- |
| Hosting | Vercel Free (Frontend), Render Free (Main Backend and AI Service), Neon Free (PostgreSQL) |
| File/Media Storage | Cloudinary Free |
| Leaderboard Scope | Platform-wide, showing display name only (confirmed fields in 22.1) |
| ORM / Data Access (V4) | EF Core + Npgsql, code-first migrations, services use `DbContext` directly, soft-delete query filters, DB-enforced uniqueness for points and attempts (14.5) |
| API style (V4) | REST, JSON, `/api/v1`, Problem Details errors, paging, rate limiting (15.4) |
| Endpoint catalog (V4) | Section 15.5 and contracts in 15.6 |
| Token handling (V4) | Access token in memory; rotating refresh token in an HttpOnly cookie (15.2) |
| RAG (V4) | pgvector in Neon; chunking and re-index on approval; top-5 with similarity threshold; source references (13.2) |
| AI model (V4) | Own fine-tuned open-weights model (LoRA/QLoRA) behind a provider-agnostic `LlmClient`; hosting open (13.1) |
| Internal AI API (V4) | Stateless endpoints secured by `X-Internal-Key` (15.7) |
| Code Runner (V4) | Engine stays deferred; `ICodeRunner` contract and security requirements defined (11.6, 16.4) |
| Failure policy (V4) | Timeouts, 503 codes, runner errors never count as submissions, AI optional for core flows (11.7) |

### 22.3 Decision Management

Only explicitly approved decisions are considered confirmed. Changes must be reflected in this section and in the relevant specification sections. Decisions must remain consistent across the project specification.

------------------------------------------------------------------------

## 23. Open Questions / Decisions Pending

All product-level decisions are confirmed. V4 proposes an answer for most technical items; they stay open until the project owner approves them (Proposed → Confirmed).

### 23.1 Deferred Technical Decisions

| Area | Status after V4 | Still open |
| --- | --- | --- |
| Code editor and code runner | Contract, security requirements, and grading flow defined (11.6, 16.4, 15.8) | **Deferred by decision:** execution engine, supported languages, sandbox implementation, runner hosting. |
| AI model | Direction Proposed: own fine-tuned open model behind an adapter (13.1) | Base model choice, where the model is served (Render Free cannot), training data preparation, model freeze date. |
| RAG | Proposed: pgvector on Neon (13.2) | Embedding model choice, final chunk size and threshold (tuned on the evaluation set). |
| Hosting and storage | Proposed providers (12), failure policy (11.7) | Confirm providers and check each free-tier limit before launch; email provider. |
| Service failures | Proposed policy (11.7) | Approval. |
| ORM / Data Access | Proposed: EF Core (14.5) | Approval. |
| API contracts | Proposed catalog and contracts (15.4–15.8) | Approval; export to OpenAPI; align sequence diagrams. |

### 23.2 Observations on Schema V3 / ERD V3 (No Change Applied)

Schema and ERD are not modified. This is a list of points for your decision only; each has a default that works without any schema change.

| # | Observation | Default used in V4 (no schema change) |
| --- | --- | --- |
| 1 | `ERD_V3.mmd` lacks `EXERCISE_SUBMISSIONS.ai_feedback`, which `Schema_V3.mmd` has. | Schema is treated as correct. Your decision if the ERD should match. |
| 2 | No attempt-number columns. | Derived by COUNT inside a locked transaction (14.5). |
| 3 | Solved/Attempted status is not stored. | Derived: Solved if any submission `is_correct`, else Attempted if any submission exists. |
| 4 | `POINTS_TRANSACTIONS` has no source columns. | Once-per-item derived from existing rows; `reason` text convention (14.5). |
| 5 | `USERS` has no suspend/ban type, reason, or last-login timestamp (the spec text says a last-login timestamp exists). | Suspend and ban both set `is_active = false` and use Identity lockout; last login = `STREAKS.last_login_date`. Ban vs. suspend difference is lost; decide if it matters. |
| 6 | No `display_name` for the leaderboard and no grade field. | Leaderboard shows `USERS.full_name` (you may prefer a nickname for privacy); grade is not stored (the student picks a subject). |
| 7 | `AI_INTERACTIONS` has no conversation id. | One continuous history per student, optionally filtered by `lesson_id`. |
| 8 | Community tables have no soft delete. | Admin delete removes the row and its answers (hard delete). |
| 9 | `HINTS` stores authored hint text; the AI also produces hints. | Your decision: hints authored by the content team (AI only rephrases) or generated by the AI. |
| 10 | `EXERCISES` has no programming language. | Language list comes from configuration (`GET /code/languages`) while the Code Runner is deferred. |
| 11 | `QUIZZES.max_attempts` is nullable (unlimited), the confirmed rule is 3. | Content team sets 3 when creating quizzes/exams. |
| 12 | `refresh_tokens` and `knowledge_chunks` are needed by V4. | Infrastructure tables outside the ERD (14.6), pending approval. |

------------------------------------------------------------------------

## 24. Change Log

| Date | Change | Reason |
| --- | --- | --- |
| 2026-09-09 | Initial specification | Establish the initial project documentation. |
| 2026-09-09 | Updated Use Case Diagram | Align actors and use cases with the documented project scope. |
| 2026-09-09 | Updated Section 9.9 — Parent Linking | Define the Student-Generated Linking Code mechanism. |
| 2026-09-09 | Updated Section 10.1 — Registration | Describe student and parent registration and their linking process. |
| 2026-10-09 | Updated Section 10.10 — Admin Content Management | Define content management, reviewer approval, publishing, soft deletion, and related business rules. |
| 2026-10-09 | Updated Section 11.1 — High-Level Architecture | Document the React, ASP.NET Core Web API, FastAPI, database, and proposed hosting architecture. |
| 2026-10-09 | Updated Section 11.5 — Database | Select PostgreSQL and outline the initial conceptual database schema. |
| 2026-10-09 | Updated Section 11.6 — External Services | Document proposed authentication and media storage solutions, secure code execution requirements, and free-tier constraints. |
| 2026-10-09 | Updated Section 12 — Technology Stack | Record selected technologies and distinguish proposed choices from pending decisions. |
| 2026-10-09 | Updated Section 13.10 — Hallucination Handling | Define grounding, uncertainty communication, source references, and the proposed RAG approach. |
| 2026-10-09 | Updated Section 13.11 — Socratic Problem Solving | Define progressive, hint-based AI guidance for problem solving. |
| 2026-10-09 | Updated Section 16.1 — Authentication Security | Document authentication security requirements and the proposed authentication technology. |
| 2026-10-09 | Updated Section 20.1 — Methodology | Select Agile methodology using the Scrum framework. |
| 2026-10-09 | Updated Section 20.2 — Development Process | Define an iterative development process aligned with Agile/Scrum. |
| 2026-10-09 | Updated Section 22 — Current Project Decisions | Organize confirmed decisions, proposed decisions, and decision-management rules. |
| 2026-10-09 | Updated Section 24 — Change Log | Record specification changes and their reasons. |
| 2026-10-09 | Added Reviewer role — Sections 2.4, 5.1, 8, 10.1, 10.10, 11.1, 11.5, 15.1, 15.3, 16.2 | Section 10.10 requires a separate Reviewer, so it is now a user role. |
| 2026-10-09 | Updated Section 9.9 and 10.9 — Parent Linking | Confirm that a parent can link more than one student and a student only one parent; define single-use code rule. |
| 2026-10-09 | Updated Section 9.8 — Leaderboard | Record the proposed opt-in rule. |
| 2026-10-09 | Updated Section 10.1 — Registration | Add the Gender attribute and the proposed Reviewer account creation. |
| 2026-10-09 | Updated Section 14 — Database Overview | Replace the potential entity list with the entities and relationships from Class Model v2; add database rules. |
| 2026-10-09 | Updated Sections 22 and 23 | Record the new confirmed and proposed decisions and the open questions. |
| 2026-10-09 | Fixed Table of Contents link for Section 20 | The link pointed to a non-existent section 21 anchor. |
| 2026-10-10 | Confirmed ASP.NET Core Identity — Sections 11.6, 12, 15.2, 16.1, 22, 23 | Decision between ASP.NET Core Identity and Supabase Auth; social sign-in stays optional and proposed. |
| 2026-10-10 | Confirmed JSON content revisions — Sections 10.10, 14.3, 22.1 | New content has no content record until its first revision is approved. |
| 2026-10-10 | Gender made optional — Sections 10.1, 22 | Gender is not used by any feature, so it is not collected at registration. |
| 2026-10-10 | Extended review scope — Section 10.10 | All educational content types go through Reviewer approval, matching the section purpose. |
| 2026-10-14 | Added Sections 10.11 (Login) and 10.12 (Profile Management); added profile update to Sections 2.1, 4.1, 5.1 | The Authentication — Login and Profile Management sequence diagrams. |
| 2026-10-14 | Detailed Sections 10.1, 10.2, 10.3, 10.4, 10.6, 10.7, 10.10 | Aligned with the nine sequence diagrams (test case execution, AI Tutor history, AI Code Review trigger, quiz scoring and recommendations, error paths). |
| 2026-10-14 | Updated Sections 9.1, 9.2, 9.3, 9.5, 9.6, 9.7 | Recorded what Schema V2 and the sequence diagrams define; values stay TBD. |
| 2026-10-14 | Updated Sections 11.1, 11.4, 11.6, 12 — Code Runner | The Use Case and Submit Exercise diagrams show the Code Runner called by the Main Backend. |
| 2026-10-14 | Updated Section 14 — Database Overview | Aligned with ERD V3 and Schema V2 (37 tables, attempt settings, junction tables, notable columns); status in Section 22.1. |
| 2026-10-14 | Updated Section 15.4 — API Endpoints | Listed the endpoints shown in the sequence diagrams as illustrative, not final. |
| 2026-10-14 | Updated Section 5.5 — Code Editor | Added an observation on the languages in the curriculum maps; the decision stays pending. |
| 2026-10-14 | Updated Section 16.3 — Student Data Protection | The AI Tutor messages are stored. |
| 2026-10-14 | Added Section 21.1 — Document Set Status | Record which documents need updates after V1.2. |
| 2026-10-14 | Added Section 23.1 — Conflicts Between Documents; updated Section 22 and 23 | Six conflicts found between the final files and this specification. |
| 2026-10-14 | Fixed Table of Contents | Added Sections 21 to 24 to the list. |
| 2026-10-29 | Resolved all six conflicts (Section 23.1 rewritten); updated Sections 7.7, 9.7, 10.3, 10.4, 10.7, 10.11, 11.4, 14, 21.1, 22.1; removed ⚠️ markers | Eliminate document conflicts. All TBD items kept unchanged. The AI feedback and last-login columns are confirmed present in the ERD and Schema. |
| 2026-10-31 | V2: confirmed the product decisions that were TBD; updated Sections 2.4, 5.10, 5.11, 6.2, 6.7, 7.7, 7.8, 9.1 to 9.8, 10.3, 10.10, 10.12, 11.6, 12, 13.1, 13.2, 13.10, 13.11, 14, 15.2, 16.1, 21.1, 22, 23; added Section 23.2 | Close the product-level TBDs through the Q&A sessions; technical decisions (code runner, AI model, RAG, hosting, storage) are deferred to the design phase. |
| 2026-11-03 | V3: Confirmed all remaining TBDs — Admin permissions (view users, suspend/ban, promote Reviewer, delete posts), quiz/exam points rules (5 pts per correct answer, once per item, based on score policy), leaderboard scope (platform-wide, Sat–Fri, all four fields visible), AI hint count (2 hints), AI Tutor personalization (uses weak-topic profile + past interactions), hallucination evaluation (periodic manual spot-checks by content team); password rules confirmed | Close all remaining product-level TBDs. |
| 2026-11-03 | Fixed version labels: the header and the 2026-11-03 row above said V2 although they belong to V3 | Correct the version history. The header is now V4. |
| 2026-11-03 | V4: Proposed technical specification — added Sections 11.3 (structure), 11.6 (Code Runner contract, email), 11.7 (service resilience), 12, 13.1 (own fine-tuned model, risks), 13.2 (pgvector RAG), 14.4–14.5 (EF Core), 15 (REST conventions, endpoint catalog, contracts, internal AI API, runner contract), 16.4 and 16.5 (requirements), 21.1, 22.2, 23.1; added Section 23.2 (gaps) | Complete the implementation details deferred in V3. All items are **Proposed** and wait for approval. No Confirmed decision was changed. |
| 2026-11-03 | V4: checked against `CodeBac_Schema_V3.mmd` and `CodeBac_ERD_V3.mmd`; rewrote Section 23.2 (12 gaps), added Section 14.6 (schema deltas); fixed attempt, points, timer and profile assumptions in 14.5, 15.5 | The V4 first draft was written before these files were reviewed. |
| 2026-11-03 | V4 revised: Schema V3 and ERD V3 are **not** changed. Rewrote 14.5 rules (derived attempts and once-per-item points), 14.6, 23.2; removed conversations, grade, display name, avatar and community reporting from the API | The owner requires the approved Schema and ERD to stay as they are. |
