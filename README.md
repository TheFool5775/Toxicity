# Toxicity classification (EDA + feature selection + Model)

Binary classification task using molecular descriptors to predict `Class` (Toxic vs NonToxic).

## Data
Expected file: `data/data.csv`

Target column: `Class`
Classes observed: `NonToxic` and `Toxic`

## Setup
```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
