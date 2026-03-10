# Mario Kart Wii - World Record History Analysis

Analyzing 17 years of human optimization using data science about the history of world records in Mario Kart Wii spanning across the 32 tracks in 2 categories since the game's launch

## Project Overview

Mario Kart Wii has maintained an active competitive community for over 17 years with players continuously pushing the boundaries of optimization on each track. This has produced an unusual dataset characterized by completeness, and documentation about the history of what humans could achieve given a fixed problem: optimization of every track. The project collects 4804 world records from mkwrs.com and asks if there is a mathematical law governing how records improve, but also if this pattern tells us anything about optimization and exploit discovery.

## Domain Knowledge

### Competitive Categories

As detailed through the majority of this project we work with two different categories: **'Unrestricted'** or Glitch, and **"NSC'** which stands for No-Shortcut. Essentially the difference is in how the tracks get raced because for the No-Shortcut category it doesnt mean any shortcut isn't allowed it's just ones that skip key checkpoints. In the Unrestricted category anything goes. Three lap times getting as low as 19 seconds.

### Vehicle Meta

The **Funky Kong + Bowser Bike** combo dominates due to hidden character stats 
that optimize the speed-drift-miniturbo tradeoff better than any other combination. 
The **Torpedo** is preferred on tracks where its hitbox geometry enables 
checkpoint-skip exploits. The **Mach Bike** excels on tracks with sharp turns 
where the Bowser Bike's turning radius is a disadvantage

### Glitch Types

Three main categories of exploits exist: **checkpoint skips** (the most common — 
tricking the game into registering a lap without crossing the finish line), 
**out-of-bounds shortcuts** (escaping the track geometry to find faster paths), 
and **physics exploits** (unique to Mushroom Gorge, where players bounce on a 
rock for 19 seconds to complete 3 laps using Wii Wheel diagonal inputs).

### TAS and Technique Discovery

TAS which stands for Tool-Assisted-Speedrunning essentially is a program that lets you simulate the game on a computer allowing for save-state or custom inputs, save-states allow players to relentlessly attempt exploits without having to restart the track every time allowing perfecting alignment for exploits. Custom inputs come in two forms first is rapid fire hopping which allows player to span the button to jump every frame which allows to get less air time which in this game means being slower. Another one is super-grinding which allows the player to phaze through the ground and build up momentum, an example of this is the Luigi Circuit exploit which was found through TAS and was later implemented in reality essentially destroying the myth that super-grinding was TAS-only.

### Technique Timeline

Early techniques like spindrifts and slipdrifts were known from the game's launch. 
Later discoveries — neutral drifts, chain wheelies, and sidetrick optimization — 
explain why NSC records never fully plateau: players continued finding new ways 
to optimize clean racing long after the obvious improvements were exhausted.

## Key Findings

1. **Records follow a universal power law:** Across all NSC tracks, the rate of improvement follows a universal law: **dx/dt = -c/t**, discovered through the use of SINDy (Sparse Identification of Nonlinear Dynamics) with adaptive LASSO. The only major difference between these tracks is the change in their c coefficient, which measures how much a given track can be optimized.

2. **Unrestricted & NSC are statistically different scenarios:** The Mann-Whitney U test confirmed highly different behaviours for the two categories, we had a p-value of almost 0, while the Cohen's d coefficient was about 1.50 which indicates large effect. Unrestricted records improved at almost four times what their NSC counterparts show. (38.2% vs 8.74%). The variance also is drastically different with 27.57% for Unrestricted and 2.85% for NSC.

3. **The game is still being broken 17 years after launch:** Rainbow Road's record dropped by 29.9 seconds in 2023 and N64 Sherbet Land's record dropped by 12 seconds in 2024. Fascinating but also very telling since it means that exploit discovery can not be predicted from the features alone.

4. **Funky Kong + Bowser Bike (FlameRunner) remains dominant at 43% of current records:** Peaking at around 65% of the records in 2013/2014 before it declined to around 30% in 2023/2024, the combo is still has double the share of any other combo with 17 years of data which confirm and quantify what the community has always known.

5. **K-Means clustering without labels found a spectrum and not a binary distinction:** Even though K-Means misclassified 15 tracks as NSC tracks and not Glitch because of their statistical behaviour it did tell us something important: the tracks category are not binary but more of a spectrum or range, we have highly glitched tracks as well as almost clean-esque tracks which still have exploits.

## Charts 

### Vehicle Meta
![Funky Kong + Bowser Bike dominance across all records](data/top_combos.png)

### Record Progressions Across All 32 Tracks
![World Record improvement curves for all 32 tracks since 2008](data/all_tracks_progression.png)

### LASSO Residual Analysis
![Residual analysis showng where the model struggles - clustering around glitch discovery moments](data/lasso_residuals.png)

### SINDy Power Law Fit
![Power law dx/dt = -c/t fitted across 5 clean tracks via SINDy with Adaptive LASSO](data/sindy_summary.png)

### K-Means Clustering Without Labels
![K-Means applied to all 32 tracks without category labels - partially recovering the glitch/clean distinction](data/combined_clustering.png)

## Methodology

### Phase 1 - Data Collection

