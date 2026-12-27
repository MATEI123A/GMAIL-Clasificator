# GMAIL Email Classifier

A Machine Learning project developed in Python for detecting spam emails using Natural Language Processing (NLP) techniques and supervised learning algorithms.

## Project Overview

The **GMAIL Email Classifier** aims to automatically distinguish between legitimate emails (Ham) and unwanted emails (Spam).

The project includes data preprocessing, exploratory data analysis, text feature extraction, model training, hyperparameter optimization, and model evaluation.

## Technologies Used

- **Python** – Main programming language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical computations
- **Matplotlib & Seaborn** – Data visualization
- **Scikit-learn** – Machine Learning algorithms and model evaluation
- **TF-IDF** – Text feature extraction
- **IMAP** – Email retrieval

## Project Workflow

### 1. Data Collection
- Loading email data from a CSV dataset.
- Retrieving emails from an inbox using the IMAP protocol.

### 2. Data Preprocessing
- Handling missing values.
- Removing duplicate records.
- Cleaning and preparing email data.
- Extracting additional features, such as message length and word count.

### 3. Exploratory Data Analysis (EDA)
- Analyzing the distribution of Spam and Ham emails.
- Comparing message length and word count between categories.
- Visualizing dataset characteristics.

### 4. Feature Extraction
- Applying **TF-IDF (Term Frequency–Inverse Document Frequency)** to convert email text into numerical features suitable for Machine Learning algorithms.

### 5. Machine Learning Models

The following algorithms were implemented and evaluated:

- Naive Bayes
- Logistic Regression
- Linear Regression
- Random Forest
- Decision Tree
- KNN
- Gradient Boosting

### 6. Model Optimization
- Using `RandomizedSearchCV` for hyperparameter optimization.
- Applying cross-validation.
- Comparing model performance using evaluation metrics.

## Model Evaluation

The models were evaluated using classification performance metrics, including:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- ROC-AUC

## Project Structure

```text
yahoo-classificator/
│
├── email.csv
├── fetch-email.py
├── spam_detection.py
├── README.md
├── requirements.txt
│
└── .gitignore
```

*Note: The structure above is illustrative. Adjust the filenames according to the actual project files.*

## Installation and Usage

### 1. Clone the repository

```bash
git clone https://github.com/USERNAME/yahoo-email-classifier.git
cd yahoo-email-classifier
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the virtual environment

Windows:

```bash
venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the project

```bash
python main.py
```

*Update the execution command according to your actual entry-point script.*

## Future Improvements

- Integrate the trained classifier with real-time email retrieval.
- Improve text preprocessing and feature engineering.
- Experiment with additional Machine Learning and Deep Learning models.
- Develop an interface for classifying emails interactively.

## Author

Developed as a personal Machine Learning project using Python and Scikit-learn.
