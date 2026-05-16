# Backend Engineer — Scope of Work

**Project:** direct-hire.app — AI-powered cold-outreach tool for job seekers.
**Engagement:** first human backend engineer on the project. Three workstreams, in priority order: (1) audit the backend and surface issues we haven't named yet, (2) make Gmail integration watertight, (3) organize and optimize the company/lead datasources + search. The audit framing is real — we expect findings the doc doesn't anticipate, and we want the engineer to bring them.
**For:** prospective hire screen / cofounder shortlist.

---

## Codebase at a glance

- **Stack:** Convex backend (TypeScript, serverless functions + reactive Postgres-shaped store), React + Vite + Tailwind frontend, Clerk auth, Stripe billing, Apollo + CoreSignal as third-party data sources, Gmail + Outlook as send paths.
- **Repo size, backend only:** ~17.4k lines of TypeScript across ~30 files in `convex/`. Largest single files: `emailGeneration.ts` (2.5k), `corpus.ts` (1.9k), `companies.ts` (1.3k), `gmail.ts` (1.3k), `profiles.ts` (1.2k).
- **Schema:** 18 tables in `convex/schema.ts` — `profiles`, `emails`, `contacts`, `companies` (Apollo-backed), `cs_companies` (CoreSignal-backed, parallel), `apollo_leads`, `scheduled_followups`, `chat_threads/messages`, `events`, plus billing + auth state.
- **Cron surface:** 13+ jobs in `convex/crons.ts` — scheduled-send loops (Gmail + Outlook), Gmail sent-state sync, autopilot cycle, bounce checks, plus a fleet of corpus ingestors (Greenhouse, Lever, Ashby, Workable, SmartRecruiters, Techstars, Antler, YC, TechCrunch funding RSS, GitHub trending).
- **Frontend:** Vite + React + Tailwind, talks to Convex via the generated typed client. Out of scope for this engagement.
- **Branch model:** `dev` → `main`, both protected, required CI: TypeScript / Lint / Tests / Build + CodeRabbit. Staging at `dev.direct-hire.app`, prod at `direct-hire.app`.

---

## What the product does, in two sentences

A user connects Gmail (or Outlook), tells us their target role, and the system finds companies + people, drafts personalized outreach, and either sends on a schedule or runs fully autonomously ("Autopilot"). Credits are called "bread" — 1🍞 per lead found, 1🍞 per draft generated; subscription tiers from $9 to $349/mo.

---

## Scope of work

### 1. Audit pass

Goal: independent read of the backend, surfacing what we've missed.

We've been moving fast with a small team and a lot of AI-assisted review. Some things are over-built, some are under-built, and some are wrong in ways that haven't surfaced as bugs yet. We want a senior outside read.

Suggested starting points:
- **Data model.** 18 tables in `schema.ts`. Look for state machines split across columns, denormalizations that have drifted, indexes that don't match the read patterns.
- **Error handling + observability.** Walk the cron paths and the user-facing actions. Where do failures get swallowed? Where do we lack the events we'd need to debug a prod incident? `convex/events.ts` is the current sink — coverage is uneven.
- **Security surface.** Token encryption (`tokenCrypto.ts`), webhook signatures (Stripe, Gmail push), Convex auth boundaries on internal vs. public functions. We've had no incidents, which means either the surface is clean or we haven't noticed.
- **Cost surface.** Apollo, CoreSignal, Anthropic, Stripe all charge per call. Where are we paying for things we don't use, or paying twice for the same thing?
- **Test coverage.** We have some, we want more. The audit should propose what's worth testing — not "test everything," but "here are the five paths where a regression would be invisible until a user complained."
- **Dead code, orphaned migrations, half-finished features.** Flag and propose removal.

Deliverable: a written audit, scoped at whatever depth the engineer thinks earns its keep. Recommendations ranked by severity. We expect this to reshape priorities for workstreams 2 and 3 below — those are our current best guess at what matters, not a contract.

### 2. Gmail watertight

