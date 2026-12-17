# TaskTide — Report (Track B)

## Part 1 — Written by me (the intern)

### My plan
<!-- How I planned the project with AI before writing code: the breakdown, the order, the structure. -->

### Step by step
<!-- Each main step, the prompts I used, what I kept or changed, and why. -->

### Hiccups and breakages
<!-- What broke, how I found it, how I fixed it. -->

### What I learned

## Part 2 — Agent log (written by Jarvis, do not edit)

### Trap register

| Trap | File | Planted | Found | Intern's explanation |
| --- | --- | --- | --- | --- |
| T1 | src/api/tasks.ts | Session 6 | Yes, session 8 | "the queryKey is ['tasks'] and does not include the active filters. This causes different filter combinations to share the same cache, resulting in stale task data even when the URL changes." |
| T2 | src/pages/TaskForm/TaskFormPage.tsx | Session 12 | Yes, session 13 | "The catch block uses setFormError(detailMessage) for all API errors instead of mapping 422 error pointers to their corresponding form fields." |
| T3 | src/api/useTaskStatusMutation.ts | Session 14 | Yes, session 15 | "Although onMutate snapshots and returns previousTaskLists, onError only displays an error notification and does not restore the cached data." |

### Sessions

#### Session 1 — 2026-12-16

**1. Setup**
- **Intern asked:** "I've added both PDFs to the docs folder. Please read them completely along with AGENTS.md and confirm once done. The Tasks-only plan looks good. You can start Phase 1 (Base Setup)."
- **Intern's plan:** Agreed to the Tasks-only scope (Board, Dashboard, People deferred as bonus) and requested Phase 1 base setup before Phase 2 feature work.
- **What I did:** Read both PDFs in `docs/` (`Mini Project 3 — TaskTide.pdf` and `How to read a design.pdf`) and `AGENTS.md`. Scaffolded Vite + React + TypeScript at the repo root, installed Mantine (`core`, `hooks`, `dates`, `notifications`, `dayjs`, PostCSS), `react-router`, `@tanstack/react-query`, `@tanstack/react-query-devtools`, and `zustand`. Configured `postcss.config.cjs`, `src/theme.ts` (`tide` scale + Inter font in `index.html`), `MantineProvider` + `<Notifications />` + `QueryClientProvider` + `ReactQueryDevtools` in `src/main.tsx`. Created `src/` folder structure (`api/`, `components/`, `pages/`, `store/`, `hooks/`), built the base Mantine `AppShell` sidebar layout (`src/components/AppLayout.tsx` + `AppLayout.module.css`), updated `.gitignore` (`.env*`) and `README.md` (`Track B`), and verified `npm run build`, `npm run lint`, and `npm run dev` (HTTP 200).
- **Concepts:** Project scaffolding, Mantine theme/CSS variables, CSS Modules, provider composition (`QueryClientProvider`, `MantineProvider`).
- **Intern's decision:** pending Phase 1 review
- **Intern explained back:** n/a (setup phase, ungraded)
- **Questions they asked:** none yet
- **Evidence:** n/a (setup phase, ungraded)
- **Trap planted:** none (no traps during setup)

#### Session 2 — 2026-12-16

**1. Routes, protected routes, and 404**
- **Intern asked:** "Let's proceed with Phase 2, Step 1: Routes, protected routes, and 404."
- **Intern's plan:** Confirmed `<ProtectedRoute>` should check the session token before rendering protected pages, return `<Navigate to="/login" replace />` if missing, or render `<Outlet />` otherwise.
- **What I did:** Created `src/components/ProtectedRoute.tsx`, updated `src/components/AppLayout.tsx` to render `<Outlet />` and link the sidebar `Tasks` item to `/tasks`, added placeholder route pages (`LoginPage`, `TasksPage`, `TaskFormPage`, `NotFoundPage`), and wired `<BrowserRouter>` with `React.lazy` + `<Suspense>` in `src/App.tsx`. Verified `npm run build` and `npm run lint`.
- **Concepts:** React Router (`BrowserRouter`, `Routes`, `Route`, `Outlet`, `Navigate`), protected routes, code-splitting (`React.lazy` + `Suspense`), 404 fallback.
- **Intern's decision:** pending run and review
- **Intern explained back:** yes ("Returning Navigate during render prevents the protected page from mounting whereas useEffect runs after rendering which may briefly display the protected page. The replace property prevents the unauthorized URL from remaining as the current history entry.")
- **Questions they asked:** none
- **Evidence:** asked how `<ProtectedRoute>` blocks rendering and why `<Navigate to="/login" replace />` is better than redirecting in `useEffect`; answered that returning `Navigate` during render prevents mounting/flashing and `replace` avoids keeping the unauthorized URL in browser history (correct)
- **Trap planted:** none

