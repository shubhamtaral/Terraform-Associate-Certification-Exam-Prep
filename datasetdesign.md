Terraform Associate 004 Question Bank Architecture

**Frontend Stack Recommendation:**
- **Framework:** Next.js 14+ (React)
- **UI Components:** shadcn/ui + TailwindCSS
- **State Management:** Zustand (lightweight) or Redux
- **Charts:** Recharts for analytics
- **Storage:** LocalStorage for offline + IndexedDB for large data

Dataset Design Goals

The question system should support:

• Randomized exams
• Topic filtering
• Difficulty balancing
• Explanation support
• Future expansion (1000+ questions)

Each question must therefore carry metadata, not just text.

Question Schema (Production Ready)

Database structure aligned with PostgreSQL + Prisma ORM.

```mermaid
classDiagram
    class Question {
        id: uuid
        question_text: text
        option_a: text
        option_b: text
        option_c: text
        option_d: text
        correct_option: char
        explanation: text
        terraform_doc_link: text
        topic: varchar
        difficulty: varchar
        created_at: timestamp
        updated_at: timestamp
    }
    
    Question : +validateOptions() boolean
    Question : +validateDifficulty() boolean
    Question : +validateTopic() boolean
```
Topic Taxonomy (Exam 004 Coverage)

The Terraform Associate exam is strongly structured around core domains. The bank should mirror that.

TERRAFORM_BASIC
CLI_USAGE
STATE_MANAGEMENT
MODULES
PROVIDERS
TERRAFORM_CLOUD
WORKSPACES
SECURITY
BEST_PRACTICES
DEBUGGING
Difficulty Levels
easy
medium
hard
Question Distribution for 300 Questions

Balanced coverage avoids topic bias in exam generation.

| Topic | Questions | Coverage % |
|-------|-----------|------------|
| Terraform Basics | 40 | 13.3% |
| CLI Commands | 35 | 11.7% |
| State Management | 40 | 13.3% |
| Modules | 30 | 10% |
| Providers | 30 | 10% |
| Terraform Cloud | 35 | 11.7% |
| Workspaces | 25 | 8.3% |
| Security | 20 | 6.7% |
| Best Practices | 25 | 8.3% |
| Debugging | 20 | 6.7% |
| **Total** | **300** | **100%** |

```mermaid
pie title "Question Distribution by Topic (300 questions)"
    "Terraform Basics" : 40
    "CLI Commands" : 35
    "State Management" : 40
    "Modules" : 30
    "Providers" : 30
    "Terraform Cloud" : 35
    "Workspaces" : 25
    "Security" : 20
    "Best Practices" : 25
    "Debugging" : 20
```

Example Question Record

Example question object stored in DB.

{
  "question_text": "Which Terraform command initializes a working directory containing Terraform configuration files?",
  "option_a": "terraform init",
  "option_b": "terraform apply",
  "option_c": "terraform validate",
  "option_d": "terraform plan",
  "correct_option": "A",
  "topic": "CLI_USAGE",
  "difficulty": "easy",
  "explanation": "terraform init initializes a working directory containing Terraform configuration files and downloads provider plugins.",
  "terraform_doc_link": "https://developer.hashicorp.com/terraform/cli/init"
}
Seeder Strategy

Instead of manually inserting rows, we generate them via a seeder script.

Benefits:

• reproducible dataset
• easy updates
• CI friendly

```mermaid
graph LR
    A["questions.json<br/>(300 questions)<br/>Source of Truth"] --> B["Prisma Seeder<br/>seed.ts"]
    B --> C["Validation<br/>& Transform"]
    C --> D["PostgreSQL<br/>questions table"]
    
    E["Development"] --> A
    F["CI/CD Pipeline"] --> B
    
    style A fill:#e3f2fd
    style B fill:#fff3e0
    style C fill:#f3e5f5
    style D fill:#e8f5e9
```

Seeder File Structure
```
/data
   questions.json

/prisma
   seed.ts
```
Example questions.json

Structure allows bulk question imports.

