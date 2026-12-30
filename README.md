# React Drag and Drop Dashboard

React dashboard for dragging blocks between private and public sections, saved per user in local storage.

## Features

- Sign in with one of two demo users
- Drag blocks between the private and public sections
- Changes are kept in the browser's local storage and restored at the next login

## Demo users

| Email | Starts with |
|---|---|
| `user_a@system.com` | Dom Private 1 and 2, plus public blocks |
| `user_b@system.com` | Dom Private 3 and 4, plus public blocks |

There is no password. The login only selects a demo user and is not real authentication.

## Tech stack

React (Create React App), CSS, browser local storage

## Getting started

You need [Node.js](https://nodejs.org/) with npm or Yarn.

```bash
git clone <repository-url>
cd <repository-folder>
npm install
npm start
```

The app opens at http://localhost:3000.

| Command | What it does |
|---|---|
| `npm start` | Runs the app in development mode |
| `npm test` | Runs the test runner |
| `npm run build` | Creates a production build in `build/` |

## Project structure

```text
src/
├── App.js
├── login/Login.js                       # Demo login
└── dashboard/
    ├── index.js                         # Loads each user's blocks
    └── PublicPrivateSection.js          # Private and public sections
```
