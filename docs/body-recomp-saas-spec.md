# Body-Recomposition App — SaaS Architecture & Migration Spec

Status: design spec (v1 of the product is the NanoClaw `body-recomp` container skill). This document defines the target mobile SaaS and how the v1 "brain" migrates into it without a rewrite. Founder profile: technical/hands-on, mobile-first (iOS+Android), lean budget, ship fast, premium positioning, handles sensitive health data.

> Compliance content here is engineering guidance synthesized from public sources (2025–2026), **not legal advice.** Engage a healthcare attorney before launch.

## 1. Guiding principle — Brain vs Plumbing

Across current industry consensus, the durable value of an AI product is the **brain** — system prompts, intake questionnaires, age-banded programs, recipe library, lab reference ranges, structured output schemas, conversation design, and eval suites. The **plumbing** — agent runtime, orchestration, and the chat/mobile delivery layer — is swappable and expected to be rebuilt as you scale.

**Implication:** v1 proves and refines the brain cheaply on NanoClaw. The SaaS keeps the brain verbatim and replaces only the plumbing.

## 2. Target architecture

| Layer | Choice | Rationale |
|------|--------|-----------|
| Mobile app | **React Native + Expo** | Fastest path to iOS+Android for a solo technical founder; direct TestFlight; strong AI-codegen support; HealthKit / Health Connect libraries (`react-native-health`, Health Connect). |
| Backend / data | **Supabase** (Postgres + Auth + Storage + Row-Level Security) | One managed stack; RLS for per-user isolation; Storage for blood-work uploads; **Team plan + BAA** when health data goes multi-tenant. (Convex is the alternative if real-time sync dominates and HIPAA isn't yet needed.) |
| AI runtime | **Claude on AWS Bedrock** (or GCP Vertex) | HIPAA-eligible under the cloud's BAA with Anthropic as sub-processor — avoids the slow/expensive direct Anthropic enterprise BAA. Your backend orchestrates calls. |
| Agent orchestration | Your Node/TS backend calling Bedrock; add **LangGraph + Postgres checkpointer** when durable multi-step state is needed | Model-agnostic, low lock-in; long-term memory is an explicit Postgres schema, never "just a bigger context window." |
| Memory | **Postgres tables** mapped 1:1 from the v1 JSON schemas | See migration map. |
| Auth | **Clerk** (fast, pre-built UI) → migrate to **Supabase Auth** at scale to cut cost | DX now, economics later. |
| Billing | **RevenueCat** | De-facto standard for iOS/Android subscriptions; abstracts Apple/Google billing; push annual plans (far better retention than monthly). |
| Notifications (accountability) | **Expo Push** + server-side cron/queue (Supabase scheduled functions); optionally **Courier/Knock** for timezone-aware scheduling | Mirrors v1's scheduled check-ins; remote scheduling must be server-driven (Expo local notifications aren't enough). |
| Cost optimization | Prompt caching with **explicit 1h TTL** on the static coaching system prompt/content | Default TTL dropped to 5 min in early 2026; set 1h to keep cache hits across user turns. |

## 3. Premium product requirements (what justifies the price)

Research-backed differentiators — build these into the brain now so the SaaS inherits them:
- **Hybrid coaching:** proactive AI nudges **plus** a periodic human coach touchpoint (hybrid satisfaction ~8.4/10 vs 7.2 AI-only; materially better outcomes). This is the moat and the responsible model for hormone/blood-work questions.
- **Adaptive personalization:** week-over-week plan/macro adjustment from real check-in data (MacroFactor-style), not static plans.
- **Day-14 habit lock onboarding:** get the user to ≥3 sessions in the first two weeks (sub-3 users churn 3–4×).
- **Measurable outcomes in one place:** body comp + strength + biomarkers tracked together.
- **Annual billing** at a premium band (~$200–400/yr range observed in comparable products).

## 4. Compliance posture

**v1 prototype (personal/small use):** minimal burden — it's personal use, not a consumer "vendor of personal health records." Keep the disclaimers (already in the skill) and don't train on the data.

**SaaS MVP (consumer scale):**
- An app ingesting blood work + TRT/peptide data is treated as **medical/health-records**, not "wellness" — a generic wellness disclaimer is not a shield.
- **FTC Health Breach Notification Rule** applies (60-day breach notice; notify FTC if 500+ affected). Keep an incident plan + access logs.
- **State/▢regional laws:** Washington MHMDA, GDPR (special-category health data → explicit opt-in consent, not pre-ticked), California CMIA/CCPA. Implement explicit consent + data export/delete from day one.
- **AI on PHI:** send health data **only** to Bedrock/Vertex (covered by cloud BAA); never to consumer Claude tiers; never use it for model training. Anthropic commercial API: data not trained on, logs deleted ~7 days.
- **App stores:** Apple HealthKit data may be used **only** to benefit the user (no ads/data-mining/training); both stores require medical disclaimers ("not a medical device; does not diagnose/treat/prevent"). Supplement claims need the FDA disclaimer and must avoid unproven efficacy claims.
- **Keep autonomous medicine out:** educational interpretation + flag + defer-to-physician only. No TRT/peptide dosing or protocols (Apple shelved its autonomous AI health coach over FDA/reliability concerns — don't repeat that).
- Estimated lean legal/setup spend at MVP: privacy policy + counsel review on the order of a few thousand dollars; defer BAA-heavy infrastructure until health data is actually multi-tenant.

## 5. Migration map — what ports vs what's scrapped

**Ports directly from v1 (the brain):**
| v1 artifact (NanoClaw) | SaaS home |
|---|---|
| `SKILL.md` coach logic + persona | System prompt(s) + orchestration policy in the backend |
| `reference/intake-*.md` questionnaires | App intake screens + the same question set |
| `reference/programs/*` | Program-generation prompts + program/exercise DB tables |
| `reference/recipes/*` | Recipe DB + meal-plan generation prompts |
| `reference/macros.md` | Deterministic macro service (port the math to code) |
| `reference/supplements.md`, `reference/bloodwork-reference-ranges.md`, `reference/disclaimers.md` | Knowledge base + guardrail/disclaimer service |
| `reference/schemas/*.json` | **Postgres table definitions** (profile, goals, diet_intake, workout_intake, schedule, labs_entry, progress_entry) |
| Per-user files (`profile.json`, `program.md`, …) | Rows in the corresponding tables, keyed by user_id |
| Accountability scheduling logic | Server cron/queue + Expo Push, same cadence rules |
| (Recommended) eval suite | CI evals against the SaaS runtime |

**Scrapped/replaced (the plumbing):** NanoClaw message loop, container-runner, IPC, SQLite store, channel code, file-based memory → replaced by Expo app + Supabase + Bedrock backend + push infra.

## 6. Phased path

1. **Now:** v1 `body-recomp` skill on NanoClaw via Telegram (recommended) / WhatsApp. Validate intake → program → meal plan → accountability with real use. Refine prompts + content. Start a small eval set.
2. **Validate:** does the coaching brain produce plans people follow and pay for? Iterate on content, not infra.
3. **Build SaaS:** stand up Expo + Supabase + Bedrock; port schemas → tables; port prompts/content; add Clerk + RevenueCat; wire Expo Push + cron to replicate accountability; layer compliance (consent, disclaimers, breach plan, BAA path).
4. **Premium layer:** add the human-coach touchpoint and adaptive engine; ship annual plans.
