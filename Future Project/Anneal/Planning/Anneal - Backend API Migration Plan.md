---
title: "Anneal - Backend API Migration Plan"
category: Architecture
doc-status: Draft
priority: P1
created: 2026-12-13
updated: 2026-12-13
tags:
  - anneal
  - architecture
  - api
  - nestjs
---

# Anneal - Backend API Migration Plan

This plan moves Anneal's server work out of the Next.js app (`anneal-web`) and into the NestJS API (`anneal-api`). The work goes one slice at a time. Each slice ships on its own branch and sits behind an on/off switch, so the web app can go back to its own code at any point.

Related: [[Anneal - Architecture & Data Model]], [[Anneal - Open Decisions]], [[Anneal - Master Build Tracker]]

---

## 1. Goal and limits

**Goal:** grading, code runs, AI drafting and long jobs run in `anneal-api`. `anneal-web` becomes the interface plus thin server actions that call the API.

**Things that do not change:**

- Students and teachers keep the same screens. Components keep calling the same server actions.
- The database (Supabase) stays the source of truth. Access rules (row-level security and RPCs) still decide who may do what.
- Reference solutions, hidden tests and keys never reach the browser.
- Sign-in stays in the web app (Supabase cookies). The API only checks the user's token.

**Not in scope:** a new database, a mobile app, or changing what any feature does.

---

## 2. Where things stand (2026-12-13)

**Already in `anneal-api` (branch `development`, commit `14a1122`):**

| Part | Where |
| :--- | :--- |
| Env checks (zod), config | `src/config/env.ts` |
| Health and ready checks | `src/health/` |
| Error filter, request ids, logger | `src/common/` |
| Helmet, CORS, `/api/v1` prefix, Swagger (not in production) | `src/app.setup.ts` |
| Rate limits (global and per IP) | `src/rate-limit/` |
| Supabase token check, role from `profiles`, `@Can(RolePolicy, …)` | `src/auth/` |
| Supabase client (`anon`, `forUser(token)`), database types | `src/supabase/` |
| `GET /api/v1/me` | `src/auth/me.controller.ts` |
| CI, commit hook, Discord notifications | `.github/`, `.husky/` |

The API uses the **publishable key plus the user's token**, never the service role key. Keep it that way unless a slice truly needs the service role key (see section 4).

**Still in `anneal-web`:** every server action, the code runners (`lib/runner/`), web page grading (`features/web/`), the agent (`features/agent/`) and the MySQL runner client.

**Git:**

- New branches come from `development`, never from `main`. `main` is the release branch and stays behind until a release.
- Branch names follow `type/short-name`: `feat/`, `refactor/`, `chore/`, `fix/`, `docs/`.

---

## 3. How each slice works

Every slice follows the same pattern:

1. **API:** a Nest module with a controller, a service and tests. The endpoint is protected with `@Can(RolePolicy, '<role>')`, and the request body is checked with a zod schema.
2. **Web:** the existing server action keeps its name and return type. Inside, it either runs the old code or calls the API, depending on a switch:
   ```ts
   if (env.API_URL && env.RUN_VIA_API) return callApi("/assignments/:id/run", body, accessToken);
   // old code stays below until the slice is finished
   ```
3. **Call path:** browser → server action → API. The browser never calls the API directly, so CORS and token handling stay on the server.
4. **Switch on, watch, then remove the old code** in a separate branch once the slice has run cleanly for a while (suggested: one week of real use).

**Shared web helper (build once, in phase 1):** `lib/api/client.ts`. It reads `API_URL` from `lib/env.ts`, gets the user's access token from the Supabase server client, sends `Authorization: Bearer <token>`, sets a time limit, and maps API errors to the existing result shapes (`unavailable`, `rate_limited`, `not_allowed` and so on).

---

## 4. Decisions to make before starting

