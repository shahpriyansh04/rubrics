# Rubrics

A grading tool for college lab work. Teachers mark experiments, assignments and mini projects against a rubric, and download each student's rubric sheet as a Word document.

**[Demo](https://rubrics-one.vercel.app)**

## What it does

- **Classes:** teachers create a class with its course code and course outcomes, and students join it.
- **Student import:** add a whole class from a CSV or Excel file. The app suggests which column holds the SAP ID.
- **Rubrics:** seven default criteria, such as knowledge, demonstration and strategy, add up to 25 marks. Each class can change them.
- **Grading:** save marks as a draft, then submit. Submitted marks are locked.
- **Rubric sheet:** fills a Word template with the student's details, course outcomes, scores and totals.
- **Roles:** admin, teacher and student, with access checked by the API.

## Built with

| Part | Technology |
|---|---|
| [`frontend/`](frontend) | Next.js, TypeScript, NextAuth, Tailwind CSS |
| [`backend/`](backend) | Express, MongoDB, JWT, Docxtemplater |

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
