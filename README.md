<div align="center">

# 🎬 Filmception

### *An AI-Powered Multilingual Movie Summary Translator & Genre Classifier*

[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)
[![Course](https://img.shields.io/badge/AI-Spring%202025-blueviolet?style=for-the-badge)]()

---

*Filmception takes a movie summary as input, translates it into **Arabic**, **Urdu**, and **Korean**, converts translations to audio, and predicts the movie's genre(s) using a machine learning model trained on the **CMU Movie Summary Dataset**.*

</div>

---

## 📖 Overview

**Filmception** is an intelligent NLP pipeline developed as a semester project for the **Artificial Intelligence** course (Spring 2025) in the **Department of Cyber Security**. The system combines natural language processing, machine learning, and text-to-speech technologies to deliver a comprehensive movie summary analysis tool.

Given a movie plot summary, Filmception can:

- 🌍 **Translate** the summary into multiple languages (Arabic, Urdu, Korean)
- 🔊 **Convert** translated text into natural-sounding audio files
- 🎯 **Predict** the movie's genre(s) using a multi-label ML classifier
- 🖥️ **Interact** through a clean, menu-driven command-line interface

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| **Multilingual Text Translation** | Translates movie summaries into Arabic, Urdu, and Korean using NLP translation APIs |
| **Text-to-Speech Audio Conversion** | Converts translated summaries into MP3 audio files using gTTS |
| **Multi-Label Genre Classification** | Predicts one or more genres from a summary using a trained ML pipeline with PCA + classifier |
| **Interactive Menu-Based UI** | User-friendly command-line interface for seamless interaction |
| **Data Preprocessing Pipeline** | Text cleaning, tokenization, stopword removal, and lemmatization |
| **Model Evaluation** | Performance metrics including accuracy, precision, recall, and F1-score |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    User Input (Movie Summary)               │
└─────────────────────┬───────────────────────────────────────┘
                      │
          ┌───────────┴───────────┐
          ▼                       ▼
┌──────────────────┐    ┌──────────────────────┐
│  Translation     │    │  Genre Prediction    │
│  Module          │    │  Module              │
│                  │    │                      │
│  • Arabic        │    │  • TF-IDF Features   │
│  • Urdu          │    │  • PCA Reduction     │
│  • Korean        │    │  • ML Classifier     │
└────────┬─────────┘    └──────────┬───────────┘
         │                         │
         ▼                         ▼
┌──────────────────┐    ┌──────────────────────┐
│  Text-to-Speech  │    │  Predicted Genres     │
│  (gTTS)          │    │  (Multi-label)        │
│                  │    │                      │
│  • MP3 Output    │    │  • Drama, Thriller,  │
│  • Multi-lang    │    │    Comedy, etc.       │
└──────────────────┘    └──────────────────────┘
```

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| **Python 3.8+** | Core programming language |
| **scikit-learn** | Machine learning model training & evaluation |
| **NLTK / spaCy** | Text preprocessing, tokenization, lemmatization |
| **gTTS (Google Text-to-Speech)** | Text-to-speech audio conversion |
| **Google Translate API** | Multilingual text translation |
| **Pandas / NumPy** | Data manipulation and processing |
| **Matplotlib / Seaborn** | Data visualization and model evaluation plots |
| **Jupyter Notebook** | Development and experimentation |

---

## 📂 Project Structure

```
Filmception/
├── 📁 data/
│   ├── movie.metadata.tsv          # CMU Movie Summary Dataset metadata
│   └── translated_checkpoints.csv  # Translation checkpoint data
├── 📁 models/
│   ├── genre_classifier.pkl        # Trained genre classification model
│   ├── genre_binarizer.pkl         # Multi-label binarizer for genres
│   └── pca_model.pkl               # PCA dimensionality reduction model
├── 📁 audio/
│   └── *.mp3                       # Generated TTS audio files (Arabic, Urdu, Korean)
├── 📁 notebooks/
│   └── Filmception.ipynb           # Main development notebook
├── 📁 docs/
│   └── Filmception - Report.pdf    # Project report documentation
├── .gitignore
├── LICENSE                         # MIT License
└── README.md                       # This file
```

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install scikit-learn nltk spacy pandas numpy matplotlib seaborn gtts googletrans jupyter
```

### Usage

1. **Clone the repository**
   ```bash
   git clone https://github.com/Umarm-u/filmception-ai.git
   cd filmception-ai
   ```

2. **Open the Jupyter Notebook**
   ```bash
   jupyter notebook notebooks/Filmception.ipynb
   ```

3. **Run the interactive menu** — Follow the on-screen prompts to:
   - Input a movie summary
   - Choose a language for translation (Arabic / Urdu / Korean)
   - Generate audio from the translated text
   - Predict movie genre(s) from the summary

---

## 📊 Dataset

This project uses the [**CMU Movie Summary Dataset**](http://www.cs.cmu.edu/~ark/personas/) available on Kaggle, which contains:

- **42,306** movie plot summaries
- **363** unique genre labels
- Metadata including movie name, release date, runtime, and genre mappings

---

## 🧪 Model Pipeline

```
Raw Text → Cleaning → Tokenization → Stopword Removal → Lemmatization
    → TF-IDF Vectorization → PCA Dimensionality Reduction → ML Classifier
        → Multi-Label Genre Predictions
```

The model is evaluated using:
- **Accuracy**
- **Precision** (macro & micro)
- **Recall** (macro & micro)
- **F1-Score** (macro & micro)

---

## 👥 Contributors

| Name | Role |
|------|------|
| **Tehreem Zafar** | Co-Developer |
| **Umar Murtaza** | Co-Developer |

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 🎓 Academic Context

> **Course:** Artificial Intelligence — Spring 2025  
> **Department:** Department of Cyber Security  
> **Institution:** University Semester Project

---

<div align="center">

*Built with ❤️ using Python & Machine Learning*

</div>
