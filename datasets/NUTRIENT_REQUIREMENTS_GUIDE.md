# 📊 Human Nutrient Requirements Dataset Guide

## 📁 Where to Save

**Save your dataset in the `datasets/` folder:**

```
NutriSeva/
└── datasets/
    ├── nutrient_requirements.xlsx  ← Save here (Excel format)
    ├── nutrient_requirements.csv   ← Or here (CSV format)
    └── nutrient_requirements.json  ← Or here (JSON format)
```

## 📋 Recommended File Format

### Option 1: Excel (.xlsx) - Recommended
**File:** `datasets/nutrient_requirements.xlsx`

### Option 2: CSV (.csv)
**File:** `datasets/nutrient_requirements.csv`

### Option 3: JSON (.json)
**File:** `datasets/nutrient_requirements.json`

## 📐 Required Columns/Fields

### Excel/CSV Format

| Column Name | Description | Example | Unit |
|------------|-------------|---------|------|
| **Age** | Age range or specific age | 30, "18-30", "adult" | years |
| **Gender** | male, female, other | "female" | - |
| **Calories** | Daily calorie requirement | 2000 | kcal |
| **Protein** | Daily protein requirement | 50 | grams |
| **Carbs** | Daily carbs requirement | 250 | grams |
| **Fats** | Daily fats requirement | 65 | grams |
| **Fiber** | Daily fiber requirement | 25 | grams |
| **Vitamin A** | RDI for Vitamin A | 700 | mcg RAE |
| **Vitamin B1** | Thiamine | 1.1 | mg |
| **Vitamin B2** | Riboflavin | 1.1 | mg |
| **Vitamin B3** | Niacin | 14 | mg |
| **Vitamin B6** | Pyridoxine | 1.3 | mg |
| **Vitamin B12** | Cobalamin | 2.4 | mcg |
| **Vitamin C** | Ascorbic acid | 75 | mg |
| **Vitamin D** | Cholecalciferol | 15 | mcg |
| **Vitamin E** | Tocopherol | 15 | mg |
| **Vitamin K** | Phylloquinone | 90 | mcg |
| **Folate** | Folic acid | 400 | mcg |
| **Calcium** | | 1000 | mg |
| **Iron** | | 18 | mg |
| **Magnesium** | | 310 | mg |
| **Phosphorus** | | 700 | mg |
| **Potassium** | | 2600 | mg |
| **Sodium** | | 2300 | mg |
| **Zinc** | | 8 | mg |
| **Copper** | | 0.9 | mg |
| **Manganese** | | 1.8 | mg |
| **Selenium** | | 55 | mcg |

### JSON Format

```json
[
  {
    "age": 30,
    "ageRange": "18-30",
    "gender": "female",
    "calories": 2000,
    "protein": 50,
    "carbs": 250,
    "fats": 65,
    "fiber": 25,
    "vitamins": {
      "A": 700,
      "B1": 1.1,
      "B2": 1.1,
      "B3": 14,
      "B6": 1.3,
      "B12": 2.4,
      "C": 75,
      "D": 15,
      "E": 15,
      "K": 90,
      "folate": 400
    },
    "minerals": {
      "calcium": 1000,
      "iron": 18,
      "magnesium": 310,
      "phosphorus": 700,
      "potassium": 2600,
      "sodium": 2300,
      "zinc": 8,
      "copper": 0.9,
      "manganese": 1.8,
      "selenium": 55
    }
  }
]
```

## 🔄 How It's Currently Used

Currently, the nutrient requirements are **hardcoded** in:
- `backend/services/nutrientCalculator.js` - function `getRDI()`

The system calculates requirements using:
1. **BMR formula** (Mifflin-St Jeor) for calories
2. **Hardcoded RDI values** for vitamins/minerals

## 🚀 Future Enhancement (Optional)

To use your dataset instead of hardcoded values:

1. **Save dataset** in `datasets/` folder
2. **Create import script** to load into MongoDB or use directly
3. **Update `nutrientCalculator.js`** to read from dataset

## 📝 Sample Data

See `datasets/SAMPLE_NUTRIENT_REQUIREMENTS.csv` for a sample file.

## ✅ Quick Steps

1. **Prepare your dataset** in Excel/CSV/JSON format
2. **Save it** in `datasets/nutrient_requirements.xlsx`
3. **Current system will work** (uses hardcoded values)
4. **Future:** Can enhance to load from your dataset

## 📚 Data Sources

Recommended sources for RDI data:
- **ICMR (Indian Council of Medical Research)** - Indian standards
- **WHO (World Health Organization)** - International standards
- **USDA Dietary Guidelines** - Reference values
- **FSSAI (Food Safety and Standards Authority of India)** - Indian food standards

---

**Note:** The current system works fine with hardcoded values. The dataset is optional and can be used for future enhancements or reference.