| #   | Decision                                                                                              | Recommendation                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| :-- | :---------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| D1  | Where the API is hosted                                                                               | **Decided 2026-12-13: Vercel, as a separate project for `anneal-api`. Confirmed working on a preview deployment the same day.** It needed three code fixes (pull request #9 in `anneal-api`, ADR 0004): our own rate limiter instead of the CommonJS `@nestjs/throttler`, a helmet import that type-checks on Vercel, and starting through Express on Vercel. Render stays the fallback if more Vercel quirks appear. **Plan caveat:** a Hobby team only builds when the newest commit is by its GitHub owner (`strata-builds`). **Pre-launch arrangement:** the project stays on the Strata Hobby team. Blaise works on branches and opens pull requests (their previews are blocked); `strata-builds` merges them on GitHub with **"Create a merge commit"** (never squash or rebase), so the newest commit is by `strata` and Vercel builds it, including all of Blaise's changes. Direct pushes by Blaise to `development` do not deploy. Production currently tracks `development`. **Deadline:** move to Pro (Blaise as a member) before the first paying school, because Hobby is for personal, non-commercial use. |
| D2  | How the API reads data the student cannot see (for example `challenge_versions.starter_files` in Run) | Extend the RPCs so they return what the API needs. Do not give the API the service role key unless a slice cannot work without it.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| D3  | How Vercel Sandbox signs in                                                                           | **Resolved by D1.** On Vercel the API signs in automatically (OIDC), so no long-lived token is stored on the API's host. The `SANDBOX_VERCEL_*` token is only for local development. If the API ever moves off Vercel, use a token with the smallest scope Vercel allows and rotate it.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| D4  | Where work that continues after the answer is sent runs (grading, agent runs)                         | A Vercel function can be frozen once it answers, so this work must use `waitUntil` (or Vercel Workflow or Queues for long jobs). Keep the job state in the database. Needed from phase 2; Run does not need it. Also note the API's rate-limit and auth caches are in memory and not shared between instances. Fine at pilot size; add a shared store later.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| D5  | What happens to plain database actions (classes, scores, workspace, admin, account)                   | Leave them in the web app. They are row-level security calls with little logic, and moving them adds a network hop for nothing.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| D6  | Observe (monitoring)                                                                                  | Optional. Re-add `ObserveModule` on its own branch if wanted.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |

Record each answer in [[Anneal - Open Decisions]].

---

## 5. Phases

### Phase 0: Prepare (no feature code)

