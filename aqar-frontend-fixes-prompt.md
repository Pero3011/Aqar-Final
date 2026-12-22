# Aqar `Frontend` Branch: Fix Prompt

> Paste everything below the line into your AI coding assistant (Claude Code, Cursor, etc.) with the repo open on the `Frontend` branch.

---

## Role and context

You are a senior React engineer. You are working on **Aqar**, an Aqarmap-style real estate / apartment rental web app, on the `Frontend` branch of `https://github.com/Pero3011/Aqar`.

**Stack:** React 19, Vite 8, Tailwind CSS v4 (`@tailwindcss/vite`), React Router 7 (`react-router-dom`), Framer Motion, Recharts, Lucide React. The project is JavaScript (`.jsx`). There is no TypeScript config.

**Current state:** `vite build` passes, but `eslint .` reports 2 errors and there are several structural and functional problems listed below. Work through them in order, one task at a time. After each task, run `npm run lint` and `npm run build`, and confirm both pass before moving to the next task. Do not change visual design or Tailwind classes unless a task says so. Keep the existing folder structure (`src/features/...`, `src/components/shared`, `src/routes`).

**Ground rules**

- Make minimal, focused changes per task and keep the diff readable.
- Do not reformat files you are not otherwise editing.
- After finishing, give me a short summary per task: files changed and anything you were unsure about.
- If a task needs a decision from me, stop and ask instead of guessing.

---

## HIGH PRIORITY

### Task 1: Make Admin and Auth reachable (routing is broken)

**Problem**
- `src/App.jsx` renders only `<Client />`. `<Auth />` and `<Admin />` are commented out, so `/auth` and every admin page are unreachable.
- Admin and client routes collide: `/` is both the Properties page (`AppRouter`) and the Admin Dashboard (`AdminRouter`), and `/profile` is linked from both navbars.
- `main.jsx` already wraps the app in `<BrowserRouter>`, so only the route tree needs fixing.

**Fix**
1. Rewrite `App.jsx` as the single top-level router:
   ```jsx
   <Routes>
     <Route path="/auth/*" element={<Auth />} />
     <Route path="/admin/*" element={<Admin />} />
     <Route path="/*" element={<Client />} />
   </Routes>
   ```
2. In `src/routes/Auth.jsx`, change the inner route from `/auth` to `/` (the parent already provides `/auth`). Add redirects if useful (`/auth/signin`, `/auth/signup`).
3. Update `AdminSidebar.tsx` link routes to `/admin`, `/admin/inventory` and `/admin/requests`. Make the Dashboard `NavLink` use the `end` prop so it is not active on every admin page.
4. In `AdminNav.jsx`, point the profile link to the correct place for admins, or remove it if admins have no profile page yet.
5. Delete the unused-import lint errors by actually using `Admin` and `Auth` here.
6. Add a simple placeholder `ProtectedRoute` wrapper component (reads a role from a context stub, see Task 10) so `/admin/*` can later be restricted to admins. Leave it permissive for now.
7. Add a catch-all `*` route that renders a small "404 Not Found" page with a link back home.

**Acceptance:** `/`, `/myFavourites`, `/myAppointments`, `/profile`, `/properties/:id`, `/auth`, `/admin`, `/admin/inventory`, `/admin/requests` all render the right page. The active state in both navbars highlights correctly.

---

### Task 2: Convert the auth pages from raw HTML to valid JSX and wire the forms

**Problem**
- `src/features/auth/components/SignIn.jsx`, `SignUp.jsx` and `pages/AuthPage.jsx` use HTML attributes instead of JSX: `class=`, `for=`, `stroke-width=`, `stroke-linecap=`, `stroke-linejoin=`, `tabindex=`, and similar. React logs warnings for these.
- Error boxes use `id="errorBox"` and `id="errorText"` with `hidden` classes, and `<form id="loginForm">` has no handler. Nothing is controlled and nothing submits.

**Fix**
1. Replace every HTML-only attribute with its JSX equivalent (`className`, `htmlFor`, `strokeWidth`, `strokeLinecap`, `strokeLinejoin`, `tabIndex`, `autoComplete`, and so on). Close any unclosed tags.
2. Convert the inputs to controlled inputs with `useState` (email, password, plus name and confirm password on sign-up).
3. Add `onSubmit` handlers with `e.preventDefault()`:
   - Validate email format, required fields and password match.
   - Use the existing `checkPasswordComplexity` for the strength meter, and block sign-up when the score is too low.
   - Show errors through React state (for example `const [error, setError] = useState("")`) instead of toggling a `hidden` class by id. Remove the `id`-based DOM lookups.
4. Add a show/hide password toggle if the markup already has an eye icon placeholder.
5. For now, the submit calls a stubbed `authService.login(email, password)` / `authService.register(...)` (see Task 5) and then navigates with `useNavigate()`: admin users go to `/admin`, clients go to `/`.
6. Make the Sign In / Sign Up toggle in `AuthPage.jsx` state-driven if it is not already. Replace `href="#"` on "Forgot Password?" with a `Link` to `/auth/forgot-password`, or a clearly marked `TODO` route.

