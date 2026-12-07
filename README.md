# Learn Lingo

A booking app for online language tutors: browse teachers, expand a card for reviews and levels, save favourites and request a trial lesson.

**[Live demo](https://nataliamahera.github.io/Learn-Lingo/)**

![Learn Lingo screenshot](docs/screenshot.jpg)

## Features

- Teacher catalogue loaded from Firebase Realtime Database, four cards at a time
- Expandable cards with reviews, lesson info and student levels
- Sign-up and log-in with Firebase Authentication
- Favourites page available only to signed-in users, kept between visits
- Trial-lesson booking form with validation

## Stack

React 18 · Vite · Redux Toolkit · redux-persist · React Router · Firebase Auth · Firebase Realtime Database · Formik · Yup · Tailwind CSS

## How it works

- **Cursor pagination.** "Load more" queries the database with `orderByKey` and `startAfter(lastKey)`, so each page fetches only the next four teachers instead of the whole list.
- **Auth state in Redux.** `onAuthStateChanged` syncs the Firebase session into the store, and a `PrivateRoutes` wrapper guards the favourites page.
- **Forms.** Formik with Yup schemas for log-in, sign-up and booking.
- **Delivery.** A GitHub Actions workflow builds the app with Firebase config from repository secrets and deploys it to GitHub Pages; Husky and lint-staged run ESLint and Prettier before each commit.

## Run locally

```bash
git clone https://github.com/NataliaMahera/Learn-Lingo.git
cd Learn-Lingo
npm install
cp .env.example .env   # fill in your Firebase project config
npm run dev
```

Seed the Realtime Database by importing [`data/teachers.json`](data/teachers.json) (Realtime Database → ⋮ → Import JSON).