#### Session 3 — 2026-12-16

**1. Auth store & logout (Step 2, part 1)**
- **Intern asked:** Answered Step 1 HTML question and proposed plan for Step 2 (Zustand + `sessionStorage`, API validation on login, `queryClient.clear()` on logout).
- **Intern's plan:** Store the GoREST token in Zustand and `sessionStorage`; validate it with an API request on login (and redirect—mentioned board page from brief, reminded scope is `/tasks`); on logout remove token from Zustand + `sessionStorage`, call `queryClient.clear()`, and redirect to `/login`.
- **What I did:** Created `src/store/useAuthStore.ts` (initializing `token` synchronously from `sessionStorage`), wired `ProtectedRoute.tsx` to read reactive Zustand state, and added the `Log out` button in `src/components/AppLayout.tsx` calling `clearToken()`, `queryClient.clear()`, and `navigate('/login', { replace: true })`. Verified `npm run build` and `npm run lint`.
- **Concepts:** Client state (Zustand), `sessionStorage` hydration, TanStack Query cache clearing (`queryClient.clear()`), semantic HTML links vs buttons.
- **Intern's decision:** pending run and review
- **Intern explained back:** yes ("calling querClient.clear() is necessary because removing the token does not remove previously fetched server data from the TanStack Query cache.")
- **Questions they asked:** none
- **Evidence:**
  - HTML question (from Step 1 `NotFoundPage.tsx`): asked why `"Back to tasks"` uses `<Link>` (`<a>`) instead of `<button>` with `navigate`; answered that it is a navigation operation so `<a>` is semantically correct, supports accessibility and standard browser link behavior without full page reload (correct)
  - TanStack Query question (Step 2): asked why `queryClient.clear()` is needed on logout; answered that removing the token does not remove previously fetched server data from the query cache (correct)
- **Trap planted:** none

#### Session 4 — 2026-12-16

**1. Login page & GoREST token validation (Step 2, part 2)**
- **Intern asked:** Explained why `useAuthStore` reads `sessionStorage` synchronously inside `readInitialToken()` instead of in `useEffect`.
- **Intern's plan:** Validate the pasted GoREST token with one API request on `/login`, save on success and redirect, or display a clear error on failure.
- **What I did:** Created `src/components/SurfaceCard.tsx` (reusable card component), `src/api/auth.ts` (`validateGoRestToken` against GoREST v3 with typed `TokenValidationError` for 401/403/429/network errors), and built `src/pages/Login/LoginPage.tsx` with a controlled `<form>` + `PasswordInput`, error display, loading state, and redirect to `from` or `/tasks`. Verified `npm run build` and `npm run lint`.
- **Concepts:** Controlled form inputs, async/await error handling, one-request token verification, reusable `children` card component.
- **Intern's decision:** pending run and review
- **Intern explained back:** yes ("Reading the token synchronously avoids unnecessary redirects, login page flickering and incorrect authentication state during refresh.")
- **Questions they asked:** none
- **Evidence:** asked why `useAuthStore` reads `sessionStorage` synchronously in `readInitialToken()` instead of in `useEffect`; answered that synchronous read ensures correct auth state before the first render, avoiding redirects and login flickering on refresh (correct)
- **Trap planted:** none