I scraped the complete world record history from mkwrs.com using 'requests' and 'BeautifulSoup', collecting 4804 records across 32 tracks and 2 categories. I handled URL encoding for track names with apostrophes and encoding issues for Japanese player names.

### Phase 2 - Data Cleaning 

Parsed custom time formats such as 1'10"837, I handled missing lap times in early 2008 records, and converted all fields to appropriate numerical types.

### Phase 3 - Exploratory Data Analysis

I looked at records per track, top players, country dominance, Funky Kong + Bowser Bike combo analysis (51.6% of all records) and vehicle meta evolution over time.

### Phase 4 - Time Series Analysis

Improvement curves for all 32 tracks, structural break detection identifying single largest drops per track, Controller analysis on Mushroom Gorge revealing Wii Wheel's mechanical advantage.

### Phase 5 - LASSO Regression

Built a predictive model for record times using track, category, combo, controller, and year as features:
- **Combined Model.** R2 = 0.852, RMSE = 12.6s
- **NSC Model.** R2 = 0.996, RMSE = 1.66s - near perfect, clean racing is deterministic
- **Unrestricted Model.** R2 = 0.844, RMSE = 13.4s - glitch discoveries are structurally unpredictable

Cross-validation curve confirmed the selected lambda (0.0552) sits at the bias-variance tradeoff sweet spot. Residual analysis showed largest errors clustering at glitch discovery moments.

Used **Adaptive LASSO** for coefficient selection, computing pilot estimates first and then applying the weight to penalize unimportant features more aggressively.

### Phase 6 - SINDy (Sparse Identification of Nonlinear Dynamics)

Applied SINDy with Adaptive LASSO to see whether it was possible to recover a governing equation for record improvement:

**dx/dt = -c/t**

This is the power law decay, it was identified by first building a set of candidate functions, then computing time derivatives using central differences and using sparse regression to find the simplest equation explaining the data. Standard LASSO preferred e^(-t) due to multicollinearity with 1/t. Manual model comparison confirmed the power law as more accurate for long term dynamics.

The coefficient c varies across tracks and measures optimization potential:
| Track | c | R² |
|---|---|---|
| DS Peach Gardens | 0.713 | 0.976 |
| Daisy Circuit | 0.645 | 0.984 |
| N64 Mario Raceway | 0.613 | 0.963 |
| Moo Moo Meadows | 0.520 | 0.951 |
| SNES Mario Circuit 3 | 0.340 | 0.981 |

### Phase 7 - Clustering

**Separate Clustering** of clean and glitch tracks using K-means ( k=2 selected via silhouette score):
- Clean tracks split by optimization potential (c coefficient): DK's Snowboard Cross and Dry Dry Ruins form a high c-cluster
- Glitch tracks split by timing and magnitude of biggest drop: massive early discoveries vs gradual late improvements

**Combined Clustering** of all 32 tracks without labels: the K-Mean algorithm partially recovered the glitch/clean distinction (silhouette = 0.546). correctly isolating the most dramatically impacted glitch tracks. PCA revealed PC1 (60.4% of variance) corresponds to how drastically was a given track transformed by the exploits.

### Phase 8 - Hypothesis Testing

Mann-Whitney U test (non-parametric, no normality assumption required) comparing percentage improvement distributions across all 22 tracks with both categories:

- **H0** improvement rates are equal across categories
- **HA** improvement rates differ
- **Result:** p = 0.000, Cohen's d = 1.50 -> Reject H0 because of large effect size

Unrestricted records improve four times more on average with nine times higher variance - statistically confirming that glitch and clean racing are fundamentally different competitive scenarios.

## Tech Stack

- **Python 3.10**
- **requests** & **BeautifulSoup4** - web scraping
- **pandas** & **seaborn** - visualization
- **scikit-learn** - LASSO, K-Means, PCA, StandardScaler
- **scipy** - curve fitting, hypothesis testing, ODE integration

## Limitations

- **Japanese player names** are garbled due to encoding issues in the source HTML
- **Early 2008 records** have missing lap times as they were not tracked at the time 
- **SINDy library sensitivity:** Standard LASSO preferred e^(-t) over 1/t due to multicollinearity
- **Unrestricted projections** are not meaningful since any glitch's discovery can invalidate any visible trend
- **Mann-Whitney U test** is a non parametric method I have learned independently for this project. A log-likelihood test, covered in my Statistical Inference course would be a natural extension which connects more directly to methods I've learned from the course

## Course Connections

| Method | Course |
|---|---|
| LASSO / Ridge regression | Mathematics for Data Science |
| Adaptive LASSO, sparse regression, SINDy | Numerical Programming |
| K-means clustering, PCA, k-fold CV | Introduction to Data Science |
| Central differences, numerical derivatives | Numerical Programming |
| Hypothesis testing | Statistical Inference |
| Causal interpretation of glitch discovery | Design, Causality and Modelling |

## Data Source

All world record data was scraped from [mkwrs.com/mkwii](https://mkwrs.com/mkwii/), 
a community-maintained database tracking the complete history of Mario Kart Wii 
world records since the game's launch in April 2008. Full credit to the site's 
developers and contributors for maintaining this resource.