# Exploratory Data Analysis of Spotify Tracks

## 1. Project overview
This project studies Spotify track data from 1971 to 2024 from the point of view of a **Music Director / Mixing Engineer**. The question it asks is: *what sets popular songs apart, and what can we learn for new releases?*

## 2. Files

| File | What it is |
|---|---|
| `Spotify_EDA.ipynb` | Notebook with all code, charts and insights |
| `spotify_tracks.csv` | The dataset (62,317 rows, 22 columns) |
| `spotify_data_description.csv` | Meaning of each column |
| `README.md` | This guide |

## 3. How to run
1. Install Python 3, then the libraries:
   ```
   pip install jupyter pandas numpy matplotlib seaborn scipy scikit-learn
   ```
2. Keep the notebook and both CSV files in the same folder (for example `D:\spotify`).
3. Open a terminal in that folder and run `jupyter notebook`.
4. Open `Spotify_EDA.ipynb` and choose **Kernel > Restart & Run All**.

The notebook looks in `D:\spotify` first, then in its own folder.

## 4. Tools used

| Library | Used for |
|---|---|
| pandas, numpy | Loading, cleaning and summarising data |
| matplotlib, seaborn | Charts |
| scipy | Statistical tests and trend lines |
| scikit-learn | Grouping similar-sounding tracks (K-Means) |

## 5. Main columns

| Column | Meaning |
|---|---|
| `popularity` | Current popularity, 0 to 100 |
| `year` | Release year |
| `duration_ms` | Song length in milliseconds |
| `loudness` | Volume in decibels (closer to 0 is louder) |
| `tempo` | Speed in beats per minute |
| `danceability`, `energy`, `valence` | How danceable, intense and cheerful a track is |
| `acousticness`, `instrumentalness`, `speechiness`, `liveness` | How acoustic, vocal-free, spoken or live it sounds |
| `key`, `mode`, `time_signature` | Musical key, major/minor, beats per bar |
| `language` | Detected language |

## 6. Data cleaning

| Problem found | What was done |
|---|---|
| 78 duplicate track IDs | Removed, leaving 62,239 tracks |
| `-1` used as a placeholder | Treated as missing |
| Impossible loudness such as -100000 dB | Values below -60 dB treated as missing |
| Tempo or time signature of 0 | Treated as missing |
| URL columns | Dropped |

Missing values were not filled with guesses. New columns added include `duration_min`, `decade`, `key_name`, `mode_name` and `group`.

**"Popular" in this project** means the top quarter of tracks: a popularity of **26 or more** (16,051 tracks).

## 7. What the notebook includes

| Section | Contents |
|---|---|
| 1. Data understanding | Preview, data types, summary statistics, anomaly check |
| 2. Data cleaning | Cleaning steps and reusable functions |
| 3. Univariate | 17 questions on single features, plus an overview of all audio features |
| 4. Bivariate | Correlation heatmaps, pair plot, 12 questions comparing features with popularity, and a same-language, same-year check |
| 5. Multivariate | 8 questions on feature combinations and clusters |
| 6. Time series | 11 questions on changes over the years |
| 7. Hypothesis testing | Statistical tests with effect sizes |
| 8. Recommendations | Summary advice and limitations |

Charts include histograms, density curves, box and violin plots, scatter and hexbin plots, heatmaps, bar, pie, line and area charts, and a 3D scatter plot.

## 8. Results

### 8.1 What a typical track looks like

| Feature | Result |
|---|---|
| Popularity | Median 7, mean 15.4; 28.4% of tracks score 0 |
| Length | Median 3.94 minutes; middle half is 3.20 to 4.77 |
| Loudness | Median -7.5 dB |
| Tempo | Median 118 BPM |
| Danceability / energy / valence | Medians 0.63 / 0.64 / 0.51 |
| Key and mode | C is the most common key (13.0%); 58.7% are major |
| Time signature | 85.7% are 4/4 |
| Instrumental tracks | 15.8% |
| Likely live recordings | 2.0% |
| Languages | English 37.6%, Unknown 20.9%, Tamil 20.3%, Korean 11.1%, Hindi 9.2%, Telugu and Malayalam under 1% each |

### 8.2 Popular tracks compared with the rest (averages)

| Feature | Top quarter | Others |
|---|---|---|
| Loudness (dB) | -7.25 | -9.53 |
| Energy | 0.66 | 0.58 |
| Danceability | 0.61 | 0.59 |
| Valence | 0.51 | 0.49 |
| Instrumentalness | 0.08 | 0.17 |
| Length (minutes) | 3.94 | 4.08 |

- The strongest audio link with popularity is loudness, and it is still weak (correlation 0.20).
- Korean tracks average the highest popularity (27.5) and Malayalam the lowest (7.3).
- Key and mode make almost no practical difference.
- Danceability and energy are moderately related (0.47).

### 8.3 Sound groups

| Sound profile | Tracks | Share that are popular |
|---|---|---|
| Low acousticness, with vocals | 31,506 | 32.0% |
| Acoustic, with vocals | 18,644 | 22.8% |
| Speech-heavy | 2,199 | 16.0% |
| Instrumental | 9,855 | 13.8% |

### 8.4 Changes over the years
These use years with at least 30 tracks in the group studied.

| Feature (popular tracks) | Change per decade |
|---|---|
| Length | About 16 seconds shorter |
| Loudness | About 1.07 dB louder |
| Energy | Up 0.04 |
| Valence | Down 0.04 |
| Acousticness | Down 0.06 |
| Tempo | Up about 1 BPM |

Average popularity across all tracks shows no clear trend.

## 9. Recommendations

| Area | Suggestion |
|---|---|
| Loudness | Use about -8.7 to -4.6 dB as a reference range |
| Length | Aim for about 3.3 to 4.5 minutes |
| Tempo | About 97 to 136 BPM is typical of popular tracks, though the rest are similar |
| Vocals | Favour vocal tracks: 28.1% are popular, against 13.7% of instrumentals |
| Testing | Try two versions of a song on listeners before changing your whole approach |

## 10. Limitations
- These are associations. They do not prove that changing a feature will make a song popular.
- Popularity is measured today, not at the time of release.
- Artist fame, marketing and playlist placement are not in the data.
- Early years have far fewer tracks than recent ones.
- Language shares reflect this dataset, not the whole music market.
- About one fifth of tracks have an unknown language.
