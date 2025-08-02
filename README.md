# Technical Interview Solutions

Two Python solutions for technical interview challenges.

## 📁 Files

- `sapo.ipynb` - Frog jumping algorithm
- `scrapping.ipynb` - ASEAN urban areas web scraper
- `asean_urban_areas.json` - Scraped data output

## 🐸 Frog Algorithm (sapo.ipynb)

Finds the minimum cost path for a frog to visit all stones and return to start.

**Problem**: Given stones at positions, find optimal visiting order to minimize maximum jump.

**Example**:
```python
stones = [0, 3, 9]
# Output: Best path [0, 3, 9, 0], Cost: 9, Max jump: 9→0
```

**Run**:
```bash
jupyter notebook sapo.ipynb
```

## 🌏 ASEAN Scraper (scrapping.ipynb)

Scrapes urban areas data from Wikipedia ASEAN page.

**Features**:
- Extracts population, area, density data
- Saves to JSON with timestamps
- Only updates file when data changes
- Handles data cleaning automatically

**Requirements**:
```bash
pip install requests beautifulsoup4
```

**Run**:
```bash
jupyter notebook scrapping.ipynb
```

## 🚀 Quick Start

1. Install dependencies:
   ```bash
   pip install requests beautifulsoup4 jupyter
   ```

2. Run notebooks:
   ```bash
   jupyter notebook
   ```

3. Open and execute the .ipynb files

## 📊 Output Examples

**Frog Algorithm**:
```
Example 1: [0, 3, 9] -> 9
Best path: [0, 3, 9, 0]
Max jump: 9 (from stone 9 to stone 0)
```

**ASEAN Scraper**:
```
COUNTRY: Indonesia
   Total Population: 69,001,101
   Total Area: 38,543.10 km²
   Cities (8): Jakarta, Surabaya, Bandung...
```