# Beyond-Accuracy-Evaluation-Metrics-for-Imbalanced-Classification

This repository contains the code and tutorial materials for a teaching project on how to evaluate classifiers on **imbalanced datasets** using metrics beyond plain accuracy. The core example uses a synthetic binary dataset generated with `sklearn.datasets.make_classification` and compares a standard logistic regression model with a class‑weighted variant.

## Repository contents

- `beyond-accuracy-eval-metrics-imbalanced-classification.ipynb`  
  Jupyter notebook containing all experiments, plots, and intermediate steps used in the tutorial.

- `beyond-accuracy-eval-metrics-imbalanced-classification.pdf`  
  Report/tutorial explaining the concepts of accuracy, precision, recall, F1‑score, ROC‑AUC, precision–recall curves, threshold tuning, and balanced accuracy in the context of imbalanced classification.

- `LICENSE`  
  Open‑source licence (for example, MIT) specifying how others may reuse the code and tutorial text.

## How to run the notebook

1. Create and activate a Python 3.10+ environment.  
2. Install the required packages:  

   ```bash
   pip install numpy matplotlib seaborn scikit-learn
   ```

3. Launch Jupyter:

   ```bash
   jupyter notebook
   ```

4. Open `beyond-accuracy-eval-metrics-imbalanced-classification.ipynb` and run the cells from top to bottom.

Running the notebook will:

- Generate the synthetic imbalanced dataset using `make_classification`.  
- Fit a baseline logistic regression model and a class‑weighted logistic regression model.  
- Produce plots for class distribution, confusion matrices, ROC curve, and precision–recall curve.  
- Compute and print accuracy, precision, recall, F1‑score, ROC‑AUC, and balanced accuracy for different thresholds.

## What this tutorial demonstrates

The tutorial is designed to help readers:

- Understand why **high accuracy can be misleading** on imbalanced datasets.
- Compute and interpret **confusion matrices, precision, recall, F1‑score, ROC‑AUC, and precision–recall curves** in scikit‑learn.
- Explore **threshold tuning**, showing how precision, recall, and F1 change for thresholds 0.10, 0.20, 0.30, and 0.50.
- Compare a standard model to a **class‑weighted logistic regression** and understand the role of **balanced accuracy** for fairer evaluation of minority classes.
- Reflect on **ethical implications** of false positives and false negatives in domains such as medical screening and fraud detection.

## Accessibility considerations

Several steps have been taken to improve accessibility:

- All plots use a **colour‑blind‑friendly palette** from Seaborn and high‑contrast styling.
- Figures in the report are accompanied by **descriptive captions and alt text**, so they remain understandable for users of screen readers.
- The PDF uses clear section headings, short paragraphs, and readable font sizes to aid navigation and comprehension.

If you encounter accessibility issues or have suggestions for improvement, please open an issue in the repository.

## How to reuse this material

- Code in the notebook can be adapted to other imbalanced datasets by replacing the data‑generation step or plugging in a real dataset while keeping the evaluation logic unchanged.
- Please check the `LICENSE` file for the exact terms under which you may reuse or modify this project.

## References

Key references for metrics and imbalanced learning are listed in the **References** section of the PDF tutorial, including the scikit‑learn documentation, Google’s Machine Learning Crash Course, and articles on ROC/PR curves and balanced accuracy.
