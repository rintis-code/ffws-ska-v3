# 🔧 FFWS Dashboard — Panduan Teknis & Setup

Panduan lengkap untuk setup, konfigurasi, dan pengembangan dashboard FFWS Surakarta.

---

## 🚀 Quick Start

### Opsi 1: Buka File Langsung

```bash
# Windows
start ok_ffws_3.1_index.html

# macOS
open ok_ffws_3.1_index.html

# Linux
xdg-open ok_ffws_3.1_index.html
```

### Opsi 2: HTTP Server

```bash
# Python 3
cd FINAL_FFWS_3
python -m http.server 8000

# Akses: http://localhost:8000/ok_ffws_3.1_index.html
```

```bash
# Node.js
http-server . -p 8000

# Akses: http://localhost:8000/ok_ffws_3.1_index.html
```

```bash
# PHP
php -S localhost:8000
```

---

## ⚙️ Detailed Configuration

### 1. Mengubah Google Sheets Source

#### Step 1: Publish Google Sheet sebagai CSV

1. Buka Google Sheet
2. **File** → **Share** → Ubah ke "Anyone with the link can view"
3. Copy URL sheet: `https://docs.google.com/spreadsheets/d/{FILE_ID}/edit#gid={SHEET_ID}`
4. Extract `FILE_ID` dan `SHEET_ID`

#### Step 2: Buat CSV Export URL

Format:

```text
https://docs.google.com/spreadsheets/d/e/{FILE_ID}/pub?gid={SHEET_ID}&single=true&output=csv
```

Contoh:

```text
https://docs.google.com/spreadsheets/d/e/2PACX-1vSwcjphNTfQo3jgi3BStbaK7VX1zBLBT4VYJXX5nV8u-KVGYOO4TQ0Qwhq1c3wgXz86Qhsiuvp2073w/pub?gid=0&single=true&output=csv
```

#### Step 3: Update di Dashboard Code

Cari section `const GS = {` (sekitar line 280) dan update URL:

```javascript
const GS = {
  TMA   : "https://docs.google.com/spreadsheets/d/e/YOUR_FILE_ID/pub?gid=0&single=true&output=csv",
  RAIN  : "https://docs.google.com/spreadsheets/d/e/YOUR_FILE_ID/pub?gid=1030380886&single=true&output=csv",
  // ... dst
};
```

#### Sheet IDs Used

| Nama | GID | Tujuan |
| --- | --- | --- |
| TMA_Realtime | 0 | Tinggi muka air |
| Rain | 1030380886 | Curah hujan |
| PSAT/PGRO | 1270888632 | Data lapangan |
| Simulasi | 1530243719 | Simulasi 2020-2023 |
| Prediksi | 1077663454 | Prediksi 2024-2028 |
| Flood Area | 1123299776 | Area banjir & koordinat |
| Calib | 41218866 | Statistik kalibrasi |
| Luas Genangan | 831918136 | Luas genangan |
| Kedalaman | 249376427 | Kedalaman genangan |

---

### 2. Mengubah Data Column Names

Jika column names di GSheets berbeda, update dalam fungsi parsing.

#### Contoh: Mengubah TMA Column

**Current code** (line ~850):

```javascript
async function renderTMA(){
  const rows = await fetchCSV(GS.TMA);
  const labels = rows.map(r=> r.Time || '');
  const data = rows.map(r=> toNum(r.TMA_cm));  // ← Expected column name
  // ...
}
```

**Jika GSheets column-nya "TMA (cm)"**:

```javascript
const getColName = (row) => {
  // Try exact match
  if('TMA_cm' in row) return row.TMA_cm;
  if('TMA (cm)' in row) return row['TMA (cm)'];
  // Try fuzzy match
  const keys = Object.keys(row);
  const tmaCols = keys.filter(k => k.toLowerCase().includes('tma'));
  return row[tmaCols[0]] || undefined;
};

async function renderTMA(){
  const rows = await fetchCSV(GS.TMA);
  const data = rows.map(r=> toNum(getColName(r)));
}
```

---

### 3. Kustomisasi Styling

#### Mengubah Color Scheme

Edit `:root` CSS (line ~15-30):