[
  {
    "question_text": "Which command shows execution plan before applying changes?",
    "option_a": "terraform apply",
    "option_b": "terraform plan",
    "option_c": "terraform validate",
    "option_d": "terraform fmt",
    "correct_option": "B",
    "topic": "CLI_USAGE",
    "difficulty": "easy",
    "explanation": "terraform plan creates an execution plan describing actions Terraform will take.",
    "terraform_doc_link": "https://developer.hashicorp.com/terraform/cli/plan"
  },
  {
    "question_text": "What file stores Terraform state locally?",
    "option_a": "terraform.tfstate",
    "option_b": "terraform.config",
    "option_c": "terraform.state",
    "option_d": "terraform.lock",
    "correct_option": "A",
    "topic": "STATE_MANAGEMENT",
    "difficulty": "easy",
    "explanation": "terraform.tfstate stores the current state of infrastructure managed by Terraform."
  }
]
Prisma Seeder Script

prisma/seed.ts

```typescript
import { PrismaClient } from "@prisma/client"
import questions from "../data/questions.json"

const prisma = new PrismaClient()

async function main() {
  console.log("Starting to seed questions...")
  
  // Batch insert for better performance (insert 100 at a time)
  const batchSize = 100;
  for (let i = 0; i < questions.length; i += batchSize) {
    const batch = questions.slice(i, i + batchSize);
    await prisma.questions.createMany({
      data: batch.map(q => ({
        question_text: q.question_text,
        option_a: q.option_a,
        option_b: q.option_b,
        option_c: q.option_c,
        option_d: q.option_d,
        correct_option: q.correct_option,
        topic: q.topic,
        difficulty: q.difficulty,
        explanation: q.explanation,
        terraform_doc_link: q.terraform_doc_link
      }))
    });
    console.log(`Seeded ${Math.min(i + batchSize, questions.length)}/${questions.length} questions`);
  }

  const count = await prisma.questions.count();
  console.log(`✅ Successfully seeded ${count} questions`);
  
  await prisma.$disconnect();
}

main()
  .catch(e => {
    console.error("Seeding failed:", e);
    process.exit(1);
  });
```

**In package.json, add:**

```json
{
  "prisma": {
    "seed": "ts-node prisma/seed.ts"
  }
}
```

**Run seeding:**

```bash
npx prisma db seed
```
Exam Generator Logic

The exam must dynamically create 57-question exams.

```mermaid
sequenceDiagram
    participant Frontend as Frontend
    participant API as API
    participant DB as Database
    
    Frontend->>API: GET /api/exam/generate
    API->>API: Load topic quotas
    API->>DB: SELECT questions by topic<br/>with LIMIT per topic
    DB-->>API: Return 57 questions
    API->>API: Shuffle questions
    API->>API: Generate exam_id (UUID)
    API-->>Frontend: Return exam with questions
    Frontend->>Frontend: Save exam locally<br/>(offline support)
```

**57-Question Distribution:**

| Topic | Questions |
|-------|-----------|
| Terraform Basics | 8 |
| CLI Commands | 7 |
| State Management | 8 |
| Modules | 6 |
| Providers | 6 |
| Terraform Cloud | 7 |
| Workspaces | 5 |
| Security | 4 |
| Best Practices | 4 |
| Debugging | 2 |
| **Total** | **57** |

**API Endpoint**

```
GET /api/exam/generate?difficulty=mixed
```

**Backend Algorithm (Recommended):**

```sql
-- Topic-quota based selection - MUCH BETTER than pure random
SELECT * FROM questions 
WHERE topic = 'CLI_USAGE'
ORDER BY RANDOM()
LIMIT 7

UNION ALL

SELECT * FROM questions 
WHERE topic = 'STATE_MANAGEMENT'
ORDER BY RANDOM()
LIMIT 8
-- repeat for each topic
```

Answer Evaluation

```mermaid
graph LR
    A["Exam Submitted"] --> B["For each answer"]
    B --> C["selected_option<br/>== correct_option?"]
    C -->|Yes| D["Mark Correct"]
    C -->|No| E["Mark Incorrect"]
    D --> F["Calculate Score"]
    E --> F
    F --> G["score = correct/total * 100"]
    G --> H["Store attempt<br/>in DB"]
    H --> I["Generate report<br/>by topic"]
    
    style A fill:#bbdefb
    style G fill:#fff3e0
    style I fill:#c8e6c9
```

**Score Calculation**

```typescript
const correctAnswers = answers.filter(a => a.correct).length;
const totalQuestions = 57;
const score = Math.round((correctAnswers / totalQuestions) * 100);
const passed = score >= 70; // Pass threshold
```

**Topic Performance Breakdown**