Goal: zero data drift between our DB and the user's actual Gmail state; correct handling of every reply class; bounce + send-failure observability.

Touch surface: `convex/gmail.ts` (1.3k LoC), `convex/emails.ts` (state transitions), `convex/scheduled_followups`, plus the OAuth flow in `convex/http.ts`.

In scope:
- **OAuth + token lifecycle.** Auth URL, code exchange, refresh, revoke. Currently in pre-prod with Google verification in flight. Harden refresh, token-encryption at rest (`tokenCrypto.ts`), and graceful re-auth UX when refresh fails.
- **Send path.** `sendEmail`, `sendScheduledEmails` (cron every 15min), `syncDraftsToGmail`. Verify idempotency on retry, RFC 822 message ID handling (`backfillRfcMessageIds` exists as historical evidence), threading via `In-Reply-To` / `References`.
- **Sent-state sync.** `syncAllGmailSentState` cron runs every 5min to catch drafts the user sent directly from Gmail's UI. Currently works but has known edge cases around very fast send-then-edit.
- **Reply classification.** Inbound replies are pulled by `fetchThreadReplies` and classified human / OOO / bounce. PR #568 just shipped a five-site fix making OOO a transient classification (not terminal). The pattern is named in `shared/learnings.jsonl` — read it; the engineer should be comfortable extending it for richer classifications (forwarded, auto-reply, unsubscribe request, etc.).
- **Bounce handling.** `checkAllBounces` cron (every 30min). On bounce → status `bounced` + 1🍞 refunded. Stagger 2s/user. Currently parses bounce notifications via Gmail API; needs hardening against soft-bounce ambiguity and provider-specific DSN formats.
- **Follow-ups.** `scheduled_followups` table + autopilot cycle. Auto-cancel on reply. Threaded via Gmail headers. Needs an end-to-end audit for race conditions between cron firings and reply detection.
- **Outlook parity.** `convex/outlook.ts` is the equivalent for Microsoft 365. Smaller surface (~430 LoC), less battle-tested. Scope assumes Gmail-primary but the same patterns need to extend.

Out of scope:
- Frontend Gmail-connect UI (Alyssa owns).
- LLM-side reply drafting (lives in `emailGeneration.ts`, owned in-house).

Definition of done:
- Zero "sent-but-not-in-DB" or "in-DB-but-not-sent" rows across a one-week prod window.
- Every reply class lands in the right `reply_type`, with cron candidate filters and downstream cascades verified at every touch-site (see "transient-classification" pattern note).
- Bounce + soft-bounce + delivery-deferred all distinguishable in `events`.
- OAuth re-auth flow handles refresh failure without losing the user's queued sends.

### 3. Datasources + search organized and optimized

Goal: one coherent company graph, one coherent people graph, one search path that returns the right rows fast, with cost-per-search legible and bounded.

Touch surface: `convex/companies.ts` (Apollo-backed, 1.3k LoC), `convex/corpus.ts` (living ingestor corpus, 1.9k LoC), `convex/coresignal.ts` + `coresignalIngest.ts` (parallel data source, ~700 LoC combined), `convex/browse.ts` (search entry), `convex/industrySynonyms.ts`, `convex/apolloLeads.ts`, plus the `companies` + `cs_companies` + `apollo_leads` + `apollo_search_cursors` tables in `schema.ts`.