**Acceptance:** No React attribute warnings in the console on `/auth`. Submitting invalid input shows an inline error. Submitting valid input calls the service stub and navigates.

---

### Task 3: Fix the lint errors

**Problem:** `npx eslint .` fails with two errors in `src/App.jsx`: `Admin` and `Auth` are imported but never used.

**Fix:** Resolved by Task 1. Re-run `npm run lint` and make sure it exits cleanly. If any other lint errors appear after the other tasks, fix them. Do not disable rules.

---

### Task 4: Dynamic property details route

**Problem:** `AppRouter.jsx` defines a fixed path `/properties/details`. Every `PropCard` links to it (`PropCard.jsx` and `SimilarProps.jsx` use `to="/properties/details"`), so every card opens the same page. Also, the Navbar "Properties" link points to `/` while some code links to `/properties`.

**Fix**
1. Change the route to `/properties/:id`.
2. Make the list route consistent: keep the Properties list at `/` and add `<Route path="/properties" element={<Navigate to="/" replace />} />`, or move the list to `/properties` and redirect `/` to it. Pick one, and update the Navbar and any `Link` that uses the other form.
3. Update `PropCard.jsx` and `SimilarProps.jsx` (and any other place that links to details) to use `` `/properties/${property.id}` ``.
4. In `DetailsPage.jsx`, read the id with `useParams()` and look up the matching property from the data source (the mock list for now, the service from Task 5 later). Show a "Property not found" state with a back link when the id doesn't exist.
5. Make sure the gallery, `PropInfo`, `BookingCard` and `ReviewsSection` receive the selected property's data as props instead of using hardcoded content.

**Acceptance:** Clicking different cards opens different details pages, the URL contains the id, and a bad id shows the not-found state.

---

## MODERATE PRIORITY

### Task 5: Extract mock data into a service layer

**Problem:** All data is hardcoded inside components and pages (`FavouritesPage.tsx`, `InventoryTable.jsx`, `RequestsTable.jsx`, `NewlyListed.jsx`, `RecentViewingRequests.jsx`, `SimilarProps.jsx`, `MatchingResults.jsx`, dashboard charts). There are no loading or error states, and some images are hotlinked from `media.istockphoto.com` and will break.

**Fix**
1. Create `src/data/` with files such as `properties.js`, `favourites.js`, `requests.js` and `dashboard.js`. Move the mock arrays there unchanged.
2. Create `src/services/` (`propertyService.js`, `favouriteService.js`, `requestService.js`, `authService.js`, `dashboardService.js`). Each exposes async functions (`getProperties()`, `getPropertyById(id)`, and so on) that currently resolve the mock data after a short `setTimeout`. This is the single place to swap in `fetch`/axios later. Read the base URL from `import.meta.env.VITE_API_URL`.
3. Replace the inline arrays in components with calls to these services. Use `useEffect` + `useState`, or a small `useFetch` hook in `src/hooks/`.
4. Add loading and error UI for each page: a simple skeleton or spinner plus an error message with a retry button.
5. Replace hotlinked istockphoto images with local images in `public/images/` or `src/assets/`, or a single reliable placeholder.
6. Add `.env.example` with `VITE_API_URL=http://localhost:3000/api`. (`.env` is already in `.gitignore`.)

**Acceptance:** No component contains a large literal data array. Every data page shows loading, then content, and has a working error state.

---

### Task 6: Remove TypeScript files from the JS project (or set up TS properly)

**Problem:** `src/components/shared/AdminSidebar.tsx` and `src/features/favourites/pages/FavouritesPage.tsx` are `.tsx`, but the project has no `tsconfig.json`, no `typescript` dependency, and ESLint is configured for JS only. They get no type checking.

**Fix (default: convert to JSX)**
1. Rename both files to `.jsx` with `git mv`.
2. Remove any type annotations, interfaces or `as` casts.
3. Update every import path that referenced the old extension (if extensions were explicit).

*(If I tell you I want TypeScript instead, add `typescript`, a `tsconfig.json` and `typescript-eslint`, and migrate the whole project. Ask me before doing that.)*

---

### Task 7: Remove Vite template leftovers

**Problem**
- `src/App.css` still contains the default Vite demo styles (`.counter`, `.hero`, and so on) and is imported in `App.jsx`.
- `src/assets/react.svg`, `vite.svg` and `hero.png` are unused.
- `vite.config.js` keeps the template's devtools plugin setup, and `package.json` has `@vitejs/devtools`, `@vitejs/devtools-rolldown` and `@vitejs/devtools-vite` that the app doesn't use.

**Fix**
1. Search the code to confirm nothing uses the `App.css` classes or the three assets. Then delete `App.css` and the unused assets, and remove the `import "./App.css"` line.
2. Remove the unused devtools packages from `package.json`. Clean the devtools block from `vite.config.js`, and keep only `tailwindcss()` and `react()`.
3. Run `npm install` to refresh the lockfile, then run build and lint.

