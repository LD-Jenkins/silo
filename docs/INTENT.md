# Silo — Product Intent

## Core flows

1. **Ingredient capture**
   - Photo: user takes/imports image of food item (bottle, bag, container). App (or backend) infers product type and quantity (e.g. “cumin, ~4 oz left in 8 oz bottle”).
   - Text: user describes item and amount; app parses and logs it.

2. **Inventory**
   - Stored list of ingredients with estimated amounts and optional low-stock thresholds.

3. **Recipes & meals**
   - User can: request meal/recipe suggestions from current inventory, or add/upload their own recipes.
   - For any recipe: show missing ingredients, and flag “would use up all you have” or “below your low-stock threshold” for any ingredient.

4. **Alerts**
   - Running low (below threshold).
   - Recipe would consume all remaining amount of an ingredient (or push below threshold).

## Platform

- **Windows** (desktop)
- **Android** (mobile)

Tech choice (e.g. .NET MAUI, Flutter) TBD.
