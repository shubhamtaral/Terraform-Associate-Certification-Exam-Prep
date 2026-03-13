# Terraform Exam Lab - Web Design Document

## Design Philosophy

Build a **clean, professional exam simulator** that feels like a real certification platform. Focus on clarity, distraction-free question interface, and actionable analytics.

**Design Principles:**
- Minimize cognitive load during exams
- Make results immediately understandable
- Track progress transparently
- Mobile-first responsive design
- WCAG 2.1 AA accessibility compliance

---

## Design System

### Color Palette

```mermaid
graph LR
    A["Brand Colors"] --> B["Primary<br/>#5C6BC0<br/>Deep Indigo<br/>CTAs, Headers"]
    A --> C["Secondary<br/>#FFA726<br/>Deep Orange<br/>Highlights, Icons"]
    
    A --> D["Success<br/>#66BB6A<br/>Green<br/>Correct answers"]
    A --> E["Error<br/>#EF5350<br/>Red<br/>Incorrect, Warnings"]
    A --> F["Warning<br/>#FFA726<br/>Orange<br/>Flags, Alerts"]
    
    A --> G["Neutral"] 
    G --> G1["Background<br/>#FAFAFA<br/>Light Gray"]
    G --> G2["Surface<br/>#FFFFFF<br/>White"]
    G --> G3["Border<br/>#E0E0E0<br/>Light Border"]
    G --> G4["Text<br/>#212121<br/>Dark Gray"]
    
    style B fill:#5C6BC0,color:#fff
    style C fill:#FFA726,color:#fff
    style D fill:#66BB6A,color:#fff
    style E fill:#EF5350,color:#fff
    style F fill:#FFA726,color:#fff
    style G1 fill:#FAFAFA,stroke:#999
    style G2 fill:#FFFFFF,stroke:#999
    style G3 fill:#E0E0E0,stroke:#999
    style G4 fill:#212121,color:#fff
```

### Typography Scale

| Element | Font | Size | Weight | Line Height | Usage |
|---------|------|------|--------|-------------|-------|
| **Display 1** | Inter | 32px | 700 | 1.25 | Page titles, Results |
| **Display 2** | Inter | 24px | 600 | 1.33 | Section headers |
| **Heading 1** | Inter | 20px | 600 | 1.4 | Card titles |
| **Heading 2** | Inter | 18px | 600 | 1.44 | Subsection titles |
| **Body Large** | Inter | 16px | 400 | 1.5 | Main content, options |
| **Body Regular** | Inter | 14px | 400 | 1.57 | Secondary content |
| **Caption** | Inter | 12px | 500 | 1.67 | Labels, metadata |
| **Overline** | Inter | 11px | 600 | 1.82 | Tag labels, badges |

**Font Family:** 
- Primary: `Inter` (system font fallback: -apple-system, BlinkMacSystemFont, Segoe UI)
- Monospace: `Fira Code` (for code examples)

### Spacing Scale

```
4px (xs)   → Tight spacing
8px (sm)   → Small gaps
12px (md)  → Medium spacers
16px (lg)  → Standard padding
24px (xl)  → Large sections
32px (2xl) → Section breaks
48px (3xl) → Page margins
```

### Shadow & Depth Tokens

```css
/* Elevation levels */
shadow-sm:   0 1px 2px rgba(0,0,0,0.05)
shadow-md:   0 4px 6px rgba(0,0,0,0.1)
shadow-lg:   0 10px 15px rgba(0,0,0,0.1)
shadow-xl:   0 20px 25px rgba(0,0,0,0.1)
shadow-2xl:  0 25px 50px rgba(0,0,0,0.25)
```

---

## Page Layouts

### 1. Landing Page (Home)

