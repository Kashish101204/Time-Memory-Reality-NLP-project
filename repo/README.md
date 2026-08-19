<div align="center">

# ⏳ Time, Memory & Reality
### An NLP Investigation into Five Movies Obsessed with Time, Memory, and What's Real

*Cleaning, vectorizing, and mining movie dialogue to see what the words themselves reveal about how films talk about time, memory, and reality.*

[![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![NLTK](https://img.shields.io/badge/NLTK-Tokenization-3E8E7E?style=for-the-badge)](https://www.nltk.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-TF--IDF%20%7C%20CountVectorizer-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![pandas](https://img.shields.io/badge/pandas-DataFrames-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](#license)
![Status](https://img.shields.io/badge/status-complete-brightgreen?style=flat-square)
![Made with ❤️](https://img.shields.io/badge/made%20with-%E2%9D%A4%EF%B8%8F-red?style=flat-square)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Kashish101204/Time-Memory-Reality-NLP-project/blob/main/Time_Memory_and_Reality_NLP.ipynb)
![GitHub last commit](https://img.shields.io/github/last-commit/Kashish101204/Time-Memory-Reality-NLP-project?style=flat-square)
![GitHub repo size](https://img.shields.io/github/repo-size/Kashish101204/Time-Memory-Reality-NLP-project?style=flat-square)

</div>

---

## 🎬 The Premise

Some movies don't just *feature* time, memory, and identity — they're *obsessed* with them. This project
asks a simple question with a not-so-simple answer:

> **Can NLP reveal differences in how movies portray time, memory, and reality through dialogue?**

To find out, five very different films were put through a full NLP pipeline — from raw subtitle files all
the way to TF-IDF and thematic vocabulary analysis:

<div align="center">

| Movie | Lens |
|:--|:--|
| 🕰️ **About Time** | Time & relationships |
| 🧠 **Eternal Sunshine of the Spotless Mind** | Memory & love |
| 🔁 **Source Code** | Time, identity & reality |
| 🌫️ **Mirage** | Time, memory & alternate realities |
| 🏝️ **Shutter Island** | Memory, identity & perceived reality |

</div>

No conclusions were assumed going in — every pattern reported in the notebook comes directly from the data.

---

## 🧠 What This Project Actually Does

This isn't a tutorial notebook — it's a full mini research pipeline, split into two parts:

### Part A — Data Engineering & Vectorization
- Loads five real movie transcripts from raw `.txt` files
- Custom cleaning pipeline: lowercasing, punctuation/number stripping, whitespace normalization
- A **hand-written regex layer** that strips speaker labels and stage directions (`[door slams]`, `JOHN:`) without touching real dialogue
- Tokenization + stop-word removal (NLTK)
- Builds a proper **corpus** and a **Document-Term Matrix**
- Hands-on experiments with `CountVectorizer`'s `ngram_range`, `min_df`, and `max_df` parameters

### Part B — Exploratory Data Analysis
- **Word clouds**, refined twice — once raw, once after manually pruning conversational filler words
- **Vocabulary size** and **words-per-minute** (using real film runtimes) per movie
- **N-gram analysis** — top unigrams, bigrams, and trigrams per film
- **Thematic lexical analysis** — custom `time_words`, `memory_words`, `reality_words`, and `love_words`
  dictionaries, normalized by transcript length
- A **scatter plot** comparing time-vocabulary vs. memory-vocabulary usage across all five films
- **TF-IDF** analysis to surface each movie's most *distinctive* dialogue terms
- Honest, uncertainty-aware **Findings**, **Limitations**, and **Conclusion** sections

---

## 📁 Repository Structure

```
.
├── Time_Memory_and_Reality_NLP.ipynb   # the full, executed notebook
├── data/                                # transcript .txt files go here (see below)
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/Kashish101204/Time-Memory-Reality-NLP-project.git
cd Time-Memory-Reality-NLP-project
```

### 2. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn nltk scikit-learn wordcloud jupyter
```

### 3. Add the transcripts
> ⚠️ **Transcripts are not included in this repository**, since movie scripts/subtitles are copyrighted
> material. You'll need to supply your own legally obtained `.txt` transcripts.

Place five files inside `data/`:

```
data/
├── about_time.txt
├── eternal_sunshine.txt
├── source_code.txt
├── mirage.txt
└── shutter_island.txt
```

If a file is missing, the notebook will tell you **exactly** which one — it never fails silently or fakes
data.

### 4. Run it
```bash
jupyter notebook Time_Memory_and_Reality_NLP.ipynb
```
Then **Run All**. The whole pipeline — cleaning, vectorizing, word clouds, TF-IDF, and every chart — runs
end to end on your data.

---

## 📊 Sample Outputs

The notebook produces (among others):

- 📉 Raw vs. cleaned transcript size comparisons
- ☁️ Word clouds (before *and* after refining the stop-word list)
- 📚 A full Document-Term Matrix and TF-IDF matrix
- 🔠 Top 15 words, bigrams, and trigrams *per movie*
- ⏱️ A words-per-minute leaderboard across all five films
- 🎯 A time-vs-memory vocabulary scatter plot
- 🕰️ Normalized thematic word-frequency comparisons

---

## 🧩 Design Principles

This project was deliberately built around a few rules:

- **No fabricated data.** Every statistic in the notebook is computed live from the supplied transcripts — nothing is hard-coded.
- **Observation ≠ conclusion.** The notebook is careful to separate *what the data shows* from *what it might mean*, and says so explicitly throughout.
- **Graceful failure.** Missing a transcript file? The notebook tells you precisely which one, instead of crashing cryptically or silently skipping it.
- **Reusable, well-commented functions** over copy-pasted code blocks.

---

## ⚠️ Limitations

Word-frequency-based NLP is a genuinely useful but narrow lens:

- Doesn't capture tone, sarcasm, or subtext
- Manually chosen thematic word lists are inherently subjective
- Ignores cinematography, acting, music, and everything non-verbal
- Transcript quality/formatting varies by source

See the notebook's **Limitations** section for the full discussion.

---

## 🛠️ Built With

`Python` · `pandas` · `NumPy` · `NLTK` · `scikit-learn` · `matplotlib` · `seaborn` · `wordcloud` · `Jupyter`

---

## 📄 License

This project's **code** is released under the MIT License — see below. Movie transcripts are **not**
included and remain the copyrighted property of their respective studios/rights holders; you are
responsible for sourcing your own legally obtained transcripts.

```
MIT License

Copyright (c) 2026 Kashish Gupta

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
```

---

<div align="center">

### 👤 Author

**Kashish Gupta**
Roll No. 10230830 · UCS772
[GitHub](https://github.com/Kashish101204)

*If this project sparked any ideas, feel free to fork it, open an issue, or reach out.*

⭐ **If you found this interesting, consider starring the repo!**

</div>
