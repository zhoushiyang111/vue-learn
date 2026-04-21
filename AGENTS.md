# AGENTS.md

## Commands
- `npm run dev` - Start Vite dev server with HMR
- `npm run build` - Build for production
- `npm run preview` - Preview production build

## Project Structure
- Entry: `src/main.js` → mounts to `#app` in `index.html`
- Router: `src/router/index.js`
- Views: `src/views/` (HomeView, AboutView)
- Components: `src/components/`
- `@` alias maps to `src/`

## Notes
- This is a Vue 3 learning project (no tests, no linting)
- Uses vue-router for SPA routing
- Vue DevTools plugin enabled in dev mode