```typescript
const topicPerformance = answers
  .reduce((acc, answer) => {
    if (!acc[answer.topic]) {
      acc[answer.topic] = { correct: 0, total: 0 };
    }
    acc[answer.topic].total++;
    if (answer.correct) acc[answer.topic].correct++;
    return acc;
  }, {})
  .map(topic => ({
    topic,
    accuracy: Math.round((topic.correct / topic.total) * 100)
  }));
```
Seeder Generation Trick (AI Assisted)

Instead of manually writing 300 questions, you can generate them using an LLM prompt like:

Generate Terraform Associate exam questions in JSON format with:

question_text
4 options
correct answer
topic
difficulty
explanation
terraform documentation reference

Then review them before seeding.

This is how modern exam prep platforms bootstrap content.

Frontend Data Flow & Web Design

The frontend needs to efficiently consume exam data from the backend. Here's the data flow:

```mermaid
graph TD
    A["Backend API<br/>/api/exam/generate"] --> B["Exam Data<br/>57 Questions"]
    B --> C["Client State<br/>Redux/Zustand"]
    C --> D["Question Component"]
    C --> E["Timer Component"]
    C --> F["Progress Tracker"]
    
    D --> G["Renders:<br/>Question Text<br/>4 Options<br/>Explanation"]
    
    H["User Interaction<br/>Select Answer"] --> I["Update State<br/>answers[]"]
    I --> J["Local Storage<br/>Offline Support"]
    
    K["Submit Exam"] --> L["POST /api/exam/submit<br/>exam_id + answers"]
    L --> M["Backend:<br/>Calculate Score<br/>Topic Breakdown"]
    M --> N["Results Page<br/>Score + Analytics"]
    
    style A fill:#bbdefb
    style C fill:#fff3e0
    style G fill:#f3e5f5
    style N fill:#c8e6c9
```

**Frontend Architecture - React/Next.js**

```mermaid
graph LR
    subgraph Pages["Pages"]
        Home["Home<br/>Landing Page"]
        Exam["Exam<br/>Question Page"]
        Results["Results<br/>Score & Breakdown"]
        Analytics["Analytics<br/>Performance Dashboard"]
        Review["Review<br/>Answer Review"]
    end
    
    subgraph Components["Components"]
        QuestionCard["QuestionCard<br/>question, options,<br/>onSelect()"]
        Timer["Timer<br/>remainingTime,<br/>onTimeUp()"]
        Progress["ProgressBar<br/>answered/total"]
        ScoreCard["ScoreCard<br/>score, passed,<br/>topics[]"]
        TopicChart["TopicChart<br/>accuracy by topic"]
    end
    
    subgraph State["State Management"]
        ExamState["ExamState<br/>exam_id, questions[],<br/>answers[], timer"]
        UserState["UserState<br/>user, attempts,<br/>performance"]
    end
    
    Home --> Exam
    Exam --> Results
    Results --> Review
    Results --> Analytics
    
    Exam --> QuestionCard
    Exam --> Timer
    Exam --> Progress
    Results --> ScoreCard
    Analytics --> TopicChart
    
    Components --> State
    
    style Pages fill:#e3f2fd
    style Components fill:#f3e5f5
    style State fill:#fff3e0
```

**Question Card Component - Data Requirements**

```typescript
interface QuestionCardProps {
  questionId: string;
  questionText: string;
  options: {
    value: 'A' | 'B' | 'C' | 'D';
    text: string;
  }[];
  topic: string;
  difficulty: 'easy' | 'medium' | 'hard';
  selected?: 'A' | 'B' | 'C' | 'D' | null;
  flagged?: boolean;
  onSelect: (option: string) => void;
  onFlag: () => void;
}

// Example rendered question
{
  questionId: "q_uuid_001",
  questionText: "Which Terraform command initializes a working directory?",
  options: [
    { value: 'A', text: 'terraform init' },
    { value: 'B', text: 'terraform apply' },
    { value: 'C', text: 'terraform validate' },
    { value: 'D', text: 'terraform plan' }
  ],
  topic: "CLI_USAGE",
  difficulty: "easy",
  selected: null,
  flagged: false
}
```

**Exam State Structure**

```typescript
interface ExamState {
  examId: string;
  startTime: Date;
  endTime: Date | null;
  totalDuration: 60; // minutes
  questions: Question[];
  answers: {
    questionId: string;
    selectedOption: 'A' | 'B' | 'C' | 'D';
    timeSpent: number; // seconds
    flagged: boolean;
  }[];
  currentQuestionIndex: number;
  status: 'in_progress' | 'submitted' | 'completed';
  savedLocally: boolean;
}
```

