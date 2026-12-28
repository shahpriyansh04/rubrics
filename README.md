# Rubrics

A grading tool for college lab work. Teachers mark experiments, assignments and mini projects against a rubric, and download each student's rubric sheet as a Word document.

`Next.js` `React` `TypeScript` `Tailwind CSS` `Radix UI` `NextAuth` `Node.js` `Express` `MongoDB` `Mongoose` `JWT` `Docxtemplater` `SheetJS` `PapaParse`

**[Demo](https://rubrics-one.vercel.app)**

![Marking a student](docs/screenshots/grade.webp)

[What was built](#what-was-built) · [Tech stack and why](#tech-stack-and-why) · [Decisions](#decisions-worth-explaining) · [Limits](#limits) · [Run it](#run-it-locally)

## The problem

Every lab experiment is marked on several criteria, and the college needs a filled-in rubric sheet for each student. By hand, that means copying the same names, course outcomes and totals again and again. Here a teacher enters the marks once and the sheet is generated.

## What was built

```mermaid
flowchart LR
  T[Teacher or student] --> F[Next.js app]
  F --> A[Express API]
  A --> R{Role and class owner?}
  R --> D[(MongoDB)]
  A --> W[Word template] --> X[Rubric sheet]
```

![A class with its grading criteria](docs/screenshots/class.webp)

- **Classes.** A teacher creates a class with its course code and outcomes, each with a Bloom's level. Students join with a code.
- **Student import.** Upload a CSV or Excel file. The app guesses which column holds the SAP ID, and the teacher confirms.
- **Criteria.** There are seven to start with, such as knowledge, demonstration and strategy. Each class can change them, but the enabled ones must add up to exactly 25.
- **Work items.** Experiments, assignments and mini projects are columns, each linked to a course outcome.
- **Grading.** Marks are saved as a draft, then submitted. Submitted marks are locked.
- **Rubric sheet.** One click fills a Word template with the student's details, outcomes, marks and totals.

## Tech stack and why

| Technology | What it does here | Why it fits |
|---|---|---|
| **Next.js, TypeScript** | Teacher and student screens | Middleware can turn away signed-out visitors before a page loads. Types keep the nested class and marks data consistent |
| **NextAuth** | Sign-in session | Wraps the API's own login, so the browser session and the API share one token |
| **Express** | API and all rules | Marks need one place that decides who may change what |
| **MongoDB, Mongoose** | Users, classes, grades | A class naturally contains its criteria, columns and outcomes, which fits one document. Mongoose adds the checks |
| **JWT, bcrypt** | Accounts and roles | Each request carries its user, and passwords are stored as hashes |
| **PapaParse, SheetJS** | Read CSV and Excel | Colleges already keep class lists in spreadsheets |
| **Docxtemplater** | Creates the Word sheet | The layout stays in a Word file, so staff can change it without touching code |
| **Tailwind CSS, Radix UI** | Interface | Accessible dialogs and menus without building them from nothing |

## Decisions worth explaining

- **Rules live in the API.** The screen also checks totals, but only for quick feedback. The API checks the role, that the teacher owns the class, and that criteria add up to 25.
- **Draft, then lock.** Teachers can mark over several days, and a submitted mark can't change by accident.
- **Word instead of PDF.** Teachers can still correct or sign the sheet.
- **Guess, then ask.** Spreadsheets name their columns differently. A suggested match saves time, and confirming it avoids a wrong import.

## Limits

- Submitted marks can't be reopened in the app.
- Removing a student from a class also deletes their marks.
- The total of 25 is fixed.

## Run it locally

Create `backend/.env`:

```sh
PORT=5002
MONGODB_URI=mongodb://localhost:27017/rubrics
JWT_SECRET=change-me
```

Create `frontend/.env.local`:

```sh
NEXT_PUBLIC_API_URL=http://localhost:5002/api
NEXTAUTH_SECRET=change-me-too
```

Start each part in its own terminal:

```sh
cd backend
npm install
npm run dev
```

```sh
cd frontend
npm install
npm run dev
```

Open http://localhost:3000.
