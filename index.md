# 📖 FFWS Dashboard — Documentation Index & Navigation Hub

Panduan lengkap FFWS Surakarta Realtime Dashboard v3.1

---

## 🎯 Quick Navigation by Role

### 👨‍💻 **Are You an Operator?**

Start with USER_GUIDE.md:

- **[📚 USER_GUIDE.md](USER_GUIDE.md)** — Mulai di sini! How to open and use dashboard, interpret each panel, emergency response procedures, FAQ & troubleshooting

- **[🚀 QUICK_REFERENCE.md](QUICK_REFERENCE.md)** — Keep nearby. Keyboard shortcuts, color codes, emergency matrix, quick lookup tables

### 🛠️ **Are You an Administrator?**

Start with TECHNICAL_GUIDE.md:

- **[📋 README.md](README.md)** — Start here. Project overview, full feature list, system architecture, technical specifications

- **[🔧 TECHNICAL_GUIDE.md](TECHNICAL_GUIDE.md)** — Get started. Setup instructions, Google Sheets configuration, customization guide, development tips

### 💻 **Are You a Developer?**

Start with README.md then TECHNICAL_GUIDE.md:

- **[📋 README.md](README.md)** — Foundation. Architecture & components, dependencies & versions, data flow diagrams, troubleshooting

- **[🔧 TECHNICAL_GUIDE.md](TECHNICAL_GUIDE.md)** — Deep dive. Source code structure, Google Sheets integration, styling & customization, advanced JavaScript, adding components

### 📊 **Are You an Analyst?**

Read in this order:

- **[📋 README.md](README.md)** — Data section. Available data sources, data format & quality, simulation & prediction data, calibration metrics

- **[📚 USER_GUIDE.md](USER_GUIDE.md)** — Interpretation section. How to read each visualization, statistics & metrics explained, threshold meanings

- **[🚀 QUICK_REFERENCE.md](QUICK_REFERENCE.md)** — Data thresholds. Rainfall levels, flood depth levels, model accuracy ranges

---

## 📚 Complete File Listing

### **README.md** — 📋 Dokumentasi Lengkap Proyek

Main entry point with complete reference.

Content includes:

- Pengenalan project
- Daftar lengkap 10 fitur utama
- Arsitektur sistem & komponen
- Sumber data (Google Sheets, simulasi, prediksi)
- Konfigurasi & customization
- Troubleshooting lengkap

**Read time**: 30-45 minutes
**Best for**: Getting complete understanding of project

### **USER_GUIDE.md** — 📚 Panduan Pengguna & FAQ

Practical guide for end-users and operators.

Content includes:

- Cara membuka dashboard
- Penjelasan setiap panel (10 panels)
- Interpretasi visualisasi & data
- Emergency response matrix
- FAQ & troubleshooting

**Read time**: 20-30 minutes
**Best for**: Learning to use the dashboard operationally

### **TECHNICAL_GUIDE.md** — 🔧 Panduan Teknis & Setup

Complete technical reference for developers & admins.

Content includes:

- Quick start (3 opsi server)
- Konfigurasi Google Sheets
- Customization guide (CSS, colors, map, thresholds)
- Adding components (templates)
- Custom functions
- Debugging & performance

**Read time**: 40-60 minutes
**Best for**: Setup, configuration, customization

### **QUICK_REFERENCE.md** — 🚀 Quick Reference Card

Cheat sheet for at-desk quick lookup.

Content includes:

- File index quick lookup
- Color legend & siaga levels
- Panel quick reference table
- Emergency response matrix
- Keyboard shortcuts
- Data thresholds
- Typical monitoring routine

**Read time**: 5 minutes (reference)
**Best for**: Quick lookup during operations

### **PROJECT_INFO.md** — 📋 Project Metadata

Project information, stakeholders, specifications.

Content includes:

- Project name & version
- Stakeholders & team
- Geographic area covered
- Key performance indicators (KPIs)
- Technical specifications
- Compliance & standards
- Roadmap & future enhancements

**Read time**: 10-15 minutes
**Best for**: Understanding project context & goals

### **ok_ffws_3.1_index.html** — 💻 Source Code

The actual dashboard application (single HTML file).

File details:

- HTML structure (60 lines)
- Embedded CSS (color scheme, layout)
- Embedded JavaScript (logic, data fetching)
- External libraries (Chart.js, Leaflet, PapaParse)
- Libraries from CDN

**Customization**: Edit CSS variables for easy theming
**No build process**: Just open in browser!

---

## 🗺️ Learning Paths by Scenario

### **Path 1: Just Want to Monitor (Operator)**

```text
1. Open USER_GUIDE.md
   ↓
2. Read "Cara Membuka Dashboard"
   ↓
3. Skim "Fitur Per Panel" (5 min)
   ↓
4. Keep QUICK_REFERENCE.md open
   ↓
5. Start monitoring!
```

**Time**: 15 minutes
**Files**: USER_GUIDE.md, QUICK_REFERENCE.md

### **Path 2: Setup & Maintain (Administrator)**

```text
1. Read README.md (overview & architecture)
   ↓
2. Follow TECHNICAL_GUIDE.md (setup steps)
   ↓
3. Configure Google Sheets URL
   ↓
4. Test in browser
   ↓
5. Train operators with USER_GUIDE.md
```

**Time**: 1-2 hours
**Files**: README.md, TECHNICAL_GUIDE.md, USER_GUIDE.md

