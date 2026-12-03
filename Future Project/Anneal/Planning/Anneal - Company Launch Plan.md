---
title: "Anneal - Company Launch Plan"
category: Business & Infrastructure Plan
doc-status: Draft
priority: P1
created: 2026-12-03
updated: 2026-12-03
tags:
  - anneal
  - planning
  - infrastructure
  - pricing
---

# Anneal - Company Launch Plan

What it takes to run Anneal as a real product for schools, from today's thesis build to a paid service, and what each part costs.

Planning size used throughout: **50 teachers x 200 students = 10,000 students**, with a small pilot (1 school, about 5 teachers and 500 students) first.

Related: [[Anneal - Overview & Roadmap]] · [[Anneal - Architecture & Data Model]] · [[Anneal - Open Decisions]] · [[Anneal - Master Build Tracker]]

> [!warning] Prices
> Prices were checked on 2026-12-03 from public pricing pages and third-party summaries, and some sources disagreed. Hetzner raised prices in June 2026. Check each provider's pricing page again before paying for anything. Where a number is my estimate rather than a listed price, it says "estimate".

---

## 1. Where Anneal is today

| Part                       | What runs it now                                        | Cost now                                        |
| :------------------------- | :------------------------------------------------------ | :---------------------------------------------- |
| App (Next.js)              | Vercel Hobby, project `annealhub`                       | Free                                            |
| Database and sign-in       | Supabase Free                                           | Free                                            |
| AI drafting                | Gemini API, free tier (`GEMINI_TIER=free`)              | Free                                            |
| C and Java runner          | Vercel Sandbox, switchable to Judge0 with `CODE_RUNNER` | Free (Hobby: 5,000 sandbox creations a month)   |
| SQL runner                 | Judge0 (`JUDGE0_URL`), MySQL runner optional            | Free (public Judge0, which has been unreliable) |
| Web runner (HTML, CSS, JS) | `web-runner/` Docker container, or in-process Chrome    | Free or the cost of its host                    |

Fine for a class. Not allowed or not safe for a business, for three reasons:
- **Vercel Hobby is for personal, non-commercial use.** A paid product must be on Pro.
- **Gemini free tier:** Google may use what is sent to improve its products and people may read it. Student and teacher content must go through a paid key.
- **Supabase Free** pauses inactive projects and has no daily backups suited to school data.

---

## 2. The plan, stage by stage

### Stage 0. Company basics (before any school pays)
- [ ] Register the business (sole proprietorship or company, per local rules). Cost depends on the country and is not included below.
- [ ] Buy a domain, for example `anneal.app` or a `.com`. **About $10 to $20 a year** (estimate).
- [ ] Write a privacy policy and terms of service that cover student data. Check the local data privacy law that applies to schools and minors.
- [ ] Prepare a short data processing agreement for schools: what is stored, where, for how long, and who can see it.
- [ ] Open a business bank account and a payment method for the services below.

### Stage 1. Move to production plans
- [ ] **Vercel Pro** for the `annealhub` project. Set a spend limit and alerts.
- [ ] **Supabase Pro**: daily backups, no pausing, room for 10,000 students. Turn on point-in-time recovery later if a school asks for it.
- [ ] **Gemini paid tier**: turn on Cloud Billing for the key's project, then set `GEMINI_TIER=paid`. Keep the per-teacher limits (`AGENT_DAILY_LIMIT`, token caps).
- [ ] **Email**: Supabase's built-in email is rate limited and not meant for production. Add your own SMTP (Resend) for sign-up, invite and password emails, sent from your domain.
- [ ] Point the domain at Vercel. Use Cloudflare or your registrar for DNS.

### Stage 2. One runner server (the main cost saving)
One small server runs both runners in Docker, with Vercel Sandbox kept as a backup.

- [ ] Rent one VPS: **4 vCPU, 8 GB memory** (for example a Hetzner CX or CPX plan, or DigitalOcean).
- [ ] Run **Judge0 (self-hosted)** with Docker Compose for C, Java and SQL. Judge0 jails each program with `isolate`, which a plain container does not do. Check its cgroup requirement against the server's Linux version before you start: budget an afternoon.
- [ ] Run **`web-runner/`** on the same server (1.5 CPU and 1.5 GB as set in its compose file).
- [ ] Put **Caddy** in front for HTTPS (already in `web-runner/Caddyfile`). Give both runners a token (`JUDGE0_AUTH_TOKEN`, `WEB_RUNNER_TOKEN`).
- [ ] Firewall: only ports 80 and 443 open. Programs run with no network.
- [ ] Switch the app: `CODE_RUNNER=judge0`, `JUDGE0_URL=https://runner.<your-domain>`.
- [ ] **Fallback:** if Judge0 fails, send the run to Vercel Sandbox instead. The runner switch in `lib/runner/server.ts` already chooses per request, so this is a small change.

Why: the runner server costs the same whether students press Run 20 times or 200 times. Vercel Sandbox costs more the more they press.

