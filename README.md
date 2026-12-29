# MERN Auth Demo

A full stack app with sign up, login and a course dashboard. It shows session-based login with Passport.js from the form to the database.

![MERN Auth Demo screenshot](screenshot.png)

## Features

- Sign up, login and logout with sessions
- Passwords are hashed with bcrypt and never sent to the browser
- Dashboard with course cards and a detail page
- Clear error messages on the login and sign up forms

## Tech stack

React, Vite, Tailwind CSS, Node.js, Express, MongoDB, Mongoose, Passport.js

## Run it

You need Node.js and MongoDB. In both folders, copy `.env.example` to `.env` and fill in the values.

Backend:

```bash
cd backend
npm install
npm start
```

Frontend, in a second terminal:

```bash
cd frontend
npm install
npm run dev
```

## API

| Method | Route | What it does |
|---|---|---|
| POST | `/api/auth/register` | Create an account |
| POST | `/api/auth/login` | Log in |
| GET | `/api/auth/logout` | Log out |
| GET | `/api/auth/user` | Current user |
| POST | `/api/auth/program-card` | All courses |
| POST | `/api/auth/program-card/:id` | One course |
