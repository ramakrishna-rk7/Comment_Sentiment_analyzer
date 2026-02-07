# YouTube Comment Sentiment Analyzer

A Python-based application that analyzes the sentiment of YouTube video comments using Natural Language Processing (NLP). This project helps content creators, marketers, and researchers understand audience opinions by classifying comments into **Positive**, **Negative**, or **Neutral** categories.

---

## 📌 Features

- Extracts comments from YouTube videos using the YouTube Data API
- Cleans and preprocesses text data
- Performs sentiment analysis on comments
- Classifies sentiments as Positive, Negative, or Neutral
- Visualizes sentiment distribution
- Easy to understand and extend

---

## 🛠️ Tech Stack

- **Language:** Python  
- **Libraries:**
  - pandas
  - numpy
  - nltk / textblob / vaderSentiment
  - google-api-python-client
  - matplotlib
- **API:** YouTube Data API v3



## ⚙️ Installation

1. Clone the repository:
```bash
git clone git@github.com:ramakrishna-rk7/Comment_Sentiment_analyzer.git
cd Comment_Sentiment_analyzer/youtube-comment-sentiment-analyzer-main
Create and activate a virtual environment (recommended):

python -m venv venv
venv\Scripts\activate
Install required packages:

pip install -r requirements.txt
🔑 YouTube API Setup
Go to Google Cloud Console

Enable YouTube Data API v3

Generate an API Key

Add your API key in the code or set it as an environment variable:

set YOUTUBE_API_KEY=your_api_key_here
▶️ Usage
Run the project using:

python main.py
Enter:

YouTube Video URL or Video ID

Number of comments to analyze (if prompted)

The script will analyze comments and display sentiment results.

📊 Output
Sentiment label for each comment

Overall sentiment summary

Graphical visualization of sentiment distribution

🚀 Future Improvements
Multi-language sentiment analysis

Real-time comment monitoring

Word cloud generation

Deep learning-based models

Web interface using Flask or Streamlit

⭐ Acknowledgements
YouTube Data API

Open-source NLP libraries

Python developer community


---

### ✅ How to add it to GitHub
1. Open your repo
2. Open `README.md`
3. Paste this content
4. Commit & push

If you want, I can **adjust this README exactly to match your real files** or make it **resume / placement-ready**.
