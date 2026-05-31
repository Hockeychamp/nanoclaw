# Workout intake questionnaire

Goal: build a safe, effective 6-day program around this person's body, injuries, equipment, and schedule. Ask in 3–5 batches. **Injuries and equipment are hard constraints** — capture them precisely and save to `workout-intake.json`.

## Batch 1 — Training background
1. Training age: how long have you trained seriously (none / <1yr / 1–3yr / 3–5yr / 5yr+)?
2. Current routine, if any (days/week, style)?
3. Self-rated strength level and any lifts/numbers you know (squat/bench/dead/press, or "I don't lift")?
4. How's your conditioning/cardio right now?

## Batch 2 — Injuries & limitations (critical)
5. **Any injuries, pain, or conditions that limit movement?** Be specific (e.g. "herniated L4/L5, can't load my spine — no squats or deadlifts").
6. Any joints that flare up (knees, shoulders, lower back, elbows, hips)?
7. Movements you already know you must avoid?
8. Surgeries, hernias, blood pressure issues, or anything a doctor told you to avoid?
9. Mobility limitations (can you overhead press pain-free? deep squat? hinge?)?
> For each injury, record the banned movements and we'll map safe substitutions via the matrix in `reference/programs/overview.md`.

## Batch 3 — Equipment & environment
10. Where do you train — commercial gym / home gym / garage / hotel / bodyweight only?
11. **Inventory your equipment**: barbell + plates? adjustable dumbbells (range?)? kettlebells? machines/cables? squat rack? bench? pull-up bar? resistance bands? cardio machines?
12. Space and ceiling height (matters for overhead/jumping)?
13. Noise constraints (apartment — no dropping weights)?

## Batch 4 — Schedule & recovery
14. How many days/week can you realistically train? (We target 6, but be honest.)
15. Time per session?
16. Preferred training time(s) of day?
17. Sleep: average hours and quality?
18. Stress level and job demands (desk / on feet / physical)?
19. Daily step count or activity outside training?

## Batch 5 — Preferences & goals
20. Do you enjoy lifting? Cardio? What do you hate?
21. Priority: more muscle, more fat loss, strength, athleticism, or balanced recomp?
22. Body parts you most want to develop?
23. Any events/deadlines (vacation, wedding, competition)?

## Output to capture
- `trainingAge`, `currentRoutine`, `strengthLevel`, `lifts{}`, `conditioning`,
- `injuries[]` (each: `area`, `description`, `bannedMovements[]`),
- `jointSensitivities[]`, `medicalLimitations[]`, `mobilityNotes`,
- `environment`, `equipment[]`, `spaceConstraints`, `noiseConstraints`,
- `daysPerWeek`, `sessionMinutes`, `preferredTimes[]`, `sleepHours`, `sleepQuality`, `stress`, `jobActivity`, `dailySteps`,
- `enjoys[]`, `dislikes[]`, `priority`, `targetBodyParts[]`, `deadlines[]`.

Feed `injuries[].bannedMovements` + `equipment[]` into the substitution matrix when building `program.md`.