**UI Mockup - Exam Interface**

```mermaid
graph TD
    Header["┌─────────────────────────────────────────────┐<br/>│ Timer: 45:32  │ Question 12/57 │ Progress: 21%│<br/>└─────────────────────────────────────────────┘"]
    
    Main["┌─────────────────────────────────────────────┐<br/>│ <b>Topic: CLI_USAGE | Difficulty: Easy</b>       │<br/>│                                               │<br/>│ Which Terraform command initializes a        │<br/>│ working directory?                          │<br/>│                                               │<br/>│ ⭕ A) terraform init                           │<br/>│ ⭕ B) terraform apply                          │<br/>│ ⭕ C) terraform validate                       │<br/>│ ⭕ D) terraform plan                           │<br/>│                                               │<br/>│ [🚩 Flag] [Previous] [Next] [Submit]         │<br/>└─────────────────────────────────────────────┘"]
    
    Nav["┌─────────────────────────────────────────────┐<br/>│ [1][2][3][4][5][6][7][8][9]...             │<br/>│ [12]🚩 ← indicates flagged questions        │<br/>│ [13] ← current question (highlighted)       │<br/>└─────────────────────────────────────────────┘"]
    
    Header --> Main
    Main --> Nav
```

**UI Mockup - Results Page**

```mermaid
graph TD
    Header["┌──────────────────────────────────────┐<br/>│ Exam Completed! ✅                   │<br/>└──────────────────────────────────────┘"]
    
    Score["┌──────────────────────────────────────┐<br/>│ Your Score: <b>78/100</b>              │<br/>│ Status: <b>PASSED ✅</b>                │<br/>│                                      │<br/>│ Time Taken: 42 minutes               │<br/>└──────────────────────────────────────┘"]
    
    Topics["┌──────────────────────────────────────┐<br/>│ <b>Topic Breakdown</b>                 │<br/>│                                      │<br/>│ Terraform Basics     [▓▓▓▓▓░░░░░] 75% │<br/>│ CLI Commands         [▓▓▓▓▓▓░░░░░] 85% │<br/>│ State Management     [▓▓▓░░░░░░░░] 42% │<br/>│ Modules              [▓▓▓▓▓▓▓▓░░░░] 90% │<br/>│ Security             [▓░░░░░░░░░░] 20% │<br/>│                                      │<br/>│ [Review Answers] [Analytics]        │<br/>│ [Start Another Exam]                │<br/>└──────────────────────────────────────┘"]
    
    Header --> Score
    Score --> Topics
```

**Results Data Structure**

```typescript
interface ExamResult {
  examId: string;
  userId: string;
  score: number; // 0-100
  passed: boolean; // >= 70
  totalQuestions: number; // 57
  correctAnswers: number;
  timeTaken: number; // seconds
  submittedAt: Date;
  
  topicBreakdown: {
    topic: string;
    correct: number;
    total: number;
    accuracy: number; // %
  }[];
  
  answers: {
    questionId: string;
    topic: string;
    difficulty: string;
    selected: 'A' | 'B' | 'C' | 'D';
    correct: 'A' | 'B' | 'C' | 'D';
    isCorrect: boolean;
    explanation: string;
    docLink: string;
  }[];
}
```

**Analytics Dashboard - Data & Components**

```mermaid
graph TD
    A["User Analytics Data"] --> B["Attempt History<br/>latest 10 attempts"]
    A --> C["Performance Trends<br/>score over time"]
    A --> D["Topic Performance<br/>accuracy by topic"]
    
    B --> B1["Chart: Line Graph<br/>Score progression"]
    C --> C1["Chart: Line Graph<br/>Moving average"]
    D --> D1["Chart: Heatmap<br/>Topics with colors"]
    
    style A fill:#e3f2fd
    style B1 fill:#fff3e0
    style C1 fill:#fff3e0
    style D1 fill:#fff3e0
```

**Caching & Offline Support Strategy**

```mermaid
graph LR
    A["Exam Downloaded<br/>57 Questions"] --> B["Save to<br/>LocalStorage"]
    B --> C["User Offline?<br/>Can still answer"]
    C --> D["Answers saved<br/>in LocalStorage"]
    
    E["Back Online"] --> F["POST answers<br/>to backend"]
    F --> G["Sync complete<br/>Show results"]
    
    style A fill:#e3f2fd
    style B fill:#fff3e0
    style C fill:#f3e5f5
    style G fill:#c8e6c9
```

