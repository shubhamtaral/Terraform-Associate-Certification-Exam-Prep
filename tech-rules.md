# Terraform Exam Lab - Tech Stack Definition

## Overview

This document defines the **technology stack**, **tools**, **frameworks**, and **platforms** for the Terraform Associate Certification Exam preparation platform. All team members must follow these rules for consistency, compatibility, and scalability.

**Stack Philosophy:** Fast development velocity + maintainability. Use modern, battle-tested tools that reduce boilerplate and maximize productivity.

---

## 1. Frontend Stack

### Framework & Runtime

| Tech | Version | Purpose | Rationale |
|------|---------|---------|-----------|
| **Node.js** | 20.x LTS | JavaScript runtime | Industry standard, excellent package ecosystem |
| **Next.js** | 14.x+ | React meta-framework | SEO-friendly, built-in API routes, file-based routing |
| **React** | 18.x+ | UI library | Component-based, hooks, large ecosystem |
| **TypeScript** | 5.x+ | Type safety | Catch errors at compile time, better DX |

### UI & Styling

| Tech | Version | Purpose | Rationale |
|------|---------|---------|-----------|
| **TailwindCSS** | 3.x+ | Utility-first CSS | Rapid development, consistent design system |
| **shadcn/ui** | Latest | Pre-built components | Accessible, customizable, copy-paste friendly |
| **Radix UI** | Latest | Primitives layer | Accessible component primitives (used by shadcn) |
| **Lucide Icons** | Latest | Icon library | +1000 beautiful icons, SVG-based |

### Charts & Data Visualization

| Tech | Version | Purpose | Rationale |
|------|---------|---------|-----------|
| **Recharts** | 2.x+ | React charts | Responsive, composable, lightweight |
| **D3.js** | 7.x+ | Advanced viz (future) | For complex heatmaps, advanced analytics |

### State Management

| Tech | Version | Purpose | Rationale |
|------|---------|---------|-----------|
| **Zustand** | 4.x+ | Client state | Lightweight, minimal boilerplate, hooks-based |
| **React Query** | 5.x+ | Server state | Caching, synchronization, background updates |
| **LocalStorage API** | Native | Offline storage | Browser-native, no dependencies needed |

### Authentication

| Tech | Version | Purpose | Rationale |
|------|---------|---------|-----------|
| **NextAuth.js** | 5.x+ | Auth framework | OAuth providers, JWT, session management |
| **Google OAuth** | 2.0 | Social login | High adoption rate |
| **GitHub OAuth** | OAuth 2.0 | Social login | Developer-friendly |
| **Email/Password** | Custom | Email auth | Self-hosted auth option |

### Form & Validation

| Tech | Version | Purpose | Rationale |
|------|---------|---------|-----------|
| **React Hook Form** | 7.x+ | Form state | Minimal re-renders, great performance |
| **Zod** | 3.x+ | Schema validation | Type-safe, composable validation |

### HTTP & API

| Tech | Version | Purpose | Rationale |
|------|---------|---------|-----------|
| **Axios** | 1.x+ | HTTP client | Built-in request/response interceptors |
| **SWR** | 2.x+ | Data fetching | Lightweight, stale-while-revalidate pattern |

### Storage & Caching

| Tech | Version | Purpose | Rationale |
|------|---------|---------|-----------|
| **IndexedDB** | Native | Large offline storage | Browser API, supports structured data |
| **Service Workers** | Native | Offline support | PWA capabilities, background sync |

---

## 2. Backend Stack

### Framework & Runtime

| Tech | Version | Purpose | Rationale |
|------|---------|---------|-----------|
| **Node.js** | 20.x LTS | JavaScript runtime | Matches frontend, single language stack |
| **Next.js API Routes** | 14.x+ | API layer | Co-located with frontend, simple deployment |
| *(Alternative)* **Express.js** | 4.x+ | If separate API server | More control, larger ecosystem if needed |

### Database & ORM

| Tech | Version | Purpose | Rationale |
|------|---------|---------|-----------|
| **PostgreSQL** | 15.x+ | Relational database | ACID compliance, proven reliability, excellent for exams data |
| **Prisma** | 5.x+ | ORM | Type-safe queries, migrations, auto-generated types |
| **Supabase** | Latest | Managed PostgreSQL | Built-in auth, realtime, storage (drop-in Postgres alternative) |
| **Neon** | Latest | Serverless Postgres | Auto-scaling, separate billing tiers |

