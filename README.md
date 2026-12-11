# 🎵 Spotify Top 50 World: Power BI Dashboard

An interactive Power BI dashboard that analyzes Spotify's Top 50 World chart. It covers song popularity, duration, explicit content, album types, release age, and artist performance, using 50+ custom DAX measures.

---

## 📸 Dashboard Preview

### Home
![Dashboard](Spotify_DashBoard/Screenshot/index.png.png)

### Overview
![Overview](Spotify_DashBoard/Screenshot/overview.png.png)

### Artist Analysis
![Artist](Spotify_DashBoard/Screenshot/artist.png.png)

![Artist 2](Spotify_DashBoard/Screenshot/artist1.png.png)

### Song Analysis
![Songs](Spotify_DashBoard/Screenshot/song.png.png)

---

## 🎯 Objective

To understand what keeps songs on Spotify's Top 50 World chart and how popularity, explicit content, album type, and song age relate to chart performance.

**Questions the dashboard answers:**
- Which artists and songs appear most often on the chart?
- How popular are explicit songs compared with non-explicit ones?
- Do singles or albums chart more often?
- Are chart songs mostly new releases or older catalog tracks?
- How do popularity and song duration change over time?

---

## 📊 Dataset

- **Source:** [Add the source, e.g. Kaggle dataset name or link]
- **Table:** `Top-50-World`
- **Rows:** XX
- **Time period:** XX to XX
- **Key columns:** `song`, `artist`, `position`, `popularity`, `duration_ms`, `is_explicit`, `album_type`, `total_tracks`, `release_date`, `date`

---

## 🔍 Key Insights

- Explicit songs make up **XX%** of chart entries.
- Singles account for **XX%** of entries, compared with **XX%** for albums.
- The average song on the chart is **XX years** old, and **XX%** are new releases (30 days or less).
- **[Artist name]** has the most chart entries (**XX**).
- The average song length is **X:XX** minutes.

*(Replace the XX values with the numbers from your dashboard cards.)*

---

## 🧮 DAX Measures

The project uses 50+ measures, grouped into:

| Category | Examples |
|---|---|
| Volume / Coverage | Total Chart Entries, Distinct Songs, Distinct Artists |
| Position / Ranking | Avg Position, Number One Entries, Top 10 Share % |
| Popularity | Avg Popularity, Median Popularity, Popularity Std Dev |
| Duration | Avg Duration (min), Avg Duration (mm:ss) |
| Explicit Content | Explicit %, Avg Popularity Explicit |
| Album Type | Single %, Album %, Avg Popularity Singles |
| Release / Song Age | Avg Song Age (Years), New Releases % |
| Leaders | Artist with Most Entries, Most Popular Song |

The full code is in [`measures.dax.txt`](Spotify_DashBoard/measures.dax.txt).

---

## 🛠️ Tools Used

- **Power BI Desktop**: data modeling and visualization
- **DAX**: measures and calculations

---

## 📁 Repository Structure

```
├── Spotify_DashBoard/
│   ├── spotify-dashboard.pbix.pbix   # Power BI file
│   ├── measures.dax.txt              # All DAX measures
│   └── Screenshot/                   # Dashboard images
└── README.md
```

---

## ▶️ How to Open

1. Download [`spotify-dashboard.pbix.pbix`](Spotify_DashBoard/spotify-dashboard.pbix.pbix) from this repo.
2. Rename it to `spotify-dashboard.pbix` if Power BI doesn't recognize it.
3. Open it with [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows only).

---

## 👤 Author

**Prajwal Dongare**
GitHub: [dongareprajwal622](https://github.com/dongareprajwal622)
LinkedIn: [Add your profile link]
