# EduRescue – Portable Project Memory (Repo Wiki)

This document is the **Portable Project Memory System** for EduRescue.  
যেকোনো নতুন ChatGPT / AI সহকারীকে শুধু এই ডকটি দেখালেই প্রজেক্টের full context পেয়ে যাবে।

---

## Section 03: Architecture

### 3.1 Route Structure (Next.js 14 – App Router)

```txt
app/
  (auth)/
    login/page.tsx          -> /login
    register/page.tsx       -> /register

  (student)/
    student/
      layout.tsx            -> shared layout for all /student routes
      assistant/page.tsx    -> /student/assistant
      emergency/page.tsx    -> /student/emergency
      notes/page.tsx        -> /student/notes
      resources/page.tsx    -> /student/resources
      dashboard/page.tsx    -> /student/dashboard
      conversations/[id]/page.tsx -> /student/conversations/:id

  (expert)/
    expert/
      layout.tsx            -> shared layout for all /expert routes
      inbox/page.tsx        -> /expert/inbox
      conversations/[id]/page.tsx -> /expert/conversations/:id

  api/
    ... (see API list below)