### Stage 3. Cut the number of runs
- [ ] **Cache results.** Same code and same input give the same output. Store results by a hash of language, source and input, and reuse them. This covers unchanged resubmits and teacher re-verification.
- [ ] **Limit presses per student**, for example a few seconds between Runs and a cap per minute.
- [ ] Already done: one machine per submission, compile once, skip the remaining tests after a compile error or timeout.
- [ ] **Later:** run the Run button in the student's browser (WebAssembly), and keep Submit on the server so grades cannot be faked. Easy for Python and JavaScript, harder for C and Java. Only do this if run costs grow.

### Stage 4. Know when something breaks
- [ ] **Uptime checks** on the app, `/health` of the web runner and Judge0 (UptimeRobot or Better Stack free plans).
- [ ] **Error reporting** for the app (Sentry free plan to start).
- [ ] **Usage numbers**: count `[sandbox]` and runner log lines per day, drafts per teacher, and active students. `npm run ops:report` is the starting point.
- [ ] **Backups you have tested**: restore a Supabase backup into a spare project once before the first school starts.
- [ ] A runbook for "runner down", "AI down" and "database down" (extend `docs/operations/runbook.md`).

### Stage 5. Pilot with one school
- [ ] 5 teachers, about 500 students, one term.
- [ ] Measure: presses per student per month, drafts per teacher per week, peak runs per minute before deadlines, monthly bill.
- [ ] Fix what teachers ask for. Decide pricing from the real cost per student.

### Stage 6. Grow to 50 teachers and 10,000 students
- [ ] Add a second runner server when the first is often busy at deadlines, with the app sending runs to either.
- [ ] Upgrade Supabase compute if database CPU stays high.
- [ ] Add a queue in front of the runners only when deadline peaks cause timeouts.

---

## 3. What it costs

### Monthly cost at each stage

| Service | Today (thesis) | Pilot (500 students) | 10,000 students | Needs payment? |
| :--- | :--- | :--- | :--- | :--- |
| Vercel (app hosting) | Free (Hobby) | $20 (Pro) | $20 + usage over the $20 credit | **Yes**, Pro required for business use |
| Supabase (database, sign-in) | Free | $25 (Pro) | $25 to about $135 with bigger compute | **Yes** |
| Runner server (Judge0 + web runner) | Not needed | About €10 to €25 | About €20 to €50 (one or two servers) | **Yes** |
| Vercel Sandbox (backup runner) | Free on Hobby | About $0 (inside Pro credit) | A few dollars as backup only | Only above Pro's credit |
| Gemini API (AI drafting) | Free tier | About $5 | About $20 to $100 | **Yes**, paid tier required for real users |
| Email (Resend) | Not needed | Free (3,000 emails a month) | Free, or $20 (Pro, 50,000 emails) | Only above 3,000 a month |
| Domain | Not needed | About $1 to $2 a month | About $1 to $2 a month | **Yes**, paid yearly |
| DNS (Cloudflare) | Not needed | Free | Free | No |
| Uptime checks | Not needed | Free plan | Free plan | No |
| Error reporting (Sentry) | Not needed | Free plan | Free plan, or about $26 for Team | Only at larger volume |
| GitHub (code) | Free | Free | Free | No |
| **Total (estimate)** | **$0** | **About $60 to $80 a month** | **About $110 to $330 a month** | |

At 10,000 students that is roughly **$0.01 to $0.03 per student per month**.

### Notes on each price