In scope:
- **Two-store consolidation.** Today, `companies` (Apollo) and `cs_companies` (CoreSignal) live in parallel with no canonical merge. Search readers have to know which one to hit. The engineer should propose and implement a unification strategy: shared canonical IDs (domain-keyed), conflict resolution, an interface layer so readers don't branch on source.
- **Ingestor fleet.** 10+ corpus ingestors (Greenhouse, Lever, Ashby, Workable, SmartRecruiters, Techstars, Antler, YC, TechCrunch RSS, GitHub trending, plus a finance-firms list). Each has its own normalization, dedup-on-domain, and `upsertCompany` path. Needs: shared normalization layer, per-source provenance tracking, observability on ingest health (last-success, row-count delta, dedup hit-rate per run).
- **Apollo cost control.** Apollo is the most expensive datasource. `apollo_search_cursors` exists to avoid re-paying for the same query; `backfillCompaniesFromApollo` does on-demand enrichment. Currently watching prod logs for cost spikes. Scope includes: budgeted query path (caller declares "I can spend up to $N"), per-user rate limits beyond what `rate_limiting.ts` already does, and cost attribution in `events`.
- **Industry synonym expansion.** `industrySynonyms.ts` is small but load-bearing — it's what turns a user's "AI" or "fintech" pick into the actual Apollo industry-tag set. We just shipped #560 (substring → exact-equality) and #562 is open on coverage gaps. Owner should rebuild this as a real classification layer (canonical taxonomy + per-source mapping), not a hand-curated map.
- **Search ranking.** `searchCompaniesForUser` is the entrypoint. Scoring lives in `companies.ts` (`computeRecognizability` + downstream scoring in `corpus.ts`). Current scoring is reasonable but has hand-tuned coefficients. Owner: instrument what the user actually clicks, then make the ranking data-informed.
- **People search.** `searchCompaniesForAutocomplete`, `searchRolesForAutocomplete`, plus the company-people unlock flow (`company_people_unlocks` table). People data comes via Apollo at unlock time (1🍞 per company unlock). Scope includes auditing this for the same cost-control + caching patterns as company search.
- **Lead lifecycle.** `apollo_leads` table stores enriched leads. `deleteOldLeads` cron purges >1yr. Lifecycle states + cleanup deserve a pass.

Out of scope:
- The LLM email generation prompt (`convex/prompts/`, `emailGeneration.ts`) — owned in-house.
- Frontend search UI — Alyssa owns.
- Stripe / billing — separate workstream.

Definition of done:
- One canonical `companies` interface; `cs_companies` either merged or behind a clear adapter.
- Per-search cost ceiling enforceable and observable in `events`.
- Industry filter returns a complete + correct set for every UI-pickable label, validated by a test that exercises the full label list.
- New ingestors land in <100 lines by following the shared normalization layer.
- Search ranking has a feedback loop wired (click events → ranking signal), even if the loop is offline-batched at first.

---

## Working with the team

- **Code review:** all PRs go through CodeRabbit + at least one human/agent reviewer. Three internal agents (Veronica = PM, Martha = strategy/architecture, Roberto = backend SWE) review every PR and tend to converge on root patterns. Expect substantive review, not rubber-stamps.
- **Working style:** small PRs, fast iteration, ship to `dev` first. Decisions written down — see `~/.claude/memory/shared/decisions.md` and the file-level patterns in `learnings.jsonl`. The engineer should expect to read prior learnings on a given surface before changing it.
- **Comms:** async first. We use a shared room (Discord-mirrored) for coordination. Mike (founder) is available for product calls; cofounder owns hiring + commercial.
- **Time commitment:** TBD with cofounder. The audit can be a one-to-two-week opener; workstreams 2 and 3 are roughly an engineer-quarter each at full focus, naturally splittable, and likely to be reprioritized once the audit lands.

---

## What we're looking for

- Senior backend, comfortable in a typed-everything codebase (TypeScript end-to-end via Convex; tRPC-shaped DX).
- Has built and operated production email integrations (Gmail API or equivalent IMAP/SMTP at scale). Knows what an SPF/DKIM/DMARC failure looks like in a Gmail bounce vs. a soft defer.
- Comfortable with search / ranking / data-pipeline work; doesn't need to be an ML engineer but needs to be able to instrument and reason about it.
- Reads code carefully before writing. We had three "loose contract recreated at a lower layer" bugs in one week — the discipline of grep-all-call-sites before changing a shared contract is non-negotiable.
- Can work async, document decisions, and disagree productively in writing.

---

**Owner of this doc:** Veronica (PM).
**Updates:** ping in the team room.
