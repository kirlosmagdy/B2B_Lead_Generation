# 🌍 B2B Lead Generation Pipeline — Google Maps Scraper

> Automated pipeline to extract targeted import company leads from Google Maps across 5 international markets — built to support real-world export business outreach.

---

## 📌 Project Overview

This project automates the discovery of B2B leads for a citrus and food export business. Instead of manually searching for import companies market by market, this pipeline scrapes Google Maps at scale, extracts structured business data, and delivers clean, analysis-ready datasets ready for outreach.

**Markets covered:** Saudi Arabia 🇸🇦 · UAE 🇦🇪 · USA 🇺🇸 · Canada 🇨🇦 · Turkey 🇹🇷

**Output:** 1,500+ targeted import company records per country

---

## 🎯 Problem & Solution

| Problem | Solution |
|--------|----------|
| Manual lead research is slow and inconsistent | Fully automated Selenium scraper |
| Google Maps blocks bots with infinite scroll | Smart scroll logic with dynamic wait conditions |
| Data comes in unstructured formats | Structured extraction into clean CSV/Excel output |
| Different search terms needed per market | Configurable keyword lists per country |

---

## ⚙️ How It Works

```
Keywords + Country Config
        ↓
Google Maps Search (Selenium)
        ↓
Smart Scroll → Dynamic Load Detection
        ↓
Business Data Extraction (Name, Address, Phone, Website, Rating)
        ↓
Deduplication & Cleaning
        ↓
Structured CSV Output → Ready for Outreach
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core language |
| Selenium | Browser automation & scraping |
| pandas | Data cleaning & structuring |
| ChromeDriver | Headless browser control |
| CSV / Excel | Output format |

---

## 📁 Project Structure

```
B2B_Lead_Generation/
│
├── scraper/
│   ├── maps_scraper.py        # Core Selenium scraper
│   ├── scroll_logic.py        # Smart scroll & dynamic load handler
│   └── extractor.py           # Data extraction functions
│
├── config/
│   ├── keywords.py            # Search keyword lists per market
│   └── countries.py           # Country & language config
│
├── data/
│   ├── raw/                   # Raw scraped outputs
│   └── cleaned/               # Deduplicated, structured datasets
│
├── utils/
│   └── cleaner.py             # Deduplication & data cleaning
│
├── requirements.txt
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/kirlosmagdy/B2B_Lead_Generation.git
cd B2B_Lead_Generation
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure your targets

Edit `config/keywords.py` to set your search keywords:

```python
KEYWORDS = [
    "citrus import company",
    "food import company",
    "fresh produce importer",
    # add more...
]
```

Edit `config/countries.py` to set your target markets:

```python
COUNTRIES = {
    "Saudi Arabia": {"lang": "ar", "region": "SA"},
    "UAE":          {"lang": "ar", "region": "AE"},
    "USA":          {"lang": "en", "region": "US"},
    "Canada":       {"lang": "en", "region": "CA"},
    "Turkey":       {"lang": "tr", "region": "TR"},
}
```

### 4. Run the scraper

```bash
python scraper/maps_scraper.py
```

---

## 📊 Sample Output

| Company Name | Address | Phone | Website | Rating | Country |
|-------------|---------|-------|---------|--------|---------|
| Al Noor Import Co. | Riyadh, SA | +966-xx | alnoor.com | 4.5 | Saudi Arabia |
| Fresh Globe Trading | Dubai, AE | +971-xx | freshglobe.ae | 4.2 | UAE |
| ... | ... | ... | ... | ... | ... |

---

## 🔑 Key Features

- **Smart scroll logic** — handles Google Maps' infinite scroll with dynamic wait conditions to avoid missing results
- **Anti-detection handling** — randomized delays and human-like interaction patterns
- **Configurable keywords** — easily swap search terms for different industries or products
- **Multi-market support** — runs across 5 countries from a single config
- **Clean output** — deduplication and structured CSV ready for CRM or outreach tools

---

## 📈 Results

| Market | Records Extracted |
|--------|-----------------|
| Saudi Arabia | 1,500+ |
| UAE | 1,500+ |
| USA | 1,500+ |
| Canada | 1,500+ |
| Turkey | 1,500+ |
| **Total** | **7,500+ leads** |

---

## 🧠 What I Learned

- Handling dynamic JavaScript-rendered content with Selenium
- Building resilient scrapers that recover from timeouts and stale elements
- Designing configurable, reusable pipeline architecture
- Real-world application of data engineering for business impact

---

## 📬 Contact

**Kirolos Magdy** — Data Engineer  
[LinkedIn](https://www.linkedin.com/in/kirlosmagdy) · [GitHub](https://github.com/kirlosmagdy)

---

> ⭐ If you found this useful, consider starring the repo!
