# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Pranešimai WEB is the VMVT (Valstybinė maisto ir veterinarijos tarnyba) client app for filling in surveys/reports about food and veterinary services. It is a thin client: surveys, pages, questions, conditions and sessions all come from the backend, the [Pranešimai API](https://github.com/vmvt-devhub/pranesimai-api-fork) (sibling repo `../pranesimai-api-fork`). UI text is Lithuanian.

## Commands

Yarn 1 (`packageManager` pins yarn 1.22), Node `>=20 <23`.

```bash
yarn install
yarn start          # Vite dev server on http://localhost:8080
yarn build          # tsc (type check, noEmit) + vite build -> dist/
yarn serve          # vite preview of dist/
yarn lint           # eslint, config @aplinkosministerija/eslint-config-biip-react
yarn tsc            # type check only
yarn test           # vitest; no test files exist yet
yarn test <pattern> # run matching test files
```

Copy `.env.example` to `.env` before `yarn start`. A husky pre-commit hook runs `lint-staged` (prettier + eslint on staged files; prettier config `@aplinkosministerija/biip-prettier-config`).

## Architecture

**API access goes through relative paths.** `src/utils/api.tsx` exports a singleton `api` (axios, `withCredentials: true`) whose interceptor prefixes every URL with `/api`. In dev, `vite.config.mts` proxies `/api` to `VITE_PROXY_URL` (and `/register` to `VITE_REGISTER_PROXY_URL`), stripping the prefix. Auth and survey sessions are cookie-based; there is no token handling in the client. Add new endpoints as methods on the `Api` class.

**Routing** (`src/utils/routes.tsx`, Lithuanian slugs): `/` survey list, `/autentifikacija` auth type choice, `/pranesimas?pageId=<responseId>` survey page, `/pabaiga` end, `/mano` and `/mano/:id` the logged-in user's submitted reports. Unknown paths redirect to `/`. On load, `App.tsx` queries `sessions/current`; if a session exists it navigates to `/pranesimas` with the session's `lastResponse`, so users resume an unfinished survey.

**Survey flow.**

1. `Surveys.tsx` lists surveys. Starting a survey is a native HTML `<form>` POST to `/api/sessions/start` (fields `survey`, `auth`), not an axios call; the backend creates the session cookie and redirects. Anonymous users first go through `AuthTypeSelection.tsx`, which offers anonymous vs authenticated depending on the survey's `authType` (`OPTIONAL`/`NONE`/`REQUIRED`) and `anonymousAuthAvailable`.
2. `pages/Survey.tsx` renders one page at a time. `pageId` in the query string is a response id: it loads `responses/:id` (populated with page + questions) and posts answers to `responses/:id/respond`, which returns `nextResponse` (absent means go to `/pabaiga`). Back navigation uses `previousResponse`.
3. `renderField` maps `QuestionType` (`src/utils/constants.ts`) to components in `src/components/fields/`. To support a new question type, add it to the enum and to this switch. Answers are kept in one `values` object keyed by question id.
4. Client-side rules in `Survey.tsx`: questions with `condition` (one or an array; all must match, `MULTISELECT` matches by inclusion) are hidden. Hidden questions are never required. `customLogic` `select_N` caps multiselect choices (default 5). A question whose `hint` is `+37000000000` is validated as a Lithuanian phone number. `FILES` uploads go to `files/upload` immediately, and the returned file metadata is stored as the answer. `LOCATION` embeds an iframe from `https://maps.biip.lt` that communicates via `postMessage`. `ADDRESS` uses the `addresses/*` search endpoints.

**User login and reports.** `UserProvider` (`src/utils/hooks.tsx`) loads `auth/current` through React Query and exposes `useUser()` (`user`, `isLoggedIn`). Login is a native form POST to `/api/auth/start` from `Header.tsx`; logout calls `auth/logout`, then reloads the page. `MySurveys`/`SurveyDetail` read `reports/my` and `reports/my/:id` and map backend statuses (`SUBMITTED`, `APPROVED`, `PHYSICALCHECK`, ...) to Lithuanian labels and tag colors defined in those files.

**State.** No global store: server state lives in TanStack React Query (`QueryClient` in `src/index.tsx`), the user lives in `UserContext`, and everything else is local component state. Styling uses styled-components with the theme and `device` media queries in `src/styles/index.ts`. Shared texts are in `src/utils/texts.ts`. Toasts use react-toastify.

## Config

- `.env.example`: `NODE_ENV`, `PORT`, `VITE_PROXY_URL`, `VITE_REGISTER_PROXY_URL`. The proxy targets apply to the dev server only.
- Docker build args: `ENVIRONMENT`, `VERSION` (exposed as `VITE_ENVIRONMENT`, `VITE_VERSION`; currently not read in `src`).

## Build and deploy

- `Dockerfile`: builds with `node:20-alpine` (`yarn build`), then serves `dist/` from `caddy:2.6-alpine` on port 80. `caddy/Caddyfile` only serves static files with SPA fallback to `index.html`. It does not proxy `/api`, so in deployed environments the `/api` routing to the backend must come from infrastructure outside this repo.
- `.github/workflows/ci.yml`: on PRs and on pushes to `main`, checks that the Docker image builds (reusable AplinkosMinisterija action, no push).
- `publish-test.yml` (push to `main` or manual) and `publish-prod.yml` (manual only) run `yarn build`, upload `dist` as an artifact, then call deployment trigger URLs stored in repo secrets.