```
┌────────────────────────────────────────────────────────┐
│  NAVBAR: Logo | Features | Pricing | Sign In | Sign Up │
└────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────┐
│                                                        │
│  Hero Section:                                         │
│  ┌──────────────────────────────────────────────────┐ │
│  │ Pass the Terraform Associate Exam               │ │
│  │ Master infrastructure-as-code with our          │ │
│  │ advanced exam simulator                         │ │
│  │                                                  │ │
│  │ [Start Free Mock Exam] [Practice by Topic]      │ │
│  │                                                  │ │
│  │ ⭐⭐⭐⭐⭐ 500+ users | 78% pass rate            │ │
│  └──────────────────────────────────────────────────┘ │
│                                                        │
└────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────┐
│ Features Section (3 columns)                           │
│ ┌──────────┐ ┌──────────┐ ┌──────────┐              │
│ │ 🎯       │ │ 📊       │ │ 🔄       │              │
│ │ Real Exam│ │Analytics │ │Practice  │              │
│ │ Simulator│ │Dashboard │ │ Mode     │              │
│ └──────────┘ └──────────┘ └──────────┘              │
└────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────┐
│ Previous Scores (if logged in)                         │
│ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐         │
│ │ 78/100 │ │ 81/100 │ │ 72/100 │ │ 85/100 │ ...     │
│ │ PASS ✓ │ │ PASS ✓ │ │ PASS ✓ │ │ PASS ✓ │         │
│ └────────┘ └────────┘ └────────┘ └────────┘         │
└────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────┐
│ Footer: Links, Copyright                               │
└────────────────────────────────────────────────────────┘
```

**Component Breakdown:**

```mermaid
graph TD
    A["Landing Page"] --> B["Navigation Bar"]
    A --> C["Hero Section"]
    A --> D["Features Grid"]
    A --> E["Recent Scores"]
    A --> F["CTA Buttons"]
    A --> G["Footer"]
    
    B --> B1["Logo | Nav Links | Auth Buttons"]
    C --> C1["Headline | Subheading | Primary CTA"]
    D --> D1["3-4 Feature cards with icons"]
    E --> E1["Score cards: Score | Status | Date"]
    
    style A fill:#e3f2fd
    style B fill:#fff3e0
    style C fill:#f3e5f5
```

---

### 2. Exam Page (Question Interface)

```
┌──────────────────────────────────────┬──────────────────┐
│  Timer: 45:32                        │  ⚙️ Settings     │
│  Question 12 / 57 (Progress: 21%)    │  ❌ Exit Exam   │
├──────────────────────────────────────┴──────────────────┤
│                                                          │
│  Topic Badge: CLI_USAGE │ Difficulty: Easy 🟢          │
│                                                          │
│  Which Terraform command initializes a working         │
│  directory containing configuration files?             │
│                                                          │
│  ⭕ A) terraform init        ← Selected answer        │
│  ⭕ B) terraform apply                                 │
│  ⭕ C) terraform validate                              │
│  ⭕ D) terraform plan                                  │
│                                                          │
├──────────────────────────────────────────────────────────┤
│  [🚩 Flag] [⬅ Previous] [Next ➡] [Submit & Review]    │
└──────────────────────────────────────────────────────────┘

Question Navigator (sticky bottom or side):
┌─────────────────────────────────────────┐
│ [1][2][3][4][5][6]...[12]🚩[13]...[57] │
│ ← Green = answered | Red = incorrect   │
│ ← Yellow 🚩 = flagged for review       │
└─────────────────────────────────────────┘
```

**Component Architecture:**

```mermaid
graph TD
    A["Exam Page"] --> B["Header"]
    A --> C["Main Question Area"]
    A --> D["Bottom Controls"]
    A --> E["Navigator Sidebar"]
    
    B --> B1["Timer Display"]
    B --> B2["Progress Indicator"]
    B --> B3["Quick Settings Menu"]
    
    C --> C1["Topic Badge"]
    C --> C2["Question Text"]
    C --> C3["Option Cards - Radio Group"]
    
    D --> D1["Flag Button"]
    D --> D2["Navigation Buttons"]
    D --> D3["Submit Button"]
    
    E --> E1["Small grid 1-57"]
    E --> E2["Color indicators"]
    E --> E3["Current position highlight"]
    
    style A fill:#f3e5f5
    style B1 fill:#fff3e0
    style C3 fill:#bbdefb
```

**Option Card Design:**

