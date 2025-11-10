# Excel Dataset Template Guide

## Dishes Dataset Excel Template

### Required Columns

| Column Name | Description | Example | Required |
|------------|-------------|---------|----------|
| **Dish Name** | Name of the dish | "Dal Tadka" | ✅ Yes |
| **Hindi Name** | Name in Hindi | "दाल तड़का" | ❌ No |
| **Description** | Brief description | "Aromatic lentil curry" | ❌ No |
| **Calories** | Calories per serving | 150 | ✅ Yes |
| **Protein** | Protein in grams | 6 | ✅ Yes |
| **Carbs** | Carbohydrates in grams | 20 | ✅ Yes |
| **Fats** | Fats in grams | 4 | ✅ Yes |
| **Fiber** | Fiber in grams | 5 | ❌ No |
| **Sugar** | Sugar in grams | 2 | ❌ No |
| **Vitamin A** | Vitamin A (IU or mcg) | 100 | ❌ No |
| **Vitamin C** | Vitamin C (mg) | 2 | ❌ No |
| **Vitamin D** | Vitamin D (IU) | 0 | ❌ No |
| **Vitamin E** | Vitamin E (mg) | 0.5 | ❌ No |
| **Vitamin K** | Vitamin K (mcg) | 2 | ❌ No |
| **Vitamin B12** | Vitamin B12 (mcg) | 0 | ❌ No |
| **Folate** | Folate (mcg) | 50 | ❌ No |
| **Calcium** | Calcium (mg) | 30 | ❌ No |
| **Iron** | Iron (mg) | 2 | ❌ No |
| **Magnesium** | Magnesium (mg) | 40 | ❌ No |
| **Phosphorus** | Phosphorus (mg) | 50 | ❌ No |
| **Potassium** | Potassium (mg) | 300 | ❌ No |
| **Sodium** | Sodium (mg) | 500 | ❌ No |
| **Zinc** | Zinc (mg) | 1 | ❌ No |
| **Copper** | Copper (mg) | 0.1 | ❌ No |
| **Manganese** | Manganese (mg) | 0.5 | ❌ No |
| **Selenium** | Selenium (mcg) | 5 | ❌ No |
| **Ingredients** | Comma-separated list | "lentils, onion, tomato, spices" | ✅ Yes |
| **Diet Type** | vegetarian, vegan, non-vegetarian, eggetarian | "vegetarian" | ✅ Yes |
| **Regional Cuisine** | north-indian, south-indian, gujarati, etc. | "north-indian" | ✅ Yes |
| **Meal Type** | breakfast, lunch, dinner, snack | "lunch" | ✅ Yes |
| **Allergens** | Comma-separated allergens | "gluten, dairy" | ❌ No |
| **Condition Unsafe** | Comma-separated conditions | "diabetes, hypertension" | ❌ No |
| **Tags** | Comma-separated tags | "high-protein, comfort-food" | ❌ No |
| **Serving Size** | Serving size in grams | 200 | ❌ No (default: 100) |
| **Typical Servings** | Typical number of servings | 1 | ❌ No (default: 1) |

### Sample Row

```
Dish Name: Dal Tadka
Hindi Name: दाल तड़का
Description: Aromatic lentil curry with tempered spices
Calories: 150
Protein: 6
Carbs: 20
Fats: 4
Fiber: 5
Vitamin A: 100
Vitamin C: 2
Calcium: 30
Iron: 2
Ingredients: lentils, onion, tomato, garlic, ginger, turmeric, cumin, coriander
Diet Type: vegetarian
Regional Cuisine: north-indian
Meal Type: lunch
Allergens: 
Condition Unsafe: 
Tags: high-protein, comfort-food
Serving Size: 200
```

## Nutrient Requirements Dataset Template

### Required Columns

| Column Name | Description | Example |
|------------|-------------|---------|
| **Age** | Age in years | 30 |
| **Gender** | male, female, other | "female" |
| **Calories** | Daily calorie requirement | 2000 |
| **Protein** | Daily protein requirement (g) | 50 |
| **Carbs** | Daily carbs requirement (g) | 250 |
| **Fats** | Daily fats requirement (g) | 65 |
| **Vitamin A** | RDI for Vitamin A (mcg) | 700 |
| **Vitamin C** | RDI for Vitamin C (mg) | 75 |
| ... (all other vitamins and minerals) | | |

## How to Import Excel Data

1. **Prepare your Excel file** with the columns above
2. **Run the import script**:
   ```bash
   node backend/scripts/importExcelData.js import datasets/your_file.xlsx
   ```

3. **Verify the import** by checking the database or using:
   ```bash
   node backend/scripts/seedDishes.js  # This will show existing dishes
   ```

## Export Data to Excel

To export existing dishes from MongoDB to Excel:

```bash
node backend/scripts/importExcelData.js export datasets/dishes_export.xlsx
```

## Excel File Format

- File format: `.xlsx` (Excel 2007+)
- First row should contain column headers
- Data starts from row 2
- Empty cells are handled gracefully
- Multiple sheets: Only the first sheet is imported

## Tips

1. **Column Names**: Column names are case-insensitive and can have spaces
2. **Comma-separated values**: For ingredients, allergens, tags - use commas
3. **Numeric values**: Ensure numeric columns contain only numbers
4. **Diet Type & Meal Type**: Must match predefined values exactly
5. **Regional Cuisine**: Use hyphens for multi-word (e.g., "north-indian")

## Troubleshooting

- **Import fails**: Check column names match the template
- **Missing data**: Ensure required columns are present
- **Duplicate errors**: Dishes with same name will be skipped
- **Type errors**: Check numeric columns don't contain text