**Local Storage Schema**

```typescript
// Save exam for offline access
localStorage.setItem('exam_' + examId, JSON.stringify({
  examId: string;
  questions: Question[];
  startTime: timestamp;
  endTime: timestamp;
}));

// Save user answers in real-time
localStorage.setItem('answers_' + examId, JSON.stringify({
  [questionId]: {
    selected: 'A' | 'B' | 'C' | 'D',
    timeSpent: number,
    flagged: boolean
  }
}));

// Recover on sync
localStorage.removeItem('exam_' + examId);
localStorage.removeItem('answers_' + examId);
```

**API Response Examples**

```json
// GET /api/exam/generate
{
  "examId": "exam_550e8400",
  "createdAt": "2026-03-13T10:30:00Z",
  "durationMinutes": 60,
  "totalQuestions": 57,
  "questions": [
    {
      "id": "q_uuid_001",
      "questionText": "Which Terraform command initializes a working directory?",
      "options": ["terraform init", "terraform apply", "terraform validate", "terraform plan"],
      "topic": "CLI_USAGE",
      "difficulty": "easy"
    }
  ]
}
```

```json
// POST /api/exam/submit
Request body:
{
  "examId": "exam_550e8400",
  "answers": [
    {
      "questionId": "q_uuid_001",
      "selected": "A"
    }
  ]
}

Response:
{
  "examId": "exam_550e8400",
  "userId": "user_123",
  "score": 78,
  "passed": true,
  "topicBreakdown": [
    {
      "topic": "CLI_USAGE",
      "correct": 5,
      "total": 7,
      "accuracy": 71
    }
  ]
}
```

**Design System & Color Palette**

```mermaid
graph LR
    A["Color Scheme"] --> B["Primary<br/>#5C6BC0<br/>Deep Indigo"]
    A --> C["Secondary<br/>#FFA726<br/>Deep Orange"]
    A --> D["Success<br/>#66BB6A<br/>Green"]
    A --> E["Error<br/>#EF5350<br/>Red"]
    A --> F["Warning<br/>#FFA726<br/>Orange"]
    
    G["Difficulty Colors"] --> G1["Easy<br/>#66BB6A<br/>Green"]
    G --> G2["Medium<br/>#FFA726<br/>Orange"]
    G --> G3["Hard<br/>#EF5350<br/>Red"]
    
    H["Status Indicators"] --> H1["Not Attempted<br/>Gray"]
    H --> H2["In Progress<br/>Blue"]
    H --> H3["Correct<br/>Green ✓"]
    H --> H4["Incorrect<br/>Red ✗"]
    H --> H5["Flagged<br/>Yellow 🚩"]
    
    style B fill:#5C6BC0,color:#fff
    style C fill:#FFA726,color:#fff
    style D fill:#66BB6A,color:#fff
    style E fill:#EF5350,color:#fff
    style F fill:#FFA726,color:#fff
    style G1 fill:#66BB6A,color:#fff
    style G2 fill:#FFA726,color:#fff
    style G3 fill:#EF5350,color:#fff
```

**Typography & Spacing**

| Element | Font Size | Weight | Usage |
|---------|-----------|--------|-------|
| Page Title | 32px | Bold (700) | Exam Results, Dashboard |
| Section Header | 24px | Semi-Bold (600) | Topic names, Sections |
| Question Text | 18px | Regular (400) | Main question content |
| Option Text | 16px | Regular (400) | Answer choices |
| Label & Metadata | 14px | Regular (400) | Topic, Difficulty badges |
| Helper Text | 12px | Light (300) | Timer, Progress hints |

**Components to Build**

```mermaid
graph TD
    Root["UI Components Library"]
    
    Root --> Q["Question-Related"]
    Q --> Q1["QuestionCard<br/>Renders question + options"]
    Q --> Q2["QuestionNavigator<br/>Number grid 1-57"]
    Q --> Q3["AnswerIndicator<br/>Correct/Incorrect badge"]
    
    Root --> E["Exam Controls"]
    E --> E1["TimerDisplay<br/>HH:MM:SS countdown"]
    E --> E2["ProgressBar<br/>Answered/Total"]
    E --> E3["FlagButton<br/>Mark for review"]
    
    Root --> R["Results-Related"]
    R --> R1["ScoreDisplay<br/>Large score + status"]
    R --> R2["TopicAccuracy<br/>Bar chart per topic"]
    R --> R3["AttemptHistory<br/>Table of past attempts"]
    
    Root --> A["Analytics"]
    A --> A1["ScoreTrendChart<br/>Line chart over time"]
    A --> A2["WeakTopicsHeatmap<br/>Visual representation"]
    A --> A3["PerformanceMetrics<br/>Key stats cards"]
    
    style Q1 fill:#bbdefb
    style E1 fill:#fff3e0
    style R1 fill:#c8e6c9
    style A1 fill:#f3e5f5
```