### API Design

| Standard | Version | Purpose | Rationale |
|----------|---------|---------|-----------|
| **REST** | - | API architecture | Simple, stateless, perfect for exam platform |
| **JSON** | - | Data format | Human-readable, universal standard |
| **OpenAPI** | 3.1 | API documentation | Auto-generate docs from spec |

### Background Jobs

| Tech | Version | Purpose | Rationale |
|------|---------|---------|-----------|
| **Bull Queue** | 4.x+ | Job Queue (if needed) | Redis-backed, reliable job processing |
| **Inngest** | Latest | Serverless jobs (preferred) | No infrastructure, easier for MVP |

### Validation & Schemas

| Tech | Version | Purpose | Rationale |
|------|---------|---------|-----------|
| **Zod** | 3.x+ | Runtime validation | TypeScript-first, parsing + validation |
| **Joi** | 17.x+ | Alternative validation | More mature option |

### Utilities

| Tech | Version | Purpose | Rationale |
|------|---------|---------|-----------|
| **Lodash** | 4.x+ | Utility functions | Functional programming helpers |
| **Day.js** | Latest | Date/time library | Lightweight Moment alternative |
| **UUID** | Latest | ID generation | RFC4122 compliant identifiers |

---

## 3. Database Schema & Rules

### Primary Database

| Property | Value |
|----------|-------|
| **Type** | PostgreSQL (relational) |
| **Version** | 15.x+ |
| **Hosting** | Supabase or Neon (managed PostgreSQL) |
| **Backup** | Daily automatic backups (managed service) |
| **Replication** | Read replicas for analytics (future) |

### Key Tables

```sql
-- User table
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  name VARCHAR(255),
  password_hash VARCHAR(255),
  provider VARCHAR(50), -- google, github, email
  provider_id VARCHAR(255), -- OAuth user ID
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Questions table
CREATE TABLE questions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  question_text TEXT NOT NULL,
  option_a TEXT NOT NULL,
  option_b TEXT NOT NULL,
  option_c TEXT NOT NULL,
  option_d TEXT NOT NULL,
  correct_option CHAR(1) NOT NULL, -- A, B, C, D
  explanation TEXT,
  terraform_doc_link VARCHAR(500),
  topic VARCHAR(50) NOT NULL, -- CLI_USAGE, STATE_MANAGEMENT, etc.
  difficulty VARCHAR(20) DEFAULT 'medium', -- easy, medium, hard
  version INT DEFAULT 1,
  flagged BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  CONSTRAINT valid_option CHECK (correct_option IN ('A', 'B', 'C', 'D')),
  CONSTRAINT valid_topic CHECK (topic IN ('TERRAFORM_BASIC', 'CLI_USAGE', 'STATE_MANAGEMENT', 'MODULES', 'PROVIDERS', 'TERRAFORM_CLOUD', 'WORKSPACES', 'SECURITY', 'BEST_PRACTICES', 'DEBUGGING'))
);

-- Exam attempts
CREATE TABLE exam_attempts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  exam_id UUID UNIQUE NOT NULL,
  score INT, -- 0-100
  total_questions INT DEFAULT 57,
  correct_answers INT,
  time_taken_seconds INT,
  completed_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- User answers
CREATE TABLE answers (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  attempt_id UUID NOT NULL REFERENCES exam_attempts(id) ON DELETE CASCADE,
  question_id UUID NOT NULL REFERENCES questions(id) ON DELETE CASCADE,
  selected_option CHAR(1), -- A, B, C, D, or NULL for skipped
  is_correct BOOLEAN,
  time_spent_seconds INT,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Topic performance tracking
CREATE TABLE user_topic_performance (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  topic VARCHAR(50) NOT NULL,
  correct_count INT DEFAULT 0,
  total_count INT DEFAULT 0,
  accuracy_percent DECIMAL(5,2),
  last_attempted TIMESTAMP,
  UNIQUE(user_id, topic)
);

-- Question feedback (user-reported issues)
CREATE TABLE question_reports (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  question_id UUID NOT NULL REFERENCES questions(id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  report_type VARCHAR(50), -- incorrect_answer, typo, unclear, other
  description TEXT,
  status VARCHAR(50) DEFAULT 'open', -- open, reviewing, resolved, dismissed
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Create indexes for performance
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_questions_topic ON questions(topic);
CREATE INDEX idx_questions_difficulty ON questions(difficulty);
CREATE INDEX idx_exam_attempts_user_id ON exam_attempts(user_id);
CREATE INDEX idx_exam_attempts_created_at ON exam_attempts(created_at DESC);
CREATE INDEX idx_answers_attempt_id ON answers(attempt_id);
CREATE INDEX idx_answers_question_id ON answers(question_id);
CREATE INDEX idx_user_topic_performance ON user_topic_performance(user_id, topic);
CREATE INDEX idx_question_reports_status ON question_reports(status);
```