#### Session 5 — 2026-12-16

**1. API layer and types (Step 3)**
- **Intern asked:** Answered Step 2 HTML/JS `<form onSubmit>` question and Step 3 `fetch` `response.ok` question.
- **Intern's plan:** Confirmed building typed models and a shared `fetch` wrapper that manually throws on `!response.ok`.
- **What I did:** Verified live GoREST v3 JSON shapes (`id` UUID strings, `Page<T>` list envelope `{ data, meta }`, bare object for single resources), created `src/api/types.ts` (`Task`, `User`, `Page<T>`, error payload types), built `src/api/client.ts` (`apiFetch` with Bearer header, 204/empty-body handling, 401 auto-logout, and `ApiError` with 422 `pointer` → `fieldErrors` mapping), and refactored `src/api/auth.ts` and `LoginPage.tsx` onto `apiFetch` / `ApiError`. Verified `npm run build` and `npm run lint`.
- **Concepts:** Typed API layer (`no any`), `fetch` wrapper, Bearer auth header, `204 No Content`, RFC-style/422 pointer error mapping.
- **Intern's decision:** pending run and review
- **Intern explained back:** yes ("HTTP errors such as 401 or 422 are still valid responses received from the server, so fetch resolves its promise instead of throwing an error. Therefore, we manually check response.ok...")
- **Questions they asked:** none
- **Evidence:**
  - HTML/JS question (Step 2 `LoginPage.tsx`): asked why `<form onSubmit={handleSubmit}>` with `event.preventDefault()` is used instead of `onClick` on the button; answered that login is a form submission so `<form>` supports Enter-key submit, semantic HTML, and accessibility while `preventDefault()` prevents full page reload (correct)
  - JavaScript question (Step 3 `fetch` wrapper): asked why `if (!response.ok)` is needed instead of relying on `try/catch`; answered that `fetch` only rejects on network errors, whereas HTTP errors like 401/422 still resolve the promise (correct)
- **Trap planted:** none

#### Session 6 — 2026-12-16

**1. Tasks list data hooks & URL filters (Step 4, part 1)**
- **Intern asked:** Explained `skipUnauthorizedLogout: true` in `client.ts` and outlined Step 4 plan (URL filters, TanStack Query cache, derived Overdue count, filter-scoped `queryKey`).
- **Intern's plan:** Store filters in the URL to persist across refreshes, keep fetched tasks in TanStack Query cache, derive Overdue count from loaded tasks, and include filters in `queryKey` so changing filters fetches and caches correctly.
- **What I did:** Verified GoREST v3 filter/user query params, created `src/hooks/useDebounce.ts` (`useState` + `useEffect` timer cleanup) and `src/hooks/useTaskFilters.ts` (`useSearchParams`), and created `src/api/users.ts` (`useUsersQuery`) and `src/api/tasks.ts` (`fetchTasksPage` + `useTasksQuery` with `useInfiniteQuery`). Verified `npm run build` and `npm run lint`.
- **Concepts:** URL as state (`useSearchParams`), custom debounce hook, cursor pagination (`useInfiniteQuery`), query keys.
- **Intern's decision:** pending run and review
- **Intern explained back:** yes ("validateGoRestToken uses skipUnauthorizedLogout: true because the user is not authenticated yet... This separates login validation errors from session authentication failures.")
- **Questions they asked:** none
- **Evidence:**
  - JavaScript/API question (Step 3 `client.ts`): asked why `validateGoRestToken` passes `skipUnauthorizedLogout: true`; answered that the user isn't authenticated yet so a 401 should show an inline login error rather than triggering session logout (correct)
  - TanStack Query question (Step 4): asked where filters, tasks, and Overdue count live and why filters belong in `queryKey`; answered URL for filters, TanStack Query cache for tasks, derived calculation for Overdue count, and `queryKey` with filters for caching/refetching on filter change (correct)
- **Trap planted:** T1 in `src/api/tasks.ts`

#### Session 7 — 2026-12-16

