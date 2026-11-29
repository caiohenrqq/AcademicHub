<div align="center">

# AcademicHub

**Real-time discussion topics for university communities: open a topic, and everyone in it chats live.**

An Ionic + React app on Firebase, usable in the browser on desktop and mobile.

[![demo](https://img.shields.io/website?url=https%3A%2F%2Facademichub-eight.vercel.app&label=demo)](https://academichub-eight.vercel.app)
[![ionic](https://img.shields.io/badge/ionic-8%20%2B%20react-3880ff)](https://ionicframework.com/)
[![firebase](https://img.shields.io/badge/firebase-firestore%20%2B%20auth-ffca28)](https://firebase.google.com/)
[![typescript](https://img.shields.io/badge/typescript-vite-3178c6)](https://vitejs.dev/)
[![license](https://img.shields.io/github/license/caiohenrqq/AcademicHub)](LICENSE)

<img src="ezgif-2-abf7c02719.gif" alt="Signing in with Google, creating a topic and searching topics" width="420">
<img src="ezgif-2-9778ac5870.gif" alt="Chatting inside a topic in real time" width="420">

</div>

## Why

AcademicHub was built for study groups and academic communities: instead of one long group chat, every subject or question gets its own topic, with its own live chat that anyone in the community can find and join.

## Features

- **Topics:** create a topic, browse them with their latest message, or search them by name.
- **Live chat:** messages appear for everyone in the topic as soon as they're sent, through Firestore listeners.
- **Google sign-in:** one click with Firebase Authentication, and every page past the login is protected.
- **Mobile-first UI:** Ionic components, so it feels like an app on a phone browser too.

## Requirements

- Node.js and npm
- A Firebase project with Firestore and Google sign-in enabled

## Quick start

```sh
git clone https://github.com/caiohenrqq/AcademicHub.git
cd AcademicHub
npm install
```

Create a `.env` file with your Firebase web app's config:

```sh
VITE_FIREBASE_API_KEY=...
VITE_FIREBASE_AUTH_DOMAIN=...
VITE_FIREBASE_PROJECT_ID=...
VITE_FIREBASE_STORAGE_BUCKET=...
VITE_FIREBASE_MESSAGING_SENDER_ID=...
VITE_FIREBASE_APP_ID=...
```

Then start it:

```sh
npm run dev
```

## Usage

| Command | What it does |
|---|---|
| `npm run dev` | Starts the Vite dev server |
| `npm run build` | Type-checks and builds for production |
| `npm run preview` | Serves the production build |
| `npm run test.unit` | Unit tests with Vitest |
| `npm run test.e2e` | End-to-end tests with Cypress |
| `npm run lint` | Runs ESLint |

## How it works

```text
src/
├── firebase.tsx         Firebase app, Firestore and Auth from the VITE_ variables
├── UserContext.tsx      signed-in user and Google login
├── ProtectedRoute.tsx   sends signed-out users to the login page
└── pages/
    ├── Login.tsx        Google sign-in
    ├── Topicos.tsx      topic list and creation
    ├── SearchBar.tsx    topic search
    └── Chat.tsx         a topic's live chat
```

Firestore holds a `topics` collection, and each topic keeps its messages in a `topics/{id}/messages` subcollection. The chat subscribes to that subcollection ordered by timestamp, so new messages arrive without polling or a server of its own.

## License

[MIT](LICENSE)
