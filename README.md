# 💪 Calisthenics Counter

A mobile-friendly web app built with Svelte to track your calisthenics workout progress. Counters are automatically saved to your device's local storage.

## Features

- ✅ Split by month (1–4, 5–8, 9–12), then by body part within each month
- ✅ "Finish Set" button per exercise, with pips that fill as you go
- ✅ Video tutorial link on every exercise
- ✅ Live progress bar for the whole month
- ✅ Persistent local storage — counters are saved automatically per month
- ✅ Mobile-first design, light and dark mode

## Setup

### Prerequisites
- Node.js (v18 or higher)
- npm

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser to `http://localhost:5173`

## Usage

- **Pick your month** with the segmented control at the top
- **Finish Set**: tap after completing a set — it caps at the prescribed number and turns to "Done"
- **Undo**: tap the `−` button if you tapped by mistake
- **Reset Month**: clears just the month you're viewing
- **Automatic Saving**: counters are saved to local storage as you go

## Building for Production

```bash
npm run build
```

The optimized build will be in the `dist/` directory.

## Accessing on Mobile

1. From the same network, find your computer's IP address
2. On your phone, visit `http://<your-ip>:5173`
3. Alternatively, build and deploy to a web server (Vercel, Netlify, GitHub Pages, etc.)

## Tech Stack

- **Svelte 4** - Reactive UI framework
- **Vite** - Fast build tool
- **Nunito Variable** - bundled locally, the single typeface used throughout
- **Local Storage API** - Persistent data storage

## Project Structure

```
src/
├── App.svelte                # Program data, month tabs, progress, storage
├── lib/
│   ├── MonthSection.svelte   # One month, split into body-part groups
│   └── ExerciseCard.svelte   # Exercise card with set pips + Finish Set
└── main.js                   # Entry point
```

---

Built with 💜 for your fitness journey