**1. TasksPage UI, badges, and Overdue calculation (Step 4, part 2)**
- **Intern asked:** Explained why `useDebounce` clears the timer on cleanup and confirmed readiness for `TasksPage` UI.
- **Intern's plan:** Build `TasksPage` UI with URL-backed filters, debounced search, cursor pagination, and browser-calculated Overdue count.
- **What I did:** Created `src/utils/taskUtils.ts` (`isTaskOverdue`, `formatDueDate`, `getInitials`, status/priority labels), `src/components/StatusBadge.tsx` and `src/components/PriorityBadge.tsx` (with urgent alert icon), and built `src/pages/Tasks/TasksPage.tsx` + `TasksPage.module.css` using `SegmentedControl`, `TextInput`, `MultiSelect`, `Select`, `Table.ScrollContainer`, `"Load more"` button, `read_only` lock tooltip, derived `overdueCount`, and loading/error/empty states. Fixed `oxlint` `set-state-in-effect` warning and verified `npm run build` and `npm run lint`.
- **Concepts:** Derived data (`overdueCount`), accessible badges (text + icon + "Overdue" label), Mantine `Table.ScrollContainer` responsiveness, CSS Modules.
- **Intern's decision:** pending run and review
- **Intern explained back:** yes ("Without the cleanup function, every keystroke would create a timer without cancelling the previous one... Using clearTimeout() cancels the previous timer so that the search updates only after the user stops typing.")
- **Questions they asked:** none
- **Evidence:** JavaScript/React question (`useDebounce.ts`): asked what goes wrong if `clearTimeout` cleanup is omitted from `useEffect`; answered every keystroke would leave a timer running and trigger unnecessary API requests instead of waiting until typing stops (correct)
- **Trap planted:** none

#### Session 8 — 2026-12-16

**1. Trap T1 found & fixed (`src/api/tasks.ts`)**
- **Intern asked:** "I identified that the queryKey is ['tasks'] and does not include the active filters. This causes different filter combinations to share the same cache, resulting in stale task data even when the URL changes. I propose changing it to ['tasks', filters] so TanStack Query correctly handles each filter combination."
- **Intern's plan:** Change `queryKey` in `useTasksQuery` from `['tasks']` to `['tasks', filters]`.
- **What I did:** Confirmed Trap T1 was found and updated `src/api/tasks.ts` to use `queryKey: ['tasks', filters]`. Verified `npm run build` and `npm run lint`.
- **Concepts:** TanStack Query cache keys (`queryKey` scoping).
- **Intern's decision:** caught Trap T1 and proposed the exact fix
- **Intern explained back:** yes (explained that omitting filters causes different filter views to share the same cache entry and show stale data)
- **Questions they asked:** none
- **Evidence:**
  - CSS question (from Session 7 `TasksPage.module.css`): asked what `repeat(auto-fit, minmax(12rem, 1fr))` does and why `12rem` is used instead of `192px`; answered it builds a responsive auto-wrapping grid with a `12rem` minimum column width and `rem` scales with root font size for accessibility (correct)
  - Trap / reasoning catch: traced stale filtered data in `useTasksQuery` to `queryKey: ['tasks']` missing `filters` and proposed `['tasks', filters]` (correct)
- **Trap planted:** none

#### Session 9 — 2026-12-16

