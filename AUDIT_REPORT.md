# ClawdBot App Audit — jon-command-center.netlify.app

**Date:** 2026-02-26
**Auditor:** Claude (Code Audit)
**Codebase:** Jonmurr.fit — React + Vite + Supabase + Gemini AI

---

## Summary

The app is an AI-powered personal fitness tracker with 6 screens (Home, Train, Log, Progress, Coach, Gamification), Supabase auth + database, Gemini AI for food/workout/coach features, and a gamification system with XP, streaks, badges, and loot. The architecture is solid in concept but there are **critical runtime bugs, security concerns, dead features, and UX issues** that need to be addressed.

---

## 🔴 CRITICAL BUGS (App-Breaking)

### 1. TrainScreen Props Mismatch — Most Features in Train Screen Are Silently Ignored

**File:** `App.tsx:595`, `screens/TrainScreen.tsx:11–17`

`App.tsx` passes ~20 props to `<TrainScreen>`:
```
generatePlan, activateGeneratedProgram, isLoading, weightUnit, savedWorkouts,
addSavedWorkout, updateSavedWorkout, setActiveWorkout, deleteSavedWorkout,
startSavedWorkout, progressionPreference, setProgressionPreference,
favoriteExercises, toggleFavoriteExercise, drafts, saveDraft, deleteDraft...
```

But `TrainScreen`'s current interface only accepts **5 props**:
```ts
{ program, setProgram, completeWorkout, workoutHistory, setActiveScreen }
```

All other props are silently dropped. This means the entire saved workout library, plan generator, exercise favorites, drafts, and progression tools **do not reach the component**. Vite/esbuild doesn't type-check on build, so this ships silently.

**Action:** Reconcile `TrainScreen`'s props interface to match what App.tsx sends, or remove the dead props from App.tsx.

---

### 2. ProgressScreen Missing Required Props

**File:** `App.tsx:597`, `screens/ProgressScreen.tsx:48–49`

`ProgressScreen`'s interface declares two required props:
```ts
awardXp: (amount: number) => void;
unlockBadge: (badgeId: string) => void;
```

Neither is passed from `App.tsx`. Additionally, `App.tsx` passes `lootInventory` which is **not in the interface**. These mismatches mean any code in ProgressScreen that calls `awardXp()` or `unlockBadge()` will throw a runtime error on invocation.

**Action:** Add `awardXp`/`unlockBadge` props to App.tsx call-site, or remove them from the ProgressScreen interface if unused.

---

### 3. Database Table Name Inconsistency

**File:** `services/database/healthCheck.ts:12` vs `services/authService.ts:188`

The health check queries the `user_profile` table:
```ts
await supabase.from('user_profile').select('id').limit(1);
```

But `authService.ts` reads/writes the `users` table:
```ts
await supabase.from('users').select('*').eq('id', userId)...
```

One of these table names is wrong. The health check will falsely report `missingTables: true` if only the `users` table exists (or vice versa), causing the SetupModal to appear endlessly.

**Action:** Standardize on one table name throughout (check `supabase/schema.sql` for the canonical name).

---

### 4. Account Deletion is Incomplete — Auth Record Orphaned

**File:** `services/authService.ts:287–306`

`deleteAccount()` only deletes from the `users` database table:
```ts
await supabase.from('users').delete().eq('id', userId);
await this.signOut();
```

It does **not** delete the Supabase Auth user (via `supabase.auth.admin.deleteUser()`). The auth record remains — the user can sign back in and get into a broken state with no profile row.

**Action:** Call `supabase.auth.admin.deleteUser(userId)` (requires service role key on a backend function) or use a Supabase database trigger/RPC to cascade-delete the auth user.

---

### 5. `addQuickAddMeal` Doesn't Persist to Database

**File:** `App.tsx:461–464`

```ts
const addQuickAddMeal = useCallback((item) => {
    const newFoodItem: FoodItem = { ...item, quantity: 1, unit: 'serving' };
    setQuickAddMeals(prev => [...prev, { name: item.name, items: [newFoodItem] }]);
}, [setQuickAddMeals]);
```

This only updates local state/localStorage. It never calls `mealService.addQuickAddMeal()`. New Quick Add meals vanish on next login when the DB overwrites local state.

**Action:** Add `await mealService.addQuickAddMeal(item.name, [newFoodItem])` inside the callback.

---

## 🟠 SECURITY ISSUES

### 6. Gemini API Key Exposed Client-Side

**File:** `services/geminiService.ts:6`

```ts
const GEMINI_API_KEY = import.meta.env.VITE_GEMINI_API_KEY || '';
```

`VITE_` prefixed env vars are **compiled into the browser bundle** and fully visible in DevTools → Sources. Anyone visiting the site can extract the API key and make unlimited Gemini API calls billed to Jon's account.

**Action:** Proxy all Gemini calls through a serverless function (Netlify Function / Supabase Edge Function). The key stays server-side only.