```css
:root{
  --bg: #1a1a2e;           /* Dark background */
  --card: #16213e;         /* Dark card */
  --ink: #ffffff;          /* Bright text */
  --brand: #0f3460;        /* Dark brand blue */

  /* Siaga status colors */
  --siaga4: #00ff88;       /* Bright green */
  --siaga3: #ffcc00;       /* Bright yellow */
  --siaga2: #ff6600;       /* Bright orange */
  --siaga1: #ff0000;       /* Bright red */
}
```

#### Mengubah Font

Edit `body` font-family (line ~23):

```css
body{
  font-family: "Segoe UI", system-ui, "Noto Sans", sans-serif;
}
```

Popular font stacks:

```css
/* Modern minimalist */
font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;

/* Indonesian-friendly (Google Fonts) */
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap');
font-family: 'Poppins', sans-serif;

/* Serif (formal) */
font-family: "Georgia", "Times New Roman", serif;
```

#### Mengubah Card Styling

```css
.card{
  background: var(--card);
  border-radius: 20px;        /* More rounded */
  box-shadow: 0 10px 30px rgba(0,0,0,.15);  /* Stronger shadow */
  padding: 20px;              /* More padding */
  border: 1px solid #e5e7eb;  /* Add border */
}
```

#### Mengubah Grid Layout

Current:

```css
.grid{
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 14px;
}
```

Untuk 2-column layout:

```css
.grid{
  grid-template-columns: repeat(2, 1fr);
}

@media (max-width: 768px){
  .grid{
    grid-template-columns: 1fr;
  }
}
```

---

### 4. Mengubah Peta (Leaflet)

#### Mengubah Tile Provider

Current: OpenStreetMap

Alternatif providers:

```javascript
// OpenStreetMap (current - open source)
L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',{
  attribution:'© OpenStreetMap'
}).addTo(map);

// Stamen Terrain (artistic)
L.tileLayer('https://tile.openstreetmap.de/tiles/osmde/{z}/{x}/{y}.png',{
  attribution:'© OpenStreetMap contributors'
}).addTo(map);

// CartoDB Positron (clean)
L.tileLayer('https://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}{r}.png',{
  attribution:'© OpenStreetMap, © CartoDB'
}).addTo(map);
```

#### Mengubah Zoom Default & Center

```javascript
map.setView([-7.566, 110.825], 11);
//          [lat,    lon,       zoom]
```

Untuk Wonosobo: `[-7.688, 109.944], 12`
Untuk Java: `[-7.5, 110], 9`
Untuk Indonesia: `[-2, 113], 4`

#### Mengubah Marker Size & Color

```javascript
const m = L.circleMarker([lat, lon], {
  radius: Math.sqrt(rad) / 2.5,        // Ukuran (pixel)
  color: color,                        // Border warna
  fillColor: color,                    // Fill warna
  fillOpacity: 0.4,                    // Transparansi (0-1)
  weight: 2                            // Border thickness
});

// Contoh: Marker lebih besar & opaque
const m = L.circleMarker([lat, lon], {
  radius: Math.sqrt(rad) / 2,          // Lebih besar
  color: color,
  fillColor: color,
  fillOpacity: 0.7,                    // Lebih solid
  weight: 3                            // Border lebih tebal
});
```

---

### 5. Mengubah Auto-Refresh Interval

```javascript
const REFRESH_MS = 5*60*1000;  // Current: 5 minutes

// Alternatif:
const REFRESH_MS = 1*60*1000;   // 1 minute (frequent updates)
const REFRESH_MS = 10*60*1000;  // 10 minutes (less frequent)
const REFRESH_MS = 30*60*1000;  // 30 minutes (very infrequent)
const REFRESH_MS = 0;            // Disable auto-refresh (manual only)
```

---

### 6. Mengubah Threshold Siaga

#### Flood Depth Thresholds

```javascript
let statusLabel = 'Siaga 4 (Aman)';
let color = '#22c55e';

if(avgKedalaman > 1.0){              // Threshold Siaga 1
  statusLabel = 'Siaga 1 (Kritis)';
  color = '#dc2626';
} else if(avgKedalaman > 0.7){       // Threshold Siaga 2
  statusLabel = 'Siaga 2 (Siaga)';
  color = '#f97316';
} else if(avgKedalaman > 0.3){       // Threshold Siaga 3
  statusLabel = 'Siaga 3 (Waspada)';
  color = '#eab308';
}
```