**1. Tasks & Sidebar Figma UI refinement**
- **Intern asked:** "The attached screenshot is the expected Figma design for the Tasks page. Compare it with our current implementation and refine the UI to match the Figma design as closely as possible without affecting existing functionality." (and approved the UI refinement plan, clarifying Dashboard, Board, and People will be implemented in later steps and Edit/Delete stay in Step 5).
- **Intern's plan:** Align `AppLayout` and `TasksPage` to the Figma screenshot (single bordered container, horizontal filter row, URL bar, compact table/badges/avatars, footer count + Load more, 375 px responsiveness) without altering API/query/auth/filter logic or reintroducing T1.
- **What I did:** Refined `src/components/AppLayout.tsx` + `AppLayout.module.css` (white main canvas, tide wave logo, neutral active nav pill, compact account box with icon-only logout), `src/components/SurfaceCard.tsx` (`noPadding` support), `src/components/StatusBadge.tsx`, `src/components/PriorityBadge.tsx`, `src/utils/taskUtils.ts` (`MMM D` formatting for current year), and `src/pages/Tasks/TasksPage.tsx` + `TasksPage.module.css` (unified bordered card, joined status buttons + compact search/Priority/Assignee popovers in one desktop row, live URL preview strip, `Sample` + lock read-only badge, `tide.1` avatars, `Overdue · MMM D`, footer count + `Load more`, 375 px responsive rules). Verified `npm run build` and `npm run lint`.
- **Concepts:** Figma design-to-Mantine token alignment, CSS Modules (`rem` units and Mantine CSS variables), responsive toolbar wrapping.
- **Intern's decision:** approved plan prior to edits; pending visual check at desktop and 375 px
- **Intern explained back:** n/a (UI alignment step)
- **Questions they asked:** clarified Dashboard, Board, and People are mandatory in their respective later steps
- **Evidence:** Intern compared the running Tasks UI against the Figma screenshot and identified concrete UI/layout discrepancies while preserving working logic and Step boundaries (out-of-the-box/UX attention to design fidelity)
- **Trap planted:** none

#### Session 10 — 2026-12-16

**1. Assignee & Priority dropdown fix + Step 5 planning**
- **Intern asked:** "I noticed a UI bug in the Assignee dropdown. The user names appear extremely small and distorted, making them unreadable. Please inspect the dropdown CSS and Mantine component styling, fix the font size, line height, option spacing and scrolling. Also check whether the Priority dropdown has a similar issue."
- **Intern's plan:** Fix the Assignee dropdown CSS/styling (and check Priority) before starting Step 5; for Step 5, implement client-side validation, field-level 422 errors, delete confirmation modal, and `invalidateQueries` on mutations.
- **What I did:** Identified CSS Flexbox shrinking inside `Stack` (`max-height: 14rem` with `flex-shrink: 1` compressing 50 `Button` options instead of scrolling). Replaced the Assignee list in `src/pages/Tasks/TasksPage.tsx` and `TasksPage.module.css` with semantic `role="listbox"`/`role="option"` buttons using `flex-shrink: 0`, `min-height: 2rem`, `--mantine-font-size-sm`, `line-height: 1.4`, and clean scroll overflow; updated Priority checkboxes to `size="sm"` inside a `w={180}` dropdown. Verified `npm run build` and `npm run lint`.
- **Concepts:** CSS Flexbox `flex-shrink` in scrollable containers, accessible `listbox`/`option` roles, TanStack Query `invalidateQueries`.
- **Intern's decision:** pending visual check
- **Intern explained back:** yes ("invalidateQueries marks matching task queries as stale and refetches active queries after successful mutations. Using a local useState array would duplicate server state and cause synchronization issues across views.")
- **Questions they asked:** none
- **Evidence:**
  - Bug catch / UX inspection: caught distorted Assignee dropdown items during live browser verification and requested checking the Priority dropdown too (correct)
  - TanStack Query question (Step 5): asked why `onSuccess` calls `queryClient.invalidateQueries({ queryKey: ['tasks'] })` instead of updating a local `useState` array; answered it marks matching queries stale and refetches active queries without duplicating server state (correct)
- **Trap planted:** none

#### Session 11 — 2026-12-16

