---
tags:
  - SDLC
  - Agile
  - InterviewPrep
  - SoftwareEngineering
  - FresherGuide
aliases:
  - Software Development Life Cycle
  - Agile Methodology
created: 2026-11-06
---

# 🔄 SDLC & Agile Methodology Master Notes

> [!summary] The Core Insight
> Almost every SDLC model follows the same basic goal: **to develop working software** (Requirements → Design → Coding → Testing → Deployment). 
> The *only* difference is **how the process is organized**, the sequence of phases, and how flexibility is handled.

---

## 1. 📊 Visual Diagrams of SDLC Models

> [!tip] Obsidian Tip
> These diagrams are written in **Mermaid.js**. They will render automatically as visual charts in Obsidian's "Reading View" or "Live Preview" mode.

### 🌊 1. Waterfall Model (Sequential)
Development flows strictly downward like a waterfall. You cannot easily go back to a previous phase.

```mermaid
graph TD
    A[📋 Requirements Gathering] --> B[🎨 System Design]
    B --> C[💻 Implementation / Coding]
    C --> D[🧪 Testing]
    D --> E[🚀 Deployment]
    E --> F[🛠️ Maintenance]
    
    style A fill:#e1f5fe,stroke:#01579b
    style F fill:#f1f8e9,stroke:#33691e
```

### 🏃‍♂️ 2. Agile Model (Iterative & Incremental)
Work is broken into small, repeating cycles (Sprints) with continuous feedback.

```mermaid
graph TD
    PB[(📦 Product Backlog)] --> SP[📅 Sprint Planning]
    SP --> SB[(📋 Sprint Backlog)]
    SB --> DEV[💻 Development & Testing]
    DEV --> REV[👀 Sprint Review / Demo]
    REV --> FB[💬 Feedback & Retrospective]
    FB -->|Plan Next Sprint| SP
    
    style PB fill:#fff3e0,stroke:#e65100
    style SB fill:#fff3e0,stroke:#e65100
    style FB fill:#e8f5e9,stroke:#2e7d32
```

### 🌀 3. Spiral Model (Risk-Driven)
Combines iterative development with systematic risk analysis. Each loop represents a phase.

```mermaid
graph TD
    subgraph Spiral Cycle
        direction TB
        Q1[1. Determine Objectives] --> Q2[2. Identify & Resolve Risks]
        Q2 --> Q3[3. Development & Testing]
        Q3 --> Q4[4. Review & Plan Next Iteration]
        Q4 -->|Next Loop| Q1
    end
    
    style Q2 fill:#ffebee,stroke:#c62828,stroke-width:2px
```

### 📐 4. V-Model (Verification & Validation)
An extension of Waterfall where every development phase has a corresponding, pre-planned testing phase.

```mermaid
graph TD
    subgraph Left Side: Development
        direction TB
        R[📋 Requirements] --> SD[🏢 System Design]
        SD --> AD[🏗️ Architecture Design]
        AD --> MD[🧩 Module Design]
    end
    
    MD --> C[💻 Coding]
    
    subgraph Right Side: Testing
        direction TB
        C --> UT[🔬 Unit Testing]
        UT --> IT[🔗 Integration Testing]
        IT --> ST[🖥️ System Testing]
        ST --> AT[✅ Acceptance Testing]
    end
    
    R -.->|Validates| AT
    SD -.->|Validates| ST
    AD -.->|Validates| IT
    MD -.->|Validates| UT
    
    style C fill:#fff9c4,stroke:#f57f17,stroke-width:2px
```

### 🔁 5. Iterative Model (Refining)
You build a basic version of the *entire* system, then repeatedly refine and improve it based on feedback.

```mermaid
graph LR
    V1[Version 1: Basic Prototype] -->|Feedback| V2[Version 2: Improved]
    V2 -->|Feedback| V3[Version 3: Polished]
    V3 -->|Feedback| V4[Version 4: Final Product]
    
    style V1 fill:#e0e0e0,stroke:#616161
    style V4 fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
```

