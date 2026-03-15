# 📊 FFWS Surakarta 24 — Dashboard Realtime

Dokumentasi proyek **Flood Forecasting and Warning System (FFWS) Surakarta Kota 2024** — Dashboard Realtime berbasis web untuk monitoring sistem peringatan dini banjir.

---

## 📋 Daftar Isi

- [Pengenalan](#pengenalan)
- [Fitur Utama](#fitur-utama)
- [Teknologi & Dependencies](#teknologi--dependencies)
- [Arsitektur Sistem](#arsitektur-sistem)
- [Komponen Dashboard](#komponen-dashboard)
- [Sumber Data](#sumber-data)
- [Cara Penggunaan](#cara-penggunaan)
- [Konfigurasi](#konfigurasi)
- [Troubleshooting](#troubleshooting)

---

## Pengenalan

**FFWS Surakarta Dashboard** adalah aplikasi web interaktif yang menampilkan data realtime terkait sistem peringatan dini banjir di Kota Surakarta. Dashboard ini mengintegrasikan berbagai sensor dan data prediktif untuk memberikan visualisasi komprehensif tentang kondisi banjir di wilayah tersebut.

### Informasi Proyek

- **Nama File**: `ok_ffws_3.1_index.html`
- **Versi**: 3.1 (FIXED)
- **Bahasa**: HTML5 + Vanilla JavaScript
- **Responsive**: Ya (adaptive grid layout)
- **Auto-refresh**: Ya (setiap 5 menit)

---

## Fitur Utama

### 1. 🗺️ Peta Flood Area (Leaflet Map)

- Visualisasi geografis area banjir dengan circle markers
- Penanda diupdate berdasarkan kedalaman genangan:
  - **Hijau** (#22c55e): Siaga 4 (Aman) — H < 0.3m
  - **Kuning** (#eab308): Siaga 3 (Waspada) — 0.3m ≤ H < 0.7m
  - **Orange** (#f97316): Siaga 2 (Siaga) — 0.7m ≤ H ≤ 1m
  - **Merah** (#dc2626): Siaga 1 (Kritis) — H > 1m
- Popup detail per kecamatan dengan informasi:
  - Rata-rata luas genangan (Ha)
  - Rata-rata kedalaman (m)
  - Rata-rata kecepatan aliran (m/detik)
  - Breakdown per kala ulang

### 2. 📈 TMA Realtime (TMA Chart)

- Grafik garis tinggi muka air (TMA) dalam cm
- Data diperbaharui realtime dari sensor lapangan
- Membantu monitoring level air sungai/waduk

### 3. 🌧️ Curah Hujan Realtime (Rain Chart)

- Grafik garis curah hujan dalam mm
- Indikator input air untuk sistem prediksi
- Source dari data station cuaca

### 4. 🛰️ PSAT vs PGRO — Scatter Plot

- Scatter plot korelasi antara PSAT (presipitasi satelit) dan PGRO (presipitasi ground)
- Mode regresi **dua pilihan**:
  - **Lewati nol** (β₀ = 0): Model y = β₁·x
  - **Bebas** (OLS): Model y = β₀ + β₁·x
- Menampilkan:
  - Trend line
  - Regression statistics: n, R², RMSE
  - Button "⟳ Hitung Ulang" untuk update model

### 5. 🧱 Bukaan Pintu — Status Siaga (Gate Bar Chart)

- Bar chart persentase bukaan pintu (%)
- Status dinamis di badge:
  - **Hijau (Normal)**: 0% bukaan
  - **Kuning (Siaga 3)**: 50–74%
  - **Orange (Siaga 2)**: 75–99%
  - **Merah (Siaga 1)**: 100% bukaan
- Warna bar sesuai level siaga

### 6. 🗺️ Tabel Luas & Durasi Genangan

- Breakdown genangan per 5 kecamatan Surakarta:
  - Pasar Kliwon
  - Jebres
  - Laweyan
  - Banjarsari
  - Serengan
- Kolom: Luas (Ha), Kedalaman (m), Kecepatan (m/det), Status

### 7. 🔬 Statistik Kalibrasi

- Tabel metrics kalibrasi model:
  - MAE, RMSE, R², MAPE
  - Nash-Sutcliffe Efficiency (NSE)
  - Bias, Correlation Coefficient
  - Performa berbagai model regresi

### 8. 📅 Grafik Garis Multi-Series

- **Psat–Pgro (Data Lapangan)**: Overlay presipitasi satelit vs ground dari lapangan
- **Simulasi Pgro (2020-2023)**: Hasil simulasi antara P_sat vs P-gro
- **Prediksi Psat–Pgro (2024-2028)**: Proyeksi presipitasi untuk periode mendatang
- **Prediksi Pgro (2024 vs 2025)**: Perbandingan prediksi antar tahun

### 9. 📊 Overlay Evaluasi Pgro (1 Tahun Terakhir)

- Overlay grafik Pgro asli vs prediksi
- Statistik akurasi:
  - **MAE** (Mean Absolute Error)
  - **MAPE** (Mean Absolute Percentage Error)
  - Jumlah data points (n)
- Button "⟳ Refresh Overlay" untuk update manual

### 10. 🛠️ Diagnostics Console

- Panel debug untuk troubleshooting
- Trigger: `Ctrl+Shift+D` atau tombol 🛠️ Diagnostics
- Log messages dengan timestamp
- Simpan status di localStorage (`ffws_debug`)

---

## Teknologi & Dependencies

### Library Eksternal

| Library | Versi | Fungsi |
| --- | --- | --- |
| **Chart.js** | 3.9.1 | Rendering grafik (line, bar, scatter) |
| **PapaParse** | 5.4.1 | Parsing CSV dari Google Sheets |
| **Leaflet** | 1.9.4 | Pemetaan geografis interaktif |
| **OpenStreetMap** | Latest | Tile maps untuk Leaflet |

### Built-in (No External Dependencies)

- HTML5 Canvas API
- Fetch API untuk HTTP requests
- JavaScript ES6+
- CSS Grid & Flexbox untuk layout

---

## Arsitektur Sistem

```text
┌─────────────────────────────────────┐
│    HTML (ok_ffws_3.1_index.html)    │
│  HTML Structure + Inline CSS + JS   │
└────────────────┬────────────────────┘
                 │
         ┌───────┴────────┐
         │                │
    ┌────▼────┐    ┌─────▼──┐
    │ Frontend │    │ Data   │
    │ Rendering│    │  Layer │
    └────┬────┘    └────┬───┘
         │              │
    ┌───▼──────────────▼───┐
    │  Google Sheets APIs   │
    │  (CSV Export Publish) │
    └───┬──────────────────┘
         │
    ┌────▼─────────────────────┐
    │  Data Sources (GSheets)   │
    │  - TMA_Realtime           │
    │  - Rainfall               │
    │  - Psat_Pgro              │
    │  - Simulasi_Pgro          │
    │  - Prediksi_Psat_Pgro     │
    │  - FloodArea_coord        │
    │  - CalibStats             │
    │  - Bukaan_Pintu           │
    └──────────────────────────┘
```

### Data Flow

1. **Init** → `renderAll()` memanggil semua render functions
2. **Fetch** → setiap render-er mengambil CSV dari GSheets APIs
3. **Parse** → PapaParse mengkonversi CSV → JSON array
4. **Process** → kalkulasi regresi, agregasi, filtering
5. **Render** → Chart.js menggambar grafik, Leaflet render peta
6. **Update** → setiap 5 menit, refresh otomatis via `setInterval()`

---

## Komponen Dashboard

### Layout Responsive

- **Header Bar**: Judul + kontrol (Refresh, Diagnostics)
- **Grid Layout**: `grid-template-columns: repeat(auto-fit, minmax(320px, 1fr))`
- **Card-based**: Setiap komponen dalam card dengan shadow & border-radius

### Color Scheme

```css
:root {
  --bg: #eef2ff;           /* Background utama */
  --card: #ffffff;         /* Card background */
  --ink: #0f172a;          /* Text utama */
  --muted: #64748b;        /* Secondary text */
  --brand: #4f46e5;        /* Brand color */
  --ok: #16a34a;           /* Status OK */
  --warn: #f59e0b;         /* Warning */
  --alert: #ef4444;        /* Alert/Error */

  /* Siaga Levels */
  --siaga4: #22c55e;       /* Aman (Hijau) */
  --siaga3: #eab308;       /* Waspada (Kuning) */
  --siaga2: #f97316;       /* Siaga (Orange) */
  --siaga1: #dc2626;       /* Kritis (Merah) */
}
```

### Ukuran Card

- **Min-width**: 320px
- **Max container**: 1200px
- **Gap**: 14px

---

## Sumber Data

Semua data source adalah **Google Sheets** dengan akses public CSV export.

| Nama Dataset | Sheet ID | Fungsi |
| --- | --- | --- |
| **TMA_Realtime** | gid=0 | Tinggi Muka Air (cm) |
| **Rainfall** | gid=1030380886 | Curah Hujan (mm) |
| **Psat_Pgro** | gid=1270888632 | Data lapangan PSAT vs PGRO |
| **Simulasi_Pgro** | gid=1530243719 | Hasil simulasi PGRO 2020-2023 |
| **Prediksi_Psat_Pgro** | gid=1077663454 | Prediksi 2024-2028 |
| **FloodArea_coord** | gid=1123299776 | Koordinat dan data area banjir |
| **CalibStats** | gid=41218866 | Statistik kalibrasi model |
| **Luas_Genangan** | gid=831918136 | Luas genangan per kecamatan |
| **Kedalaman** | gid=249376427 | Kedalaman genangan per kecamatan |
| **Bukaan_Pintu** | gid=831918136 | Persentase bukaan pintu |

### Format CSV

Setiap sheet di-export sebagai CSV dengan format:

- **Header row**: Nama kolom (indonesian, dengan underscore)
- **Data rows**: Nilai-nilai
- **Delimiter**: Koma (,)
- **Encoding**: UTF-8

### Contoh Data Psat_Pgro

```csv
Tanggal_Akhir,Psat,Pgro
2024-01-01,15.5,18.2
2024-01-02,20.1,21.8
```

---

## Cara Penggunaan

### 1. Buka File

```bash
# Buka di browser (Chrome, Firefox, Safari, Edge)
file:///path/to/ok_ffws_3.1_index.html

# Atau host di server
python -m http.server 8000
# Buka http://localhost:8000/ok_ffws_3.1_index.html
```

### 2. Interface Utama

#### Top Bar

- **Logo + Judul**: "📊 FFWS Ska 24 — Dashboard Realtime (FIXED)"
- **⟳ Refresh**: Fetch data sekarang (tidak menunggu 5 menit)
- **🛠️ Diagnostics**: Buka/tutup console debug

#### Last Updated

- Timestamp terakhir auto-refresh (Asia/Jakarta timezone)

#### Navigasi Map

- **Zoom**: `+/-` button atau mouse wheel
- **Pan**: Drag map
- **Klik marker**: Buka popup dengan detail kecamatan

#### Kontrol Scatter Plot

- **Intercept Mode**: Dropdown pilihan regresi
  - "Lewati nol (β₀ = 0)" → model through origin
  - "Bebas (OLS)" → ordinary least squares
- **⟳ Hitung Ulang**: Recalculate regression & scale

#### Overlay Stats

- **⟳ Refresh Overlay**: Update evaluasi manual

### 3. Keyboard Shortcuts

- **Ctrl+Shift+D**: Toggle Diagnostics panel
- **Browser DevTools**: F12 atau Ctrl+Shift+I (untuk inspect element)

---

## Konfigurasi

### Variabel Konstant (Baris ~280)

```javascript
const REFRESH_MS = 5*60*1000;  // Auto-refresh interval (5 menit)
const TZ = 'Asia/Jakarta';      // Timezone untuk date formatting

const GS = {
  TMA   : "https://docs.google.com/spreadsheets/d/e/...",
  RAIN  : "https://docs.google.com/spreadsheets/d/e/...",
  // ... lebih banyak URLs
};
```

### Mengubah Interval Refresh

Ubah `REFRESH_MS` untuk periode berbeda:

```javascript
const REFRESH_MS = 10*60*1000;  // 10 menit
// atau
const REFRESH_MS = 60*1000;     // 1 menit (tidak disarankan, rate-limit risk)
```

### Mengubah Timezone

```javascript
const TZ = 'Asia/Bangkok';  // Thailand
// atau
const TZ = 'America/New_York';  // USA
```

### Mengubah URL Google Sheets

1. Buka Google Sheet yang di-published
2. Copy share URL
3. Format: `https://docs.google.com/spreadsheets/d/e/{FILE_ID}/pub?gid={SHEET_ID}&single=true&output=csv`
4. Ganti di object `GS`

### Mengubah Pusat Peta

Baris ~800, dalam fungsi `renderMap()`:

```javascript
map = L.map('map',{zoomControl:true}).setView([-7.566, 110.825], 11);
//                                               ↑ lat   ↑ lon    ↑ zoom
```

Untuk Surakarta: **[-7.566°, 110.825°]**

---

## Komponen JavaScript

### Utility Functions

#### `$ (selector)`

- CSS query selector shorthand
- Contoh: `$("#tmaChart")` = `document.querySelector("#tmaChart")`

#### `log(...args)`

- Print ke console dan diagnostic panel
- Otomatis timestamp
- Useful untuk debugging

#### `toNum(value)`

- Konversi string ke number
- Handle koma (,) → titik (.)
- Handle % sign stripping
- Return `NaN` jika invalid

#### `normalizeHeaders(rows)`

- Cleanup header names dari CSV
- Remove BOM (`\ufeff`)
- Replace spaces → underscores
- Standardisasi format kolom

#### `fetchCSV(url)`

- Fetch CSV dari URL dengan caching bypass
- Parse menggunakan PapaParse + fallback custom parser
- 3 attempt levels: PapaParse → custom → error
- Return array of objects

#### `parseDate(dateStr)`

- Parse string → Date object
- Handle format ISO & custom
- Return `null` jika invalid

#### `fmtDate(date)`

- Format: "01 Jan 24" (locale GB)
- Timezone-aware (default Asia/Jakarta)

#### `isoFromDate(date)`

- Format: "2024-01-01" (ISO 8601)
- Timezone-aware

#### `getCol(row, candidates)`

- Cari kolom di object row
- Try exact name match dulu
- Fallback: substring match (case-insensitive)
- Return first matched key

#### `safeLabel(row, idx)`

- Extract label dari row (Tanggal_Akhir, Time, dll)
- Return formatted date atau "Idx N"

### Regression Function

#### `regress(xArr, yArr, mode)`

- Compute linear regression
- Mode:
  - `'through'`: β₀=0, y = β₁·x
  - `'free'`: OLS, y = β₀ + β₁·x
- Return object: `{b0, b1, n, R², RMSE}`
- Handle NaN filtering

### Chart Rendering

#### `lineChart(ctx, labels, series, colors)`

- Factory untuk Chart.js line chart
- Input:
  - `ctx`: canvas element
  - `labels`: array of x-axis labels
  - `series`: array of {label, data}
  - `colors`: array of borderColor
- Output: Chart instance

#### Scatter Chart Factory

```javascript
scatter = new Chart(ctx, {
  type: 'scatter',
  data: {datasets: [{...}, {...}]},
  options: {...}
});
```

#### Bar Chart Factory

```javascript
gateChart = new Chart(ctx, {
  type: 'bar',
  data: {labels, datasets: [{...}]},
  options: {...}
});
```

### Render Functions (Main)

| Function | Panel | Data Source | Purpose |
| --- | --- | --- | --- |
| `renderMap()` | Peta | GS.FLOOD | Render peta area banjir dengan Leaflet |
| `renderTMA()` | TMA Chart | GS.TMA | Grafik tinggi muka air |
| `renderRain()` | Rain Chart | GS.RAIN | Grafik curah hujan |
| `renderScatter()` | PSAT vs PGRO Scatter | GS.PSAT | Scatter + regression line |
| `renderGate()` | Bukaan Pintu | GS.BUKAAN_PINTU | Bar chart bukaan pintu |
| `renderFlood()` | Tabel Genangan | GS.LUAS_GENANGAN, GS.KEDALAMAN | Tabel luas & kedalaman |
| `renderCalib()` | Tabel Kalibrasi | GS.CALIB | Statistik kalibrasi |
| `renderPairLine()` | Psat-Pgro Line | GS.PSAT | Overlay PSAT vs PGRO historical |
| `renderPredPgroLine()` | Simulasi Pgro | GS.SIMULASI_PGRO | Grafik simulasi 2020-2023 |
| `renderPredPairLine()` | Prediksi Psat-Pgro | GS.PRE_PAIR | Grafik prediksi 2024-2028 |
| `renderPredYearLine()` | Prediksi 2024 vs 2025 | GS.PRE_PAIR | Perbandingan tahun |
| `renderOverlay()` | Overlay Evaluasi | GS.PSAT, GS.PRE_PAIR | Overlay + stats MAE/MAPE |

### Event Listeners

```javascript
// Refresh Button
$("#btnRefresh").addEventListener('click', renderAll);

// Diagnostics Toggle
$("#btnDiag").addEventListener('click', toggleDiag);

// Scatter Recalculate
$("#recalc").addEventListener('click', async () => {
  psatRows = [];
  await renderScatter();
});

// Overlay Refresh
$("#refreshOverlay").addEventListener('click', renderOverlay);

// Keyboard Shortcut
window.addEventListener('keydown', e => {
  if(e.ctrlKey && e.shiftKey && (e.key === 'D' || e.key === 'd'))
    toggleDiag();
});

// Global Error Handler
window.addEventListener('error', (e) => {
  log('❌ JS Error:', e.message, '@', e.filename+':'+e.lineno);
});
```

### Initialization Flow

```javascript
// Analytics
(async function init() {
  log('🚀 Initializing dashboard...');
  await renderAll();        // Render semua komponen
  startAutoRefresh();       // Start 5-minute refresh timer
})();

function renderAll() {
  log('🔄 Starting renderAll...');
  await Promise.all([
    renderMap(),
    renderTMA(),
    renderRain(),
    renderScatter(),
    renderGate(),
    renderFlood(),
    renderCalib(),
    renderPairLine(),
    renderPredPgroLine(),
    renderPredPairLine()
  ]);
  await renderOverlay();
  await renderPredYearLine();
  setUpdated();
  log('✅ renderAll complete');
}
```

---

## Troubleshooting

### Problem: Data tidak muncul di grafik

**Cause**: CSV tidak ter-fetch atau parse gagal

**Solution**:

1. Buka DevTools (F12)
2. Lihat tab Network → cek status CSV requests
3. Lihat Console → cek error messages
4. Trigger Diagnostics (Ctrl+Shift+D) → lihat log details

**Checklist**:

- Google Sheets URL valid & published? (share link public)
- Column names sesuai? (check expected names di code)
- CSV format valid? (comma-separated, proper encoding)

### Problem: Peta tidak render

**Cause**: Leaflet CDN down atau coordinates invalid

**Solution**:

1. Cek Leaflet CDN: [https://unpkg.com/leaflet@1.9.4/dist/leaflet.css](https://unpkg.com/leaflet@1.9.4/dist/leaflet.css)
2. Cek OpenStreetMap access
3. Inspect map coordinates (Lat/Lon in FLOOD sheet)

### Problem: Grafik terlihat teracak/overlapping

**Cause**: Browser zoom atau screen size issue

**Solution**:

- Reset browser zoom: Ctrl+0
- Fullscreen: F11
- Resize window
- Hard refresh: Ctrl+Shift+R (clear cache)

### Problem: Performance lambat / Freeze browser

**Cause**: Data terlalu besar atau JavaScript blocking

**Solution**:

1. Reduce REFRESH_MS (longer interval)
2. Check GSheets sheet size (limit rows?)
3. Use browser performance profiler (DevTools → Performance tab)
4. Check for memory leaks (DevTools → Memory tab)

### Problem: Regression model tidak update

**Cause**: Mode belum diubah atau recalc button belum dipencet

**Solution**:

1. Pilih mode baru di dropdown "Intercept"
2. Klik button "⟳ Hitung Ulang"
3. Check console untuk confirm recalc executed

### Problem: Status badge warna salah

**Cause**: Threshold kedalaman mungkin berbeda

**Solution**:

Edit thresholds dalam fungsi `renderMap()` & `renderFlood()`:

```javascript
if(avgKedalaman > 1) {           // Siaga 1
  statusLabel = 'Siaga 1 (Kritis)';
  color = '#dc2626';
} else if(avgKedalaman > 0.7) {  // Siaga 2
  // ...
}
```

Ubah angka (1, 0.7, 0.3) sesuai kebutuhan.

---

## Development Tips

### Modifikasi Styling

Edit CSS dalam `<style>` block (line ~14-60). Contoh:

```css
/* Ubah warna background */
body { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); }

/* Ubah ukuran card minimum */
.grid { grid-template-columns: repeat(auto-fit, minmax(400px, 1fr)); }

/* Ubah warna brand */
:root { --brand: #8b5cf6; }
```

### Menambah Chart Baru

1. Tambah canvas di HTML:

```html
<div class="card">
  <h3>📈 New Chart Title</h3>
  <canvas id="newChart"></canvas>
  <div class="src" id="srcNew"></div>
</div>
```

1. Tambah variable global:

```javascript
let newChart;
```

1. Tambah render function:

```javascript
async function renderNewChart() {
  const rows = await fetchCSV(GS.NEW_SHEET);
  if(!rows.length) { log('⚠️ NewChart: no data'); return; }

  const labels = rows.map(r => r.Date);
  const data = rows.map(r => toNum(r.Value));

  if(newChart) newChart.destroy();
  newChart = lineChart($("#newChart"), labels,
    [{label: 'New Data', data}], ['#ec4899']);

  $("#srcNew").textContent = `Sumber: New_Sheet (baris: ${rows.length})`;
}
```

1. Tambah ke `renderAll()`:

```javascript
await renderNewChart();
```

### Local Development dengan Mock Data

Replace fetch dengan local JSON:

```javascript
// Mock mode
const MOCK_MODE = true;

const mockData = {
  GS_TMA: [{Time: '2024-01-01', TMA_cm: 150}, ...],
  GS_RAIN: [{Time: '2024-01-01', Rainfall_mm: 5}, ...]
};

async function fetchCSV(url) {
  if(MOCK_MODE) {
    return mockData[Object.keys(GS).find(k => GS[k] === url)] || [];
  }
  // ... normal fetch ...
}
```

### Debugging Chart.js

```javascript
// Inspect chart instance
console.log(tmaChart.data);
console.log(tmaChart.options);

// Update chart programmatically
tmaChart.data.labels.push('New');
tmaChart.data.datasets[0].data.push(new_value);
tmaChart.update();
```

### Testing Google Sheets Connection

```javascript
// Test URL
const testUrl = "https://docs.google.com/spreadsheets/d/e/.../pub?gid=0&single=true&output=csv&_ts=" + Date.now();
fetch(testUrl).then(r => r.text()).then(txt => {
  console.log(txt.substring(0, 500));
});
```

---

## File Structure

```text
FINAL_FFWS_3/
├── ok_ffws_3.1_index.html    ← Main dashboard file
├── README.md                  ← This documentation
└── desktop.ini                ← Windows folder metadata
```

### Single-File Architecture

Semua kode (HTML, CSS, JavaScript) ada dalam satu file `.html` untuk:

- ✅ Easy deployment (cukup copy 1 file)
- ✅ No build process needed
- ✅ No external dependencies installation
- ✅ Direct file:// protocol compatible
- ❌ Harder to maintain untuk project besar
- ❌ No code splitting/modularization

---

## Performance Metrics

### Load Time

- Initial render: ~2-3 detik (depend pada GSheets latency)
- Subsequent auto-refresh: ~1-2 detik

### Data Volume

- Typical dataset: 100-500 rows per sheet
- CSV size: 5-50 KB per sheet
- Total bandwidth per refresh: ~100 KB (9 sheets)
- Network requests: 10-15 (3 library CDNs + 9 data sheets)

### Browser Compatibility

| Browser | Version | Status |
| --- | --- | --- |
| Chrome | 90+ | ✅ Full support |
| Firefox | 88+ | ✅ Full support |
| Safari | 14+ | ✅ Full support |
| Edge | 90+ | ✅ Full support |
| IE 11 | Any | ❌ Not supported |

---

## Security Considerations

### CORS

- Google Sheets CSV export adalah public resource
- No authentication needed
- CORS headers automatically set by Google

### Data Privacy

- Dashboard tidak menyimpan data di local device
- Chart.js & Leaflet tidak mengirim data ke external servers
- Only Google Sheets accessed (explicitly configured URLs)

### XSS Protection

- No HTML sanitization in use (assume trusted data sources)
- Input dari GSheets bisa risky jika tidak divalidate
- Recommendation: Validate & sanitize user-editable cells di GSheets

---

## Future Enhancements

1. **Export Feature**
   - PDF export dengan Chart.js plugins
   - CSV export hasil prediksi

2. **Real-time WebSocket**
   - Replace polling dengan WebSocket untuk instant updates
   - Reduce bandwidth

3. **Database Backend**
   - Move from GSheets ke database (PostgreSQL, MySQL)
   - Better access control & audit logging

4. **Advanced Analytics**
   - Time series forecasting (ARIMA, Prophet)
   - Anomaly detection algorithms
   - Risk scoring model

5. **Mobile Optimization**
   - Touch-friendly controls
   - Responsive font scaling
   - Offline capability (PWA)

6. **Dark Mode**
   - CSS custom properties → toggle
   - localStorage preference persistence

7. **Internationalization**
   - Multiple language support (ID, EN, etc)
   - Locale-specific formatting

8. **Accessibility**
   - ARIA labels untuk screen readers
   - Keyboard-only navigation
   - High-contrast mode

---

## Contact & Support

- **Project Owner**: FFWS Surakarta 2024
- **Version**: 3.1 (FIXED)
- **Last Updated**: Oktober 2025
- **Documentation**: This README.md

---

## License & Attribution

Dashboard menggunakan library open-source:

- **Chart.js**: MIT License ([https://www.chartjs.org/](https://www.chartjs.org/))
- **PapaParse**: MIT License ([https://www.papaparse.com/](https://www.papaparse.com/))
- **Leaflet**: BSD 2-Clause License ([https://leafletjs.com/](https://leafletjs.com/))
- **OpenStreetMap**: ODbL License ([https://www.openstreetmap.org/](https://www.openstreetmap.org/))

---

**Generated**: February 2026  
**Status**: Production Ready ✅
