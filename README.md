<div align="center">

<h1>Breast Cancer Classification Using Machine Learning Models</h1>

<h3>Prince Musaid Bin Abdulrahman University</h3>
<h4>College of Computing and Informatics</h4>

<p><strong>Course:</strong> DS471 Machine Learning</p>
<p><strong>CRN:</strong> 10701</p>

</div>

<hr>

<h2>Group Members</h2>

<ul>
    <li><strong>Abdulhamid Ashmawi</strong></li>
    <li><strong>Fuad Hommadi</strong></li>
    <li><strong>Raed Alamri</strong></li>
    <li><strong>Abdulmajeed Alahdal</strong></li>
</ul>

<hr>

<h2 align="center">Project Abstract</h2>

<p>
This project focuses on the classification of breast tumors using machine learning techniques.
The Breast Cancer Wisconsin (Diagnostic) dataset was used to develop predictive models capable
of identifying whether a tumor is benign or malignant based on measurements obtained from
digitized breast mass images.
</p>

<p>
The dataset contains 569 observations and 30 numerical attributes describing characteristics
such as radius, texture, perimeter, area, smoothness, compactness, concavity, symmetry, and
fractal dimension. Data preparation included removing non-predictive attributes, encoding the
target variable, and applying feature scaling where appropriate. Exploratory analysis was
performed to understand feature relationships and class distribution.
</p>

<p>
Three machine learning models were developed and evaluated: Logistic Regression, Random Forest,
and a Neural Network. Model performance was assessed using Accuracy, Precision, Recall,
F1 Score, ROC-AUC, and Confusion Matrices. Hyperparameter optimization was performed using
cross-validation to improve model performance and reduce the risk of overfitting.
</p>

<p>
The experimental results showed that all three models achieved strong classification performance.
Random Forest produced the highest overall performance with an accuracy of 98.84%, while
Logistic Regression achieved the highest ROC-AUC score of 99.88%. The Neural Network also
demonstrated strong predictive capability and successfully learned meaningful patterns within
the dataset.
</p>

<p>
Based on the evaluation results, Random Forest was identified as the most suitable model for this
dataset due to its high accuracy, strong balance between precision and recall, and minimal
classification errors. The findings demonstrate that machine learning techniques can be effective
tools for supporting breast cancer diagnosis and classification tasks.
</p>

<hr>

<h2>Repository Structure</h2>

<pre>
DS471-Breast-Cancer-Classification/
│
├── Data.csv
├── Python Code.py
├── DS471 ML Project - Final.docx
├── DS471 ML Project - Final.pdf
├── model_comparison.csv
│
├── images/
│   ├── target_distribution.png
│   ├── correlation_matrix.png
│   ├── nn_training_curve.png
│   ├── roc_comparison.png
│   ├── Logistic Regression_confusion_matrix.png
│   ├── Random Forest_confusion_matrix.png
│   └── Neural Network_confusion_matrix.png
│
└── README.md
</pre>

<p>
The repository contains the complete machine learning workflow, including the dataset,
source code, generated visualizations, project report, and model evaluation results.
All files required to reproduce the analysis and verify the reported results are included.
</p>

<hr>
