# football_data_analysis
End-to-End Data Analysis using Web Scraping and Python
# 📊 End-to-End Data Analysis: Impact of Penalties on Match Outcomes

## 📌 Project Overview  
This project analyzes the impact of penalties on football match outcomes using real-world data collected through web scraping.

The goal is to understand how penalties influence match results, how timing (early vs late penalties) affects outcomes, and whether these patterns have changed across different football eras, including the VAR period.

---

## 🛠 Tools & Technologies  
- Python  
- Pandas & NumPy  
- Web Scraping (BeautifulSoup / Selenium)  
- Data Visualization (Matplotlib / Seaborn)  

---

## 🌐 Data Collection  
Data was collected via web scraping from:

- Transfermarkt  
- FBref  

The dataset includes:
- Match-level data  
- Penalty events  
- Team and player performance metrics  

---

## 🧹 Data Cleaning & Preparation  
- Handled missing values  
- Removed duplicates  
- Standardized data formats  
- Ensured match-level accuracy using `DISTINCT match_id` to avoid duplication bias  

---

## 📈 Analysis Performed  

### 1. Impact of Penalties on Match Outcomes  
- Matches with penalties show higher home win rates (~49.6%) vs matches without (~44.7%)  
- Draws decrease significantly when penalties occur (~21% vs ~26%)  

👉 **Insight:** Penalties shift matches toward decisive outcomes and favor home teams.

---

### 2. Early Penalties (First 15 Minutes)  
- Home win rate increases to ~56%  
- Draw rate drops to ~17%  

👉 **Insight:** Early penalties have a stronger influence on match outcomes.

---

### 3. Win Probability Analysis  
- Early penalties: ~70–73% win probability  
- Later penalties: ~60–61%  

👉 **Insight:** Early penalties increase win probability by ~10–12 percentage points.

---

### 4. Era Comparison (2000+, 2013+, Post-2019 VAR)  
- No significant structural changes in penalty impact across eras  

👉 **Insight:** The effect of penalties remains consistent over time.

---

### 5. Team-Level Performance  
- Stronger teams achieve higher points-per-game when awarded penalties  

👉 **Insight:** Penalties reinforce team strength rather than introduce randomness.

---

## 🧠 Key Conclusions  
- Penalties reduce draws and increase decisive outcomes  
- Clear home advantage when penalties occur  
- Early penalties have significantly higher impact  
- Effects remain stable across eras, including VAR  
- Penalties amplify existing team strength  

---

## 📌 Methodology Note  
To ensure accurate results, matches with multiple penalties were counted only once using `DISTINCT match_id`.  

This prevents inflated results and ensures the analysis reflects match-level impact rather than event frequency.
