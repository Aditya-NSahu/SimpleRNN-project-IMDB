# Sentiment Analysis on IMDB Reviews using Simple RNN

## 📌 Project Overview

This project demonstrates **sentiment analysis** on the **IMDB movie reviews dataset** using a **Simple Recurrent Neural Network (RNN)**. The goal is to classify movie reviews as **positive** or **negative** based on the textual content.

The IMDB dataset contains 50,000 highly polarized movie reviews, making it a popular benchmark dataset for binary text classification tasks. A Simple RNN is used to capture sequential dependencies in text data and learn sentiment patterns.

---

## 🎯 Objectives

* Perform text preprocessing on movie reviews
* Convert text data into numerical representations
* Build and train a Simple RNN model
* Evaluate model performance on unseen data
* Understand the working of RNNs for NLP tasks

---

## 🧠 Model Architecture

The model follows a sequential deep learning architecture:

1. **Embedding Layer** – Converts words into dense vector representations
2. **Simple RNN Layer** – Captures sequential information from text
3. **Dense Layer** – Fully connected layer with sigmoid activation for binary classification

---

## 📂 Dataset

* **Name:** IMDB Movie Reviews Dataset
* **Type:** Binary Sentiment Classification (Positive / Negative)
* **Total Samples:** 50,000 reviews

  * 25,000 training samples
  * 25,000 testing samples
* **Source:** Keras built-in dataset

---

## ⚙️ Tech Stack

### Programming Language

* Python

### Libraries & Frameworks

* TensorFlow / Keras – Model building and training
* NumPy – Numerical computations
* Pandas – Data handling and analysis
* Matplotlib – Data visualization

### Tools

* Jupyter Notebook
* Python 3.x

---

## 🔄 Workflow

1. Load IMDB dataset from Keras
2. Preprocess text data (padding & sequencing)
3. Build Simple RNN model
4. Compile the model with loss and optimizer
5. Train the model on training data
6. Evaluate performance on test data
7. Visualize accuracy and loss

---

## 📊 Results

* The model successfully learns sentiment patterns from movie reviews
* Achieves reasonable accuracy for a Simple RNN architecture
* Demonstrates the effectiveness of RNNs in sequence-based NLP tasks

> Note: Performance can be improved further using LSTM/GRU or pretrained embeddings.

---

## 🚀 Future Enhancements

* Replace Simple RNN with LSTM or GRU
* Use pretrained word embeddings (GloVe, Word2Vec)
* Apply regularization techniques
* Hyperparameter tuning
* Deploy model using Streamlit or Flask

---

## 📁 Project Structure

```
├── imdb_rnn_model.ipynb
├── README.md
└── requirements.txt
```

---

## 🧪 How to Run the Project

1. Clone the repository
2. Install required dependencies
3. Open the Jupyter Notebook
4. Run all cells sequentially

---

👤 Author

Aditya Narayan Sahu
MCA Graduate | Python | SQL | AI & ML Enthusiast

⭐ Acknowledgement

Thanks to open-source datasets and libraries that made this project possible.


---

.

🚀 Connect With Me

📧 Email: adityanarayansahu4247@gmail.com 
🔗 LinkedIn:https://www.linkedin.com/in/aditya-narayan-sahu-766bb5318 
🐙 GitHub: - https://github.com/Aditya-NSahu 
Thanks for checking out this project!

If this project helped you, feel free to ⭐ star the repo and share it with others learning 

This project is for educational purposes only.

---