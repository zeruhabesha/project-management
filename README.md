# Project Management System

A web app for tracking projects, their items and deadlines, with reports and user accounts.

## Features

- Projects and items with status tracking
- Reports and dashboard
- User accounts
- Email alerts for deadlines

## Built with

React, TypeScript, Vite, Redux Toolkit, Tailwind CSS, Express, PostgreSQL

## Getting started

You need Node.js 18 or later and PostgreSQL. Create an empty database, then set these variables in `.env`:

| Variable | What it is for |
| --- | --- |
| `DB_HOST, DB_PORT` | Database address |
| `DB_NAME, DB_USER, DB_PASSWORD` | Database name and login |
| `JWT_SECRET` | Secret for signing login tokens. Always set your own long random value. |
| `PORT` | API port (default 5000) |
| `CLIENT_URL` | Address of the front end |
| `VITE_API_URL` | Address of the API, for the front end |
| `SMTP_HOST, SMTP_PORT, SMTP_USER, SMTP_PASS, SMTP_FROM` | Email settings for alerts |

```bash
git clone https://github.com/zeruhabesha/project-management.git
cd project-management
npm install
npm run dev
```

`npm run dev` starts the API and the front end together. The API creates its tables the first time it connects.

## Project structure

| Path | Contents |
| --- | --- |
| `src/pages/` | App pages |
| `src/store/` | Redux store |
| `server/routes/` | API routes |
| `server/services/` | Alert service |
