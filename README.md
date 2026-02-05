# Deep Neural Networks - Programming Assignment

## Assignment Overview
This assignment focuses on comparing **Linear Models** and **Multi-Layer Perceptrons (MLP)** for a regression problem: predicting student exam scores based on various features. The goal is to implement both models from scratch, evaluate their performance, and analyze the results.

---

## Group Details
- **Group:** 219
- **Members:**
  - AISHWARYA M (2024AD05166)
  - ASTHA SONI (2024AD05203)
  - HARISH BABU M K (2024AD05290)
  - PRASANNA R T (2024AC05999)
- **Date:** 28/12/2025

---

## Files Included
- **DNN_Assignment_Template.ipynb**: Official template with instructions and required structure.
- **Group 219 assignment 1.ipynb**: Main solution notebook (work in progress).
- **To upload/Group 219 assignment.ipynb**: Final version for submission.
- **Exam_Score_Prediction.csv**: Dataset used for training and evaluation.
- **Review comments.md**: Detailed feedback and checklist for improvements.
- **Assignment 1 DNN.pdf** and **To upload/Group 219 assignment.pdf**: PDF exports of the assignment.

---

## Problem Statement
Predict student exam scores using features such as study habits, attendance, internet access, sleep quality, and more. The aim is to identify at-risk students and inform targeted interventions.

---

## Dataset
- **Name:** Exam Score Prediction
- **Source:** Kaggle
- **Samples:** 1000 (subset of a larger dataset)
- **Features:** 12 (after preprocessing, more due to one-hot encoding)
- **Type:** Regression

---

## Instructions & Requirements
- Complete **all sections** marked with `TODO` in the template.
- **Do not modify** the structure of the `get_assignment_results()` function.
- Track **training time** for both models using `time.time()`.
- Store **loss history** in both model classes.
- Calculate **all required metrics** (MSE, RMSE, MAE, R² for regression).
- **Print results** for auto-grader visibility.
- **Run all cells** before submission.
- **Follow the template structure** for section headers, variable names, and output format.

---

## Review Summary
**Strengths:**
- Clean, well-structured code for both models.
- Correct implementation of gradient descent and backpropagation.
- Proper data preprocessing and feature scaling.
- Good analysis section.

**Critical Issues (to fix):**
- Missing student info in notebook header.
- Missing warning/instructions section.
- Missing dedicated dataset info and preprocessing stats cells.
- No training time tracking or explicit loss variables.
- Only RMSE calculated; need MSE, MAE, R².
- Incomplete `get_assignment_results()` function (must match template).
- Missing JSON output and validation cell.
- Missing final checklist and some print statements.

**See `Review comments.md` for a detailed checklist and code snippets to address each issue.**

---

## How to Use
1. Open `To upload/Group 219 assignment.ipynb` in Jupyter or VS Code.
2. Ensure all TODOs are completed and all required variables/cells are present.
3. Run all cells (Kernel → Restart & Run All).
4. Verify that the final JSON output cell shows all fields and passes validation.
5. Export as PDF if required.
6. Submit the notebook and PDF as per instructions.

---

## Submission Checklist
- [ ] All student names, IDs, and date filled in.
- [ ] All instructions and warnings included at the top.
- [ ] Dataset info and preprocessing stats cells present.
- [ ] Training time and loss variables for both models.
- [ ] All regression metrics calculated and stored.
- [ ] Visualizations: loss plots and metric comparison bar chart.
- [ ] Analysis stored in `analysis_text` variable (≥200 words).
- [ ] `get_assignment_results()` matches template structure.
- [ ] JSON output and validation cell included.
- [ ] Final checklist cell present.
- [ ] All cells run without errors.
- [ ] File renamed as per instructions.

---

## References
- [Kaggle Dataset: Exam Score Prediction](#)
- [Assignment Template and Instructions](DNN_Assignment_Template.ipynb)
- [Review Comments](Review comments.md)

---