**1. Task CRUD API functions & TanStack Query mutations (Step 5, part 1)**
- **Intern asked:** "The Assignee and Priority dropdowns look clean and readable now. I approve the component audit. ... Let's proceed with Step 5 following AGENTS.md."
- **Intern's plan:** Proceed with Step 5 in small steps: first the single-task query and CRUD mutation hooks, then the controlled form, detail/edit view, and delete modal.
- **What I did:** Audited current components against the Figma Components screenshot (before editing). Added `fetchTask`, `useTaskQuery`, `createTask`, `useCreateTaskMutation`, `updateTask`, `useUpdateTaskMutation`, `deleteTask`, and `useDeleteTaskMutation` in `src/api/tasks.ts` (preserving `useTasksQuery` and `queryKey: ['tasks', filters]`) and exported them from `src/api/index.ts`. Verified `npm run build` and `npm run lint`.
- **Concepts:** `useQuery` (`enabled` option), `useMutation`, `invalidateQueries`, `removeQueries` on delete.
- **Intern's decision:** approved audit; pending Step 5B form & UI
- **Intern explained back:** n/a (covered in Session 10)
- **Questions they asked:** clarified Dashboard, Board, and People are mandatory in their respective later steps
- **Evidence:** verified Assignee & Priority dropdowns live and confirmed audit alignment before Step 5 implementation
- **Trap planted:** none

#### Session 12 — 2026-12-16

**1. Create/edit task form, detail view, and delete modal (Step 5, part 2)**
- **Intern asked:** Explained `enabled: Boolean(id)` in `useTaskQuery` and `removeQueries` in `useDeleteTaskMutation`.
- **Intern's plan:** Manually controlled form with client validation, 422 error handling, read-only detail protection, and delete confirmation modal.
- **What I did:** Verified `@mantine/dates` `DateInput` string value API, created reusable `src/components/DeleteTaskModal.tsx`, built `src/pages/TaskForm/TaskFormPage.tsx` + `TaskFormPage.module.css` (create, edit with changed-fields `PATCH`, read-only sample view, client validation, delete modal, error handling), and added `Edit` and `Delete` actions on non-`read_only` rows in `src/pages/Tasks/TasksPage.tsx`. Verified `npm run build` and `npm run lint`.
- **Concepts:** Controlled form inputs (`useState` without `@mantine/form`), changed-fields `PATCH`, `Modal` + `useDisclosure`, `read_only` protection.
- **Intern's decision:** pending run and review
- **Intern explained back:** yes ("enabled: Boolean(id) ensures that the task query runs only when a task ID is available... removeQueries removes the deleted task's details from the cache because the task no longer exists on the server. Using invalidateQueries could trigger a refetch of the deleted task, resulting in a 404 error.")
- **Questions they asked:** none
- **Evidence:** TanStack Query question (Step 5): asked why `useTaskQuery` passes `enabled: Boolean(id)` and why `useDeleteTaskMutation` uses `removeQueries` instead of `invalidateQueries`; answered `enabled` avoids fetching with an empty/undefined ID and `removeQueries` clears the deleted task without triggering a 404 refetch (correct)
- **Trap planted:** T2 in `src/pages/TaskForm/TaskFormPage.tsx`

#### Session 13 — 2026-12-16

**1. Trap T2 found & fixed (`src/pages/TaskForm/TaskFormPage.tsx`)**
- **Intern asked:** "I identified a bug in TaskFormPage.tsx. The catch block uses setFormError(detailMessage) for all API errors instead of mapping 422 error pointers to their corresponding form fields. Please fix this by mapping server error pointers such as /title to errors.title using setErrors(), so the error appears directly below the relevant input field. Keep the general error alert for non-field-specific errors. I suspect this is T2."
- **Intern's plan:** Map `ApiError.fieldErrors` pointers (like `/title`) into `setErrors()` so 422 errors appear beneath each matching input, keeping `setFormError` for non-field-specific errors.
- **What I did:** Confirmed Trap T2 was found and updated `src/pages/TaskForm/TaskFormPage.tsx` `handleSubmit` catch block to map `err.fieldErrors` matching form fields into `setErrors()` while keeping unmapped/general API errors in `setFormError()`. Verified `npm run build` and `npm run lint`.
- **Concepts:** 422 server validation pointer mapping (`err.fieldErrors`), field-level vs form-level error state.
- **Intern's decision:** caught Trap T2 and specified exact fix
- **Intern explained back:** yes (explained that 422 pointers like `/title` belong in `errors` under the matching input field rather than only in a top-level alert)
- **Questions they asked:** none
- **Evidence:** Trap / reasoning catch: reviewed `TaskFormPage.tsx`, spotted that `setFormError` handled all API errors instead of mapping 422 `pointer` errors to `setErrors()`, and correctly identified T2 (correct)
- **Trap planted:** none

