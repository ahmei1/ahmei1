<!-- If you're reading the raw source: hi 👋  GET /ahmed → 200 OK -->

<div align="center">
  <img src="assets/hero.svg" alt="Ahmed Abdelrahman, Full-Stack Developer. A request travels from browser to API to database and back." width="100%"/>

  <br/>

  <a href="https://portfolio-seven-rust-10.vercel.app">portfolio</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/ahmed-abdelrahman-8ba7b9389/">linkedin</a> &nbsp;·&nbsp;
  <a href="mailto:se.ahmed1010@gmail.com">email</a> &nbsp;·&nbsp;
  <a href="https://twitter.com/ahmei_1">x / twitter</a>
</div>

<br/>

> **This README is an API.** Every section below is an endpoint. Scroll to make requests. 🚀

---

## `GET /about`

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "name": "Ahmed Abdelrahman",
  "role": "Full-Stack Developer",
  "base": "Kigali, Rwanda",
  "studying": "BSc Software Engineering @ UNILAK (graduating Oct 2027)",
  "speaks": ["Arabic", "English"],
  "superpower": "taking an idea from user problem -> UI -> API -> database",
  "obsessions": ["loading states", "empty states", "error states", "things that actually ship"],
  "works_with_ai": "My AI copilot is a fast research partner and decision sounding board. I make the calls.",
  "currently": [
    "building GraSyn, a workspace for small software teams",
    "levelling up React + TypeScript + Next.js"
  ],
  "trophies": 2,
  "status": "open to work"
}
```

---

## `GET /stack`

<div align="center">
  <img src="assets/stack.svg" alt="Network waterfall of my stack: ui, state, realtime, api, db and ai" width="100%"/>
</div>

<sub>Also in the toolbox: JavaScript (ES6+), SQL, Python, Java, Git, GitHub, Vite, Postman, Vercel, Linux.</sub>

---

## `GET /projects`

### 🧩 GraSyn &nbsp;`200 OK · in active development`

*One workspace for small software teams, so tasks, chat, meetings and code stop living in four different tabs.*

- Tasks, discussion, meeting records and a linked GitHub code tab, all in one place
- Drag-and-drop Kanban with **live** updates, comments and presence over Socket.IO
- Every screen designed with loading, empty, error and success states
- I built the React app against a documented NestJS + Prisma + PostgreSQL API contract

`React` `Vite` `Tailwind` `TanStack Query` `Socket.IO` `dnd-kit` · [repo →](https://github.com/ahmei1/Grasyn)

### 🤟 SignBridge AI &nbsp;`🏆 Top 5 · GDG × Google DeepMind`

*A two-way communicator for Deaf and hearing people, built for African language context.*

- Sign → text **on-device** with MediaPipe, so video never leaves the browser and no GPU is needed
- Speech → text for hearing users, then Gemini cleans up grammar and outputs bilingual text
- I built the user-facing experience and the live two-way demo flow

`MediaPipe` `JavaScript` `FastAPI` `WebSockets` `Gemini` `Web Speech API`

### 🚨 Ijwi &nbsp;`🥉 3rd place · Cursor Kigali`

*Citizen and emergency reporting for Rwanda.*

- Report with camera capture, location and authentication
- I built the citizen-facing frontend in a team of 5, scoped tightly enough to demo in one sitting

`React` `TypeScript` `Vite` `Express` `PostgreSQL`

### 📝 Assignment Hub &nbsp;`503 · backend napping 😴`

*Assignment create / submit / track for lecturers and students. Solo, full-stack.*

- Role-based dashboards, JWT auth, Prisma + PostgreSQL schema
- [Frontend is live](https://assignment-hub-ten.vercel.app). The API is paused because I'm not paying for backend hosting right now (student budget, sorry!)

`React` `Tailwind` `Express` `Prisma` `PostgreSQL` `JWT`

### 📊 Academic Marks & Claims &nbsp;`503 · learning project`

*Replacing the paper-and-queue process for mark review and disputes at university.*

- Student portal (view marks, submit claims) + lecturer dashboard (publish marks, respond to claims)
- Built on Supabase Auth + PostgreSQL. Backend is currently offline, and it was never a production campus product

`React` `Tailwind` `Supabase` · [repo →](https://github.com/ahmei1/Academic-Marks-Claims-System)

---

## `GET /trophies`

| | Event | Project | Result |
|:-:|:--|:--|:--|
| 🏆 | GDG × Google DeepMind Frontier Hackathon · 28 Jul 2026 | SignBridge AI | **Top 5** |
| 🥉 | Cursor Kigali Hackathon · 6 Jul 2026 | Ijwi | **3rd place** |

---

## `GET /how-i-work`

```mermaid
sequenceDiagram
    participant U as Real user
    participant A as Ahmed
    participant C as AI copilot
    participant P as Production
    U->>A: this process is painful
    A->>A: scope it small
    A->>C: research the options, trade-offs, prior art
    C-->>A: fast findings + pros and cons
    A->>C: stress-test my plan
    C-->>A: risks, edge cases, alternatives
    Note over A,C: The copilot advises. Ahmed decides.
    A->>A: decide, design, build
    A->>P: ship it
    P-->>U: problem solved
```

---

## `GET /learning`

- 🎓 **BSc Software Engineering**, UNILAK (Sep 2024 → Oct 2027)
- ⚛️ The Ultimate React Course 2025, Udemy (Jul 2026)
- 🟨 The Complete JavaScript Course 2025, Udemy (Feb 2026)
- 🌍 ALX Frontend Development Program (Nov 2025)
- 🌍 ALX Professional Foundations Program (Jun 2025)
- 🧱 Introduction to Front-End Development, Meta / Coursera (Apr 2025)

---

## `POST /hire-me`

```http
POST /hire-me HTTP/1.1
Host: kigali.rw
Content-Type: application/json

{
  "role": "software engineering intern",
  "mode": "remote (happy to relocate)",
  "hours_per_week": "30-45",
  "start": "immediately",
  "full_time_from": "October 2027",
  "email": "se.ahmed1010@gmail.com"
}
```

```http
HTTP/1.1 201 Created
Location: /ahmed/your-team
```

<div align="center">

**Got a messy real-world problem and a team that needs someone who can build the whole thing?**
**[Send the request → se.ahmed1010@gmail.com](mailto:se.ahmed1010@gmail.com)**

<sub><i>"Great software is built by solving real problems, one step at a time."</i></sub>

</div>
