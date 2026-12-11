# VJTHC Memory Lane — Vercel-ready source

This is the corrected separated-file React + TypeScript + Tailwind CSS project.

## Run locally
1. Install Node.js 18 or newer.
2. Open this folder in VS Code.
3. Run `npm install`.
4. Run `npm run dev` and open the localhost URL printed by Vite.
5. Before deploying, run `npm run build` and confirm it completes successfully.

## Deploy to Vercel
1. Push the project to a GitHub repository.
2. Import that repository in Vercel.
3. Use these settings:
   - Framework: Vite
   - Build command: `npm run build`
   - Output directory: `dist`
   - Install command: `npm install`

`vercel.json` is included with the Vite deployment settings.

## Folder structure
- `src/pages/` — Home, Timeline, Gallery, Challenges, Games.
- `src/components/` — reusable page components.
- `src/games/` — quiz runner and game questions.
- `src/data/` — timeline, gallery data, and shared types.
- `src/App.tsx` — navigation and shared app state.
- `src/index.css` — Tailwind directives and custom styling.

Timeline and gallery content are sample placeholders. Replace them with approved VJTHC records and photos before public launch. Scores are currently held in browser memory for the active session; persistent accounts and leaderboards need a backend.
