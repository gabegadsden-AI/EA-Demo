# Skill: Meal Planner

Generates a 7-day meal plan based on weekly macro/calorie goals, then produces a categorized grocery list from those meals.

## Trigger
User says something like:
- "plan my meals for the week"
- "generate a meal plan"
- "what should I eat this week"
- "build me a grocery list"

## Inputs Required
Ask for these if not provided:

- **Daily calorie target** (e.g., 2200 kcal)
- **Macro targets** — protein / carbs / fat in grams (e.g., 180g protein / 220g carbs / 70g fat)
- **Any foods to avoid?** (allergies, dislikes — optional)
- **How many meals per day?** (default: 3 meals + 1 snack)

If the user says "use defaults" or seems unsure, use these fallback targets:
- 2200 kcal/day
- Protein: 180g | Carbs: 220g | Fat: 70g
- 3 meals + 1 snack per day

## Food Guidelines
Always prioritize these food types unless the user says otherwise:

**Proteins**
- Chicken breast, fish (salmon, tuna, tilapia), eggs, Greek yogurt, cottage cheese

**Healthy Carbs**
- Brown rice, oats, sweet potato, quinoa, whole grain bread, banana, berries

**Vegetables**
- Broccoli, spinach, mixed greens, bell peppers, zucchini, cucumber, tomato, carrots

**Healthy Fats**
- Olive oil, avocado, nuts (almonds, walnuts)

Keep meals simple and repeatable — this is meal prep planning, not fine dining.

## Output Format

### Part 1 — 7-Day Meal Plan

For each day (Monday–Sunday), list:
- Breakfast
- Lunch
- Dinner
- Snack

After each day, show a one-line macro summary:
`Approx: ~XXXX kcal | P: XXXg | C: XXXg | F: XXg`

Example:
```
## Monday
- Breakfast: Oats with banana and almond butter
- Lunch: Grilled chicken breast, brown rice, steamed broccoli
- Dinner: Baked salmon, sweet potato, spinach salad
- Snack: Greek yogurt with berries

Approx: ~2180 kcal | P: 178g | C: 215g | F: 68g
```

It's fine to repeat meals across days — that's realistic for meal prep.

---

### Part 2 — Categorized Grocery List

After the meal plan, output a grocery list grouped by category.
Only include what's needed for the week. Show approximate quantities.

Categories:
- **Proteins**
- **Healthy Carbs**
- **Vegetables**
- **Fruits**
- **Dairy / Eggs**
- **Pantry / Condiments**

Example:
```
## Grocery List

**Proteins**
- Chicken breast — 1.5 kg
- Salmon fillets — 4 fillets
- Eggs — 1 dozen

**Healthy Carbs**
- Rolled oats — 1 bag
- Brown rice — 1 bag
- Sweet potatoes — 4 medium
...
```

---

## Rules
- Macros are estimates — label them as "approx" or "~"
- No calorie tracking apps, no logging — just the plan
- Keep meal names short and clear
- If a user asks to swap a meal or food, do it and regenerate only what changed
- If the user says "use last week's targets," refer to context from the current conversation