```
Unselected:
┌─────────────────────────────────┐
│ ⭕  A) terraform init            │
│     Initializes working dir      │
└─────────────────────────────────┘

Selected:
┌─────────────────────────────────┐
│ ⭕✓ A) terraform init ✓          │
│     Initializes working dir      │
│ ← Highlighted border + bg       │
└─────────────────────────────────┘

Colors:
- Unselected: #E0E0E0 border
- Selected: #5C6BC0 border + light blue bg
- Hovered: #F5F5F5 bg
```

---

### 3. Results Page

```
┌────────────────────────────────────────────────────┐
│                                                    │
│  ✅ EXAM COMPLETED                                │
│                                                    │
│  ┌──────────────────────────────────────────────┐ │
│  │ Your Score: 78/100                           │ │
│  │ Status: PASSED ✅                             │ │
│  │ Time Taken: 42 minutes                       │ │
│  │ Accuracy: 78%                                │ │
│  └──────────────────────────────────────────────┘ │
│                                                    │
├────────────────────────────────────────────────────┤
│                                                    │
│ TOPIC BREAKDOWN:                                  │
│                                                    │
│ Terraform Basics      [▓▓▓▓▓░░░░░] 75%           │
│ CLI Commands          [▓▓▓▓▓▓░░░░░] 85%          │
│ State Management      [▓▓▓░░░░░░░░] 42% ⚠️      │
│ Modules               [▓▓▓▓▓▓▓▓░░░░] 90%          │
│ Providers             [▓▓▓░░░░░░░░] 50%           │
│ Terraform Cloud       [▓▓▓▓░░░░░░░░] 65%         │
│ Workspaces            [▓▓▓▓▓░░░░░░░] 70%         │
│ Security              [▓▓░░░░░░░░░░] 30% ❌     │
│ Best Practices        [▓▓▓▓▓▓▓▓▓░░░] 95%         │
│ Debugging             [▓▓▓▓▓░░░░░░░] 75%         │
│                                                    │
├────────────────────────────────────────────────────┤
│ [Review Answers] [See Analytics] [Start New Exam] │
└────────────────────────────────────────────────────┘
```

**Results Data Cards:**

```mermaid
graph TD
    A["Results Page"] --> B["Score Card"]
    A --> C["Topic Breakdown"]
    A --> D["Action Buttons"]
    
    B --> B1["Large score display"]
    B --> B2["Pass/Fail status"]
    B --> B3["Time taken"]
    B --> B4["Overall accuracy %"]
    
    C --> C1["Horizontal bar charts"]
    C --> C2["Color-coded difficulty"]
    C --> C3["Top performers highlighted"]
    C --> C4["Weak areas marked"]
    
    D --> D1["Review Answers button"]
    D --> D2["View Analytics button"]
    D --> D3["Retake Exam button"]
    D --> D4["Practice Mode button"]
    
    style B fill:#c8e6c9
    style C fill:#fff3e0
    style D1 fill:#e3f2fd
```

---

### 4. Practice Mode Page

```
┌────────────────────────────────────────────────────┐
│ PRACTICE MODE                                      │
├────────────────────────────────────────────────────┤
│                                                    │
│ Select a Topic to Practice:                       │
│                                                    │
│ [Terraform Basics]  [CLI Commands]  [State Mgmt] │
│ [Modules]           [Providers]      [Terraform  │
│ [Workspaces]        [Security]       [Best       │
│                                                    │
│ ┌─ Selected: State Management ────────────────┐ │
│ │ 40 questions available                      │ │
│ │ Difficulty: Show All / Easy / Medium / Hard │ │
│ │                                             │ │
│ │ [Start Practice]                            │ │
│ └─────────────────────────────────────────────┘ │
│                                                    │
├────────────────────────────────────────────────────┤
│                                                    │
│ Practice Interface:                               │
│                                                    │
│ Question: What does terraform.tfstate contain?    │
│                                                    │
│ A) Terraform configuration files                  │
│ B) Current infrastructure state ✓                 │
│ C) Planned changes                                │
│ D) Plugin binaries                                │
│                                                    │
│ ✨ Explanation:                                   │
│ terraform.tfstate is a JSON file that stores...  │
│                                                    │
│ [📖 Read Docs] [Next Question]                   │
│                                                    │
└────────────────────────────────────────────────────┘
```

