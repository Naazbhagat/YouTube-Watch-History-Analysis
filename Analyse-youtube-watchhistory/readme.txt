# 📊 YouTube Watch History Analysis

This project analyzes your YouTube watch history to extract meaningful insights about your viewing habits and content preferences.

---

## ✅ Project Highlights

- 📦 Built a mini ETL pipeline using Python
- 🧹 Cleaned and transformed JSON data exported from Google Takeout
- 📈 Performed exploratory data analysis (EDA) on video titles and timestamps
- 🧠 Gained hands-on experience with data storytelling using personal behavior data

---

## 🚀 Key Features

- End-to-end data pipeline (ETL) using Python
- Duplicate detection and rewatch frequency analysis
- Text analysis of most-watched videos
- Summary statistics and top trends
- Visualizations using Matplotlib (e.g., bar charts, time trends)

---

## 🛠 Setup Instructions

1. Export your YouTube watch history (`watch-history.json`) from [Google Takeout](https://takeout.google.com/)
2. Place the JSON file in the project root directory
3. Set up a virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