**Mengubah threshold**:

```javascript
// Lebih ketat (trigger earlier)
if(avgKedalaman > 0.6){
  statusLabel = 'Siaga 1';
} else if(avgKedalaman > 0.4){
  statusLabel = 'Siaga 2';
} else if(avgKedalaman > 0.2){
  statusLabel = 'Siaga 3';
}
```

#### Gate Opening Percentage Thresholds

```javascript
function gateColor(v){
  if(v>=100) return '#dc2626';  // Siaga 1: 100%
  if(v>=75) return '#f97316';   // Siaga 2: 75-99%
  if(v>=50) return '#eab308';   // Siaga 3: 50-74%
  return '#22c55e';             // Normal: 0-49%
}

// Contoh perubahan:
function gateColor(v){
  if(v>=100) return '#dc2626';  // 100% → Alert
  if(v>=80) return '#f97316';   // 80%+ → Siaga 2
  if(v>=60) return '#eab308';   // 60%+ → Siaga 3
  return '#22c55e';             // <60% → Normal
}
```

---

## 🔧 Advanced Customization

### Menambah Komponen Chart Baru

#### Template: Line Chart

```html
<div class="card">
  <h3>📈 Chart Title</h3>
  <canvas id="myChart"></canvas>
  <div class="src" id="srcMyChart"></div>
</div>
```

```javascript
let myChart;

async function renderMyChart(){
  const rows = await fetchCSV(GS.MY_SHEET);
  if(!rows.length) {
    log('⚠️ MyChart: no data');
    return;
  }

  const labels = rows.map(r => r.Date || '');
  const data = rows.map(r => toNum(r.Value));

  if(myChart) myChart.destroy();
  myChart = lineChart($("#myChart"), labels,
    [{label: 'My Data', data}],
    ['#8b5cf6']);  // Purple

  $("#srcMyChart").textContent = `Sumber: My_Sheet (${rows.length} rows)`;
  log(`✅ MyChart rendered: ${rows.length} points`);
}
```

#### Template: Bar Chart

```html
<div class="card">
  <h3>📊 Bar Chart</h3>
  <canvas id="myBar"></canvas>
  <div class="src" id="srcBar"></div>
</div>
```

```javascript
let myBar;

async function renderMyBar(){
  const rows = await fetchCSV(GS.MY_SHEET);
  if(!rows.length) return;

  const labels = rows.map(r => r.Category);
  const values = rows.map(r => toNum(r.Value));

  if(myBar) myBar.destroy();
  myBar = new Chart($("#myBar"), {
    type: 'bar',
    data: {
      labels,
      datasets: [{
        label: 'Values',
        data: values,
        backgroundColor: ['#3b82f6', '#10b981', '#f59e0b', '#ef4444'],
        borderColor: '#334155'
      }]
    },
    options: {
      responsive: true,
      maintainAspectRatio: false,
      scales: {
        y: { beginAtZero: true }
      }
    }
  });

  $("#srcBar").textContent = `Sumber: My_Sheet (${rows.length} rows)`;
}
```

#### Template: Doughnut Chart

```javascript
let myDoughnut;

async function renderMyDoughnut(){
  const rows = await fetchCSV(GS.MY_SHEET);
  const labels = rows.map(r => r.Category);
  const values = rows.map(r => toNum(r.Value));

  if(myDoughnut) myDoughnut.destroy();
  myDoughnut = new Chart($("#myDoughnut"), {
    type: 'doughnut',
    data: {
      labels,
      datasets: [{
        data: values,
        backgroundColor: [
          '#3b82f6', '#10b981', '#f59e0b', '#ef4444',
          '#8b5cf6', '#06b6d4', '#ec4899'
        ]
      }]
    },
    options: {
      responsive: true,
      maintainAspectRatio: false
    }
  });
}
```

---

### Menambah Custom Function untuk Perhitungan

#### Contoh: Tren Detection

