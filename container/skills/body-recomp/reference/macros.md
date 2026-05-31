# Macros, TDEE & adaptive nutrition

Educational nutrition math. Always pair calorie targets with the supplement/health disclaimers when relevant.

## Step 1 — BMR (Mifflin-St Jeor)
- Men: BMR = 10·weight(kg) + 6.25·height(cm) − 5·age + 5
- Women: BMR = 10·weight(kg) + 6.25·height(cm) − 5·age − 161
- If body-fat % is known and reliable, you may cross-check with Katch-McArdle: BMR = 370 + 21.6·LBM(kg), where LBM = weight·(1 − bodyfat%).

## Step 2 — TDEE (activity multiplier)
Multiply BMR by:
- Sedentary (desk, little exercise): 1.2
- Light (1–3 sessions/wk + some steps): 1.375
- Moderate (training ~6 days/wk, our default): 1.55
- High (physical job + training): 1.725
- Very high (athlete/laborer): 1.9

Use daily steps + job activity from the workout intake to choose honestly. When unsure, pick the lower bracket and adapt from real data.

## Step 3 — Recomp calorie target
Body recomposition = build muscle while losing fat. Strategy by starting point:
- **Higher body-fat / beginner / returning:** small deficit, TDEE − 10–15%. Recomp + visible fat loss are both realistic.
- **Lean-ish, intermediate+:** eat at/around maintenance (TDEE ± 5%), or calorie-cycle: slight surplus on workout days, slight deficit on rest days (net ~maintenance). This app's workout-day vs rest-day meal split supports calorie cycling cleanly.
- **Very lean wanting to add muscle:** small surplus, TDEE + 5–10%.

## Step 4 — Macros
- **Protein:** 1.6–2.2 g/kg bodyweight (use ~2.0 g/kg, or ~1.8–2.0 g/kg of *target* weight if very high body-fat). Protein is the recomp priority — keep it high and consistent every day.
- **Fat:** 0.6–1.0 g/kg (don't go below ~0.5 g/kg; needed for hormones).
- **Carbs:** fill the remainder of calories. Bias carbs **higher on workout days**, **lower on rest days** — this is the basis of the two-menu meal-prep split.
- 1 g protein = 4 kcal, 1 g carb = 4 kcal, 1 g fat = 9 kcal.

## Step 5 — Two-menu split (workout day vs rest day)
1. Set protein the same both days (e.g. 180 g).
2. Workout day: higher carbs (fuel + recovery), slightly higher calories.
3. Rest day: lower carbs, slightly higher fat to stay satiating, lower calories.
4. Net weekly average should match the Step 3 target.
Record both menus' macro totals in the `meal-plan.md` header.

## Step 6 — Adaptive adjustment (weekly check-in)
Read the last 2–3 `progress/` entries (bodyweight trend, measurements, adherence, energy, hunger, gym performance). Then:
- **Fat loss too slow** (<0.25%/wk when fat loss is the goal) and adherence is good → cut workout+rest day calories ~5% (trim carbs first).
- **Losing too fast** (>1%/wk) or strength dropping / very hungry → add ~5–8% calories (mostly carbs on workout days).
- **Recomp at maintenance, scale flat but measurements/strength improving** → hold; that's success.
- **Weight up but waist up too** → small deficit. **Weight up, waist flat/down, strength up** → muscle gain, keep going.
- Never make big swings. Adjust off **trends (7+ days)**, not single weigh-ins. Log every change in `progress/` with the reason.

## Notes
- Hydration, fiber (25–40 g/day), and micronutrients matter — the curated recipes are built to cover these.
- Refeeds/diet breaks: after 8–12 weeks in a deficit, a week at maintenance can help adherence and hormones. Suggest, don't force.