---

### 5. Analytics Dashboard

```
┌────────────────────────────────────────────────────┐
│ YOUR PERFORMANCE DASHBOARD                         │
├────────────────────────────────────────────────────┤
│                                                    │
│ Key Metrics (4 cards):                            │
│ ┌──────────┐ ┌──────────┐ ┌──────────┐          │
│ │ 385      │ │ 78%      │ │ 5        │          │
│ │ Total    │ │ Avg      │ │ Exams    │          │
│ │ Questions│ │ Score    │ │ Completed│          │
│ │ Answered │ │          │ │          │          │
│ └──────────┘ └──────────┘ └──────────┘          │
│ ┌──────────┐                                     │
│ │ State Mgmt│                                    │
│ │ 42%       │                                    │
│ │ Weak Area │                                    │
│ └──────────┘                                     │
│                                                    │
├────────────────────────────────────────────────────┤
│                                                    │
│ Score Trend (Line Chart):                        │
│ 100 |        ╱╲                                   │
│  80 |  ╱╲╱  ╱  ╲╱╲                               │
│  60 |_╱__╲╱____                                  │
│      Exam 1 2 3 4 5 6                            │
│                                                    │
├────────────────────────────────────────────────────┤
│                                                    │
│ Topic Performance Heatmap:                        │
│                                                    │
│ Terraform Basics  [████████████░░░] 95%          │
│ CLI Commands      [████████░░░░░░░] 75%          │
│ State Management  [███░░░░░░░░░░░░] 42% 🔴      │
│ Modules           [█████████████░░░] 92%         │
│ Security          [██░░░░░░░░░░░░░░] 25% 🔴🔴  │
│                                                    │
│ [Recommended: Practice Security & State Mgmt]    │
│                                                    │
└────────────────────────────────────────────────────┘
```

---

## Component Library

### Button Styles

```
Primary Button (CTA):
┌──────────────────┐
│ Start Mock Exam  │ ← Indigo (#5C6BC0), white text
└──────────────────┘  Hover: darker indigo
                      Active: pressed effect
                      Disabled: gray

Secondary Button:
┌──────────────────┐
│ Practice Mode    │ ← White bg, indigo border/text
└──────────────────┘  Hover: light indigo bg

Danger Button:
┌──────────────────┐
│ Exit Exam        │ ← Red (#EF5350), white text
└──────────────────┘  Confirm required

Text Button:
┌──────────────────┐
│ Skip This        │ ← No background, indigo text
└──────────────────┘  Hover: light indigo bg
```

### Badge Components

```
Topic Badge:
[Terraform Basics] ← Gray bg, dark text

Difficulty Badges:
[Easy]   ← Green bg
[Medium] ← Orange bg
[Hard]   ← Red bg

Status Badges:
[PASSED ✓]   ← Green, checkmark
[FAILED ✗]   ← Red, X mark
[In Progress] ← Blue, loading icon
```

### Card Component

```
Standard Card:
┌─────────────────────────────────┐
│ Card Title                      │
│                                 │
│ Card content goes here...       │
│                                 │
│ [Action Button]                 │
└─────────────────────────────────┘
└─ Rounded corners (8px)
└─ Box shadow (shadow-md)
└─ Padding: 24px
└─ Border: 1px light gray
```

### Progress Indicators

```
Linear Progress Bar:
Progress: 21/57 ━━━━━━═════════════ 37%

Circular Progress (percentages):
    ╱─────╲
   │  78%  │  ← For score display
    ╲─────╱

Status Indicators: [Answered] [Flagged] [Skipped]
```

---

## Responsive Design

### Breakpoints Strategy

