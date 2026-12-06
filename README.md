# Prayer Times

A small React app that shows daily prayer times for a chosen country and city. The interface is in Arabic.

Live demo: https://prayer-olive.vercel.app

## Features

- Prayer times for the selected city (default: Cairo, Egypt)
- Country and city selection
- Loading state while the times are fetched

Data comes from the [Aladhan API](https://aladhan.com/prayer-times-api).

## Tech stack

React 19, Vite.

## Run locally

```bash
git clone https://github.com/mahmoudYousssef/prayer-react.js.git
cd prayer-react.js
npm install
npm run dev
```

Open the URL Vite prints (usually http://localhost:5173). Build with `npm run build`.

## Folder structure

```
src/
  App.jsx               page, data fetching, city selection
  component/Prayer.jsx  one prayer name and time
  main.jsx
```