### 🧱 6. Incremental Model (Building Blocks)
You build and deliver the system piece by piece. Each increment adds new, fully functional features.

```mermaid
graph LR
    Core[🧱 Core Module] -->|Add Feature A| Inc1[+ Module A]
    Inc1 -->|Add Feature B| Inc2[+ Module B]
    Inc2 -->|Add Feature C| Final[✅ Complete System]
    
    style Core fill:#bbdefb,stroke:#0d47a1
    style Final fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
```

---

## 2. 🧠 Quick Comparison Cheat Sheet

| Model | Remember This | Best Used When... |
| :--- | :--- | :--- |
| **Waterfall** | One by one, no going back | Requirements are 100% clear and won't change. |
| **Agile** | Small cycles + continuous feedback | Requirements change often; fast delivery is needed. |
| **Spiral** | Risk analysis at every turn | The project is large, expensive, and high-risk. |
| **V-Model** | Development + corresponding testing | High reliability is required (e.g., medical, aerospace). |
| **Iterative** | Improve the *same* version repeatedly | You have a clear vision but need to refine details over time. |
| **Incremental** | Deliver *new* modules piece by piece | You need a core product fast, then add features later. |

> [!important] Iterative vs. Incremental Distinction
> - **Iterative** = Refining a single painting (sketch → add color → add details).
> - **Incremental** = Building a house (foundation → walls → roof → interior).
> - *Note: Agile is actually **both** iterative and incremental!*

---

## 3. 💼 Interview Preparation: The Fresher Guide

> [!warning] What Companies Actually Want
> When a company asks about Agile, they **do not** expect you to be a Scrum Master. As a fresher (MERN/React), they just want to know: *Can you take a task, communicate well, write code, and work in a team?*

### 🗓️ Your Day-to-Day in an Agile Team
1. **Task Assignment:** PM/Lead assigns tasks via tools like [[Jira]] or [[Trello]].
2. **Daily Stand-up:** You report: *What I did yesterday, what I'm doing today, any blockers.*
3. **Development:** You code your assigned React/MERN features.
4. **Code Review:** Seniors review your PR (Pull Request) on [[GitHub]].
5. **Testing & Deployment:** You test your work and push it to the staging environment.

### 🗣️ Top Interview Questions & Perfect Answers

**Q1: What is the Agile methodology?**
> [!quote] Your Answer
> "Agile is an iterative software development methodology where we build software in small, time-boxed cycles called sprints. It focuses on teamwork, continuous customer feedback, flexibility to changes, and frequent delivery of working software."

**Q2: What is a Sprint and a Daily Stand-up?**
> [!quote] Your Answer
> "A Sprint is a fixed time period, usually 1 to 4 weeks, where the team completes a specific set of tasks. A Daily Stand-up is a short 15-minute meeting where the team discusses what they did yesterday, what they will do today, and any blockers they are facing."

**Q3: What is the difference between Agile and Waterfall?**
> [!quote] Your Answer
> "Agile is flexible and develops software incrementally, allowing changes at any time. Waterfall is sequential; one phase must be completely finished before the next begins, making changes very difficult once development starts."

**Q4: Have you worked in an Agile environment before? (The Trap Question)**
> [!important] Do not lie! Answer honestly but confidently:
> "I haven't worked in a professional corporate Agile environment yet, but I thoroughly understand how it works. I know about sprints, sprint planning, daily stand-ups, and task management. In my personal projects, I break my work into smaller tasks, track my progress, and use GitHub for version control. I am fully comfortable adapting to sprint planning, daily stand-ups, and code reviews in a professional team."

**Q5: Which SDLC model do you prefer as a developer and why?**
> [!quote] Your Answer
> "I prefer Agile because it allows us to develop software in smaller, manageable parts, get regular feedback, and adapt to changes easily. It also promotes better team collaboration. However, I understand that the final choice always depends on the specific project requirements."

---

## 4. 🔗 Related Notes
- [[MERN Stack Interview Questions]]
- [[React Component Lifecycle]]
- [[Git & GitHub Workflow]]
- [[System Design Basics for Freshers]]