---

### 7. Weak Password Policy

**File:** `screens/SettingsScreen.tsx:69`

Password change only requires ≥6 characters. No complexity requirements (uppercase, number, special char). Combined with no visible brute-force protection on the frontend, accounts are vulnerable to weak passwords.

**Action:** Enforce at minimum 8 characters + 1 number + 1 special character. Consider Supabase's built-in password strength settings.

---

### 8. Third-Party CDN for React Core Libraries

**File:** `index.html:78–84`

```json
"react": "https://aistudiocdn.com/react@^19.2.0",
"recharts": "https://aistudiocdn.com/recharts@^3.3.0",
"@google/genai": "https://aistudiocdn.com/@google/genai@^1.28.0"
```

`aistudiocdn.com` is **not an official CDN** (not cdn.jsdelivr.net, unpkg.com, or esm.sh). Serving core React from an unverified third-party CDN is a supply-chain risk — a compromised CDN could inject malicious code into every user session.

**Action:** Use a build step to bundle React (it's already in `package.json` dependencies) via Vite instead of the CDN import map.

---

## 🟡 LOGIC / DATA BUGS

### 9. `useStickyState` Hook Defined Inside Component

**File:** `App.tsx:98–111`

The `useStickyState` function is defined inside the `App` function body. This violates the Rules of Hooks — it creates a new function reference on every render and can cause subtle bugs (hooks must not be defined conditionally or inside non-hook functions at runtime, even if they appear stable here). It also means the hook can't be reused elsewhere.

**Action:** Move `useStickyState` to `/hooks/useStickyState.ts` as a top-level export.

---

### 10. Hardcoded Mock Data Bleeds Into Production

**File:** `App.tsx:24–28, 121–127`

```ts
const MOCK_USER = { name: 'Jon', avatarUrl: 'https://picsum.photos/id/237/100/100', ... };
const weightLogs = [
    { date: '2024-07-01', weightKg: 86.0 },
    ...
    { date: '2024-07-29', weightKg: 84.1 },
];
```

If the database is slow or unavailable on load, users see "Jon" as their name and see 2024 weight data as their own history. These also pre-populate localStorage for new users.

**Action:** Replace `MOCK_USER` with empty/null defaults. Replace mock weight logs with an empty array `[]`.

---

### 11. `removeFoodItem` Delete-Then-Reinsert Pattern

**File:** `App.tsx:440–458`

When removing a food item from an existing meal, the code **deletes the entire meal and re-inserts** a new one. This:
- Creates a new meal ID (breaking any foreign key references)
- Creates a race condition if the delete succeeds but insert fails
- Is inefficient — a single `UPDATE` would suffice

**Action:** Implement a proper `updateMeal(id, items)` method in `mealService`.

---

### 12. `getWeekLogs` Returns Fabricated Past Data

**File:** `App.tsx:61–86`

```ts
const pastCaloriesPattern = [2500, 1500, 2800, 2600, 1200, 3100, 1900];
```

Past days in the week display hardcoded fake calorie numbers instead of real historical data from the database. This makes the Home screen chart misleading for any real user.

**Action:** Load actual historical logs from `mealService` and display those instead.

---

### 13. `useGamification` Stale Closure — Missing Dependency

**File:** `hooks/useGamification.ts:78`

```ts
const awardXpWithContext = useCallback(async (...) => { ... }, []);
```

The empty dependency array `[]` means `gamificationService` (captured from the outer scope) could go stale. It works accidentally because `gamificationService` is created via `useMemo` with stable reference, but this is fragile.

**Action:** Add `gamificationService` to the `useCallback` dependency array.

---

### 14. Workout History Only Stored in LocalStorage

**File:** `App.tsx:557–564`

`completeWorkout` appends to `workoutHistory` which is managed by `useStickyState` (localStorage only). There's no `workoutService.saveCompletedWorkout()` call. Workout history is device-local and lost on clearing browser data.

**Action:** Persist completed workouts to Supabase via `workoutService`.

---

### 15. Photos Stored as Base64 in LocalStorage

**File:** `App.tsx:128`

```ts
const [photos, setPhotos] = useStickyState<PhotoBundle[]>([], 'jonmurrfit-photos');
```

Progress photos serialized to localStorage as base64 strings will very quickly exceed the 5MB localStorage quota, causing silent write failures and data loss.

**Action:** Upload photos to Supabase Storage and store only the URL in local state/DB.

---

## 🔵 UX / DESIGN ISSUES

### 16. Gamification Screen Is Orphaned — No Nav Access

**File:** `components/BottomNav.tsx:16–22`, `types.ts:2`

`Screen` type includes `'gamification'` and `GamificationScreen` is lazy-loaded, but there is **no bottom nav item** for it. Users can't reach it through the UI (only programmatically via `setActiveScreen('gamification')`).

**Action:** Add a Gamification/Trophy nav item to `BottomNav`, or remove the screen entirely if it's embedded elsewhere.

---

### 17. AI Coach Chat History Is Not Persisted

**File:** `screens/CoachScreen.tsx:7–9`

```ts
const [messages, setMessages] = useState<AiMessage[]>([
    { role: 'assistant', content: "Hello! I'm Jonmurr.fit..." }
]);
```

Every time the user navigates away from Coach and back, the chat history resets. There's no persistence (neither localStorage nor DB).

**Action:** Persist coach messages to localStorage or Supabase to maintain conversation continuity.

---

### 18. Settings Screen Is Only Accessible via Home Screen Gear Icon

The Settings screen is not reachable from any other screen. There's no bottom nav entry, no link from other screens. If the user is on Train/Log/Progress, they can't access settings without going home first.

**Action:** Add Settings access to the bottom nav (e.g., as an icon on the active user avatar area) or via a persistent header menu.

---

### 19. Excessive Use of `alert()` and `window.confirm()`

**Files:** `App.tsx` (lines 432, 437, 470, 473, 485, 508, etc.), `screens/TrainScreen.tsx`

Native browser `alert()` and `confirm()` dialogs:
- Look out-of-place on mobile (especially iOS where they block the thread)
- Can't be styled or animated
- Break the immersive dark UI aesthetic

**Action:** Replace all `alert()` calls with a toast notification system (e.g., a `ToastContext`) and `confirm()` calls with styled in-app modal dialogs.

---

### 20. Tailwind Loaded via CDN Script Tag

**File:** `index.html:7`

```html
<script src="https://cdn.tailwindcss.com"></script>
```

The CDN version of Tailwind:
- Includes the entire Tailwind library (large download, ~350KB)
- Is slower than a purged/built Tailwind CSS file
- Is flagged as "not for production use" by the Tailwind docs

The project already uses Vite; Tailwind should be integrated as a PostCSS plugin.

**Action:** Install `tailwindcss` and `postcss` as devDependencies and configure `vite.config.ts` to use them, removing the CDN script tag.

---

### 21. `adm-zip` Listed as Runtime Dependency

**File:** `package.json:13`

```json
"adm-zip": "^0.5.16"
```

`adm-zip` is a Node.js package for ZIP file manipulation. It cannot run in a browser environment. It's used only by `scripts/usda_seed_loader.ts` (a one-time data seeding script). Including it as a runtime dependency adds unnecessary bloat to the production bundle.

**Action:** Move to `devDependencies` or remove if the USDA seeding is already complete.

---

### 22. No React Error Boundary

The app has no `<ErrorBoundary>` component. Any uncaught rendering error (e.g., from the prop mismatches above) will crash the entire app with a blank white screen and no recovery path.

**Action:** Wrap `<Suspense>` and screen components with an `ErrorBoundary` that shows a friendly "Something went wrong" UI with a refresh button.

---

### 23. Coach Screen Has No Context About the User

**File:** `screens/CoachScreen.tsx`

The AI Coach receives no user data (no macros, no workout history, no goals, no current weight). The AI has to answer generic fitness questions without any personalization.

**Action:** Pass user profile, macro targets, and recent activity as system context to the Gemini coach prompt so it can give truly personalized advice.

---

## Prioritized Action Items

| Priority | Issue | Impact |
|----------|-------|--------|
| 🔴 P0 | TrainScreen props mismatch | Entire train library broken |
| 🔴 P0 | ProgressScreen missing required props | Runtime crash on awardXp/unlockBadge |
| 🔴 P0 | DB table name inconsistency | SetupModal shows incorrectly |
| 🔴 P0 | Account deletion leaves auth orphan | Security / data integrity |
| 🔴 P0 | addQuickAddMeal not persisted to DB | Data loss |
| 🟠 P1 | Gemini API key exposed client-side | API key theft / cost abuse |
| 🟠 P1 | Photos in localStorage | Data loss, storage quota crash |
| 🟠 P1 | Workout history not persisted to DB | Data loss |
| 🟠 P1 | Hardcoded mock data | Misleading UI for real users |
| 🟡 P2 | Replace alert()/confirm() with modals | UX polish |
| 🟡 P2 | Gamification screen has no nav access | Dead feature |
| 🟡 P2 | Coach chat not persisted | UX polish |
| 🟡 P2 | Tailwind via CDN | Performance |
| 🟡 P2 | No Error Boundary | Reliability |
| 🟡 P2 | Weak password policy | Security hygiene |
| 🔵 P3 | useStickyState in component body | Code quality |
| 🔵 P3 | removeFoodItem delete-reinsert | Data integrity edge case |
| 🔵 P3 | getWeekLogs fake data | Data accuracy |
| 🔵 P3 | adm-zip in runtime deps | Bundle size |
| 🔵 P3 | Aistudiocdn.com CDN risk | Supply chain |