---

## 4. Deployment & Hosting

### Frontend Hosting

| Component | Service | Details |
|-----------|---------|---------|
| **Web Server** | Vercel | Zero-config Next.js deployment |
| **CDN** | Vercel Edge Network | Global content distribution |
| **SSL/TLS** | Automatic | Free Let's Encrypt certificates |
| **Domain** | Custom domain | Managed DNS |
| **Environment** | Production + Staging | Separate branches for preview deployments |

### Database Hosting

| Component | Service | Details |
|-----------|---------|---------|
| **Managed DB** | Supabase or Neon | PostgreSQL as a service |
| **Backups** | Automated | Daily backups, point-in-time recovery |
| **Scaling** | Automatic | Vertical scaling, read replicas |
| **Connection Pool** | PgBouncer | Connection pooling for serverless |

### Deployment Process

```mermaid
graph LR
    A["Push to main<br/>on GitHub"] --> B["GitHub Actions<br/>CI/CD"]
    B --> C["Run Tests<br/>& Linting"]
    C --> D["Build Artifacts"]
    D --> E["Deploy to Vercel"]
    E --> F["Database Migrations<br/>Prisma"]
    F --> G["Live on Production"]
    
    style A fill:#e3f2fd
    style E fill:#c8e6c9
    style G fill:#fff3e0
```

### Environment Configuration

```
.env.local (Development)
├── DATABASE_URL=postgresql://...
├── NEXTAUTH_SECRET=...
├── NEXTAUTH_URL=http://localhost:3000
├── GOOGLE_CLIENT_ID=...
├── GOOGLE_CLIENT_SECRET=...
└── GITHUB_CLIENT_ID=...

.env.production (Vercel)
├── DATABASE_URL=postgresql://...
├── NEXTAUTH_SECRET=...
├── NEXTAUTH_URL=https://exam.terraform.app
├── GOOGLE_CLIENT_ID=...
└── GITHUB_CLIENT_ID=...
```

---

## 5. Testing Stack

### Unit Testing

| Tech | Version | Purpose | Rationale |
|------|---------|---------|-----------|
| **Jest** | 29.x+ | Test runner | Industry standard, great for React |
| **React Testing Library** | 14.x+ | Component testing | User-centric testing, queries |

### End-to-End Testing

| Tech | Version | Purpose | Rationale |
|------|---------|---------|-----------|
| **Playwright** | 1.x+ | E2E automation | Cross-browser, fast, reliable |

### Test Coverage Requirements

```
Minimum Coverage Requirements:
- Statements: 70%
- Branches: 65%
- Functions: 70%
- Lines: 70%

Priority Coverage:
1. Auth flows (sign in, sign up, logout)
2. Exam submission logic
3. Score calculation
4. Data persistence
```

### API Testing

| Tech | Version | Purpose | Rationale |
|------|---------|---------|-----------|
| **Supertest** | 6.x+ | HTTP assertions | Agent-based testing for Express/Next |

---

## 6. Development Tools

### Version Control

| Tech | Version | Purpose | Rules |
|------|---------|---------|-------|
| **Git** | 2.40+ | Version control | Use Git for all code |
| **GitHub** | Latest | Remote repository | Main collaboration platform |

### Code Quality

