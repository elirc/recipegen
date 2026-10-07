# weeknight — recipe generator (baseline)

A small Next.js 16 / React 19 app: type the ingredients you have, pick a time limit (15/30/45/60 min) and a few preferences, and a server route asks Claude for **three** weeknight dinner recipes. Results can be scaled by servings, shared by link, favourited, and revisited from a local history. There is no database and no account: history and favourites live in the browser's `localStorage`.

This repository is the **original, pre-hardening version** (single commit, "Initial commit — weeknight recipe generator"). The sibling repository `recipegen-app` contains the same UI plus runtime validation, a testable orchestrator and a 46-case test suite. Ignoring line endings, every file under `app/`, `components/` and `lib/` here is identical to `recipegen-app` **except** `app/api/recipes/route.ts` and `lib/storage.ts`; `recipegen-app` keeps exact copies of those two originals in `astraupskill/snapshots/`. Read this repo as the "before" picture.

## Getting started

```bash
npm install
cp .env.example .env.local      # then put a real key in ANTHROPIC_API_KEY
npm run dev                     # http://localhost:3000
```

Scripts: `dev`, `build`, `start`, `lint`. There is **no test script and no test directory** in this version.

## How it fits together

| Route | File | Purpose |
| --- | --- | --- |
| `/` | `app/page.tsx` → `app/HomeClient.tsx` | Ingredient chips, time options, preference chips, submit |
| `/results` | `app/results/page.tsx` | Reads `sessionStorage.currentResult`, renders 3 `RecipeCard`s, "Give Me 3 More" |
| `/history` | `app/history/page.tsx` | Past generations from `localStorage` |
| `/favorites` | `app/favorites/page.tsx` | Favourited recipes from `localStorage` |
| `/recipe/[share]` | `app/recipe/[share]/page.tsx` | Decodes a base64 recipe embedded in the URL (`lib/share.ts`) |
| `POST /api/recipes` | `app/api/recipes/route.ts` | The only server code |

Supporting code: `lib/types.ts` (TypeScript interfaces only — no runtime checks), `lib/scaling.ts` (servings ratio and fraction formatting), `lib/share.ts` (base64 share links), `lib/storage.ts` (history capped at 50, favourites toggle).

### The API route, step by step (`app/api/recipes/route.ts`)

1. `:106-116` — IP from `x-forwarded-for`, then `x-real-ip`, else `"unknown"`; more than 10 requests/minute from one key → 429 (`checkRateLimit`, `:10-20`, backed by the module-level `Map` at `:8`).
2. `:118-123` — `request.json()`; a JSON syntax error → 400.
3. `:125-129` — the decoded body is **destructured through a type assertion**. If the body is the valid JSON `null`, this line throws a `TypeError` that nothing catches, so the request fails with a framework 500 instead of a 400.
4. `:131-145` — hand-written checks: ingredient array length 2–20 (but not that items are strings), `timeLimit` in {15,30,45,60}, `preferences.dietary` is an array and `servings` is a number. `skillLevel`, `allowMissingOne`, dietary values and the servings range are not checked.
5. `:147-164` — `callClaude` up to twice. The error message on final failure mentions the API key.
6. `callClaude` (`:83-103`) reads `message.content[0]` (assumes the first block is text), `JSON.parse`s it, and calls `validateRecipes`.
7. `validateRecipes` (`:72-81`) checks only: an array of 3, each with truthy `id`/`title`/`description` and array-typed `ingredients`/`steps`. It then returns `r as Recipe` — amounts, units, step order, `totalMinutes` and `servings` are never checked against the request.

### Storage (`lib/storage.ts`)

`getHistory` and `getFavorites` return `JSON.parse(raw) as ...[]` (`:21`, `:55`). Valid JSON of the wrong shape — for example `{}` — is returned as-is, and `app/history/page.tsx:63` then calls `history.map(...)` on an object. `saveToHistory` (`:7-15`) and `toggleFavorite` (`:35-49`) write whatever they are given.

## Known issues in this baseline

| Issue | Where | Fixed in `recipegen-app`? |
| --- | --- | --- |
| `null` body crashes the route (500 instead of 400) | `route.ts:125` | Yes — `lib/validation.ts` + `lib/generation.ts` |
| Ingredient items, skill level, boolean flag and servings range unchecked before a paid call | `route.ts:131-145` | Yes |
| Provider output trusted after a shallow check; time/servings not compared to the request | `route.ts:72-81` | Yes |
| Corrupt `localStorage` of the wrong shape breaks history/favourites | `lib/storage.ts:21`, `:55` | Yes — per-entry recovery |
| Share link decoded with a cast, no validation | `lib/share.ts:17` | **No** |
| `sessionStorage` result parsed without validation | `app/results/page.tsx:37` | **No** |
| Rate limit keyed on client-controlled header, never pruned | `route.ts:8-20`, `:106-109` | **No** |
| Model-chosen recipe ids used as global favourite keys | `lib/storage.ts:38` | **No** |
| No tests | — | Yes (46 cases, parsers/orchestration/storage only) |

## Suggested exercise

**Goal:** see the baseline's runtime gap for yourself. **Check:** with the dev server running, `curl -X POST localhost:3000/api/recipes -H "content-type: application/json" -d "null"` returns a 500 (not a 400) and the dev-server terminal shows a `TypeError` from the destructuring on line 125. Run the same request against `recipegen-app` and expect a 400 with `Request must be an object.`