```javascript
function detectTrend(data) {
  const recent = data.slice(-5);
  const older = data.slice(-10, -5);

  const recentAvg = recent.reduce((a,b)=>a+b,0) / recent.length;
  const olderAvg = older.reduce((a,b)=>a+b,0) / older.length;

  const change = ((recentAvg - olderAvg) / olderAvg) * 100;

  if(change > 10) return {trend: '📈 Naik', change};
  if(change < -10) return {trend: '📉 Turun', change};
  return {trend: '→ Stabil', change};
}
```

#### Contoh: Alert Generation

```javascript
function generateAlert(value, threshold) {
  if(value > threshold * 1.5) return '🟠 HIGH ALERT';
  if(value > threshold) return '🟡 WARNING';
  return '🟢 NORMAL';
}
```

---

## 📊 Working with Google Sheets

### CSV Column Name Best Practices

| ❌ Avoid | ✅ Prefer |
| --- | --- |
| TMA (cm) | TMA_cm |
| Curah Hujan (mm) | Rainfall_mm atau Curah_Hujan_mm |
| Tanggal Awal | Tanggal_Awal |
| P sat | Psat atau P_sat |
| P-gro | Pgro atau P_gro |

### CSV Best Practices

1. **No merged cells**: Each cell is independent
2. **Consistent types**: All column values should be same type
3. **No empty rows**: Insert separator row if needed
4. **Header in row 1**: Always first row
5. **No formatting-only cells**: Values only, no styling
6. **Dates in ISO format**: YYYY-MM-DD
7. **Numbers clean**: No currency symbols, use decimal point

### Sample GSheets Structure for PSAT

```text
Tanggal_Awal    Tanggal_Akhir   Psat   Pgro
2024-01-01      2024-01-02      15.5   18.2
2024-01-02      2024-01-03      20.1   21.8
2024-01-03      2024-01-04      10.3   12.5
```

---

## 🐛 Debugging & Console

### Enable Debug Mode

```javascript
// Method 1: URL parameter
// http://localhost:8000/ok_ffws_3.1_index.html?debug=1

// Method 2: Keyboard shortcut
// Ctrl+Shift+D (inside the app)

// Method 3: DevTools console
localStorage.ffws_debug = '1';
location.reload();
```

### Console API Reference

```javascript
// Log to diagnostics panel
log('Your message');
log('Multi', 'part', 'message');

// Check diagnostic panel
$("#diag").style.display === 'block'

// Clear diagnostics
$("#log").textContent = '';

// Export logs
const logs = $("#log").textContent;
console.log(logs);
```

---

## 📈 Performance Optimization

### Reduce Data Points for Better Performance

```javascript
const maxRows = 100;
const rows = (await fetchCSV(GS.TMA)).slice(-maxRows);
```

### Debounce Resize Events

```javascript
let resizeTimer;
window.addEventListener('resize', () => {
  clearTimeout(resizeTimer);
  resizeTimer = setTimeout(() => {
    tmaChart.resize();
  }, 500);
});
```

---

## 🎨 Color Reference

### Siaga Status Colors

```css
--siaga4: #22c55e;  /* Green */
--siaga3: #eab308;  /* Yellow */
--siaga2: #f97316;  /* Orange */
--siaga1: #dc2626;  /* Red */
```

### UI Colors

```css
--bg:     #eef2ff;  /* Light background */
--card:   #ffffff;  /* White cards */
--ink:    #0f172a;  /* Dark text */
--muted:  #64748b;  /* Gray muted text */
--brand:  #4f46e5;  /* Indigo brand */
--ok:     #16a34a;  /* Success green */
--warn:   #f59e0b;  /* Warning amber */
--alert:  #ef4444;  /* Danger red */
```

---

## 📚 References

- **Chart.js**: [https://www.chartjs.org/docs/latest/](https://www.chartjs.org/docs/latest/)
- **Leaflet**: [https://leafletjs.com/reference.html](https://leafletjs.com/reference.html)
- **PapaParse**: [https://www.papaparse.com/docs](https://www.papaparse.com/docs)
- **Google Sheets API**: [https://developers.google.com/sheets/api/guides/concepts](https://developers.google.com/sheets/api/guides/concepts)
- **OpenStreetMap**: [https://wiki.openstreetmap.org/](https://wiki.openstreetmap.org/)

---

**Last Updated**: February 2026
