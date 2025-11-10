# NutriSeva Datasets

This directory should contain the following datasets:

## Required Datasets

1. **Human Nutrient Requirements Dataset**
   - File: `nutrient_requirements.json` or `nutrient_requirements.csv`
   - Contains: RDI (Recommended Daily Intake) values for all nutrients by age, gender, and conditions
   - Format: JSON array or CSV with columns for age, gender, nutrients

2. **Indian Dish Dataset**
   - File: `indian_dishes.json` or `indian_dishes.csv`
   - Contains: Complete nutrition data for Indian dishes
   - Required fields:
     - name, nameHindi
     - nutrition (calories, protein, carbs, fats, vitamins, minerals)
     - ingredients
     - dietType (vegetarian, vegan, non-vegetarian, eggetarian)
     - regionalCuisine
     - mealType (breakfast, lunch, dinner, snack)
     - allergenFlags
     - conditionSafe/conditionUnsafe

## Sample Data Structure

### Nutrient Requirements
```json
{
  "age": 30,
  "gender": "female",
  "calories": 2000,
  "protein": 50,
  "carbs": 250,
  "fats": 65,
  "vitamins": { ... },
  "minerals": { ... }
}
```

### Indian Dish
```json
{
  "name": "Dal Tadka",
  "nameHindi": "दाल तड़का",
  "nutrition": {
    "calories": 150,
    "protein": 6,
    "carbs": 20,
    "fats": 4,
    "vitamins": { ... },
    "minerals": { ... }
  },
  "dietType": "vegetarian",
  "regionalCuisine": "north-indian",
  "mealType": "lunch",
  "ingredients": ["lentils", "onion", "tomato", "spices"]
}
```

## Importing Data

Use MongoDB import scripts or add data through the admin panel/API endpoints.

