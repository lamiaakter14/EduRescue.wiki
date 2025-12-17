# EduRescue Wiki (Source of Truth)

Welcome to **EduRescue** — Bangladesh-এর ২৪/৭ Academic Emergency Platform.

এই Wiki-ই EduRescue v1-এর **single source of truth**।  
নতুন developer বা নতুন AI সহকারীকে দ্রুত context দিতে এই Wiki ব্যবহার করুন।

---

## Best Prompt (New Chat Bootstrap)

নতুন ChatGPT chat এ গিয়ে এইটা লিখবেন, তারপর নিচের Wiki থেকে প্রয়োজনীয় অংশ paste করবেন:

> You are joining an ongoing project.  
> This is the Portable Project Memory for my app EduRescue.  
> Use this as full project context for all future answers.  
> Do NOT re-invent architecture or flows; align with what is written here.  
>  
> [Paste: Project Summary + Features & Flows + Architecture (and optionally Prompts)]

Recommended paste set:
- **Project Summary**
- **Features & Flows**
- **Architecture**
- (যদি role-based কাজ হয়) **AI Roles & Prompts**

---

## Quick Start (What EduRescue is)

**EduRescue** is a 24/7 academic emergency platform for Bangladeshi students where:

- AI answers first (fast)  
- Students can escalate to human experts when it really matters  
- Verified answers can be saved as Notes  
- Resources provide curated exam-focused materials  

---

## Wiki Navigation

নিচের পেজগুলো GitHub Wiki-তে আলাদা আলাদা page হিসেবে থাকবে:

- [[Project Summary]]  
  - App goal, target users, problem statement, one-line pitch  

- [[Features & Flows]]  
  - MVP routes, components, student/expert flows, phased roadmap  

- [[Architecture (Routes, DB, APIs)]]  
  - Next.js App Router structure, Prisma schema, API map, state logic  

- [[AI Roles & Prompts]]  
  - Reusable “Portable AI Roles” prompts for:
    - Founder HQ
    - Architect
    - Frontend Builder
    - Backend Specialist

---

## Repo Mirror (Portable File)

Repo-এর ভিতরে একই কনটেন্ট mirror করা থাকবে:

- `docs/PROJECT_WIKI.md`

যদি Wiki unavailable থাকে বা PR review-এ context দরকার হয়, এই file reference করুন।

এই file-টাই নতুন ChatGPT / AI সহকারীকে “Portable Project Memory” হিসেবে paste করা যাবে।