- [ ] Rename the current branch: `git branch -m refactor/move-code-runner-to-api`
- [x] Fill `anneal-api/.env` from `.env.example`: `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY` (same values as the web app's `NEXT_PUBLIC_SUPABASE_*`)
- [x] Delete `anneal-api/.env.local` (a stale copy of the web app's secrets)
- [x] Delete `OBSERVE_APP_KEY` and `OBSERVE_APP_SECRET` from `anneal-web/.env.local` (placeholders the web app never reads)
- [x] Start the API and call `GET /api/v1/me` with a real user token. Expect `{ id, role, displayName }`.
- [x] D1 decided: Vercel (D3 follows from it). D2, D4 and D5 are still open.
- [x] Preview deployment of `anneal-api` on Vercel works (Strata Hobby team): `/health` 200, and a signed-in `/api/v1/me` returned the profile and role. Needed the three fixes in pull request #9.
- [x] Pull request #9 merged into `development` (2026-12-13)
- [ ] Decide where the production API project lives: the web app's team (Pro, sandbox sign-in by OIDC) or a Pro upgrade of the Strata team. The Strata Hobby project was a test.
- [ ] Confirm the merge-commit arrangement on the first pull request opened by Blaise: after `strata-builds` merges it with a merge commit, the production deploy should succeed
- [ ] Before the first paying school: upgrade to Pro and add Blaise, or move the API to the web app's team if that is on Pro
- [ ] Revoke the "Protection Bypass for Automation" secret that `vercel curl` added to the Strata test project, if that project stays
- [ ] Decide D2, D4 and D5

**Done when:** `/api/v1/me` answers for a teacher and a student, and the decisions are recorded.

### Phase 1: Student Run (first slice)

Branches: `refactor/move-code-runner-to-api` (API) and the same name in `anneal-web`.

**Web repo, migration first:**

- [ ] New migration: `begin_assignment_run` also returns the visible tests for one problem when given a problem id, so the API needs no service role key (D2). Keep the old return fields so the current code still works.

**API:**

- [ ] Copy `lib/runner/` (run, sandbox, sandbox-vercel, judge0, mysql, interpret, compare, types, server) and `lib/runner/languages/` (c, java, sql) into `src/runner/`
- [ ] Replace `server-only` and `lib/env` with Nest `ConfigService`. Add to `envSchema`: `CODE_RUNNER`, `SANDBOX_SNAPSHOT_ID`, `SANDBOX_VERCEL_*` (local development only; deployed on Vercel it signs in by OIDC), `JUDGE0_URL`, `MYSQL_RUNNER_URL`, `MYSQL_RUNNER_TOKEN`
- [ ] Copy the runner tests (Vitest already). Keep the `*.live.test.ts` files out of CI.
- [ ] Copy the slicing helpers Run needs from `fix-set`, `complete-set`, `order-set` and `write-set`
- [ ] Add an `assignments` module: `POST /api/v1/assignments/:id/run`, `@Can(RolePolicy, 'student')`. The body is `{ code, problemId? }`. The answer keeps the shape of today's `RunResult`.
- [ ] Unit tests for the service; one e2e test with the runner mocked

**Web:**

- [ ] `lib/env.ts`: add `API_URL` and `RUN_VIA_API`
- [ ] `lib/api/client.ts` (see section 3)
- [ ] `runCode` calls the API when the switch is on

**Check:**

- [ ] Run works for C, Java, SQL and C++ with the switch on and off
- [ ] Locked, closed, not open and rate limited give the same messages as before
- [ ] An API that is down shows "unavailable", not a crash

**Done when:** the switch has been on in production for a week with no new errors.

### Phase 2: Submit and grading

Same runner as phase 1, plus `grade.ts` and `grading-store.ts`.

- [ ] Move `gradeSubmission` and the grading store into the API (`src/grading/`)
- [ ] `POST /api/v1/assignments/:id/submissions`: starts the submission (existing RPC), answers straight away, then grades (D4)
- [ ] `GET /api/v1/submissions/:id`: status for polling, replacing the work in `getSubmissionStatus`
- [ ] A crash or restart mid-grade must leave the submission retryable, not stuck as "grading". Add a check that finds stuck submissions and grades them again.
- [ ] `submitCode` and `submitAnswer` call the API behind `SUBMIT_VIA_API`
- [ ] Web page grading (`features/web/`): decide whether it moves now or stays in the web app (it needs Chromium). Suggested: leave it for phase 6.

**Done when:** submissions grade correctly through the API, and a forced restart during grading recovers.

### Phase 3: Arcade

- [ ] `runArcadeCode` and `submitArcadeLevel` call the API (reuse the runner and grading from phases 1 and 2)
- [ ] Campaign assign and remove stay in the web app (D5)

### Phase 4: Teacher checks (challenges)

- [ ] `verifyCurrentVersion` and `previewOutput` move to the API. They run the reference solution, so keep these endpoints teacher-only and never return hidden tests.
- [ ] Keep the existing limits: verify 6 per minute, fill 20 per minute
- [ ] Create, save, archive, delete and duplicate stay in the web app (D5)

### Phase 5: The agent

This is the largest slice, and long-running.

- [ ] Move `features/agent/` (pipelines, prompts, quota, Gemini client) into `src/agent/`. Consider `@nestjs/ai` as the AGENTS.md note suggests, but only if it does not change prompt behaviour.
- [ ] Add to `envSchema`: `GEMINI_API_KEY`, `GEMINI_TIER`, `AGENT_DAILY_LIMIT`, `AGENT_FIVE_HOUR_TOKEN_LIMIT`, `AGENT_MONTHLY_TOKEN_LIMIT`
- [ ] `startAgentRun`, `cancelAgentRun`, `getAgentRunStatus`, `sendAssistantMessage` and `getMyAiUsage` call the API behind `AGENT_VIA_API`
- [ ] Runs store their state in `agent_runs` already. Make sure a restart marks unfinished runs as failed or resumes them.
- [ ] Compare token use before and after on the same prompts. It must not go up.

### Phase 6: SQL Labs and web page grading

- [ ] `inspectSqlLabDatabase` and `runMysqlShellCommand` move to the API (needs `MYSQL_RUNNER_URL` on the API host). This waits on SQL Labs hosting, which is on hold: the MySQL runner's Render files are ready on the `anneal-web` `development` branch (`mysql-runner/mysql/`), but nothing is hosted yet.
- [ ] Web page grading: the API host runs Chromium, or calls the hosted `web-runner`. Decide when this phase starts.

### Phase 7: Clean up

- [ ] Remove the old code paths and switches from the web app, one slice at a time
- [ ] Remove the runner, Gemini and Sandbox variables from the web app's env (local, Vercel preview, Vercel production)
- [ ] Remove `lib/runner/` from the web app once nothing imports it
- [ ] Update [[Anneal - Architecture & Data Model]] and `docs/operations/runbook.md`

---

## 6. Environment variables by phase

| Variable | Web app | API | Moves in |
| :--- | :--- | :--- | :--- |
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Keep | As `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY` | Phase 0 |
| `API_URL` | Add | — | Phase 1 |
| `RUN_VIA_API`, `SUBMIT_VIA_API`, `AGENT_VIA_API` | Add, then remove in phase 7 | — | Phases 1, 2, 5 |
| `CODE_RUNNER`, `SANDBOX_*`, `JUDGE0_URL` | Remove in phase 7 | Add | Phase 1 |
| `MYSQL_RUNNER_URL`, `MYSQL_RUNNER_TOKEN` | Remove in phase 7 | Add | Phase 1 (Run) and phase 6 (labs) |
| `WEB_RUNNER_*`, `WEB_CHROMIUM`, `WEB_CHROME_PATH` | Remove in phase 7 | Add if web grading moves | Phase 6 |
| `GEMINI_*`, `AGENT_*` | Remove in phase 7 | Add | Phase 5 |
| `SUPABASE_SERVICE_ROLE_KEY` | Keep while the web app needs it | Only if D2 forces it | — |
| `ADMIN_EMAILS` | Keep | Not needed | — |
| `CORS_ORIGINS`, `THROTTLE_*`, `TRUST_PROXY_HOPS`, `PORT` | — | Already there | Done |

Each environment needs its own values: local `.env` files, Vercel preview, Vercel production, and the API host. Never copy `127.0.0.1` addresses to a hosted environment.

---

## 7. Hosting the API

- [ ] Create a second Vercel project from the `anneal-api` repo, branch `main` for production (D1). Follow Vercel's NestJS guide for the build settings.
- [ ] Set `NODE_ENV=production`, `CORS_ORIGINS` (the web app's address), `TRUST_PROXY_HOPS=1` (Vercel's proxy), `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY`, plus the variables for the phases already done. Set them separately for preview and production.
- [ ] Check `/health` answers on the deployed address
- [ ] Set `API_URL` in the web project to the API's address
- [ ] Put the API in the same region as the web project's functions and as Supabase, so the extra hop stays short
- [ ] Link the project with `vercel link`, so Sandbox OIDC works; do not copy `SANDBOX_VERCEL_*` tokens into production

**Cost:** no new host. A second Vercel project on the same plan adds no seat; its functions are billed by usage like the web project's, so expect a small increase from the extra hop and any `waitUntil` time. If D4 later needs Redis or a queue, add that then. Sandbox, Gemini and Supabase costs do not change; they only move to a different caller.

**Fallback:** if the preview deployment does not work, host on Render (Starter $7, about ₱450 a month to start) and add the `SANDBOX_VERCEL_*` token there.

---

## 8. Risks

| Risk | What to do |
| :--- | :--- |
| The extra hop makes Run slower | Same region for both. Measure Run time before and after phase 1. |
| The runner lives in both repos during the move | Change runner code only in the API once phase 1 starts. Remove the web copy in phase 7. |
| Grading or agent work is lost on a restart | Job state in the database, plus a check for stuck jobs (phases 2 and 5) |
| A secret ends up in two places | Move each variable, then remove it from the web app in the same week |
| The API host is down | The switches let the web app go back to its own code until phase 7 |
| Too much at once | One slice per branch and one pull request per repo, merged into `development` |

---

## 9. Order and rough size

| Phase | Size | Depends on |
| :--- | :--- | :--- |
| 0. Prepare | Small | — |
| 1. Student Run | Medium | 0, D2 |
| 2. Submit and grading | Large | 1, D4 |
| 3. Arcade | Small | 2 |
| 4. Teacher checks | Small | 1 |
| 5. Agent | Large | 0, D4 |
| 6. SQL Labs and web grading | Medium | 2, SQL Labs hosting |
| 7. Clean up | Small per slice | Each slice done |

Phases 4 and 5 can run beside phases 2 and 3, because they share nothing but the runner.

---

## 10. Open questions

- Is the split worth it for the MVP? All-in-Vercel still works, and the split costs time and a second host. Revisit if launch dates slip.
- Should the web app ever call the API from the browser (for live progress, for example)? If so, CORS and token refresh need work. Not needed for any phase above.

## Update 2026-12-14: Strata accounts

- **Supabase:** one new project on the Strata account (`wqofagqfytuyfzbneiab`, Southeast Asia) is shared by the web app and the API. All 37 migrations are applied. Old-project data was not restored; the built-in C Fundamentals Dungeon campaign is seeded by migration and matches. The old project stays as a safety net. ADR 0003 updated (pull request pending).
- **Vercel:** `anneal-web` now exists on the Strata team. A preview of `development` serves the real app. The production branch is still `main` (blank starter) until the first real deploy, which is postponed by choice.
- **Admin:** `/admin` opens only for emails in `ADMIN_EMAILS`. The first teacher account is made by signing up as a student and promoting it in the SQL editor. Later teachers use invite codes from `/admin`.
- **Sign-up:** confirm-password field added (web pull request #3, merged).
- **Still to do:** Sandbox snapshot built in the Strata team, then `SANDBOX_SNAPSHOT_ID` and `CODE_RUNNER=sandbox` set together; update `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` on the Strata `anneal-api` project; Supabase Site URL and redirect URLs; set `ADMIN_EMAILS` on Vercel; revoke the bypass secret; delete the old-project dump; later, a separate dev project.
