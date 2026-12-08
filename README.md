# EX. NO. 7: DEVELOPING A PROMPT-BASED PERSONAL PRODUCTIVITY APPLICATION

**Register No.:** `[212224060143]`

---

# AIM
To design and develop a prompt-based personal productivity application using ChatGPT (or an equivalent Large Language Model) that organizes daily tasks, schedules reminders, detects time conflicts, and generates personalized wellness tips. This experiment demonstrates the systematic progression from simple zero-shot prompts to advanced, structured, and adaptive prompt designs, highlighting how prompt engineering transforms a general-purpose LLM into a tailored software utility.

---

# AI TOOLS REQUIRED

| Tool / Component | Specification / Example | Purpose in Experiment |
| :--- | :--- | :--- |
| **Large Language Model** | ChatGPT (GPT-4o / GPT-3.5) | Core natural language processing, task prioritization, and response generation |
| **Interface Platform** | Web Browser (Chrome / Edge) or ChatGPT App | Interactive testing and iterative prompt refinement |
| **Documentation Tool** | GitHub Markdown / Google Docs | Recording prompt iterations, outputs, and comparative analysis |
| **Optional Simulation** | Python 3.x + OpenAI API | Building a command-line interface (CLI) prototype with basic conversation memory |

---

# PROBLEM STATEMENT & REQUIREMENTS
Students and professionals frequently juggle academic deadlines, personal errands, and health habits across disconnected tools. Traditional productivity apps require rigid manual data entry. A **prompt-based application** solves this by allowing users to interact in natural language while the LLM handles structuring, prioritization, and scheduling.

**Functional Requirements:**
- **Daily Task Manager:** Accept unstructured tasks in natural language, classify them by urgency and category, and track pending items.
- **Smart Scheduler:** Convert tasks into time-blocked schedules, detect overlapping appointments, and identify open free slots.
- **Wellness Tips Generator:** Provide actionable, context-aware wellness advice (hydration, posture, eye-strain breaks) aligned with the user's workload.
- **General Query Handler:** Answer quick factual or academic questions without losing track of the daily schedule.

**Non-Functional Requirements:**
- **Adaptability:** Adjust future recommendations based on user feedback and stated preferences (simulated memory).
- **Readability:** Present outputs in clean, scannable formats (tables, bullet points, and clear headings).
- **Consistency:** Maintain a helpful, concise, and structured persona across multiple conversation turns.

---

# EXPLANATION
A **prompt-based application** replaces traditional hard-coded control flow (`if/else` logic and rigid databases) with carefully engineered natural language instructions—often called a **System Prompt**. Instead of writing code to parse dates or categorize tasks, the developer guides the LLM's behavior using core prompt engineering techniques:

1. **Role Assignment (Persona Pattern):** Instructing the model to act as a dedicated personal productivity assistant sets the appropriate tone, vocabulary, and decision-making framework.
2. **Context & Module Definition:** Explicitly defining the application's features (Task Manager, Smart Scheduler, Wellness Generator) prevents the model from giving generic or off-topic replies.
3. **Output Formatting Constraints:** Requiring Markdown tables, priority labels, and summary sections ensures the output looks like a real application interface rather than a wall of text.
4. **Feedback Loop (Simulated Memory):** Instructing the model to ask clarifying questions and retain user preferences across turns simulates stateful software behavior within a chat session.

**Conceptual System Architecture:**
```text
[User Natural Language Input]
             │
             ▼
┌─────────────────────────────────────────┐
│     SYSTEM PROMPT (Application Logic)   │
│  • Persona & Tone                       │
│  • Module Rules (Tasks/Schedule/Health) │
│  • Output Format (Tables & Summaries)   │
└─────────────────────────────────────────┘
             │
             ▼
     [Large Language Model] ◄──► [Conversation History / Memory]
             │
             ▼
[Structured Schedule + Wellness Tips + Preference Follow-up]