**Responsive Design Breakpoints**

```typescript
// Tailwind breakpoints used in Next.js
const breakpoints = {
  mobile: '0px',        // 320px - 640px (default)
  sm: '640px',          // Portrait tablets
  md: '768px',          // Landscape tablets
  lg: '1024px',         // Small desktops
  xl: '1280px',         // Large desktops
  '2xl': '1536px'       // Extra large screens
};

// Exam interface responsive behavior:
// - Mobile (sm): Stack layout, smaller fonts, simplified navigator
// - Tablet (md): Side-by-side layout becomes possible
// - Desktop (lg+): Full 3-column layout with navigator sidebar
```

**Accessibility Considerations**

```typescript
// WCAG 2.1 Level AA Compliance

// Color contrast ratios (text on background)
- Primary text on white: 4.5:1+
- Disabled text: 3:1+

// Font sizes
- Minimum: 14px for body text
- Focus indicators: 2px solid ring
- Form labels explicit (not placeholder-only)

// Keyboard navigation
- Tab through all interactive elements
- Spacebar/Enter to select options
- Arrow keys to navigate question list

// Screen reader support
- Semantic HTML (button, fieldset, legend)
- ARIA labels for custom components
- Skip to main content link

// Mobile-friendly
- Touch targets minimum 44x44px
- Meta viewport tag
- Responsive font sizes
```

Future Scaling

```mermaid
graph TD
    A["Current State<br/>300 Questions"]
    
    A --> B["Phase 1: Content Expansion"]
    B --> B1["Add 200+ more questions"]
    B --> B2["Question versioning system"]
    B --> B3["Community review process"]
    
    A --> C["Phase 2: Quality Control"]
    C --> C1["Question feedback tracking"]
    C --> C2["Flag problematic questions"]
    C --> C3["Review metrics & audit"]
    
    A --> D["Phase 3: Adaptive Learning"]
    D --> D1["Track user weak topics"]
    D --> D2["Adjust question difficulty"]
    D --> D3["Personalized exam generation"]
    
    B1 --> E["1000+ Questions<br/>Production Ready"]
    B2 --> E
    B3 --> E
    C1 --> E
    C2 --> E
    C3 --> E
    D1 --> E
    D2 --> E
    D3 --> E
    
    style A fill:#e3f2fd
    style B fill:#fff3e0
    style C fill:#f3e5f5
    style D fill:#e8f5e9
    style E fill:#c8e6c9
```

**Recommended Schema Additions:**

```sql
-- Question Versioning & Quality Control
ALTER TABLE questions ADD COLUMN version INT DEFAULT 1;
ALTER TABLE questions ADD COLUMN reviewed_by VARCHAR;
ALTER TABLE questions ADD COLUMN review_date TIMESTAMP;
ALTER TABLE questions ADD COLUMN flagged BOOLEAN DEFAULT FALSE;
ALTER TABLE questions ADD COLUMN flag_reason TEXT;

-- Question Feedback System
CREATE TABLE question_reports (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  question_id UUID REFERENCES questions(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  report_type VARCHAR(50),
  description TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  status VARCHAR(50) DEFAULT 'open'
);

CREATE INDEX idx_question_reports_status ON question_reports(status);
CREATE INDEX idx_question_reports_question_id ON question_reports(question_id);

-- Difficulty Analytics
ALTER TABLE questions ADD COLUMN avg_difficulty_score DECIMAL(3,2);
ALTER TABLE questions ADD COLUMN times_attempted INT DEFAULT 0;
ALTER TABLE questions ADD COLUMN times_correct INT DEFAULT 0;

-- Personalization tracking
CREATE TABLE user_topic_performance (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  topic VARCHAR(50),
  correct INT DEFAULT 0,
  total INT DEFAULT 0,
  last_attempt_date TIMESTAMP,
  UNIQUE(user_id, topic)
);
```