- **Vercel Pro:** $20 a month platform fee, includes one deploying seat and a $20 monthly usage credit. Extra seats with deploy rights are $20 each. Viewer seats are free. Unused credit does not carry over. ([Vercel Pro plan](https://vercel.com/docs/plans/pro-plan))
- **Supabase Pro:** $25 a month, includes Micro compute and a $10 compute credit, 8 GB disk then $0.125 per GB, and 100,000 monthly active users included. Bigger compute is extra, for example Large at about $110 a month. ([Supabase pricing](https://supabase.com/pricing), [MAU usage](https://supabase.com/docs/guides/platform/manage-your-usage/monthly-active-users))
- **Hetzner runner server:** prices rose on 15 June 2026. Third-party listings before the rise show 4 vCPU / 8 GB plans at about €11 to €16 a month. Expect more now. IPv4 is €0.50 a month extra. ([Hetzner price adjustment](https://docs.hetzner.com/general/infrastructure-and-availability/price-adjustment/), [Hetzner cloud plans](https://www.hetzner.com/cloud/regular-performance))
- **Vercel Sandbox:** Active CPU $0.128 per hour. Older rate card: memory $0.0106 per GB-hour, $0.60 per million sandboxes created. Usage first comes out of the Pro $20 credit. ([Vercel Sandbox pricing](https://vercel.com/docs/sandbox/pricing))
- **Gemini 2.5 Flash, paid tier:** about $0.30 per million input tokens and $2.50 per million output tokens. Half that with Batch. ([Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing))
  - One draft is about 1,100 input and 1,400 output tokens per call, 3 to 5 calls (measured 2026-11-14). That is about **$0.01 to $0.02 per draft**.
  - 50 teachers making 20 drafts a week is about 4,000 drafts a month, or about **$40 to $80**. The daily limit caps the worst case.
  - Check which model `docs/agent-evals/` chose. A different model has different prices.
- **Resend:** free plan 3,000 emails a month (100 a day). Pro $20 a month for 50,000. ([Resend pricing](https://resend.com/pricing))

### If you stay on Vercel Sandbox instead of a runner server

From the earlier comparison, for 10,000 students, using CPU and memory rates and assuming about 3 seconds of CPU and 5 seconds of a 4 GB machine per press:

| Presses per student per month | Runs | Vercel Sandbox (estimate) | Own runner server |
| :--- | :--- | :--- | :--- |
| 20 | 200,000 | About $33 | About €20 to €50, flat |
| 50 | 500,000 | About $83 | About €20 to €50, flat |
| 100 | 1,000,000 | About $166 | About €20 to €50, flat |

RapidAPI's hosted Judge0 at $0.0017 per submission would be $340 to $1,700 a month for the same runs, so it is not an option.

**Rule:** start on Vercel Sandbox while the pilot is small (it is inside the Pro credit). Move to the runner server when the sandbox part of the bill is more than the server would cost, about 300,000 runs a month.

---

## 4. What does not need payment

- GitHub for code and pull requests.
- Cloudflare DNS.
- Uptime checks (free plans).
- Sentry error reporting (free plan) at pilot size.
- Resend email up to 3,000 a month.
- Vercel Sandbox, but only while usage stays inside Pro's $20 credit (and Hobby is not allowed for a business).
- Your own tools: Obsidian, VS Code, the Supabase and Vercel CLIs.

Everything else in the table needs a paid plan once real schools use Anneal.

---

## 5. Risks and what to do about them

| Risk | What to do |
| :--- | :--- |
| Runner server goes down at a deadline | Automatic fallback to Vercel Sandbox; uptime alert to your phone. |
| A student's program attacks the server | Judge0's `isolate` jail, no network, memory and time limits, server holds nothing else of value. |
| AI bill jumps | Per-teacher daily and monthly token caps already exist; set a budget alert in Google Cloud. |
| Vercel bill jumps | Spend limit and alerts in Vercel. |
| Data loss | Supabase daily backups, plus a restore tested before the first school starts. |
| A school asks where data is stored | Choose Supabase and runner regions near your schools, and state them in the data agreement. |

---

## 5b. Pricing at ₱549 per teacher per month

Assumes ₱57 to the dollar, about 30 students per teacher, 50 code runs per student per month, and every teacher paying the full price. Estimates, not quotes.

Cost per teacher: Gemini about ₱68, payment fees about ₱19 (3.5%, check the real rate), Sandbox runs about ₱14. Net about ₱450 per teacher.

| Paying teachers | Revenue / month | Variable cost | Fixed cost | Profit before staff and tax |
|---|---|---|---|---|
| 5 | ₱2,745 | ₱3,056 total | | about -₱310 |
| 6 (break-even) | ₱3,294 | ₱3,150 total | | about +₱140 |
| 10 | ₱5,490 | | | about ₱2,000 |
| 100 | ₱54,900 | ₱10,100 | ₱4,700 | about ₱40,000 |
| 250 | ₱137,000 | ₱25,000 | ₱11,400 | about ₱100,000 |
| 500 | ₱274,500 | ₱50,500 | ₱22,800 | about ₱201,000 |
| 1,000 | ₱549,000 | ₱101,000 | ₱45,600 | about ₱402,000 |

Not in the table:
- Staff: part-time support about ₱15-20k at 100 teachers, full-time about ₱35-40k at 250, a small team at 500.
- Tax: about 3-8% of revenue. VAT (12%) once yearly sales pass ₱3M, around 455 teachers. Check with an accountant.
- Churn: at 5% a month, 5 new teachers per 100 just to stay level.
- School discounts: a 20% discount (about ₱440 a teacher) drops profit at 100 teachers from about ₱40k to about ₱29k.

Milestones:
1. 10 teachers: covers its costs.
2. 100 teachers: part-time income, about ₱20-40k a month.
3. 250 teachers: full-time income, about ₱60k a month.
4. 500+ teachers: VAT registration and a small team.

What changes as it grows:
- Around 250 teachers: bigger Supabase compute (about $110) and error monitoring.
- Around 500 teachers: about 750,000 runs a month, so the Docker runner server starts to pay off.
- Gemini is two-thirds of variable cost. Cache similar drafts, cap drafts per teacher, or use a cheaper model past about 250 teachers.
- Sell to schools on a flat plan (for example ₱2,500 a month for up to 8 teachers) instead of one teacher at a time.

---

## 6. Order of work, in short

1. Company basics, domain, privacy policy.
2. Vercel Pro, Supabase Pro, Gemini paid key, Resend email.
3. Monitoring and a tested backup restore.
4. Pilot one school on Vercel Sandbox, measuring presses per student.
5. Runner server with Judge0 and the web runner, Sandbox as fallback.
6. Result cache and per-student press limits.
7. Grow to 50 teachers; add a second runner server and bigger database compute only when the numbers say so.
