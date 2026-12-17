# AML
Advance Machine Learning Techniques 
# Advanced Machine Learning Techniques (AML)

**Course Code:** U23ADT407  
**Semester:** IV  
**Department:** Artificial Intelligence & Data Science  
**Institution:** Sri Manakula Vinayagar Engineering College (SMVEC), Pondicherry  
**Instructor:** Dr. R. Rajan  

---

## Course Overview

This repository contains lecture materials, lab exercises, datasets, and resources for the **Advanced Machine Learning Techniques** course. The focus is on practical, hands-on implementation of advanced ML algorithms with strong theoretical foundations.

Students will implement algorithms from scratch (where appropriate) and using industry-standard libraries (scikit-learn, XGBoost, etc.).

### Course Outcomes
- Understand and implement Decision Tree algorithms (ID3, C4.5, CART)
- Apply ensemble methods (Bagging, Random Forest, Boosting, Stacking)
- Analyze bias-variance tradeoff and overfitting
- Build and evaluate advanced models on real datasets
- Gain practical experience through lab experiments

---

## Repository Structure

| Folder | Description |
|--------|-------------|
| `lectures/` | Unit-wise slides, notes, and theory materials |
| `labs/` | Jupyter notebooks for hands-on experiments |
| `datasets/` | Sample datasets used in labs (Play Tennis, etc.) |
| `assignments/` | Assignment questions and templates |
| `resources/` | Additional reading links and references |

---

## Lab Experiments (AML Lab)

| Lab No. | Topic | Notebook | Status |
|---------|-------|----------|--------|
| Lab 01 | Decision Tree – ID3 from Scratch (Play Tennis) | `Lab01_Decision_Tree_ID3_PlayTennis.ipynb` | Available |
| Lab 02 | Decision Trees with scikit-learn | `Lab02_Decision_Tree_sklearn.ipynb` | Available |
| Lab 03 | Random Forest & Bagging | `Lab03_Random_Forest.ipynb` | Upcoming |
| Lab 04 | AdaBoost & Gradient Boosting | `Lab04_AdaBoost_GradientBoosting.ipynb` | Upcoming |
| Lab 05 | XGBoost & LightGBM | `Lab05_XGBoost_LightGBM.ipynb` | Upcoming |
| Lab 06 | Model Evaluation & Overfitting | `Lab06_Evaluation_Overfitting.ipynb` | Upcoming |

---

## Prerequisites

- Python 3.8+
- Basic knowledge of Machine Learning (from previous semester)
- Familiarity with NumPy, Pandas, and Matplotlib

### Environment Setup

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/Advanced-ML-Techniques.git
cd Advanced-ML-Techniques

# Create virtual environment (recommended)
python -m venv aml-env
source aml-env/bin/activate   # On Windows: aml-env\Scripts\activate

# Install dependencies
pip install -r requirements.txt
