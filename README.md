# ABDC Journal Explorer

> A cinematic, neon-styled single-page web application for searching the **Australian Business Deans Council (ABDC) Journal Quality List** across six review years (2010 – 2025).

🌐 **Live Demo:** [abdcexplorer.vercel.app](https://abdcexplorer.vercel.app)

---

## ✨ Features

- **Six-year coverage** — 2010, 2013, 2016, 2019, 2022, and 2025 ABDC lists in one search
- **Three search modes** — Journal Title (fuzzy match), ISSN (print), ISSN Online
- **16 000+ entries** indexed across all lists simultaneously
- **Tabbed year results** — green dot = listed, grey = not listed; auto-jumps to first match
- **Rating badges** — A\* (gold), A (cyan), B (purple), C (green) with neon glow
- **Real publisher logos** via Clearbit, with instant canvas fallback
- **Cinematic loader** — 0 → 100 % counter inspired by Active Theory

### UI Highlights
| Feature | Detail |
|---|---|
| Background | Three.js 3-D scene — 36 floating publisher panels (Elsevier, Springer Nature, Wiley, SAGE, T&F, Emerald, OUP, CUP, IEEE, INFORMS …) |
| Animation | Seeded-RNG panel placement · slow orbit camera · mouse parallax · easeOutCubic fly-in |
| Atmosphere | Scanlines · vignette · corner frame · exponential fog |
| Footer | Pulsing neon rings · shimmer name gradient · breathing contact glow |

---

## 📁 Project Structure

```
ABDC-WEB/
├── index.html          # Single-page app (HTML + CSS + JS)
├── abdc_data.json      # Extracted journal data (2.9 MB, all 6 years)
└── ABDC-JQL-2025-v1-260326.xlsx   # Original Excel source
```

> The Excel file is the authoritative source. Run the extraction script below if you need to regenerate `abdc_data.json`.

---

## 🚀 Run Locally

```bash
# Clone
git clone https://github.com/arad1367/ABDC_journal_explorer.git
cd ABDC_journal_explorer

# Serve (fetch() requires HTTP, not file://)
python -m http.server 8080
# or: npx serve .

# Open
open http://localhost:8080
```

---

## 🔄 Regenerate Data from Excel

```bash
pip install openpyxl
python extract_data.py      # outputs abdc_data.json
```

<details>
<summary>extract_data.py</summary>

```python
import openpyxl, json

wb = openpyxl.load_workbook('ABDC-JQL-2025-v1-260326.xlsx', data_only=True)

sheet_configs = {
    '2025 JQL': {'header_row': 8,  'year': 2025, 'col_map': {1:'title',2:'publisher',3:'issn',4:'issn_online',5:'year_inception',6:'for_code',7:'rating'}},
    '2022 JQL': {'header_row': 9,  'year': 2022, 'col_map': {0:'title',1:'publisher',2:'issn',3:'issn_online',4:'year_inception',5:'for_code',6:'rating'}},
    '2019 JQL': {'header_row': 9,  'year': 2019, 'col_map': {0:'title',1:'publisher',2:'issn',3:'issn_online',4:'year_inception',5:'for_code',6:'rating'}},
    '2016 JQL': {'header_row': 8,  'year': 2016, 'col_map': {0:'title',1:'publisher',2:'issn',3:'issn_online',4:'year_inception',5:'for_code',6:'rating'}},
    '2013 JQL': {'header_row': 1,  'year': 2013, 'col_map': {0:'title',1:'issn',2:'issn_online',3:'year_inception',4:'www',5:'for_code',6:'rating'}},
    '2010 JQL': {'header_row': 1,  'year': 2010, 'col_map': {0:'title',1:'issn',2:'issn_online',3:'year_inception',4:'www',5:'for_code',6:'rating'}},
}

all_data = {}
for sheet_name, cfg in sheet_configs.items():
    ws   = wb[sheet_name]
    rows = list(ws.iter_rows(values_only=True))
    journals = []
    for row in rows[cfg['header_row']:]:
        if not any(v is not None and str(v).strip() for v in row):
            continue
        entry = {}
        for col_idx, field in cfg['col_map'].items():
            val = row[col_idx] if col_idx < len(row) else None
            entry[field] = str(val).strip().replace('\t','') if val is not None else ''
        if entry.get('title'):
            journals.append(entry)
    all_data[str(cfg['year'])] = journals
    print(f"{sheet_name}: {len(journals)} journals")

with open('abdc_data.json', 'w', encoding='utf-8') as f:
    json.dump(all_data, f, ensure_ascii=False, separators=(',',':'))
print("Done — abdc_data.json written")
```

</details>

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla HTML / CSS / JavaScript (no framework) |
| 3-D scene | [Three.js r128](https://threejs.org/) |
| Data | JSON extracted from official ABDC Excel release |
| Publisher logos | [Clearbit Logo API](https://clearbit.com/logo) (async, canvas fallback) |
| Hosting | [Vercel](https://vercel.com) |

---

## 📊 Data Coverage

| List Year | Journals | Notes |
|---|---|---|
| 2025 | 2 651 | Current to March 2026 |
| 2022 | 2 680 | Current to March 2023 |
| 2019 | 2 679 | Version 16 |
| 2016 | 2 777 | — |
| 2013 | 2 765 | — |
| 2010 | 2 662 | — |

Data sourced from the official [ABDC website](https://abdc.edu.au/research/abdc-journal-list/).

---

## 📄 License

This project is released under the **MIT License**.  
Journal quality data © Australian Business Deans Council — used for educational/research purposes.

---

## 👤 Author

**Pejman Ebrahimi**  
📧 [pejman.ebrahimi77@gmail.com](mailto:pejman.ebrahimi77@gmail.com)  
🐙 [github.com/arad1367](https://github.com/arad1367)

---

<p align="center">Built with ❤️ and neon lights</p>