---

### Task 8: Replace dead `href="#"` links

**Problem:** "Forgot Password?" (`SignIn.jsx`), the footer link list (`Footer.jsx`), and the terms and privacy links in `AuthPage.jsx` use `href="#"`, which jumps to the top of the page and does nothing.

**Fix:** Use React Router `Link` components pointing at real routes. Create simple placeholder pages for `/terms`, `/privacy` and `/auth/forgot-password`, or, where a destination doesn't exist yet, render a non-link element or add `aria-disabled="true"` plus a `// TODO` comment. Internal links must use `Link`, not `<a>`.

---

### Task 9: Deduplicate pagination

**Problem:** There is a shared `src/components/shared/Pagination.jsx` (used by Requests, Inventory, Favourites and MatchingResults) and a separate `features/client/myAppointments/components/AppointmentsPagination.jsx`.

**Fix:** Make `AppointmentsPage.jsx` use the shared `Pagination` and delete `AppointmentsPagination.jsx`. If the Appointments version has a real visual difference, add a prop or variant to the shared component instead of keeping a copy.

---

### Task 10: Add context for auth and favourites

**Problem:** The `context/` folder from the earlier structure commit has no files. There is no shared auth state (current user, role) and no shared favourites state, so, for example, favouriting a property on the list page isn't reflected on the Favourites page.

**Fix**
1. Create `src/context/AuthContext.jsx` with `user`, `role`, `login`, `logout` and `isAuthenticated`. Persist the session in `localStorage` (wrapped in try/catch), and expose a `useAuth()` hook.
2. Create `src/context/FavouritesContext.jsx` with `favourites`, `toggleFavourite(id)`, `isFavourite(id)` and a `useFavourites()` hook.
3. Wrap the app in both providers in `main.jsx`, inside `BrowserRouter`.
4. Use `useAuth` in `ProtectedRoute` (Task 1), in the navbars (show Sign in or the profile menu and Logout), and in the auth forms (Task 2).
5. Connect the heart/favourite buttons in `PropCard` and the details page to `toggleFavourite`, and make `FavouritesPage` read from the context.

---

### Task 11: Code-split routes

**Problem:** `vite build` produces one JS chunk of about 881 KB (about 267 KB gzipped) and warns about chunk size.

**Fix**
1. Lazy-load each page with `React.lazy` and wrap the route trees in `<Suspense fallback={<PageLoader />}>`. Create a small `PageLoader` component. Prioritise the admin pages (they pull in Recharts) and the Profile page.
2. Optionally add `build.rolldownOptions.output.codeSplitting` or `manualChunks` for `react`, `recharts` and `framer-motion` vendor chunks.
3. Re-run `npm run build` and confirm the largest chunk is under 500 KB with no size warning.

---

## LOW PRIORITY

### Task 12: Fix favicon and page title

In `index.html`, change `type="image/png+xml"` to `type="image/png"`, and change `<title>aqar-app</title>` to `Aqar | Find Your Home`. Optionally add a `<meta name="description">`.

### Task 13: Naming cleanup

- Rename `CustomePieChart.jsx` to `CustomPieChart.jsx`, and update all imports.
- In `PasswordComplexity.js`, rename the file to `passwordComplexity.js` and keep the default export name consistent (`checkPasswordComplexity`). Update imports.
- Move `src/features/favourites` to `src/features/client/favourites` so all client-only features live together, and update the imports in `AppRouter.jsx`.
- Fix the double slash in `AppRouter.jsx`'s import: `"../features/client//profile/pages/ProfilePage"` should be `"../features/client/profile/pages/ProfilePage"`.

### Task 14: Add Prettier

Add `prettier` as a devDependency with a `.prettierrc` (double quotes, semicolons, 2-space indent, 80 columns). Add a `"format": "prettier --write ."` script. Run it once in a **separate commit** so formatting changes don't mix with logic changes. `main.jsx` was already reformatted to double quotes and semicolons, so match that.

### Task 15: Accessibility and small hygiene

- The mobile menu opener in `Navbar.jsx` is a `div` with `onClick`. Make it a `<button type="button" aria-label="Open menu">`, and do the same for the close control.
- Add descriptive `alt` text to every property image, and `aria-label` to icon-only buttons (favourite, share, filter).
- Add a trailing newline to `.gitignore`.
- Make sure every `.map()` renders a stable `key` that is not the array index where an id is available.

---

## Final checklist

- [ ] `npm run lint` exits with 0 errors
- [ ] `npm run build` succeeds with no chunk-size warning
- [ ] No React warnings in the browser console on any route
- [ ] Every route listed in Task 1 renders correctly, and the navbar active states are right
- [ ] Details pages differ by property id
- [ ] Auth forms validate and navigate
- [ ] No large hardcoded data arrays remain inside components
- [ ] Commits are split per task with clear messages (for example `fix(routing): mount Admin and Auth under /admin and /auth`)
