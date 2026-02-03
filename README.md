# Sampling-tanishadua-102303545

## Sampling Assignment (Imbalanced Dataset)

---

## 1) Objective
To understand the importance of **sampling techniques** for imbalanced datasets and analyze how different sampling strategies affect the **accuracy** of machine learning models.

---

## 2) Dataset
- Dataset file: `Creditcard_data.csv`
- Target column: `Class`  
  - `0` = Non-Fraud  
  - `1` = Fraud  

---

## 3) Tasks Performed
- Loaded dataset from the given GitHub source  
- Converted the imbalanced dataset into a **balanced dataset**  
- Created **five different samples**  
- Applied **five sampling techniques (Sampling1–Sampling5)** on **five ML models (M1–M5)**  
- Prepared the required **5×5 accuracy comparison table**  
- Identified which sampling method performs best for each model  

---

## 4) Sampling Techniques Used
- **Sampling1:** Random Under Sampling  
- **Sampling2:** NearMiss  
- **Sampling3:** Random Over Sampling  
- **Sampling4:** SMOTE  
- **Sampling5:** SMOTE + Tomek Links  

---

## 5) ML Models Used
- **M1:** Logistic Regression  
- **M2:** Random Forest  
- **M3:** Support Vector Machine (SVM)  
- **M4:** Decision Tree  
- **M5:** Naive Bayes  

---

## 6) Result
The notebook generates an accuracy table (**5 Models × 5 Sampling Techniques**) as required.

### Accuracy Table Output
<img width="1225" height="246" alt="image" src="https://github.com/user-attachments/assets/9d471309-62b1-44c6-9af9-ddfc986bb6ba" />


---

## 7) Conclusion
From the accuracy comparison table:
- Different models perform best with different sampling methods.  
- In general, synthetic over-sampling methods (**SMOTE / SMOTE + Tomek**) improve performance for multiple models.  
- Under-sampling methods can work well in some cases but may reduce useful training data for certain models.  

✅ The best sampling technique for each model is printed at the end of the notebook.

---

## 8) Repository Structure
- **Sampling.ipynb**  
  Contains the complete implementation (dataset loading, balancing, sample creation, applying sampling techniques on ML models, accuracy table generation, and final conclusion).

- **README.md**  
  Contains project overview, objective, dataset details, methods used, results summary, conclusion, and repository structure.
