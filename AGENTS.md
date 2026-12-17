# jeromes — guide for coding assistants

React front end (Create React App) for a customer list, with an Express back end on port 5000. The repository holds the front end in `frontend/`; the back end is referenced as a git submodule entry but is not present in this checkout. The `frontend/README.md` is the stock Create React App guide.

## Where is what

| Path | Role |
|---|---|
| `frontend/src/index.js` | React entry point |
| `frontend/src/App.js` | root component: header and the `Customers` list |
| `frontend/src/components/customers.js` | fetches and edits customers via `/api/customers` and `/api/customers/:id` |
| `frontend/src/components/button.js` | shared button component |
| `frontend/src/App.test.js` | the only test: renders `App` without crashing |
| `frontend/package.json` | scripts (`react-scripts`) and the dev proxy to `http://localhost:5000` |
| `backend` | gitlink (`160000`) with no `.gitmodules` file; its content is not in this repository |

## Checking a change

Run from `frontend/`:

```bash
npm test      # react-scripts test --env=jsdom ; runs App.test.js
npm run build # react-scripts build
npm start     # dev server on port 3000, proxies /api to localhost:5000
```

- The customer list needs the back end on port 5000 to show data. Without it, say the UI was not checked against live data.
- `npm test` is the only automated check. It runs once, without watch mode.

## Project rules

- Work in `frontend/` unless the task is explicitly about the back end.
- Do not change the `backend` gitlink from a front-end task.
- Code and comments are in English, as in the existing sources.
