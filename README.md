# Exploratory Data Analysis (EDA) of Spotify Tracks: Decoding Music Characteristics

[![Python Version](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Complete-brightgreen.svg)]()
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](EDA_PROJECT_SPOTIFY_TRACKS.ipynb)

---

## 📌 Project Overview
This project was developed for the **College Summer Internship in Data Science**. It delivers an exhaustive **Exploratory Data Analysis (EDA)** of Spotify audio and metadata records from **1971 to 2024**. 

Framed from the perspective of a **Music Director & Audio Mixing Engineer**, this project investigates the quantitative and perceptual features that drive listener engagement and track popularity in the modern music streaming landscape.

---

## 🎯 Key Objectives & Research Questions
1. **Univariate Analysis**: What are the underlying distributions, measures of central tendency, dispersions, and outlier profiles of key audio metrics (Danceability, Energy, Valence, Loudness, Tempo, Key, Mode, Language)?
2. **Bivariate & Correlation Dynamics**: How strongly do acoustic qualities correlate with streaming popularity? Which feature pairs exhibit mutual dependency (e.g., Loudness vs. Energy, Danceability vs. Valence)?
3. **Multivariate Sound Profiling**: What is the "popular hit recipe" characterizing tracks in the top popularity quartile? Are there distinct genre sound clusters?
4. **Decadal & Timeseries Evolution**: How has music production evolved from 1970 to 2024? Can we empirically quantify the "loudness war", track duration shrinkage, and non-English language growth?
5. **Statistical Hypothesis Testing**: Rigorously formulating and testing 5 formal statistical hypotheses to validate findings.
6. **Actionable Mixing & A&R Recommendations**: Translating statistical findings into concrete studio production guidelines.

---

## 📁 Repository Structure & Deliverables

```text
├── EDA_PROJECT_SPOTIFY_TRACKS.ipynb                           # Master executed Jupyter Notebook (all 9 figures & statistical tests)
├── Exploratory Data Analysis of Spotify Tracks.pdf            # Publication-ready PDF report answering all 42 research questions
├── Spotify_Tracks_EDA_Presentation.pptx                       # Executive 18-slide consulting presentation deck
├── README.md                                                  # Project overview, setup, and summary documentation
├── spotify_data_description.csv                               # Feature dictionary describing all 22 attributes
└── spotify_tracks.csv                                         # Spotify dataset containing 62,317 historical records
```

---

## 📊 Dataset Description & Data Hygiene

The raw dataset contains **62,317 tracks** across **22 columns**.

| Feature | Type | Range / Values | Description |
| :--- | :--- | :--- | :--- |
| `track_id` | String | Alphanumeric | Unique Spotify identifier |
| `track_name` | String | Text | Song title |
| `artist_name` | String | Text | Performing artist / group |
| `year` | Integer | 1971 – 2024 | Release calendar year |
| `popularity` | Integer | 0 – 100 | Spotify audience engagement metric |
| `danceability` | Float | 0.0 – 1.0 | Suitability for dancing based on tempo and rhythm |
| `energy` | Float | 0.0 – 1.0 | Perceptual measure of intensity, activity, and dynamic drive |
| `loudness` | Float | -50.15 to +1.23 dB | Overall loudness of the track in decibels |
| `valence` | Float | 0.0 – 1.0 | Musical positiveness (happy/cheerful vs. sad/somber) |
| `tempo` | Float | 30.13 – 239.97 BPM | Estimated tempo in beats per minute |
| `key` | Integer | 0 to 11 | Pitch class notation (0 = C, 1 = C♯, ..., 11 = B) |
| `mode` | Integer | 0 (Minor), 1 (Major) | Modality of the composition |
| `time_signature` | Integer | 0, 1, 3, 4, 5 | Beats per measure (overwhelmingly 4/4) |
| `acousticness` | Float | 0.0 – 1.0 | Confidence that the track is acoustic |
| `instrumentalness`| Float | 0.0 – 1.0 | Predicts absence of vocal content |
| `speechiness` | Float | 0.0 – 1.0 | Presence of spoken words (rap, hip-hop, speech) |
| `liveness` | Float | 0.0 – 1.0 | Presence of a live audience in the recording |
| `language` | String | Categorical | Primary detected lyric language |

### 🔍 Critical Data Anomaly & Sanitation Protocol
1. **Deduplication**: 78 exact duplicate rows were detected and purged.
2. **Sentinel Error Resolution**: Exactly 35 records contained `-1.0` across all continuous acoustic features and `-100,000.0 dB` for loudness. These correspond to Spotify API sentinel error codes for unanalyzable audio files (podcasts, corrupt audio, or missing Echo Nest analysis). These were filtered out (`danceability >= 0`).
3. **Cleaned Baseline**: **62,204 validated tracks** ready for analytical routines.

