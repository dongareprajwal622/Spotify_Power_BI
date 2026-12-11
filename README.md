# 🎵 Spotify Top 50 World: Power BI Dashboard

An interactive Power BI dashboard analyzing Spotify's Top 50 World chart: popularity, song duration, explicit content, album types, and artist performance.

## 📸 Dashboard Preview


![Dashboard](Spotify_DashBoard/Screenshot/index.png.png)

![Overview](Spotify_DashBoard/Screenshot/overview.png.png)

![Artist](Spotify_DashBoard/Screenshot/artist.png.png)

![Artist 2](Spotify_DashBoard/Screenshot/artist1.png.png)

![Songs](Spotify_DashBoard/Screenshot/song.png.png)


<!-- Add more pages below, one line each -->
<!-- ![Page 2](screenshots/page2.png) -->

## 🎯 Objective

[Write 1 to 2 sentences about what you wanted to find out, e.g. "To understand what makes a song stay on the Top 50 chart and how explicit content and release type affect popularity."]

## 📊 Dataset

- **Source:** [e.g. Kaggle: Spotify Top 50 World]
- **Rows:** [number of rows]
- **Time period:** [first date] to [last date]
- **Key columns:** `song`, `artist`, `position`, `popularity`, `duration_ms`, `is_explicit`, `album_type`, `release_date`, `date`

## 🔍 Key Insights

- [Insight 1, e.g. "Explicit songs make up X% of chart entries."]
- [Insight 2, e.g. "Singles account for X% of entries compared with X% for albums."]
- [Insight 3, e.g. "The average song on the chart is X years old."]
- [Insight 4]

## 🧮 DAX Measures

Around 50 measures are used, grouped into:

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

The full code is in [`measures.dax`](measures.dax).

## 🛠️ Tools Used

- Power BI Desktop
- DAX
- [Power Query, if you cleaned the data]

## 📁 Repository Structure

```
├── spotify-dashboard.pbix   # Power BI file
├── measures.dax             # All DAX measures
├── screenshots/             # Dashboard images
└── README.md
```

## ▶️ How to Open

1. Download `spotify-dashboard.pbix`.
2. Open it with [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows only).

## 👤 Author

**Prajwal Dongare**
 
