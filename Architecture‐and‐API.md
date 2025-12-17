Wiki: 03-Architecture-and-API

Target: GitHub Wiki page — 03-Architecture-and-API

Markdown:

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

3.2 DB Schema (Prisma)

Canonical schema (dev = SQLite, prod = Postgres):

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "sqlite" // change to "postgresql" in production
  url      = env("DATABASE_URL")
}

enum Role {
  STUDENT
  EXPERT
  ADMIN
}

enum SenderRole {
  STUDENT
  AI
  EXPERT
  SYSTEM
}

enum TicketStatus {
  REQUESTED
  ASSIGNED
  IN_REVIEW
  VERIFIED
  CLOSED
}

enum ConversationStatus {
  ACTIVE
  CLOSED
}

model User {
  id        String   @id @default(cuid())
  name      String?
  email     String   @unique
  role      Role     @default(STUDENT)

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  conversations    Conversation[]    @relation("StudentConversations")
  ticketsAsStudent EmergencyTicket[] @relation("StudentTickets")
  ticketsAsExpert  EmergencyTicket[] @relation("ExpertTickets")
  notes            Note[]
  messages         Message[]
}

model Conversation {
  id        String   @id @default(cuid())
  studentId String
  status    ConversationStatus @default(ACTIVE)

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  student  User       @relation("StudentConversations", fields: [studentId], references: [id], onDelete: Cascade)
  messages Message[]
  ticket   EmergencyTicket?

  @@index([studentId, updatedAt])
}

model Message {
  id             String     @id @default(cuid())
  conversationId String
  senderRole     SenderRole
  senderId       String?
  text           String
  attachmentUrl  String?

  createdAt      DateTime   @default(now())

  conversation   Conversation @relation(fields: [conversationId], references: [id], onDelete: Cascade)
  sender         User?        @relation(fields: [senderId], references: [id], onDelete: SetNull)

  @@index([conversationId, createdAt])
}

model EmergencyTicket {
  id             String       @id @default(cuid())
  conversationId String       @unique
  studentId      String
  expertId       String?

  status         TicketStatus @default(REQUESTED)

  createdAt      DateTime     @default(now())
  updatedAt      DateTime     @updatedAt
  verifiedAt     DateTime?

  conversation Conversation @relation(fields: [conversationId], references: [id], onDelete: Cascade)
  student      User        @relation("StudentTickets", fields: [studentId], references: [id], onDelete: Cascade)
  expert       User?       @relation("ExpertTickets", fields: [expertId], references: [id], onDelete: SetNull)

  @@index([studentId, updatedAt])
  @@index([expertId, status, updatedAt])
}

model Note {
  id             String   @id @default(cuid())
  studentId      String
  title          String?
  content        String
  conversationId String?

  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt

  student User @relation(fields: [studentId], references: [id], onDelete: Cascade)

  @@index([studentId, updatedAt])
  @@index([conversationId])
}

model Resource {
  id          String   @id @default(cuid())
  title       String
  description String?
  url         String?

  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}

3.3 API List (Logical Operations + Suggested Routes)

Auth / User

auth.login → POST /api/auth/login
auth.logout → POST /api/auth/logout
auth.me → GET /api/auth/me
users.getMe → GET /api/users/me

Conversations & Messages & AI

conversations.create → POST /api/conversations
conversations.get → GET /api/conversations/[id]
messages.list → GET /api/conversations/[id]/messages
messages.send → POST /api/conversations/[id]/messages
ai.generateReply → POST /api/assistant

Calls LLM + writes AI Message

Emergency Tickets

tickets.create → POST /api/tickets
tickets.get → GET /api/tickets/[id]
tickets.listMy → GET /api/tickets/my (student)
tickets.inbox → GET /api/tickets/inbox (expert)
tickets.assignToMe → POST /api/tickets/[id]/assign
tickets.setInReview → POST /api/tickets/[id]/in-review
tickets.verify → POST /api/tickets/[id]/verify
tickets.close → POST /api/tickets/[id]/close

Expert Messaging

experts.sendMessage → POST /api/experts/tickets/[id]/messages

Adds EXPERT Message in the linked conversation

Notes

notes.createFromConversation → POST /api/notes/from-conversation
notes.listMy → GET /api/notes/my
notes.get → GET /api/notes/[id]
notes.update → PATCH /api/notes/[id]
notes.delete → DELETE /api/notes/[id]

Resources

resources.list → GET /api/resources
resources.get → GET /api/resources/[id]

3.4 State Logic (High-level)

Server state:

Conversations, messages, tickets, notes, resources → Prisma + DB
All mutations go through the API routes above

Client state (MVP):

Local React useState for message list in the assistant view (can be hydrated from messages.list)
Simple optimistic update for new messages
Emergency escalation button triggers API, then UI refresh (re-fetch tickets or use returned payload)

Auth state:

Session via NextAuth (or similar)
Each API checks session.user.role (STUDENT / EXPERT / ADMIN)

Error handling (MVP):

API routes return clear error messages
UI shows toast (sonner) for failure (e.g., ticket creation failed)


---