# Toxicity classification (EDA + feature selection + Model)

Binary classification task using molecular descriptors to predict `Class` (Toxic vs NonToxic).

## Data
file: `data/data.csv`

Target column: `Class`
Classes observed: `NonToxic` and `Toxic`

##  Key Results

| Model | F1-Score | ROC-AUC | Precision | Recall |
|-------|----------|---------|-----------|--------|
| **Random Forest + SMOTE** | **0.787** | **0.851** | **0.788** | **0.791** |
| Logistic Regression + SMOTE | 0.726 | 0.715 | 0.686 | 0.781 |
| Balanced Random Forest | 0.454 | 0.473 | 0.276 | 0.467 |

**Best Model:** Random Forest with SMOTE preprocessing

##  Key Findings

1. **Class Imbalance:** 2.05:1 ratio (NonToxic:Toxic) required special handling
2. **Feature Reduction:** 1203 → 50 features using ANOVA F-test (96% reduction)
3. **Outlier Analysis:** 1100+ features contain outliers - tree-based models handle this naturally
4. **SMOTE Effectiveness:** SMOTE + standard RF outperformed specialized imbalance algorithms

##  Methods

### Data Preprocessing
- Variance threshold filtering (removed near-constant features)
- SelectKBest with ANOVA F-test (top 50 features)
- SMOTE for class imbalance

### Models Tested
- Logistic Regression (baseline)
- Random Forest with class weights
- Balanced Random Forest
- **Winner:** Random Forest + SMOTE

### Evaluation Metrics
- Primary: F1-score (balances precision/recall)
- Secondary: ROC-AUC, Precision, Recall, Balanced Accuracy

##  Visualizations

### Class Distribution
![Class Distribution](reports/figures/class_distribution.png)

### Feature Importance
![Feature Importance](reports/figures/feature_importance.png)

### Model Comparison
![Model Comparison](reports/figures/model_comparison.png)

##  Notebook

All code, analysis, and visualizations are contained in a single Jupyter notebook:

 **[01_Exploratory_Data_Analysis.ipynb](01_Exploratory_Data_Analysis.ipynb)**

The notebook includes:
- Data loading and exploration
- Feature selection
- Model training with 3 algorithms
- Performance comparison
- Visualizations and interpretations
  
## Setup
```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
