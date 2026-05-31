# Diet intake questionnaire

Goal: understand exactly what this person will actually eat, cook, and stick to. Ask in 3–5 conversational batches (not all at once). Confirm and save answers into `diet-intake.json` as you go. Mirror their language back so they feel heard.

## Batch 1 — How they eat now
1. Typical day of eating right now (rough is fine)?
2. How many meals/snacks per day do you prefer? (2–6)
3. Do you cook? Skill level: none / basic / comfortable / advanced?
4. Realistic cooking time on a prep day, and per meal on a normal day?
5. Do you meal-prep already, or eat ad hoc?

## Batch 2 — Preferences & constraints
6. Cuisines you love (e.g. Mediterranean, Mexican, Thai, Indian, BBQ, Japanese)?
7. Proteins you enjoy / will eat (chicken, beef, fish, eggs, dairy, tofu, legumes…)?
8. Hard dislikes — foods you refuse to eat?
9. **Allergies / intolerances** (gluten, dairy, nuts, shellfish, soy, eggs…)? Be explicit — this is a hard constraint.
10. Dietary pattern (omnivore / pescatarian / vegetarian / vegan / halal / kosher / other)?
11. Spice tolerance and flavor preferences (bold/spicy vs mild)?

## Batch 3 — Lifestyle & logistics
12. Budget per week for food (rough)?
13. Who are you cooking for — just you, or a household? Scale recipes accordingly.
14. Kitchen equipment (oven, stovetop, air fryer, Instant Pot/pressure cooker, slow cooker, blender, grill, rice cooker)?
15. Eating out / travel frequency — how many meals/week are out of your control?
16. Caffeine and alcohol habits?
17. Any GI issues with certain foods (FODMAPs, dairy bloat, etc.)?

## Batch 4 — Adherence psychology
18. What's wrecked past diets for you (boredom, hunger, social events, sweet cravings, time)?
19. Sweet tooth or savory? Need a planned treat?
20. Do you prefer **variety** or are you happy eating the **same few meals** all week? (This app is built around same-meals-per-day meal prep, so set expectations.)
21. How do you feel about repeating one workout-day menu and one rest-day menu for a full week?

## Output to capture
- `mealsPerDay`, `cookingSkill`, `prepTimeBudget`, `cuisines[]`, `proteins[]`, `dislikes[]`, `allergies[]`, `pattern`, `spice`, `budgetWeekly`, `householdSize`, `equipment[]`, `eatOutMealsPerWeek`, `caffeine`, `alcohol`, `giIssues[]`, `adherenceRisks[]`, `treatPreference`, `varietyTolerance`.

Use these to pick recipes from `reference/recipes/overview.md` and to set the calorie/macro targets from `reference/macros.md`.
