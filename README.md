# Prayer Times

A small React app that shows daily prayer times for a chosen country and city. The interface is in Arabic.

Live demo: https://prayer-olive.vercel.app

![Arabic Prayer Times screen with the country set to Egypt and Cairo selected](docs/cairo-prayer-times.png)

*Actual browser capture. The times shown are for the date and city in the image.*

## Features

- Prayer times for the selected city (default: Cairo, Egypt)
- Country and city selection
- Loading state while the times are fetched

Data comes from the [Aladhan API](https://aladhan.com/prayer-times-api).

## Tech stack

React 19, Vite. No API key or local backend is needed.

## Run locally

Use Node.js 20.19+ or 22.12+ and an internet connection for the Aladhan API.

```bash
git clone https://github.com/mahmoudYousssef/prayer-react.js.git
cd prayer-react.js
npm ci
npm run dev
```

Open the URL Vite prints (usually http://localhost:5173). Build with `npm run build`.

## Architecture decisions

- The UI keeps a fixed list of supported countries and cities. Changing country selects its first city, keeping the next request valid.
- The browser calls Aladhan's `timingsByCity` endpoint when city or country changes. The API supplies the displayed date and timings using calculation method 5.
- `App.jsx` handles the selection and fetch; `Prayer.jsx` renders a reusable name-and-time row. With no result, the UI shows dashes instead of inventing a time.

## Folder structure

```
src/
  App.jsx               page, data fetching, city selection
  component/Prayer.jsx  one prayer name and time
  main.jsx
```
