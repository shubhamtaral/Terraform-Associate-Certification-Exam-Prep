Product Requirement Document (PRD)
Product Name

Terraform Exam Lab

Product Vision

Create a focused preparation platform for the Terraform Associate Certification (Exam 004) that simulates the real exam environment while helping users learn from mistakes through explanations, analytics, and topic-level performance insights.

The platform should feel like a real certification exam simulator, not a casual quiz app.

Target Users
Primary Users

DevOps engineers preparing for Terraform Associate 004

Cloud engineers transitioning into IaC

Platform engineers validating Terraform knowledge

Secondary Users

Training institutes

DevOps bootcamps

Core Product Goals

Simulate real exam conditions

Provide topic-wise performance analytics

Reinforce learning through explanations

Enable repeated practice with different question sets

Success Metric:

User completes 3+ mock exams

Average score improves between attempts

70%+ pass rate on final attempt

```mermaid
graph TD
    SM["Success Metrics"]
    
    SM --> M1["3+ Mock Exams Completed"]
    SM --> M2["Score Improvement<br/>Between Attempts"]
    SM --> M3["70% Pass Rate<br/>on Final Attempt"]
    
    M1 --> F1["Mock Exam Mode<br/>+ Repeated Practice"]
    M2 --> F2["Analytics Dashboard<br/>+ Performance Tracking"]
    M3 --> F3["Explanations<br/>+ Review System<br/>+ Practice Mode"]
    
    F1 --> OUT1["Users motivated to<br/>complete exams"]
    F2 --> OUT2["Users track progress<br/>& identify weak areas"]
    F3 --> OUT3["Users learn from<br/>mistakes effectively"]
    
    style SM fill:#4CAF50,color:#fff
    style M1 fill:#2196F3,color:#fff
    style M2 fill:#2196F3,color:#fff
    style M3 fill:#2196F3,color:#fff
    style F1 fill:#FF9800,color:#fff
    style F2 fill:#FF9800,color:#fff
    style F3 fill:#FF9800,color:#fff
```

Core Features

```mermaid
mindmap
  root((Terraform Exam Simulator))
    Mock Exam Mode
      57 Questions
      60 Minute Timer
      MCQ Format
      Flag Questions
      Submit & Result
    Practice Mode
      Topic Selection
      Instant Feedback
      Explanations
      Terraform Docs Links
    Performance Analytics
      Score Trends
      Topic Breakdown
      Weak/Strong Topics
      Attempt History
    Review System
      Correct Answers
      User Answers
      Detailed Explanations
      Doc References
    Admin Panel
      Add Questions
      Edit Questions
      Tag Topics
      Upload Explanations
    Question Bank
      300-500 Questions
      Topic Tagged
      Difficulty Levels
      Doc References
```

Simulates the actual exam.

Specifications:

57 questions

60 minutes timer

MCQ format

Flag questions for review

Submit at end

Result Screen:

Score

Pass / Fail indicator

Topic breakdown

2. Practice Mode

Allows targeted learning.

User selects:

Terraform Basics

State Management

Providers

Modules

CLI Commands

Terraform Cloud

Security

Workspaces

Features:

Instant feedback

Explanation per question

3. Question Review Mode

After exam submission:

User can see:

Correct answer

Their answer

Explanation

Terraform documentation reference

4. Performance Analytics Dashboard

Tracks progress over time.

Metrics:

Average score

Weak topics

Strong topics

Attempt history

Question accuracy %

Example Insight:

"Your accuracy in Terraform State questions is 42%. Review this topic."

5. Question Bank Engine

Admin or system stores:

300–500 questions

Tagged by topic

Difficulty level

Exam generator randomly selects questions.

6. Admin Panel

Allows:

Add new questions

Edit questions

Tag by topic

Upload explanations

User Flow

```mermaid
graph TD
    A[Landing Page] --> B{User Action}
    B -->|First Time| C[Start Mock Exam]
    B -->|Practice| D[Choose Topic]
    C --> E[Answer 57 Questions]
    D --> F[Answer Selected Topic Questions]
    E --> G[Submit Exam]
    F --> H[Instant Explanation]
    G --> I[Results Dashboard]
    I --> J{Next Action}
    J -->|Review| K[Review Answers & Explanations]
    J -->|Practice| D
    J -->|Analytics| L[Performance Analytics]
    H --> M{Continue?}
    M -->|Another Topic| D
    M -->|Back to Dashboard| A
    K --> L
```

Question Structure

Example schema:

Question
{
  id
  question_text
  options[]
  correct_option
  explanation
  terraform_doc_link
  topic
  difficulty
}
Acceptance Criteria

Mock exam must:

Prevent skipping timer

Allow question navigation

Store answers locally during exam

Submit final result to backend

Analytics must:

Persist user attempt history

Compute topic accuracy

Design Document (UI/UX)
Pages
Landing Page

Sections:

Hero: "Pass Terraform Associate Exam"

Start Exam Button

Practice by Topic

Previous Scores

Exam Interface

Layout:

------------------------------------------------
Timer          Question 12 / 57
------------------------------------------------
Question Text

A. Option
B. Option
C. Option
D. Option

------------------------------------------------
Prev | Next | Flag | Submit
------------------------------------------------
Question Navigator
[1][2][3][4][5]
------------------------------------------------
Result Page

Shows:

Score

78% PASS

Topic Breakdown

Terraform State        60%
Providers              80%
Modules                90%

Buttons:

Review Answers

Start Another Exam

Analytics Dashboard