```mermaid
graph TD
    A["Responsive Design"] --> B["Mobile<br/>320px-512px"]
    A --> C["Tablet<br/>512px-1024px"]
    A --> D["Desktop<br/>1024px+"]
    
    B --> B1["Stack layout"]
    B --> B2["Full-width cards"]
    B --> B3["Bottom navigation"]
    B --> B4["Question navigator<br/>in modal"]
    
    C --> C1["2-column layout"]
    C --> C2["Sidebar navigator"]
    C --> C3["Medium padding"]
    C --> C4["Touch-friendly<br/>44x44px targets"]
    
    D --> D1["3-column layout"]
    D --> D1a["Main | Questions | Analytics"]
    D --> D2["Sticky sidebar"]
    D --> D3["Optimal line length"]
    
    style B fill:#fff3e0
    style C fill:#f3e5f5
    style D fill:#e3f2fd
```

### Mobile-First Layout: Exam Page

**Mobile (320px-512px):**
```
┌─────────────────┐
│ Timer: 45:32    │ ← Top bar, sticky
├─────────────────┤
│ Q 12/57         │
│                 │
│ [Question...]   │
│ ⭕ A)           │
│ ⭕ B) [selected]│
│ ⭕ C)           │
│ ⭕ D)           │
│                 │
│ [Flag][Submit]  │
├─────────────────┤
│ [1][2][3][4]... │ ← Scrollable navigator
└─────────────────┘
```

**Tablet (512px-1024px):**
```
┌──────────────────────────────────┐
│ Timer: 45:32 | Q 12/57          │
├──────────┬──────────────────────┤
│ [1][2]   │ Question             │
│ [3][4]   │ ⭕ A)               │
│ ...      │ ⭕ B) [selected]    │
│ [56][57] │ ⭕ C)               │
│          │ ⭕ D)               │
│          │                     │
│          │ [Flag][Submit]      │
└──────────┴──────────────────────┘
```

**Desktop (1024px+):**
```
┌────────────────────────────────────────────┐
│ Timer: 45:32 | Progress 21% | Settings    │
├────────┬─────────────────────┬────────────┤
│ Nav    │ Main Question Area  │ Quick tips │
│ [1]    │                     │            │
│ [2]    │ Question text...    │ Topic:     │
│ [3]🚩  │                     │ CLI_USAGE  │
│ ...    │ ⭕ A)               │            │
│ [57]   │ ⭕ B) [selected]    │            │
│        │ ⭕ C)               │            │
│        │ ⭕ D)               │            │
│        │                     │            │
│        │ [Flag] [Next]       │            │
└────────┴─────────────────────┴────────────┘
```

---

## Interaction Patterns

### Selecting an Answer

```mermaid
sequenceDiagram
    participant User
    participant Component
    participant State
    participant Browser
    
    User->>Component: Click option B
    Component->>State: Update selected answer
    State->>State: Check if correct
    Component->>Component: Highlight selected (indigo)
    Component->>Browser: Save to LocalStorage
    Browser-->>Component: Saved
    
    alt Show Instant Feedback (Practice)
        Component->>User: Show explanation ✓
    else Just Select (Exam)
        Component->>User: Only highlight selection
    end
```

### Submitting an Exam

```mermaid
graph LR
    A["Click Submit<br/>Button"] --> B["Show Confirmation<br/>Modal"]
    B --> C{User Confirms?}
    C -->|Cancel| A
    C -->|Confirm Submit| D["Show Loading<br/>Spinner"]
    D --> E["Send answers<br/>to /api/exam/submit"]
    E --> F["Backend calculates<br/>score & breakdown"]
    F --> G["Receive results"]
    G --> H["Animate to<br/>Results Page"]
    H --> I["Show score<br/>with celebration"]
    
    style I fill:#c8e6c9,color:#000
```

### Flagging Questions

```
Before Flag:          After Flag:
┌──────────────────┐ ┌──────────────────┐
│ [🚩 Flag]        │ │ [🚩 Flagged ✓]   │
│ Plain button     │ │ Highlighted in   │
│ Gray text       │ │ yellow           │
└──────────────────┘ └──────────────────┘

Question Navigator:
Before: [13] ← Normal text
After:  [13]🚩 ← Yellow flag added
```

---

## Accessibility (WCAG 2.1 AA)

### Color Contrast