| Tech | Version | Purpose | Requirements |
|------|---------|---------|---|
| **ESLint** | 8.x+ | JavaScript linting | Must pass before commit |
| **Prettier** | 3.x+ | Code formatting | Auto-format on save |
| **TypeScript** | 5.x+ | Type checking | Strict mode enabled |

### Pre-commit Hooks

```json
{
  "husky": {
    "hooks": {
      "pre-commit": "lint-staged",
      "pre-push": "npm run type-check && npm test"
    }
  },
  "lint-staged": {
    "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.json": ["prettier --write"]
  }
}
```

### Development Environment

| Tool | Version | Purpose |
|------|---------|---------|
| **Turborepo** | 1.x+ | Monorepo management (if needed) |
| **Storybook** | 7.x+ | Component documentation |
| **Vitest** | Latest | Fast unit test runner (alternative to Jest) |

---

## 7. DevOps & Infrastructure

### CI/CD Pipeline

```yaml
# GitHub Actions Workflow
name: CI/CD Pipeline
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run type-check
      - run: npm run lint
      - run: npm test
      - run: npm run build

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm run db:migrate
      - uses: vercel/action@main
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
```

### Database Migrations

| Tool | Version | Purpose |
|------|---------|---------|
| **Prisma Migrate** | 5.x+ | Schema versioning | 
| **Manual SQL** | - | Complex migrations |

**Migration Rules:**
- Always create reversible migrations
- Test migrations locally before production
- Name migrations descriptively: `add_question_versioning`
- Never run `prisma migrate reset` on production

### Monitoring & Logging

| Service | Purpose | Rules |
|---------|---------|-------|
| **Vercel Analytics** | Performance monitoring | Built-in, no setup needed |
| **Sentry** | Error tracking | React + Node.js errors |
| **LogRocket** | Session replay (optional) | Debug user issues |
| **Datadog** | APM & monitoring (future) | When scaling beyond MVP |

---

## 8. Security & Compliance

### Authentication & Authorization

```
✅ REQUIRED:
- NextAuth.js for session management
- HTTPS everywhere (enforced)
- Secure cookies (httpOnly, sameSite)
- CSRF protection (built into NextAuth)
- Rate limiting on auth endpoints

❌ FORBIDDEN:
- Storing passwords in plaintext
- Hardcoding secrets in code
- Exposing API keys in frontend code
- Using HTTP in production
```

### Environment Variables

```
.env files MUST NEVER be committed

Use:
├── .env.example (template with dummy values)
├── .env.local (local development only, gitignored)
├── Vercel Secrets Dashboard (production)
└── GitHub Secrets (CI/CD)

Sensitive Variables:
├── DATABASE_URL
├── NEXTAUTH_SECRET
├── API_KEYS (OAuth, Stripe, etc.)
├── ENCRYPTION_KEYS
└── ADMIN_PASSWORDS
```

### Data Protection

```sql
-- Encryption examples (if needed for sensitive data)
SELECT pgcrypto; -- PostgreSQL extension for encryption

-- User passwords should be hashed
-- NextAuth handles this automatically

-- GDPR compliance (future)
-- Add data deletion endpoints
-- Log user data access
-- Allow export of user data
```

---

## 9. Naming Conventions

### TypeScript/JavaScript

```typescript
// Files
- lowercase, dash-separated
- examples: exam-page.tsx, question-card.tsx, use-timer.ts

// Classes (rare in React, but when needed)
export class ExamEngine { }

// Functions & Components
export const examGenerator = () => { }
export const QuestionCard = () => { }

// Constants (in SCREAMING_SNAKE_CASE)
const MAX_QUESTIONS = 57;
const PASS_SCORE_THRESHOLD = 70;

// Private functions/variables (with _ prefix)
const _calculateScore = () => { }
const _internalState = {};

// Boolean variables (with is/has prefix)
const isLoading = false;
const hasError = true;
const shouldRetry = false;
```

### Database

```sql
-- Tables (plural, snake_case)
CREATE TABLE users { }
CREATE TABLE exam_attempts { }
CREATE TABLE question_reports { }

-- Columns (snake_case, descriptive)
user_id, exam_id, question_id
created_at, updated_at
is_correct, has_feedback

-- Enums (SCREAMING_SNAKE_CASE or lowercase)
CHECK (difficulty IN ('easy', 'medium', 'hard'))
CHECK (status IN ('open', 'reviewing', 'resolved'))
```