Graphs:

Score trend

Topic heatmap

Accuracy %

Tech Stack (Tech Rules)

This stack is optimized for rapid vibe coding + maintainability.

```mermaid
graph LR
    subgraph Client["Frontend (Next.js)"]
        UI["UI Components<br/>shadcn/ui + TailwindCSS"]
        Pages["Pages<br/>Landing, Exam, Results, Analytics"]
    end
    
    subgraph Server["Backend (Node.js + Express)"]
        API["API Routes"]
        Auth["NextAuth"]
        Engine["Exam Engine"]
    end
    
    subgraph Data["Data Layer"]
        DB["PostgreSQL<br/>Supabase/Neon"]
        ORM["Prisma ORM"]
    end
    
    subgraph Viz["Visualization"]
        Charts["Recharts<br/>Charts & Graphs"]
    end
    
    subgraph Deploy["Deployment"]
        Vercel["Vercel<br/>Frontend Hosting"]
        DB
    end
    
    UI --> API
    Pages --> API
    Auth --> DB
    API --> ORM
    Engine --> ORM
    Charts --> API
    API --> Vercel
    DB --> ORM
    
    style Client fill:#e1f5ff
    style Server fill:#fff3e0
    style Data fill:#f3e5f5
    style Viz fill:#e8f5e9
    style Deploy fill:#fce4ec
```

Frontend

Framework

Next.js

Why:

Fast development

SEO friendly

API routes support

UI

TailwindCSS

Components

shadcn/ui

Charts

Recharts

Backend

Runtime

Node.js

Framework

Express or Next.js API routes

Database

PostgreSQL

Tables:

users
questions
exam_attempts
answers
topics

ORM:

Prisma

Authentication

NextAuth

Options:

Google

GitHub

Email login

Hosting

Frontend

Vercel

Database

Supabase or Neon

Analytics

Store:

attempt scores

question accuracy

topic accuracy

Testing

Unit Tests

Jest

E2E

Playwright

Database Schema

```mermaid
erDiagram
    USERS ||--o{ EXAM_ATTEMPTS : "has"
    USERS ||--o{ ANSWERS : "gives"
    EXAM_ATTEMPTS ||--o{ ANSWERS : "contains"
    QUESTIONS ||--o{ ANSWERS : "answered in"
    QUESTIONS ||--o{ TOPICS : "tagged with"
    
    USERS {
        int id PK
        string email UK
        string name
        timestamp created_at
    }
    
    QUESTIONS {
        int id PK
        string question_text
        string option_a
        string option_b
        string option_c
        string option_d
        string correct_option
        string topic FK
        string difficulty
        text explanation
        string doc_link
    }
    
    EXAM_ATTEMPTS {
        int id PK
        int user_id FK
        int score
        timestamp completed_at
        int duration
    }
    
    ANSWERS {
        int id PK
        int attempt_id FK
        int question_id FK
        string selected_option
        boolean correct
    }
    
    TOPICS {
        int id PK
        string name
    }
```
todo.md (Development Tasks)

```mermaid
gantt
    title Terraform Exam Simulator - Development Timeline
    dateFormat YYYY-MM-DD
    axisFormat %b %d
    
    section Phase 1
    Project Setup :ph1, 2026-03-13, 14d
    
    section Phase 2
    Core Models & DB :ph2, after ph1, 14d
    
    section Phase 3
    Exam Engine :ph3, after ph2, 21d
    
    section Phase 4
    Practice Mode :ph4, after ph3, 14d
    
    section Phase 5
    Analytics Dashboard :ph5, after ph4, 14d
    
    section Phase 6
    Admin Panel :ph6, after ph5, 10d
    
    section Phase 7
    Deployment & Testing :ph7, after ph6, 14d
    
    section Parallel
    Question Bank Content :content, 2026-03-13, 60d
    GitHub & CodeRabbit Setup :setup, 2026-03-13, 3d
```

Phase 1 — Project Setup
Initialize Next.js project
Setup Tailwind
Setup shadcn components
Configure Prisma
Setup PostgreSQL database
Phase 2 — Core Models
Create database schema
Seed question data
Implement question API
Phase 3 — Exam Engine
Generate exam (random questions)
Start timer
Save answers locally
Submit exam
Calculate score
Store attempt
Phase 4 — Practice Mode
Topic selection
Fetch topic questions
Show instant explanation
Phase 5 — Analytics
Score history chart
Topic performance graph
Weak topic detection
Phase 6 — Admin Panel
Add question form
Edit question
Tag topics
Phase 7 — Deployment
Initialize Git
Push to GitHub
Connect Vercel
Setup database
GitHub + CodeRabbit Setup

After local development works:

git init
git add .
git commit -m "initial terraform exam simulator"

Create GitHub repo

git remote add origin
git push -u origin main

Install CodeRabbit GitHub App

Now every PR gets:

AI code review

bug detection

security analysis

Advanced Features (Future)

These make the product much more powerful.

AI Explanation Generator

If explanation missing:

LLM generates explanation from Terraform docs.

Adaptive Exams

System gives more questions from weak topics.

Leaderboard

Gamified ranking.

Terraform CLI Labs

Users run commands in simulated terminal.

Killer Feature Idea

Terraform State Visualizer

Show diagram of:

Resources
State
Dependencies

Many people struggle with this concept.

Visual learning = massive advantage.

Reality Check

Most certification apps fail because they are just question dumps.

The opportunity here is building a learning system, not just quizzes.

Exam + analytics + explanations = real differentiation.