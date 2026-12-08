# EX. NO. 7: DEVELOPING A PROMPT-BASED PERSONAL PRODUCTIVITY APPLICATION

**Register No.:** `[212224060143]`

---

# AIM
To develop a prompt-based personal productivity application using ChatGPT that organizes daily tasks, schedules reminders, and suggests wellness tips—demonstrating the progression from simple to advanced prompt designs and their corresponding outputs.

---

# AI TOOLS REQUIRED
- **Large Language Model:** ChatGPT (OpenAI GPT-4o / GPT-3.5) or equivalent LLM interface
- **Platform:** Web Browser (Chrome/Edge) or ChatGPT Desktop/Mobile App
- **Optional (for prototype simulation):** Python 3.x with the OpenAI API

---

# EXPLANATION
A **prompt-based application** uses natural language instructions (prompts) rather than traditional hard-coded logic to define software behavior. By applying **prompt engineering** techniques—such as role assignment, context setting, constraints, and structured output formatting—an LLM can act as a tailored personal assistant.

This experiment demonstrates **iterative prompt refinement**: starting with a basic zero-shot prompt and progressively adding persona, formatting rules, and adaptability instructions to produce a reliable, structured productivity assistant.

---

# PROCEDURE
1. **Define Requirements:** Identify the core features of the personal productivity assistant (task management, smart scheduling, wellness tips, and general Q&A).
2. **Design Iterative Prompts:** Construct three levels of prompts—Simple, Intermediate, and Advanced—to observe how added context and constraints improve output quality.
3. **Test and Simulate Interaction:** Input sample daily user requests into ChatGPT and evaluate the clarity, relevance, and structure of the responses.
4. **Refine and Adapt:** Collect feedback on the outputs and add rules for tone, prioritization, and preference adaptation (simulating basic memory).
5. **Document Results:** Record the prompts and corresponding LLM outputs to demonstrate the progression.

---

# PROMPT PROGRESSION & EXPECTED OUTPUTS

## Stage 1: Simple Prompt (Zero-Shot)

**Prompt:**
> "Help me organize my day. I need to study for my AI exam, call mom at 6 PM, buy groceries, and drink more water."

**Output (Example Response by LLM):**
> Sure! Here is a simple list for your day:
> - Study for your AI exam
> - Buy groceries
> - Call mom at 6 PM
> - Remember to drink water throughout the day.

> [!NOTE]
> **Observation:** The output is generic, lacks prioritization, and does not provide a time-blocked schedule or actionable wellness advice.

---

## Stage 2: Intermediate Prompt (Role + Structure)

**Prompt:**
> "Act as a personal productivity assistant. Organize the following tasks by priority and suggest a time-blocked schedule for today (9 AM to 8 PM): Study for AI exam (3 hours), Call mom at 6 PM, Buy groceries (1 hour). Also include two quick wellness tips."

**Output (Example Response by LLM):**
> **Priority Order:**
> 1. **High:** Study for AI exam
> 2. **Medium:** Call mom (fixed time: 6:00 PM)
> 3. **Low:** Buy groceries
>
> **Suggested Schedule:**
> - **9:00 AM – 12:00 PM:** Study for AI exam (take a 5-minute break every 50 minutes)
> - **4:30 PM – 5:30 PM:** Buy groceries
> - **6:00 PM – 6:30 PM:** Call mom
>
> **Wellness Tips:**
> - Keep a 1-liter water bottle at your desk and finish it before lunch.
> - Follow the 20-20-20 rule during study sessions to reduce eye strain.

> [!NOTE]
> **Observation:** Assigning a role and requesting a specific format yields a much more practical, structured plan.

---

## Stage 3: Advanced Prompt (System Design + Adaptability)

**Prompt:**
> "Design and act as a personal productivity assistant that helps manage daily tasks, schedule reminders, suggest wellness tips, and answer general queries. Interact using natural language and adapt to my changing preferences over time.
>
> **Core Modules:**
> 1. **Daily Task Manager:** Accept tasks in natural language, organize them by priority and deadline, and show pending items.
> 2. **Smart Scheduler:** Schedule events using context and flag overlapping appointments or free slots.
> 3. **Wellness Tips Generator:** Suggest tailored hydration, posture, or screen-break tips based on my workload.
>
> **Rule:** Always respond with a clean summary table, ask one follow-up question to learn my preferences, and remember my feedback for future turns."

**Output (Example Response by LLM):**

> **Personal Productivity Assistant Activated**
>
> | Time Slot | Task / Event | Priority | Category |
> | :--- | :--- | :--- | :--- |
> | 09:00 AM – 11:00 AM | AI Exam Prep (Deep Work) | High | Study |
> | 11:00 AM – 11:15 AM | Stretch & Hydrate Break | Medium | Wellness |
> | 04:30 PM – 05:30 PM | Grocery Run | Low | Errand |
> | 06:00 PM – 06:30 PM | Call Mom (Reminder Set) | High | Personal |
>
> **Smart Scheduler Note:** You have an open block between 11:15 AM and 4:30 PM with no overlapping appointments.
>
> **Wellness Tip:** Since you have a 2-hour study block this morning, drink a glass of water before starting and step away from your screen at 11:00 AM.
>
> **Preference Check:** Do you prefer longer study blocks in the morning or shorter 45-minute Pomodoro sessions? I will adjust future schedules based on your answer.

*(Attach Drive link or screenshots of your live ChatGPT session here)*

---

# RESULT
The lab exercise successfully resulted in the creation of a prompt-based personal productivity assistant prototype using a large language model. Through this experiment, students were able to:
- [x] Understand how to tailor LLM prompts to real-life personal and academic workflows.
- [x] Observe how progressing from simple to structured, role-based prompts significantly improves output quality.
- [x] Apply prompt engineering techniques (persona, formatting constraints, and feedback loops) for optimal AI interaction.
- [x] Demonstrate the versatility of generative AI in solving everyday organizational problems.