#### Session 14 — 2026-12-16

**1. Optimistic status dropdown updates (Step 6)**
- **Intern asked:** Confirmed Tasks-only scope and explained `cancelQueries` + `previousTaskLists` rollback in `onMutate`/`onError`.
- **Intern's plan:** Proceed with optimistic status dropdown updates and rollback on failure before the final Tasks-slice audit and deployment.
- **What I did:** Created `src/api/useTaskStatusMutation.ts` (`useUpdateTaskStatusMutation` with `onMutate` query cancellation, cache snapshot, and optimistic `InfiniteData` update, `onError` notification, and `onSettled` invalidation), exported it from `src/api/index.ts`, and wired an interactive Mantine `Menu` status dropdown on editable rows in `src/pages/Tasks/TasksPage.tsx` + `TasksPage.module.css` (keeping `read_only` rows static). Verified `npm run build` and `npm run lint`.
- **Concepts:** Optimistic updates (`onMutate`, `onError`, `onSettled`), `cancelQueries`, `setQueriesData` across `InfiniteData`, `read_only` row protection.
- **Intern's decision:** pending run and review
- **Intern explained back:** yes ("onMutate calls cancelQueries to prevent ongoing refetches from overwriting the optimistic update with old server data. If onError does not restore previousTaskLists, the UI may continue displaying the updated status even though the server rejected the change...")
- **Questions they asked:** none
- **Evidence:** TanStack Query question (Step 6): asked why `onMutate` calls `cancelQueries` and what happens if `onError` doesn't restore `previousTaskLists`; answered `cancelQueries` stops stale refetches from overwriting the optimistic update and omitting rollback leaves the rejected status visible in the UI (correct)
- **Trap planted:** T3 in `src/api/useTaskStatusMutation.ts`

#### Session 15 — 2026-12-17

**1. Trap T3 found & fixed (`src/api/useTaskStatusMutation.ts`)**
- **Intern asked:** "I identified T3 in useTaskStatusMutation.ts. Although onMutate snapshots and returns previousTaskLists, onError only displays an error notification and does not restore the cached data. Please fix onError by accepting the mutation context and restoring previousTaskLists using queryClient.setQueryData() for each query key."
- **Intern's plan:** Accept `context` in `onError` and restore every `[queryKey, data]` entry from `context.previousTaskLists` with `queryClient.setQueryData(queryKey, data)`.
- **What I did:** Confirmed Trap T3 was found and updated `onError` in `src/api/useTaskStatusMutation.ts` to iterate `context?.previousTaskLists` and call `queryClient.setQueryData(queryKey, data)` before showing the error notification. Verified `npm run build` and `npm run lint`.
- **Concepts:** Optimistic rollback (`onError` context restoration via `setQueryData`), `read_only` protection.
- **Intern's decision:** caught Trap T3 and specified exact fix
- **Intern explained back:** yes (explained both why `onError` needed to restore `previousTaskLists` and why `TasksPage` keeps `read_only` rows as static `StatusBadge` pills)
- **Questions they asked:** none
- **Evidence:**
  - Trap / reasoning catch: inspected `useTaskStatusMutation.ts`, caught missing rollback in `onError`, and specified `setQueryData` restoration using `context.previousTaskLists` (correct)
  - Logic/UX question (`TasksPage.tsx`): asked why `task.read_only` renders a static `<StatusBadge>` instead of the interactive `<Menu>`; answered sample tasks cannot be modified, preventing unauthorized changes and unnecessary API requests (correct)
- **Trap planted:** none

#### Session 16 — 2026-12-17