### **Path 3: Develop & Customize (Developer)**

```text
1. Read README.md (architecture & components)
   ↓
2. Study 'ok_ffws_3.1_index.html' source code
   ↓
3. Follow TECHNICAL_GUIDE.md (customization section)
   ↓
4. Edit CSS/JavaScript as needed
   ↓
5. Test changes in browser
   ↓
6. Deploy & maintain
```

**Time**: 2-4 hours (first time)
**Files**: README.md, TECHNICAL_GUIDE.md, HTML file

### **Path 4: Quick Learner (Everyone)**

```text
1. Start with QUICK_REFERENCE.md (5 min)
   ↓
2. Skim README.md intro (10 min)
   ↓
3. Open dashboard in browser
   ↓
4. Explore panels yourself
   ↓
5. Consult USER_GUIDE.md as needed
```

**Time**: 30 minutes
**Files**: QUICK_REFERENCE.md, Dashboard

---

## 🎓 Topic Index

### **Getting Started**

- [How to open dashboard](USER_GUIDE.md#memulai)
- [First time tips](USER_GUIDE.md#pertama-kali-membuka)
- [Browser requirements](QUICK_REFERENCE.md#-browser-compatibility)

### **Understanding Each Panel**

- [Map visualization](USER_GUIDE.md#1️⃣--peta-flood-area-flood-map)
- [TMA Water Level Chart](USER_GUIDE.md#2️⃣--tma-realtime-water-level-chart)
- [Rainfall Chart](USER_GUIDE.md#3️⃣--curah-hujan-realtime-rainfall-chart)
- [PSAT vs PGRO Scatter](USER_GUIDE.md#4️⃣--psat-vs-pgro--scatter-plot)
- [Gate Opening Status](USER_GUIDE.md#5️⃣--bukaan-pintu--status-siaga)
- [Flood Area Table](USER_GUIDE.md#6️⃣--tabel-luas--durasi-genangan)
- [Calibration Stats](USER_GUIDE.md#7️⃣--statistik-kalibrasi)
- [Historic Lines](USER_GUIDE.md#8️⃣--grafik-garis-multi-series-3-chart)
- [Overlay Evaluation](USER_GUIDE.md#9️⃣--📊-overlay-evaluasi-pgro-1-tahun-terakhir)
- [Annual Forecast](USER_GUIDE.md#🔟--📅-prediksi-pgro-2024-vs-2025)

### **Emergency & Alert Response**

- [Alert levels](USER_GUIDE.md#kapan-harus-alert)
- [Emergency matrix](QUICK_REFERENCE.md#-emergency-response-matrix)
- [Thresholds reference](QUICK_REFERENCE.md#-data-thresholds)

### **Data & Calibration**

- [Data sources](README.md#sumber-data)
- [Data interpretation](USER_GUIDE.md#interpretasi-data)
- [Calibration metrics](USER_GUIDE.md#7️⃣--statistik-kalibrasi)
- [Google Sheets config](TECHNICAL_GUIDE.md#1-mengubah-google-sheets-source)

### **Customization & Styling**

- [Color scheme](TECHNICAL_GUIDE.md#mengubah-color-scheme)
- [Font customization](TECHNICAL_GUIDE.md#mengubah-font)
- [Layout changes](TECHNICAL_GUIDE.md#mengubah-grid-layout)
- [Map styling](TECHNICAL_GUIDE.md#4-mengubah-peta-leaflet)
- [Thresholds](TECHNICAL_GUIDE.md#6-mengubah-threshold-siaga)

### **Development & Troubleshooting**

- [Adding components](TECHNICAL_GUIDE.md#menambah-komponen-chart-baru)
- [Custom functions](TECHNICAL_GUIDE.md#menambah-custom-function-untuk-perhitungan)
- [Debug mode](TECHNICAL_GUIDE.md#enable-debug-mode)
- [Performance tips](TECHNICAL_GUIDE.md#-performance-optimization)
- [FAQ & errors](USER_GUIDE.md#faq--troubleshooting)

---

## 🔍 Search by Keyword

| Keyword | Find in | Section |
| --- | --- | --- |
| **Banjir** | USER_GUIDE.md | Interpretasi Data |
| **Google Sheets** | TECHNICAL_GUIDE.md | Configuration |
| **Tema/Warna** | TECHNICAL_GUIDE.md | Styling |
| **Error** | USER_GUIDE.md | FAQ |
| **Peta** | USER_GUIDE.md | Panel 1 |
| **Chart** | TECHNICAL_GUIDE.md | Adding Components |
| **Setup** | TECHNICAL_GUIDE.md | Quick Start |
| **Shortcut** | QUICK_REFERENCE.md | Keyboard Shortcuts |

---

## 📞 Support & Contact

- **Operation Issues**: Refer to USER_GUIDE.md FAQ section
- **Configuration Help**: Refer to TECHNICAL_GUIDE.md
- **Technical Problems**: Check README.md Troubleshooting
- **Feature Requests**: Contact development team

---

## 📅 Documentation Version History

| Version | Date | Changes |
| --- | --- | --- |
| 1.0 | February 2026 | Initial documentation |
| 1.1 | (TBD) | Expected updates |

---

**Last Updated**: February 2026
**Dashboard Version**: 3.1
**Location**: d:\FINAL_FFWS_3\index.html
