# NLP Twitter Sentiment Analysis 🚀

A comprehensive Natural Language Processing (NLP) project that classifies tweets into **Positive** or **Negative** sentiments. This project includes a detailed training pipeline in a Jupyter Notebook and a real-time web application built with **Streamlit**.

## 📌 Project Overview
Sentiment analysis is a crucial task in NLP that helps in understanding the emotional tone behind social media posts. This project uses a dataset of 1.6 million tweets (Sentiment140) to train a machine learning model that can accurately predict the sentiment of any given tweet.

## ✨ Key Features
- **Data Preprocessing**: Includes regex cleaning, lowercase conversion, tokenization, stemming (PorterStemmer), and stopword removal.
- **Machine Learning**: Leverages a pre-trained classification model for fast and accurate sentiment prediction.
- **Streamlit Web App**: A user-friendly interface to test the model with your own custom tweets.
- **Scalable Pipeline**: Organized structure from data analysis in notebooks to production-ready scripts.

## 🛠️ Tech Stack
- **Languages**: Python
- **Libraries**: NLTK, Scikit-learn, Pandas, NumPy, Pickle
- **Web Framework**: Streamlit
- **Tools**: Jupyter Notebook

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/YOUR_USERNAME/NLP-Sentiment-analysis.git
cd NLP-Sentiment-analysis
```

### 2. Install Dependencies
Make sure you have Python installed, then run:
```bash
pip install -r requirements.txt
```

### 3. Run the Web Application
Launch the Streamlit app using the following command:
```bash
streamlit run app.py
```

## 📂 Project Structure
- `Sentimentanalysis.ipynb`: Analysis, preprocessing, and model training steps.
- `app.py`: Streamlit application code for the web interface.
- `sentiment_analysis_model`: The serialized pre-trained sentiment classification model.
- `vectorizer.pkl`: Serialized TF-IDF/CountVectorizer for text transformation.
- `requirements.txt`: List of required Python packages.

## 📊 Dataset
The model is trained on the [Sentiment140 Dataset](https://www.kaggle.com/datasets/kazanova/sentiment140), which contains 1,600,000 tweets annotated for sentiment analysis.

## 🤝 Contributing
Contributions are welcome! If you have any ideas or improvements, feel free to open an issue or submit a pull request.

## 📜 License
This project is licensed under the MIT License - see the LICENSE file for details.
