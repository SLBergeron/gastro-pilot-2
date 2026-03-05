# Code Review: Teaching Taste

**Project:** CoffeeFlow (Gastro Pilot)
**Date:** 2026-03-05
**Reviewer:** Teacher code review

---

## Overall Impression

This is an ambitious project — an AI-powered daily decision coach for coffee shops with 20+ pages, 55 API routes, a suggestion engine, i18n, dark mode, PWA support, and more. The student clearly has energy and drive. The app *does things*. That's the good news.

The bad news: this codebase has the fingerprints of AI-assisted development all over it. It was built *wide* (many features) instead of *deep* (few features, done well). The result is a project that looks impressive in a demo but would be painful to maintain, debug, or hand off to another developer.

Here's what "taste" looks like, and where this codebase misses it.

---

## 1. The Biggest Problem: Copy-Paste Architecture

**This is the #1 thing to fix. Everything else is secondary.**

The same types, constants, and utility functions are duplicated across files instead of being shared:

| What | Where it's duplicated |
|---|---|
| `interface Product` | `eingabe/page.tsx`, `abend/page.tsx`, `emergency/page.tsx`, `einstellungen/page.tsx` (4 copies) |
| `REASON_OPTIONS` array | `eingabe/page.tsx:41`, `abend/page.tsx:44` (identical) |
| `function Skeleton()` | `eingabe/page.tsx:80`, `abend/page.tsx:56` (identical) |
| `function formatDate()` | `page.tsx`, `eingabe/page.tsx`, `abend/page.tsx` (3 copies) |
| `interface InventoryItem` | `eingabe/page.tsx`, `abend/page.tsx` |
| `interface SalesEntry` | `eingabe/page.tsx`, `abend/page.tsx` |

**Why this matters:** When you copy-paste, you create a maintenance tax. Change the Product interface? You have to find and update 4 files. Miss one? You get a runtime bug that TypeScript *should* have caught but can't because each file has its own private version of the truth.

**The taste move:** Create a `src/types/` directory. Define shared types once. Import everywhere. Same for shared constants (`REASON_OPTIONS`) and shared components (`Skeleton`).

---

## 2. God Components (838-line page files)

Several pages are enormous single-component files:

- `abend/page.tsx` — **877 lines**, 31 useState calls, 8 useEffects
- `eingabe/page.tsx` — **838 lines**, 25 useState calls, 5 useEffects
- `einstellungen/page.tsx` — **1,193 lines**, 28 useState calls, 8 useEffects
- `emergency/page.tsx` — **951 lines**, 21 useState calls

`eingabe/page.tsx` alone manages: sales entry, inventory editing, waste logging, quick notes, customer counting, voice input, plausibility checking, and date formatting. That's at least 5 different features crammed into one component.

**Why this matters:** A component with 25+ state variables is impossible to reason about. You can't look at it and understand what it does. You can't test individual behaviors. You can't reuse any of it. When something breaks, you're debugging 838 lines instead of 80.

**The taste move:** Each tab in `eingabe/page.tsx` should be its own component: `<SalesTab />`, `<InventoryTab />`, `<WasteTab />`. The customer counter is its own component. The quick note form is its own component. The page file becomes ~50 lines of composition: tabs + routing between child components.

**Rule of thumb:** If you need to scroll more than twice to see an entire component, it's too big.

---

## 3. No Custom Hooks (State Logic Lives in JSX)

The codebase has almost no custom hooks. All data fetching and state management is done inline with raw `useEffect` + `useState` + `fetch` in every page component.

Look at `page.tsx` (the home page): 3 separate `useEffect` blocks making 3 separate API calls, each with their own loading/error handling:

```tsx
// Effect 1: fetch suggestions
useEffect(() => { fetch("/api/suggestions")... }, []);

// Effect 2: fetch KPIs + inventory alerts (two fetches, one effect)
useEffect(() => {
  fetch("/api/dashboard/kpis")...
  fetch("/api/inventory/alerts")...
}, []);
```

This pattern repeats in *every single page*.

**Why this matters:** This is the React equivalent of writing raw SQL in your HTML templates. It works, but it tangles your data logic with your UI logic. You can't test the fetching separately. You can't reuse the fetching pattern. Every page reinvents the wheel.

**The taste move:** Extract custom hooks:
```tsx
// hooks/useProducts.ts
function useProducts() {
  const [products, setProducts] = useState<Product[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);
  // ... fetch logic
  return { products, loading, error };
}
```

Now `eingabe/page.tsx`, `abend/page.tsx`, `emergency/page.tsx`, and `einstellungen/page.tsx` all use `const { products } = useProducts()` instead of each having their own copy of the same fetch logic.

Even better: look into `useSWR` or React Query. They handle caching, revalidation, and deduplication out of the box.

---

## 4. Everything Is "use client"

Every single page is a client component. The entire app is client-rendered. This means:
- Zero SEO benefit from Next.js
- No server-side data fetching
- The browser does all the work
- You're paying for Next.js's complexity but using none of its advantages

**Why this matters:** You chose Next.js (App Router) but you're using it as if it were Create React App. The App Router's entire value proposition is server components and server-side rendering. If every page is `"use client"` with `useEffect` + `fetch`, you could delete Next.js and use Vite + React Router for a simpler, faster setup.

