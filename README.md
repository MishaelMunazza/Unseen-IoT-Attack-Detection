# Unseen-IoT-Attack-Detection
# Detecting Unseen IoT Attack Subtypes Using Machine Learning

## 1. Project Overview
This project focuses on detecting unseen cyber attack subtypes in IoT network traffic using machine learning. The aim is to train models on known traffic categories and evaluate whether they can identify an attack subtype that was not included during training.

## 2. Project Objectives
- Analyse IoT network traffic.
- Train machine learning models to classify benign and attack traffic.
- Test model performance on an unseen Mirai attack subtype.
- Compare the performance of different machine learning models.

## 3. Dataset Information
This project uses the **CICIoT2023 dataset**, provided by the Canadian Institute for Cybersecurity (CIC), University of New Brunswick.

Dataset source: https://www.unb.ca/cic/datasets/iotdataset-2023.html

The Mirai-udpplain subtype is excluded from training and reserved for unseen attack evaluation.

*Note: Dataset files are not included in this repository.*

## 4. Machine Learning Models
The following models are used:
- Decision Tree
- Random Forest
- XGBoost

## 5. Project Workflow
1. Dataset acquisition
2. Data preprocessing
3. Feature selection
4. Handling class imbalance
5. Model training
6. Testing on unseen Mirai-udpplain traffic
7. Model evaluation and comparison

## 6. Repository Structure

```text
Unseen-IoT-Attack-Detection/
│
├── README.md
├── requirements.txt
├── notebooks/
│   └── Unseen_IoT_Attack_Detection.ipynb
└── reports/
    └── Project_Report.pdf
```

## 7. Requirements and Installation

Python and the libraries listed in `requirements.txt` are required.

Install dependencies using:

```bash
pip install -r requirements.txt
```

## 8. How to Run the Project
1. Clone or download this repository.
2. Install the required Python libraries.
3. Download or access the CICIoT2023 dataset from its official source.
4. Open the notebook in Google Colab or Jupyter Notebook.
5. Update the dataset paths according to your environment.
6. Run the notebook cells in order.

## 9. Results and Evaluation
The models are evaluated using accuracy, precision, recall, F1-score and confusion matrices. Their ability to detect the unseen Mirai-udpplain subtype is also examined.

Detailed results are provided in the project report and notebook.

## 10. References
- Canadian Institute for Cybersecurity. CICIoT2023 Dataset. https://www.unb.ca/cic/datasets/iotdataset-2023.html

