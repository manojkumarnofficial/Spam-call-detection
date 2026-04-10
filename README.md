# 📞 Spam Call Detection using RNN (LSTM)

## 📌 Project Description

This project is a **Spam Detection System** that classifies messages as **Spam** or **Not Spam** using a Deep Learning model (LSTM). It uses Natural Language Processing (NLP) techniques to analyze and understand text patterns.

---

## 🧠 Technologies Used

* Python
* TensorFlow / Keras
* Natural Language Processing (NLP)
* Scikit-learn
* NLTK

---

## ⚙️ How It Works

1. Load the dataset
2. Clean and preprocess text (remove stopwords, special characters)
3. Convert text into numerical format using Tokenization
4. Apply Padding to make sequences equal length
5. Train an LSTM (RNN) model
6. Predict whether input text is Spam or Not Spam

---

## 📊 Dataset

* SMS Spam Collection Dataset

---

## ▶️ How to Run the Project

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Run the program

```bash
python spam_model.py
```

---

## 📌 Example Output

* Input: *"You won a lottery! Call now"* → **SPAM**
* Input: *"Let's meet tomorrow"* → **NOT SPAM**

---

## 📈 Model Details

* Model: LSTM (Recurrent Neural Network)
* Loss Function: Binary Crossentropy
* Optimizer: Adam
* Accuracy: ~95% (depends on dataset split)

---

## 🚀 Future Improvements

* Add GUI (Tkinter)
* Convert to Web App (Flask)
* Real-time call detection
* Voice-based spam detection

---

## 👨‍💻 Author

Manojkumar Natarajan

---

## 📌 License

This project is for educational purposes.