**The taste move:** Either:
1. Use Next.js properly: make pages server components, fetch data on the server, pass it to client components as props. Or
2. Acknowledge this is a SPA and use a simpler framework.

Option 1 would look like:
```tsx
// app/eingabe/page.tsx (server component, no "use client")
export default async function EingabePage() {
  const products = await prisma.product.findMany({ where: { isActive: true } });
  return <EingabeForm products={products} />;
}
```

---

## 5. API Routes That Are Just Prisma Pass-Through

Most of the 55 API routes follow this exact pattern:

```tsx
export async function GET(request: Request) {
  try {
    const data = await prisma.someModel.findMany({ ... });
    return NextResponse.json(data);
  } catch {
    return NextResponse.json({ error: "..." }, { status: 500 });
  }
}
```

There's no middleware, no authentication, no rate limiting, no shared error handling. Each route re-implements the same try/catch + NextResponse pattern. With 55 routes, that's a lot of boilerplate.

**Why this matters:** If you ever need to add auth, logging, or input validation across routes, you'll need to touch all 55 files. There's no shared structure.

**The taste move:**
- Create a wrapper function that handles try/catch and error responses
- Since you're using Prisma directly in both API routes AND the engine, consider whether you even need API routes for everything — server components can call Prisma directly
- At minimum, create a shared `apiHandler` utility that standardizes error responses

---

## 6. The 585-Line CSS File

`globals.css` is 585 lines with a massive `@theme` block defining dozens of CSS custom properties, then redefining them all for dark mode, then defining utility classes that duplicate what Tailwind already provides.

There are "backward-compatible aliases" (line 51-71) — aliases of aliases. `--color-accent` points to `--color-accent-primary`. `--color-profit` points to `--color-accent-profit`. This is complexity that serves no purpose in a project with one developer.

**The taste move:** Delete the aliases. Pick one name for each color and use it everywhere. If a refactor is needed, find-and-replace is your friend. Indirection is not.

---

## 7. Hardcoded German Strings (Despite Having i18n)

The project has a full i18n system with German translations... but also has hardcoded German strings scattered everywhere:

- `eingabe/page.tsx:299`: `"Keine Änderungen zum Speichern."`
- `eingabe/page.tsx:339`: `"Produkt und Menge erforderlich."`
- `eingabe/page.tsx:824`: `"Notiz speichern"`
- `abend/page.tsx`: `"Tagesübersicht"`, `"Waste erfassen"`, `"Restbestand"`, etc.
- `page.tsx:181`: `"Laden fehlgeschlagen"`, `"Nochmal versuchen"`

**Why this matters:** You went to the effort of building an i18n system but then didn't use it consistently. This is half-done work — the worst kind, because it creates the illusion of internationalization while actually not being translatable.

**The taste move:** Either use i18n for everything or don't use it at all. Half-and-half is worse than neither because it misleads anyone reading the code.

---

## 8. Over-Scoped for Its Maturity

The project has 20+ pages: analytics, reports, recipes, menu planning, shift scheduling, HACCP compliance, temperature monitoring, cleaning logs, emergency management, supplier management, purchase orders...

But many of these are thin shells. The test suite has **5 test files** covering only the engine's math utilities, scorer, and guardrails. Zero tests for:
- Any of the 55 API routes
- Any of the 20+ page components
- The suggestion generator (the core feature!)
- Data fetching logic
- User interactions

**Why this matters:** Breadth without depth is a demo, not a product. A coffee shop owner would rather have 3 features that work perfectly than 20 features that are fragile.

**The taste move:** Cut the scope in half. Focus on the core loop: data entry → suggestion generation → feedback. Make that bulletproof with tests. Add features only after the core is solid.

---

## 9. What's Actually Good

Because taste isn't just about criticism:

- **The engine architecture** (`src/lib/engine/`) is genuinely well-structured. Analyzer → Generator → Scorer → Optimizer is a clean pipeline. The files are reasonably sized and focused. This is the best code in the project.
- **Accessibility** is considered: `aria-label`, `role="tablist"`, `aria-expanded`, focus rings. Not perfect, but above average.
- **The design system** (CSS variables, consistent spacing, dark mode) shows design sensibility. The visual direction is strong.
- **Zod is in the dependencies** — schema validation is the right instinct.
- **The Prisma schema** is well-organized with appropriate indexes and cascade rules.

---

## Summary: The Three Things to Do First

If the student fixes only three things, fix these:

1. **Extract shared types, constants, and components.** Kill all the duplication. One source of truth for `Product`, `REASON_OPTIONS`, `Skeleton`, `formatDate`.

2. **Break up the god components.** No file over 200 lines. Each page should be composition of smaller, focused components. Extract custom hooks for all data fetching.

3. **Write tests for the core path.** Suggestion generation, the main API routes, basic smoke tests for key pages. Five well-written tests are worth more than five new features.

The underlying question for the student: **Are you building something, or are you generating something?** Taste is the difference between code that was *thought about* and code that was *produced*. Every line should be there because you decided it should be, not because a tool generated it and you didn't delete it.
