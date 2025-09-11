#### Name: Abhimanyu vashishtha
#### Rollno: DA25C001

####The Assignment-3.ipnyb is the file related to this project

#### 📝 Project 3: Credit Card Fraud Detection – Summary

#### Objective
The goal of this project was to build and evaluate models for **credit card fraud detection** on a highly imbalanced dataset, where fraudulent transactions represent a very small fraction of total transactions.

---

#### Baseline Model
- **Accuracy:** ~99.9%  
- **Minority Class (Fraud) Metrics:**  
  - Precision: 0.74  
  - Recall: 0.65  
  - F1-score: 0.69  
- **Insight:** Despite high accuracy, recall is only moderate, showing that many fraud cases are missed. Accuracy is misleading due to severe class imbalance.

---

#### Resampling Techniques
1. **Undersampling (CBU):**  
   - Precision: 0.04, Recall: 0.86, F1-score: 0.07  
   - High recall but extremely poor precision → too many false positives.  

2. **Oversampling (CBO):**  
   - Precision: 0.08, Recall: 0.86, F1-score: 0.15  
   - Better recall but still poor precision → noisy predictions.  

3. **SMOTE:**  
   - Precision: 0.08, Recall: 0.86, F1-score: 0.15  
   - Similar to CBO, recall is high but precision is very low.  

---

#### Key Findings
- **Baseline** model provided the best balance (F1 = 0.69), showing that naive resampling worsened precision drastically.  
- **SMOTE and CBO** improved recall but at the cost of very high false positive rates.  
- **CBU** achieved high recall but completely sacrificed precision.  
- Accuracy was not a reliable metric; **precision, recall, and F1-score** for the minority class were more meaningful.

---

#### Conclusion & Recommendation
- The **Baseline model** performed the best overall on the minority class with balanced precision and recall.  
- If the business objective is to **minimize financial losses**, improving **recall** is more critical (even if precision drops).  
- Recommended next step: Combine **SMOTE with ensemble classifiers** (e.g., Random Forest, XGBoost) to achieve better recall without severely hurting precision.
