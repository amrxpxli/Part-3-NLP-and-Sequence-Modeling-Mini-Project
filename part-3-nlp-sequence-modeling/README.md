# Part 3: NLP Sequence Modeling

## Objective
The objective of this project is to perform Natural Language Processing (NLP) on customer support messages and classify them into sentiment categories such as positive, neutral, and negative.

---

## Dataset
Dataset Used:
- customer_support_text_classification.csv

Target Column:
- sentiment_label

Input Feature:
- customer_message

---

## Tasks Performed

### Task 1: Dataset Understanding
- Loaded dataset
- Analyzed number of records
- Checked class labels
- Calculated average text length
- Visualized class distribution

### Task 2: Text Preprocessing
Performed:
- Lowercasing
- Removing special characters
- Tokenization
- Stopword removal
- Padding/truncating sequences

### Task 3: Text Vectorization
Used:
- TF-IDF Vectorization
- Tokenizer-based sequences

### Task 4: Model Training
Built and trained:
- Neural Network / LSTM model

### Task 5: Evaluation
Evaluated using:
- Accuracy
- Loss
- Confusion Matrix

---

## Technologies Used
- Python
- Pandas
- NumPy
- NLTK
- Scikit-learn
- TensorFlow / Keras
- Matplotlib

---

## How to Run

Install dependencies:

```bash
pip install -r requirements.txt