# Training programs — age bands, phased structure & substitutions

Build a 6-day/week program. Pick the age band, use the phased structure, then apply the substitution matrix for the user's injuries and equipment. Always honor `workout-intake.json` constraints over any template default.

## Age bands (evidence-informed defaults)

Older trainees recover more slowly, need more warm-up/joint care, tolerate slightly less raw volume per session but respond well to frequency, and benefit from more managed intensity (fewer true failure sets). Younger trainees can push higher volume and intensity and recover faster. These are starting points — individualize from sleep, stress, and recovery feedback.

### 18–29 — "Build aggressively"
- High volume tolerated: ~14–20 hard sets/muscle/week.
- Intensity: can train close to failure (RIR 0–2) on most sets.
- Recovery: fast; minimal deload frequency (every 6–8 weeks).
- Conditioning: can handle harder HIIT.

### 30–39 — "Build smart"
- Volume: ~12–18 sets/muscle/week.
- Intensity: RIR 1–3 mostly; save failure for isolation/finishers.
- Warm-ups matter; add 5–8 min mobility pre-session.
- Deload every 5–6 weeks.

### 40–49 — "Build durable"
- Volume: ~10–16 sets/muscle/week, slightly more frequency, less per-session junk volume.
- Intensity: RIR 2–3; prioritize tendon/joint health; longer warm-ups.
- Favor machines/DBs and controlled tempo over max-effort barbell grinders.
- More zone-2 cardio, less all-out HIIT. Deload every 4–5 weeks.

### 50+ — "Build for longevity"
- Volume: ~8–14 sets/muscle/week; emphasize quality, full ROM, control.
- Intensity: RIR 2–4; almost never to failure on compounds.
- Joint-friendly variations, extended warm-ups, balance + mobility work.
- Prioritize protein + recovery; zone-2 cardio + daily walking. Deload every 4 weeks.

## 6-day phased structure (Push/Pull/Legs ×2 default)

Default split (adapt to constraints/preferences):
- Day 1 Push (chest/shoulders/triceps)
- Day 2 Pull (back/rear delts/biceps)
- Day 3 Legs (quads/hams/glutes/calves)
- Day 4 Push
- Day 5 Pull
- Day 6 Legs
- Day 7 Rest (active recovery / walk / mobility)

Alternative splits if it fits the person better: Upper/Lower ×3, or Arnold-style. Keep 6 training days but allow one to be lighter/conditioning if recovery is limited.

### Phases (mesocycles ~4–6 weeks each, then deload)
- **Phase 1 — Foundation/Hypertrophy (accumulation):** moderate loads, 8–15 reps, RIR 2–3, build work capacity and movement quality. Add a set/week to key lifts (progressive overload).
- **Phase 2 — Growth (intensification):** push volume to the band's upper range, 6–12 reps, RIR 1–2, more overload. Conditioning maintained.
- **Phase 3 — Strength/Density or Cut-support:** depending on goal — either heavier 4–8 rep work for strength, or maintain lifting + tighten nutrition + add conditioning for a fat-loss block.
- **Deload week:** ~50–60% volume, RIR 3–4, restorative. Then start the next phase with adjusted targets.

Each session: 1–2 compound (or machine equivalents), 2–4 accessories, optional finisher. Log sets/reps/load in `progress/` to drive progression.

## Injury × equipment substitution matrix

Replace, never force. Pick the first option the user's equipment supports.

| Banned / problematic | Avoid | Substitute with |
|---|---|---|
| **Lower-back / spinal loading** (e.g. back injury → no squats/deadlifts) | Back squat, conventional/sumo deadlift, barbell row, good-morning, standing OHP | Leg press, hack squat, Bulgarian split squat, goblet/heel-elevated squat, hip thrust, glute-ham/leg curl, chest-supported row, machine/cable row, seated DB press, trap-bar (only if cleared) |
| **Knee pain** | Deep barbell squats, leg extensions to lockout, lunges if painful | Box squats to comfortable depth, leg press partial ROM, hip thrust, Romanian deadlift (if back ok), sled, step-ups low, terminal-knee-extension bands |
| **Shoulder pain / impingement** | Barbell flat/overhead press, upright rows, behind-neck, dips | Neutral-grip DB press, landmine press, incline DB at lower angle, cable/face-pull external rotation, machine press, push-ups in scapular plane |
| **Elbow tendinopathy** | Heavy straight-bar curls, skull-crushers | EZ-bar/DB neutral curls, cable pushdowns with rope, controlled tempo, reduce load |
| **Hip pain** | Deep squats, conventional deadlift | Hip thrust, leg press, RDL to tolerance, glute kickbacks, abductor work |
| **Wrist issues** | Straight-bar pressing/curling, front squat rack position | DB/neutral-grip variants, wrist wraps, machines, cross-arm front squat |
| **No/low equipment (home, bodyweight)** | Machine-dependent moves | Bands, adjustable DBs, backpack-loaded movements, push-ups/dips/pull-ups variations, tempo + unilateral work, slow eccentrics |
| **Home / apartment, no dropping, no rack** | Heavy barbell, dropped weights | DB/KB/band work, floor press, goblet squat, single-leg, hip thrust off bench, controlled tempo to compensate for lighter load |

### Worked example
User: back injury (no squats/deadlifts), home gym = adjustable DBs to 50 lb + bench + bands + pull-up bar, 6 days, 45 min.
- Legs without spinal loading: DB Bulgarian split squat, DB hip thrust off bench, DB RDL (light, hinge to tolerance — confirm with their clinician), band leg curl, DB step-ups, calf raises.
- Push: DB neutral-grip bench/incline, seated DB shoulder press, lateral raises, band pushdowns.
- Pull: pull-ups/band-assisted, chest-supported DB row (on incline bench — no spinal load), DB pullover, rear-delt fly, DB curls.
- Progress via reps/tempo/sets since load is capped at 50 lb.

Write the final, personalized plan into the user's `program.md` with phase, week number, and each day's exercises, sets, reps, RIR, and notes.