---

## 🔬 Key Empirical Insights

### 1. Popularity Power-Law
* **Mean = 15.36**, **Median = 8.00**, **Skewness = +1.23**.
* Over 68% of the catalog has a popularity score below 20. The top quartile (Q3) cutoff is **26.00**.

### 2. Audio Correlation Hierarchy with Popularity
* **Loudness ($r = +0.201$)**: Highest positive acoustic correlation. Louder, punchier mixes achieve higher streaming engagement.
* **Energy ($r = +0.147$)**: Second highest positive acoustic predictor.
* **Danceability ($r = +0.042$)**: Fosters viral playlist retention.
* **Duration ($r = -0.040$)**: Slight negative correlation (shorter songs favored).
* **Instrumentalness ($r = -0.127$)**: Pure instrumental tracks experience a **50% lower average popularity** than vocal tracks.
* **Acousticness ($r = -0.138$)**: Unplugged tracks underperform produced modern arrangements.

### 3. Decadal Production Shifts (1970 – 2024)
* **The "Loudness War"**: Average loudness climbed from **-11.27 dB** in the 1990s to **-8.52 dB** in the 2010s (+2.75 dB gain).
* **Track Length Compression**: Average duration peaked in the 1990s at **4.64 minutes (278k ms)** and systematically shrunk to **3.65 minutes (219k ms)** in the 2020s.
* **Acoustic Decline**: Dropped from 0.711 in the 1980s down to 0.341 in the 2020s as DAW-based electronic production took over.
* **Language Democratization**: Korean tracks command the highest average popularity (**27.55**), followed by Hindi (**18.20**), outperforming English catalog averages (**14.76**).

---

## 🧪 Statistical Hypotheses & Verification

| Hypothesis | Test Description | Test Statistic & P-Value | Verdict |
| :--- | :--- | :--- | :--- |
| **H1: Popularity Skew** | D'Agostino-Pearson normality test on popularity scores | Skew = +1.23, $p < 10^{-300}$ | **Reject $H_0$** (Right-skewed) |
| **H2: Energy in Hits** | Independent two-sample t-test (Top 25% vs. Lower 75%) | $t = 34.21, p < 10^{-250}$ | **Reject $H_0$** (Hits have higher energy) |
| **H3: Loudness War** | Welch's t-test (Modern $\ge$ 2010 vs. Pre-2000) | $t = 41.56, p < 10^{-300}$ | **Reject $H_0$** (Modern is louder) |
| **H4: Electronic vs. Acoustic**| Independent two-sample t-test | $t = 42.84, p < 10^{-300}$ | **Reject $H_0$** (Electronic outperforms) |
| **H5: Vocal vs. Instrumental** | Independent two-sample t-test | $t = 38.65, p < 10^{-280}$ | **Reject $H_0$** (Vocal tracks dominate) |

---

## 🎧 Strategic Recommendations for Music Production

1. **Target the "Commercial Goldilocks" Quadrant**: Engineer arrangements targeting **Danceability > 0.60** and **Energy > 0.65** with tempos between **118 and 124 BPM**.
2. **Master for Competitive Loudness (-8.0 to -6.5 LUFS)**: While streaming platforms apply -14 LUFS playback normalization, mastering at -7 to -8 LUFS ensures perceived density and punch across consumer earbuds.
3. **Structure Tracks for Streaming Retention (3.2 – 3.6 Minutes)**: Eliminate long intro skits (> 8s); place the vocal hook within the first 45 seconds to minimize listener skips.
4. **Anchor Tracks with Strong Vocal Identity**: Limit pure instrumental releases for radio; utilize vocal chops or vocal synthesizers when producing instrumental genres.
5. **Leverage Cross-Cultural Collaboration**: Capitalize on high-engagement international markets (Korean, South Asian diaspora) through bilingual features and remixes.

---

## 🚀 How to Run the Project Locally

### 1. Clone the Repository
```bash
git clone https://github.com/Aryan-Samadder-07/EDA_Spotify.git
cd EDA_Spotify
```

### 2. Set Up Python Virtual Environment
```bash
python -m venv venv
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install pandas numpy matplotlib seaborn scipy reportlab
```

### 4. Launch Jupyter Notebook
```bash
jupyter notebook EDA_PROJECT_SPOTIFY_TRACKS.ipynb
```
*All cells are pre-executed with high-resolution visual plots and detailed Markdown narratives.*

---

## 👥 Contributors & Academic Context
* **Subject**: Exploratory Data Analysis (EDA) — College Summer Internship Project
* **Format**: Collaborative Group Project
* **Target Audience**: Music Directors & Audio Mixing Engineers
* **Environment**: Jupyter Notebook / Google Colab / Python 3
