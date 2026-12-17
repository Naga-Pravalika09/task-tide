# TaskTide — Track B (AI-assisted)

A React + TypeScript task tracker built on the GoREST v3 API with Mantine, CSS Modules, React Router, TanStack Query, and Zustand.

## Scope

Mandatory Tasks slice:
- Token login and logout with query cache clearing
- Tasks list with URL-based filters, debounced search, cursor pagination, and browser-calculated Overdue count
- Create, edit, and delete tasks with manual form validation and field-level 422 errors
- Optimistic status dropdown updates with rollback on failure
- Protected routes, 404, loading/error/empty states, and deployment

## Submission checklist

- [ ] Add a screenshot of the running Tasks page (for example, `docs/tasks-screenshot.png`).
- [ ] Add the deployed Vercel URL: <!-- Fill in after deployment. -->
- [ ] Answer these required questions in your own words:
  1. Which files in `dist/` are the lazy-loaded pages, and how big are they?
  2. Why is `@tanstack/react-query-devtools` a `devDependency`?
  3. What does the built `index.html` contain, and how does the browser find the code for `/board`?

## Deploying to Vercel

1. Push this repository to GitHub, including `package-lock.json`.
2. In Vercel, import the GitHub repository. Keep the detected Vite defaults: build command `npm run build`, output directory `dist`.
3. No GoREST token environment variable is needed. The app asks for the token at sign-in and keeps it in the browser session.
4. Deploy, then verify the login page, a protected task URL after signing in, refresh on a nested URL, and the logout flow.
5. Add the deployment URL and a screenshot above. Do not add a token to the README or repository.
