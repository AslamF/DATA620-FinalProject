# Meccan vs. Medinan: Measuring a Shift in the Quran

**Fraz Aslam · DATA 620 Web Analytics (CUNY SPS) · Final Project**

The Quran was revealed over 23 years in two settings. In **Mecca**, the Muslims were a small, persecuted community. In **Medina**, after the Hijrah, they became an organized society. Islamic scholars have long described how the surahs from each period differ in content and tone. This project uses **network analysis** and **natural language processing (NLP)** to *measure* that shift.

> Scholars describe the shift. This project measures it.

![Average verse length in each surah](images/verse_length_by_surah.png)

---

## Guiding Questions

| | Question | Method |
|---|---|---|
| **Who** | Which prophets and figures does each part focus on, and who is most central? | Co-occurrence network, weighted degree centrality (NetworkX) |
| **What** | Which words and topics stand out in Meccan vs. Medinan surahs? | Word rates, collocations, LDA topic modeling, VADER sentiment (NLTK, scikit-learn) |
| **Tell apart** | Can a computer predict whether a verse is Meccan or Medinan from its words alone? | Naive Bayes classifier (scikit-learn) |

---

## Data

| File | Source | What it gives |
|---|---|---|
| `quran_dataset.csv` | [malekverse/quran-dataset](https://github.com/malekverse/quran-dataset) | All 6,236 verses with surah info and the **Meccan/Medinan** label |
| `sahih.txt` | [Tanzil.net](https://tanzil.net/trans/), Sahih International translation | Modern English text of every verse |

The two files are joined on **surah number + verse number**. Every one of the 6,236 verses finds its match.

- **Meccan:** 86 surahs, 4,613 verses (74%)
- **Medinan:** 28 surahs, 1,623 verses (26%)

---

## Key Findings

### 1. Medinan verses are much longer
Medinan verses average **37.5 words**, compared with **21.3** for Meccan verses, about **75% longer**.

### 2. Different words set each group apart
Comparing word rates per 1,000 words:
- **Medinan:** *fight, hypocrites, wives, women, spend, lawful, covenant*. These cover war, community, family law and charity.
- **Meccan:** *Pharaoh, destroyed, warn, criminals, woe, denied, created*. These cover prophet stories, warnings and creation.

![Words that set Meccan and Medinan apart](images/distinctive_words.png)

Common word pairs tell the same story. Meccan surahs repeat *heavens–earth*, *day–resurrection* and *Moses–said*. Medinan surahs repeat *fear–Allah*, *Allah–messenger* and *cause–Allah*.

### 3. Topic modeling finds the same themes on its own
LDA sorted the verses into 6 topics without being told which verses were Meccan or Medinan:
- **Prophet stories** are mostly Meccan (**23%** vs. **9%**).
- **Believers' conduct** rises the most in Medinan (**11% → 19%**).
- **Creation** and **Revelation** appear at similar levels in both.

![Share of verses in each topic](images/topics.png)

### 4. Tone
Using VADER sentiment, Medinan verses carry more emotion: fewer are neutral (**14%** vs. **31%**), and more are positive and negative.

![Tone of verses](images/tone.png)

### 5. The cast of prophets changes
A network links two figures when they appear in the same surah. Overall, **Moses** is the most central figure, followed by Noah and Abraham.
- **Meccan:** Moses, Noah, Abraham, Lot and Pharaoh lead. These are stories of prophets warning their people.
- **Medinan:** **Mary** and **Jesus** move to the center, as the Quran addresses the People of the Book.
- **8 prophets appear only in Meccan surahs:** Hud, Salih, Shu'ayb, Joseph, Idrees, Elias, Elisha and Dhul-Kifl.

![Meccan vs. Medinan prophet networks](images/meccan_vs_medinan_networks.png)

### 6. A computer can tell them apart
A Naive Bayes model trained on 75% of the verses guessed the other 25% correctly **84%** of the time, beating the **74%** baseline of always guessing "Meccan."
- Top Medinan clues: *fight, wives, treaty, charity, war, orphans, hajj*
- Top Meccan clues: *warn, reminder, deniers, resurrected, Joseph*

---

## Limitations
- The analysis uses an English translation, not the original Arabic.
- Labels are per surah, so a few verses that scholars place in Medina but that sit inside Meccan surahs (such as 73:20) are labeled Meccan.
- There are about 3× more Meccan verses than Medinan verses.
- VADER was built for social media English, so the sentiment results are a rough signal.
- Muhammad ﷺ is left out of the network because the translation often adds his name in brackets (e.g. "[O Muhammad]").

---

## How to Run
1. Install [Anaconda](https://www.anaconda.com/download) (Python 3 with pandas, matplotlib, NLTK, NetworkX and scikit-learn).
2. Download or clone this repository, keeping `quran_dataset.csv` and `sahih.txt` in the same folder as the notebook.
3. Open `Final_Project_Meccan_Medinan.ipynb` in Jupyter and choose **Kernel → Restart & Run All**.
   The notebook downloads NLTK's `stopwords` and `vader_lexicon` data if needed.

## Repository Contents
```
Final_Project_Meccan_Medinan.ipynb   # full analysis
quran_dataset.csv                    # verse labels (Meccan/Medinan)
sahih.txt                            # Sahih International English text
images/                              # charts used in this README
README.md
```

## Data Sources
- Verse labels: [malekverse/quran-dataset](https://github.com/malekverse/quran-dataset) (CC BY 4.0)
- English translation: Sahih International, courtesy of [Tanzil.net](https://tanzil.net)
