# Predicting Student Dropout and Academic Success

**CIS*4020 — Course Project**  
University of Guelph, Fall 2026

**Authors:** Rohit Dalal, Wesley Renaud, Sudipta Saha

## 1. Project Overview

This project investigates how early a student's academic outcome (Graduate, Dropout, or Enrolled) can be predicted using university-provided student data. We compare predictions made at enrolment, after the first semester, and after the second semester to assess the potential for early risk identification and student support.

The notebook documents the complete analysis, including data acquisition, cleaning, exploratory data analysis, feature engineering, modelling, evaluation, and reflection. We compare logistic regression and random forest against a majority-class baseline and investigate differences in academic outcomes and model performance across student groups.

## 2. Environment Setup

The notebook was developed and executed using Python 3.11.5 in Visual Studio Code.

### Prerequisites

- Python 3.11.5
- Visual Studio Code
- Python extension for VS Code
- Jupyter extension for VS Code

### Installation

Open the project directory in VS Code and create a virtual environment:

**macOS/Linux:**

```bash
python3 -m venv .venv
```

**Windows (PowerShell):**

```powershell
python -m venv .venv
```

Activate the virtual environment.

**macOS/Linux:**

```bash
source .venv/bin/activate
```

**Windows (PowerShell):**

```powershell
.venv\Scripts\Activate.ps1
```

Install the required Python packages:

```bash
python -m pip install -r requirements.txt
```

The `requirements.txt` file specifies the package versions used to execute the notebook.

## 3. Dataset

The project uses the **Predict Students' Dropout and Academic Success** dataset from the UCI Machine Learning Repository.

- **Source:** https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success
- **Institution:** Polytechnic Institute of Portalegre, Portugal
- **Size:** 4,424 student records and 36 input features
- **Licence:** Creative Commons Attribution 4.0 International (CC BY 4.0)

The original `data.csv` file is included in the repository. If the file is missing, download and extract the dataset from the UCI Machine Learning Repository and place `data.csv` in the same directory as the notebook. No manual modifications to the dataset are required.

The directory should contain at least the following files:

```
README.md
requirements.txt
CIS4020_Course_Project.ipynb
data.csv
```

## 4. Running the Notebook

1. Open the project directory in VS Code.
2. Open `CIS4020_Course_Project.ipynb`.
3. Select the Python interpreter associated with the `.venv` virtual environment as the notebook kernel.
4. Select **Run All** to execute the notebook from beginning to end.

All data cleaning, feature engineering, model training, and evaluation are performed within the notebook. A fixed random seed is used to support reproducibility.

Some sections, particularly hyperparameter tuning and learning curve generation, may take longer to execute depending on the available computing resources.

## 5. Interactive Demonstration

Section 9 of the notebook provides an interactive demonstration of student outcome prediction.

Users can select a student from the held-out test set, choose a classification model, and examine predicted outcome probabilities at different stages of academic progression. The student's actual outcome can also be revealed for comparison.

The demonstration requires an active Python kernel and the execution of the preceding notebook cells. It must be initialized again after restarting the kernel.