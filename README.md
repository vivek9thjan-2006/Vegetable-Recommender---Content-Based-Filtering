# Nutrient-Specific Vegetable Recommender (Content-Based Filtering)

### 👥 Team: Neural Nexus
1. **Ranit Ghosh**
2. **Rittik Das**
3. **Soumyadeep Das**
4. **Vivek Majumder**

---

## 📌 Project Overview
Many people know vegetables are healthy but do not know which ones can replace each other nutritionally. This project recommends substitutes by comparing **21 nutritional dimensions**, with no user ratings needed.

| Profile | Dimensions | Example use |
|---------|------------|-------------|
| `macro` | 7: energy, water, protein, fat, carbohydrates, fiber, sugars | Replace beet greens |
| `micro` | 14: minerals and vitamins | Replace tomatoes |
| `all` | 21 | Closest overall match |
| custom | Any nutrients, with weights | Focus on calcium, for example |

---

## 📂 Project Structure

```
Vegetable-Recommender-Content-Based-Filtering/
│
├── data/
│   └── vegetables.csv                <- 96 rows: name + 21 nutrients
├── outputs/                          <- Created by the notebook (not committed)
│   └── all_recommendations.csv
├── vegetable_recommender.ipynb       <- Executed notebook: cleaning, EDA, model, evaluation
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 🧹 Data Preparation
- Energy text such as `22/92` reduced to kcal.
- `-` treated as missing and filled by KNN imputation (fiber 1, sugars 12, vitamin E 12).
- 2 repeated rows removed, leaving **94 unique entries**.
- Sodium is labelled grams in the file, but the values can only be milligrams.

## 🔬 Method
`log(1 + x)` → standardisation → KNN imputation → cosine similarity → top-N.
Other preparations of the queried vegetable are excluded from its suggestions.

---

## ⚙️ Environment Setup & Execution

```powershell
# 1. Create the virtual environment
python -m venv .venv

# 2. Activate it (Windows PowerShell)
.\.venv\Scripts\Activate.ps1

# 3. Upgrade packaging tools
python -m pip install --upgrade pip setuptools wheel

# 4. Install project dependencies
python -m pip install -r requirements.txt

# 5. Open the notebook, then run all cells
jupyter notebook vegetable_recommender.ipynb
```

On macOS or Linux, activate with `source .venv/bin/activate`.

```python
recommend("Beet greens, raw", "macro")
recommend("Tomatoes, red, ripe, raw", "micro", n=5)
```

---

## 📊 Results

**Proxy test:** how highly is the raw or cooked partner of a vegetable ranked? (60 queries)

| Method | Hit@1 | Hit@5 | MRR |
|--------|-------|-------|-----|
| Random ranking | 0.01 | 0.05 | 0.05 |
| Cosine, unscaled data | 0.55 | 0.77 | 0.65 |
| **Cosine, log + standard scaling (used)** | **0.83** | **0.85** | **0.85** |

Min-max scaling with cosine scored slightly higher on MRR (0.86) and clearly higher on Hit@5 (0.93), but lower on Hit@1 (0.80).

**Example suggestions**

| Query | Profile | Top matches |
|-------|---------|-------------|
| Beet greens, raw | macro | Endive (raw), Broccoli raab (raw), Spinach (cooked) |
| Tomatoes, raw | micro | Eggplant (cooked), Pumpkin (cooked), Green pepper (raw) |

---

## ⚠️ Limitations
- The test checks that similarity is sensible; it is not expert validation.
- Taste, price, season and allergens are not considered.
- A close match can still differ a lot in some nutrients.
- Academic project only, not medical or dietary advice.

## 🚀 Future Work
Taste features, dietary restrictions, nutritionist evaluation and a web app.