```
✅ PASS (4.5:1+ for normal text)
- Dark text #212121 on white #FFFFFF
- White text on indigo #5C6BC0
- White text on error red #EF5350

⚠️ WARNING (3:1 for large text only)
- Avoid relying on color alone (use icons/text)
- Always provide text labels for colored elements
```

### Keyboard Navigation

```
Tab Order:
1. Start Exam button
2. Practice Mode link
3. Username (if logged in)
4. Sign Out button

Exam Page Tab Order:
1. Question options (radio buttons)
2. Flag button
3. Previous button
4. Next button
5. Submit button
6. Question navigator

Keyboard Shortcuts:
- Tab: Move to next element
- Shift+Tab: Move to previous
- Space/Enter: Select radio option
- Alt+F: Flag question
- Alt+P: Previous question
- Alt+N: Next question
- Alt+S: Submit exam
```

### Screen Reader Support

```html
<!-- Example semantic HTML -->
<fieldset>
  <legend>Question 1: Which command initializes...?</legend>
  <div role="group" aria-labelledby="question-1">
    <label>
      <input type="radio" name="q1" value="A" />
      A) terraform init
    </label>
    <label>
      <input type="radio" name="q1" value="B" />
      B) terraform apply
    </label>
  </div>
</fieldset>

<!-- Aria labels for custom components -->
<button aria-label="Flag this question for later review">
  🚩 Flag
</button>

<!-- Live region for score announcement -->
<div role="status" aria-live="polite" aria-atomic="true">
  Your score is 78 out of 100. You passed!
</div>
```

### Touch Accessibility

```
Minimum Touch Targets: 44x44px
- Buttons: Minimum 44x44px
- Radio buttons: 40x40px area
- Links: Minimum 44x40px

Spacing Between Targets: 8px minimum
- Options in exam: Space them 16px apart
- Buttons in footer: 12px gap minimum

Mobile Touch Zones:
- Top area (0-60px): Easy to reach
- Middle area (60-200px): Most comfortable
- Bottom area (200+px): Reachable but harder

Avoid small text links: Minimum 14px font-size
```

---

## Animations & Transitions

### Page Transitions

```
Landing → Exam:
- Fade in with 200ms ease-out
- Question appears with subtle slide-down

Exam → Results:
- Current page fades out (200ms)
- Results page slides in from right (300ms)
- Celebration animation on score

Results → Analytics:
- Smooth fade transition (150ms)
- Charts animate on load
```

### Micro-interactions

```
Button Hover:
1. Background color shift (100ms)
2. Slight scale increase (1.02x, 100ms)
3. Shadow increase (100ms)

Question Selection:
1. Border highlight (100ms)
2. Background color fill (150ms)
3. Checkmark fade-in (100ms)

Flag Toggle:
1. Icon rotation (90°, 200ms)
2. Color shift to yellow (150ms)
3. Bounce effect (200ms total)

Loading States:
- Spinner animation (infinite, smooth rotation)
- Loading skeleton cards (shimmer effect)
- Progress bar animation (smooth fill)
```

---

## Dark Mode Support

```mermaid
graph TD
    A["Color Modes"] --> B["Light Mode<br/>Default"]
    A --> C["Dark Mode<br/>Optional"]
    
    B --> B1["Background: #FAFAFA"]
    B --> B2["Text: #212121"]
    B --> B3["Cards: #FFFFFF"]
    
    C --> C1["Background: #121212"]
    C --> C2["Text: #E0E0E0"]
    C --> C3["Cards: #1E1E1E"]
    
    B --> B4["Contrast: 4.5:1"]
    C --> C4["Contrast: 4.5:1"]
    
    style B fill:#f5f5f5
    style C fill:#333333,color:#fff
```

**Implementation:** 
- Use CSS custom properties (variables)
- System preference detection: `prefers-color-scheme`
- Manual toggle in settings

---

## Loading States

### Skeleton Screens

```
Question Card Loading:
┌─────────────────────────────┐
│ ▓▓▓▓▓░░░░░░░░░░░░░░░░░░░░░ │
│ ▓▓▓░░░░░░░░░░░░░░░░░░░░░░░ │
│                             │
│ ▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░ │
│ ▓▓▓▓▓▓░░░░░░░░░░░░░░░░░░░░ │
│                             │
│ ▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░ │
│ (shimmer animation)          │
└─────────────────────────────┘
```