### Git Commits

```
Format: <type>(<scope>): <subject>

Types:
feat:   New feature
fix:    Bug fix
docs:   Documentation
style:  Code style (no logic change)
refactor: Code refactoring
test:   Test additions
chore:  Build, dependencies, tooling

Examples:
✅ feat(exam): add question navigator component
✅ fix(timer): correct countdown timing issue
✅ docs(api): update exam endpoint documentation
❌ Fixed stuff
❌ Updated things
```

---

## 10. Performance Requirements

### Frontend Performance

| Metric | Target | Tools |
|--------|--------|-------|
| **Lighthouse Score** | 90+ | Vercel Analytics |
| **Core Web Vitals** | Green | PageSpeed Insights |
| **First Contentful Paint** | < 1.5s | Vercel Analytics |
| **Largest Contentful Paint** | < 2.5s | Vercel Analytics |
| **Cumulative Layout Shift** | < 0.1 | Vercel Analytics |
| **Bundle Size** | < 200KB gzipped | Next.js analyzer |

### Backend Performance

| Metric | Target | Monitor |
|--------|--------|---------|
| **API Response Time** | < 200ms | Vercel |
| **Database Query Time** | < 100ms | Supabase logs |
| **Concurrent Users** | 1000+ | Load testing |

### Optimization Rules

```typescript
// ✅ DO:
- Use Next.js Image component for optimization
- Code splitting with dynamic imports
- Memoization with useMemo, useCallback
- IndexedDB for offline caching
- Service workers for PWA features

// ❌ DON'T:
- Inline large images or external fonts
- Render full question list (pagination/virtualization)
- Fetch all user data on page load
- Store sensitive data in IndexedDB
```

---

## 11. Code Quality Standards

### TypeScript Configuration

```json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictPropertyInitialization": true,
    "noImplicitThis": true,
    "alwaysStrict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "esModuleInterop": true,
    "resolveJsonModule": true,
    "target": "ES2020",
    "module": "ESNext"
  }
}
```

### ESLint Rules

```javascript
// Key rules:
{
  "rules": {
    "no-console": "warn",        // Allow console but warn
    "no-var": "error",            // Use const/let only
    "prefer-const": "error",
    "eqeqeq": ["error", "always"], // Use === not ==
    "@typescript-eslint/no-unused-vars": "error",
    "react-hooks/rules-of-hooks": "error",
    "react-hooks/exhaustive-deps": "warn"
  }
}
```

---

## 12. Documentation Standards

### Code Comments

```typescript
// ✅ Good: Explains WHY, not WHAT
// We paginate questions to prevent memory overload on mobile devices
const questionsPerPage = 10;

// ❌ Bad: States obvious
// Set questions per page
const questionsPerPage = 10;

// JSDoc for public functions
/**
 * Calculate exam score with breakdown by topic
 * @param answers - Array of answer objects
 * @param questions - Array of question objects
 * @returns Score breakdown with topic accuracy
 */
export const calculateScore = (answers, questions) => { }
```

### README Standards

Every repo/module should have:
```markdown
- Project description
- Tech stack
- Setup instructions
- Environment variables needed
- Running locally
- Building for production
- Testing
- Contributing guidelines
- Deployment process
```

---

## 13. Version Control Workflow

### Branch Strategy

```
main (→ Production)
  ├── staging (→ Staging environment)
  └── develop
      ├── feature/exam-generator
      ├── feature/analytics-dashboard
      ├── fix/timer-bug
      └── docs/api-documentation
```

### Pull Request Requirements

```
✅ Before merging to main:
- All tests pass
- Code review approved
- No console warnings
- TypeScript strict mode passes
- Prettier formatted
- ESLint passes
- 70%+ test coverage
```

---

## 14. API Design Standards

### REST Conventions

```
GET    /api/exams              → List exams
GET    /api/exams/:id          → Get exam
POST   /api/exams              → Create exam
PUT    /api/exams/:id          → Update exam
DELETE /api/exams/:id          → Delete exam

GET    /api/questions          → List questions
GET    /api/questions/:id      → Get single question
POST   /api/questions          → Create question (admin)

GET    /api/user/analytics     → User analytics
POST   /api/exam/submit        → Submit exam answers
GET    /api/exam/generate      → Generate new exam
```