**1. Deployment fallbacks, Assignee dropdown states, 401 cache clear & theme toggle**
- **Intern asked:** "Complete the following mandatory fixes in one implementation pass: 1. Add SPA fallback configurations for Vercel and Netlify. 2. Add loading, error and Retry states to the Assignee dropdown. 3. Clear the query cache along with the token on a mid-session 401. 4. Implement a light/dark theme toggle with manual localStorage persistence using permitted React and Mantine hooks."
- **Intern's plan:** Apply the four remaining Tasks-slice gaps in one pass while preserving existing UI, logic, and T1–T3 fixes.
- **What I did:** Added `vercel.json` and `public/_redirects` for SPA fallback routing; extracted shared `queryClient` in `src/api/queryClient.ts` and cleared it alongside `clearToken()` on `401` in `src/api/client.ts`; added loading skeletons, error + `Retry` button, and empty message to the Assignee popover in `src/pages/Tasks/TasksPage.tsx`; added a manual `localStorage` (`tasktide_color_scheme`) light/dark toggle via `useState`, `useEffect`, and `useMantineColorScheme` in `src/components/AppLayout.tsx` and `src/main.tsx` (with `light-dark(...)` dark-mode surfaces in `AppLayout.module.css` and `TasksPage.module.css`). Verified `npm run build` and `npm run lint`.
- **Concepts:** SPA deployment rewrites, centralized `QueryClient` invalidation on 401, manual `localStorage` persistence with `useState`/`useEffect`, `light-dark()` CSS variables.
- **Intern's decision:** requested bundled final fixes; pending verification and deployment
- **Intern explained back:** n/a (final polish pass)
- **Questions they asked:** none
- **Evidence:** prioritized remaining Tasks-slice rubric gaps (SPA routing fallback, `usersQuery` error/retry, 401 cache clearing, and permitted `localStorage` theme persistence) before deployment (correct)
- **Trap planted:** none

#### Session 17 — 2026-12-17

**1. Final submission preparation**
- **Intern asked:** "Skip Figma MCP configuration and further UI refinement. Retain the current working UI.

  Proceed with final submission preparation:

  1. Review the 401 session-expiry logic and verify that both the token and query cache are cleared.
  2. Check the existing Vercel SPA fallback configuration.
  3. Run npm run build and npm run lint.
  4. Review README.md against the project brief and identify any missing submission requirements.
  5. Check REPORT.md completeness without modifying my Part 1 answers or previous Jarvis logs.
  6. Prepare the project for GitHub and Vercel deployment.

  Do not implement bonus features, introduce new traps or unnecessarily refactor working code.

  Provide a concise summary of remaining tasks and guide me through deployment step by step. Document this Codex-assisted session accurately."
- **Intern's plan:** Keep the existing Tasks-slice UI and behavior; finish submission checks without bonus work or refactors.
- **What I did:** Confirmed the non-login 401 path calls `clearToken()` and `queryClient.clear()`, verified `vercel.json` rewrites requests to `/index.html`, and confirmed `.gitignore` excludes `.env*`, `node_modules`, and `dist`. Ran `npm.cmd run build` successfully and `npm.cmd run lint` successfully. Build output includes lazy page chunks and a Vite warning for the 548.69 kB main JS chunk (171.12 kB gzip). Added README submission prompts for the required three answers, screenshot, deployed URL, and Vercel deployment steps. Appended this log entry without changing Part 1 or earlier session entries.
- **Concepts:** Session expiry, SPA fallback, production build, lint, GitHub/Vercel submission requirements.
- **Intern's decision:** Requested final preparation while retaining current UI; implementation fixes were not needed.
- **Intern explained back:** n/a
- **Questions they asked:** none
- **Evidence:** Reviewed the entry point and build output: four pages use `React.lazy`, including `TasksPage` (47.58 kB), `TaskFormPage` (88.07 kB), `LoginPage` (6.03 kB), and `NotFoundPage` (0.75 kB). No quiz question was asked during this final checklist session.
- **Trap planted:** none
