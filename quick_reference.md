# 🚀 FFWS Dashboard — Quick Reference Card

**Cheat sheet** untuk operator dan user yang butuh quick access info.

---

## 📋 File Documentation Index

| File | Untuk Siapa | Tujuan |
| --- | --- | --- |
| **README.md** | Semua | Overview lengkap project, fitur, arsitektur |
| **USER_GUIDE.md** | Operator/User | Cara pakai, interpretasi data, FAQ |
| **TECHNICAL_GUIDE.md** | Developer | Setup, konfigurasi, customization |
| **QUICK_REFERENCE.md** | Semua | Cheat sheet ini — quick lookup |

---

## 🎯 Start Here

### Pertama Kali Buka Dashboard?

1. Buka file: `ok_ffws_3.1_index.html`
2. Tunggu 2-5 detik
3. Baca USER_GUIDE.md untuk tutorial

### Ingin Customize?

1. Baca TECHNICAL_GUIDE.md
2. Edit HTML file sesuai instruksi

### Punya Error?

1. Tekan `Ctrl+Shift+D` untuk Diagnostics
2. Lihat error log
3. Search di FAQ section (USER_GUIDE.md)

---

## 🎨 Color Legend

```text
🟢 HIJAU   = Siaga 4 (Aman)    | Depth < 0.3m
🟡 KUNING  = Siaga 3 (Waspada) | Depth 0.3-0.7m
🟠 ORANGE  = Siaga 2 (Siaga)   | Depth 0.7-1.0m
🔴 MERAH   = Siaga 1 (Kritis)  | Depth > 1.0m
```

---

## 📊 Panel Quick Lookup

| Icon | Panel | Quick Action | Metric |
| --- | --- | --- | --- |
| 🗺️ | **Map** | Klik marker untuk detail | Area & depth per distrik |
| 📈 | **TMA** | Trend up/down | Tinggi muka air (cm) |
| 🌧️ | **Rain** | Intensity reading | Curah hujan (mm) |
| 🛰️ | **Scatter** | Change regression mode | PSAT vs PGRO correlation |
| 🧱 | **Gate (Pintu)** | Watch % opening | Bukaan pintu siaga level |
| 🗺️ | **Flood Table** | Sort by area/depth | Detail per kecamatan |
| 🔬 | **Calib Stats** | Verify R², RMSE | Model performance |
| 📅 | **Historic Lines** | Zoom in/out | H/W/Y trends |
| 📊 | **Overlay Eval** | Refresh button | Prediction accuracy |
| 📅 | **2024 vs 2025** | Compare by year | Annual forecast |

---

## ⚡ Emergency Response Matrix

| Condition | Status | Action | Contact |
| --- | --- | --- | --- |
| **TMA > critical** | 🔴 CRITICAL | Evacuate NOW | Emergency Center |
| **All red on map** | 🔴 CRITICAL | Full mobilization | 119 + Social Media |
| **Gate 100%** | 🔴 CRITICAL | Prepare downstream | Hydro operator |
| **Rainfall > 50mm/hr** | 🔴 CRITICAL | Alert residents | Public warning system |
| **TMA rising + Gate opening** | 🟠 WARNING | Level 2 alert | Operations team |
| **Rainfall > 30mm/hr** | 🟠 WARNING | Monitoring heighten | Duty officer |
| **Gate 50-75%** | 🟡 CAUTION | Standby teams | Supervisor |
| **Rainfall 15-30mm/hr** | 🟡 CAUTION | Monitor closely | Keep alert |
| **All normal** | 🟢 NORMAL | Routine monitoring | Standard operations |

---

## 🔄 Auto-Refresh Schedule

```text
Dashboard updates every 5 minutes automatically
└─ Data from Google Sheets
└─ Last fetched at "Last updated" timestamp
```

**Manual refresh**: Click ⟳ Refresh button (top-right)

---

## 🔑 Keyboard Shortcuts

| Shortcut | Function |
| --- | --- |
| `Ctrl+Shift+D` | Toggle Diagnostics |
| `Ctrl+0` | Reset browser zoom |
| `F11` | Fullscreen |
| `F5` atau `Ctrl+R` | Refresh page |
| `Ctrl+Shift+R` | Hard refresh (clear cache) |

---

## 📱 Browser Compatibility

| Browser | Version | Support |
| --- | --- | --- |
| Chrome | 90+ | ✅ Full |
| Firefox | 88+ | ✅ Full |
| Safari | 14+ | ✅ Full |
| Edge | 90+ | ✅ Full |
| IE 11 | Any | ❌ No |

---

## 🐛 Quick Troubleshoot

| Problem | Solution |
| --- | --- |
| No data | ⟳ Click Refresh, check internet |
| Blurry text | Ctrl+0 (reset zoom) |
| Slow | Close other tabs, try different browser |
| Data mismatch | Check source Google Sheet |
| Map not loading | Allow location permission, refresh |
| Weird colors | Hard refresh (Ctrl+Shift+R) |

---

## 📊 Data Thresholds

### Rainfall Alert Levels

```text
0-15 mm/hour   → Light   (OK)
15-30 mm/hour  → Moderate (MONITOR)
30-50 mm/hour  → Heavy   (ALERT)
> 50 mm/hour   → Extreme (CRITICAL)
```

### Flood Depth Levels

```text
< 0.3m  → Safe (Siaga 4)
0.3-0.7m  → Wary (Siaga 3)
0.7-1.0m  → Alert (Siaga 2)
> 1.0m  → Crisis (Siaga 1)
```

### Gate Opening Levels

```text
0%        → Normal (Closed)
50-74%    → Siaga 3 (Opening)
75-99%    → Siaga 2 (Wide Open)
100%      → Siaga 1 (Full Open)
```

### Model Accuracy (R²)

```text
> 0.8     → Excellent ✅
0.6-0.8   → Good
< 0.6     → Poor ⚠️
```

---

## 📍 Data Sources

All data from **Google Sheets** (GSheets):

| Data Type | Update Frequency | Typical Count |
| --- | --- | --- |
| TMA realtime | Every 1-10 min | 100+ records |
| Rainfall | Every 1-10 min | 100+ records |
| PSAT/PGRO | Daily | 1000+ records |
| Gate status | Real-time | Latest value |
| Flood extent | Hourly/Daily | 5 records (per district) |
| Calibration | Weekly/Monthly | 5-10 metrics |

---

## 🎯 Typical Monitoring Routine

### **Every Hour**

- [ ] Check map colors (any red?)
- [ ] TMA trend (up/down/stable?)
- [ ] Latest rainfall amount

### **Every 4 Hours**

- [ ] Review 24-hour TMA trend
- [ ] Check gate status
- [ ] Verify accuracy stats (R², MAE)

### **Daily**

- [ ] Review 7-day trend chart
- [ ] Check historic predictions vs actual
- [ ] Validate data integrity
- [ ] Backup important data

### **Weekly**

- [ ] Full system health check
- [ ] Model retraining (if applicable)
- [ ] Update documentation

---

**Last Updated**: February 2026