### Response Format

```json
// Success Response
{
  "success": true,
  "data": { ... },
  "meta": {
    "timestamp": "2026-03-13T10:30:00Z",
    "version": "1.0"
  }
}

// Error Response
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "User-friendly error message",
    "details": [...]
  },
  "meta": {
    "timestamp": "2026-03-13T10:30:00Z"
  }
}
```

---

## 15. Deployment Checklist

```
□ All tests passing (npm test)
□ No TypeScript errors (npm run type-check)
□ ESLint clean (npm run lint)
□ Build successful (npm run build)
□ Environment variables set in Vercel Dashboard
□ Database migrations reviewed
□ Security audit passed
□ Lighthouse score verified
□ Staging deployment tested
□ Production rollback plan documented
□ Team notified of deployment time
```

---

## Technology Decision Matrix

```mermaid
graph TD
    A["Technology Selection"] 
    
    A --> B["Frontend"]
    B --> B1["Next.js 14+<br/>✅ Proven, fast dev, SEO"]
    B --> B2["React 18+<br/>✅ Large ecosystem"]
    B --> B3["TailwindCSS<br/>✅ Rapid UI development"]
    
    A --> C["Backend"]
    C --> C1["Next.js API Routes<br/>✅ Same language as frontend"]
    C --> C2["Alternative: Express<br/>⚠️ If more control needed"]
    
    A --> D["Database"]
    D --> D1["PostgreSQL 15+<br/>✅ Proven, reliable, scalable"]
    D --> D2["Prisma ORM<br/>✅ Type-safe, migrations"]
    
    A --> E["Deployment"]
    E --> E1["Vercel<br/>✅ Zero-config, fast builds"]
    E --> E2["Supabase/Neon<br/>✅ Managed PostgreSQL"]
    
    A --> F["Testing"]
    F --> F1["Jest + React Testing<br/>✅ Unit & component tests"]
    F --> F2["Playwright<br/>✅ E2E across browsers"]
    
    style B1 fill:#66BB6A,color:#fff
    style C1 fill:#66BB6A,color:#fff
    style D1 fill:#66BB6A,color:#fff
    style E1 fill:#66BB6A,color:#fff
    style F1 fill:#66BB6A,color:#fff
```

---

## Summary Table

| Layer | Technology | Version | Status |
|-------|-----------|---------|--------|
| **Language** | TypeScript | 5.x+ | ✅ Required |
| **Frontend** | Next.js | 14.x+ | ✅ Required |
| **UI Framework** | React | 18.x+ | ✅ Required |
| **Styling** | TailwindCSS | 3.x+ | ✅ Required |
| **Components** | shadcn/ui | Latest | ✅ Required |
| **State** | Zustand | 4.x+ | ✅ Required |
| **Server State** | React Query | 5.x+ | ✅ Required |
| **Auth** | NextAuth.js | 5.x+ | ✅ Required |
| **Forms** | React Hook Form | 7.x+ | ✅ Recommended |
| **Validation** | Zod | 3.x+ | ✅ Recommended |
| **Backend** | Next.js API | 14.x+ | ✅ Required |
| **Database** | PostgreSQL | 15.x+ | ✅ Required |
| **ORM** | Prisma | 5.x+ | ✅ Required |
| **Hosting** | Vercel | - | ✅ Required |
| **DB Provider** | Supabase/Neon | - | ✅ Required |
| **Testing** | Jest | 29.x+ | ✅ Required |
| **E2E Tests** | Playwright | 1.x+ | ✅ Required |
| **Linting** | ESLint | 8.x+ | ✅ Required |
| **Formatting** | Prettier | 3.x+ | ✅ Required |
| **Git** | GitHub | - | ✅ Required |
| **CI/CD** | GitHub Actions | - | ✅ Required |

---

## Updating This Document

**When to update:**
- Adding new technology
- Changing version requirements
- New standards adopted
- Deprecating old tools

**Process:**
1. Create PR with changes
2. Get team consensus
3. Document migration path if breaking
4. Update all related docs
5. Merge to main

**Last Updated:** March 13, 2026
**Owner:** Tech Lead