### Error States

```
Network Error:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
⚠️ Connection Lost

Unable to submit your exam.
Please check your internet connection.

[Retry]  [Save Offline]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Question Not Found:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Something went wrong

The question could not be loaded.
ID: q_uuid_123

[Reload]  [Report Issue]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## File Organization

```
src/
├── pages/
│   ├── index.tsx           (Landing)
│   ├── exam.tsx            (Exam interface)
│   ├── results.tsx         (Results page)
│   ├── analytics.tsx       (Analytics dashboard)
│   ├── review.tsx          (Review answers)
│   └── practice.tsx        (Practice mode)
│
├── components/
│   ├── layout/
│   │   ├── Header.tsx
│   │   ├── Footer.tsx
│   │   └── Navigation.tsx
│   │
│   ├── exam/
│   │   ├── QuestionCard.tsx
│   │   ├── OptionButton.tsx
│   │   ├── Timer.tsx
│   │   ├── ProgressBar.tsx
│   │   ├── QuestionNavigator.tsx
│   │   └── FlagButton.tsx
│   │
│   ├── results/
│   │   ├── ScoreCard.tsx
│   │   ├── TopicBreakdown.tsx
│   │   └── ResultsActionBar.tsx
│   │
│   ├── analytics/
│   │   ├── ScoreTrendChart.tsx
│   │   ├── TopicHeatmap.tsx
│   │   ├── MetricsCards.tsx
│   │   └── RecommendationCard.tsx
│   │
│   └── common/
│       ├── Button.tsx
│       ├── Badge.tsx
│       ├── Card.tsx
│       └── Modal.tsx
│
├── hooks/
│   ├── useExam.ts
│   ├── useTimer.ts
│   ├── useAnalytics.ts
│   └── useLocalStorage.ts
│
├── store/
│   ├── examStore.ts        (Zustand exam state)
│   └── userStore.ts        (Zustand user state)
│
├── styles/
│   ├── globals.css         (Tailwind imports)
│   ├── variables.css       (CSS custom properties)
│   └── animations.css      (Keyframes)
│
└── utils/
    ├── scoreCalculation.ts
    ├── formatTime.ts
    └── analytics.ts
```

---

## Design Tokens Summary

```typescript
// Design tokens (TypeScript)
export const colors = {
  primary: '#5C6BC0',
  secondary: '#FFA726',
  success: '#66BB6A',
  error: '#EF5350',
  warning: '#FFA726',
  background: '#FAFAFA',
  surface: '#FFFFFF',
  border: '#E0E0E0',
  text: '#212121'
};

export const spacing = {
  xs: '4px',
  sm: '8px',
  md: '12px',
  lg: '16px',
  xl: '24px',
  '2xl': '32px',
  '3xl': '48px'
};

export const typography = {
  display1: { fontSize: '32px', fontWeight: 700, lineHeight: '1.25' },
  display2: { fontSize: '24px', fontWeight: 600, lineHeight: '1.33' },
  h1: { fontSize: '20px', fontWeight: 600, lineHeight: '1.4' },
  body: { fontSize: '16px', fontWeight: 400, lineHeight: '1.5' },
  caption: { fontSize: '12px', fontWeight: 500, lineHeight: '1.67' }
};

export const shadows = {
  sm: '0 1px 2px rgba(0,0,0,0.05)',
  md: '0 4px 6px rgba(0,0,0,0.1)',
  lg: '0 10px 15px rgba(0,0,0,0.1)'
};

export const transitions = {
  fast: '150ms ease-out',
  normal: '200ms ease-out',
  slow: '300ms ease-out'
};
```

---

## Next Steps

1. **Figma Prototypes:** Create interactive prototypes for each page
2. **Component Library:** Build React components with Storybook
3. **Accessibility Audit:** Run WCAG 2.1 AA checks
4. **User Testing:** Test with 5-10 users (mobile & desktop)
5. **Performance:** Optimize animations and interactions for 60fps
