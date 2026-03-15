# 📚 FFWS Dashboard — User Guide & FAQ

Panduan penggunaan dashboard FFWS Surakarta untuk operator dan pengguna akhir.

---

## 📖 Daftar Isi

- [Memulai](#memulai)
- [Interface Overview](#interface-overview)
- [Fitur Per Panel](#fitur-per-panel)
- [Interpretasi Data](#interpretasi-data)
- [FAQ / Troubleshooting](#faq--troubleshooting)

---

## Memulai

### Cara Membuka Dashboard

#### Cara 1: Langsung dari File

1. Buka Windows Explorer / Finder
2. Navigasi ke folder proyek
3. Double-click `ok_ffws_3.1_index.html`
4. Browser akan membuka dashboard secara otomatis

#### Cara 2: Dari Browser

1. Buka browser (Chrome, Firefox, Safari, Edge)
2. Tekan `Ctrl+O` (Windows) atau `Cmd+O` (Mac)
3. Pilih file `ok_ffws_3.1_index.html`
4. Klik "Open"

#### Cara 3: Dari Link

Jika dashboard dihosting di server:

```text
http://nama-server/ok_ffws_3.1_index.html
```

### Pertama Kali Membuka

- Dashboard akan **otomatis memuat data** dari server
- Proses loading: 2-5 detik (tergantung koneksi internet)
- Lihat "Last updated: [waktu]" di atas untuk konfirmasi data terbaru

---

## Interface Overview

### Top Navigation Bar

```text
┌─────────────────────────────────────────────────────────━┐
│ 📊 FFWS Ska 24 — Dashboard Realtime (FIXED)    ⟳ Refresh  │
│                                               🛠️ Diagnostics│
└─────────────────────────────────────────────────────────━┘
```

**Elemen**:

- **📊 Judul**: FFWS Ska 24 — Dashboard Realtime
- **⟳ Refresh**: Perbarui data sekarang (tidak perlu tunggu auto-refresh)
- **🛠️ Diagnostics**: Lihat log teknis (untuk debugging)

### Last Updated Timestamp

```text
Last updated: 16 February 2024, 14:35:27 (Asia/Jakarta)
```

Menunjukkan waktu terakhir dashboard diperbarui. Dashboard otomatis refresh setiap 5 menit.

---

## Fitur Per Panel

### 1️⃣ 🗺️ Peta Flood Area (Flood Map)

**Tujuan**: Visualisasi geografis area yang tergenang banjir

#### Interpretasi Warna

- 🟢 **HIJAU (Siaga 4)** — Aman, kedalaman < 0,3m
- 🟡 **KUNING (Siaga 3)** — Waspada, kedalaman 0,3-0,7m
- 🟠 **ORANGE (Siaga 2)** — Siaga, kedalaman 0,7-1m
- 🔴 **MERAH (Siaga 1)** — Kritis, kedalaman > 1m

#### Cara Menggunakan

1. **Zoom in/out**:
   - Mouse wheel ⬆️ / ⬇️
   - Tombol `+` `-` di sudut peta
   - Double-click untuk zoom in

2. **Pan/Geser**:
   - Click & drag peta ke mana saja

3. **Lihat Detail**:
   - Klik marker (lingkaran berwarna)
   - Popup akan menampilkan:
     - Nama kecamatan
     - Status FFWS (Siaga 1/2/3/4)
     - Rata-rata luas genangan (Ha)
     - Rata-rata kedalaman (m)
     - Rata-rata kecepatan aliran (m/detik)
     - Breakdown per kala ulang (opsional)

4. **Close popup**: Klik X atau klik area lain

#### Interpretasi Peta

- **Ukuran marker**: Semakin besar = luas genangan semakin besar
- **Warna marker**: Warna menunjukkan kedalaman genangan = tingkat kritis
- **Jika semua hijau**: Kondisi aman di seluruh kota
- **Jika ada merah**: Ada area yang sangat kritis, perlu evakuasi

---

### 2️⃣ 📈 TMA Realtime (Water Level Chart)

**Tujuan**: Monitor tinggi muka air (TMA) dalam sentimeter

#### Interpretasi TMA

- **Sumbu Y (Vertical)**: Tinggi TMA dalam cm
- **Sumbu X (Horizontal)**: Waktu (waktu terbaru di kanan)
- **Garis naik**: Water level sedang naik ⬆️ (potential flooding)
- **Garis turun**: Water level sedang turun ⬇️ (flooding subsiding)
- **Garis datar**: Water level stabil (normal condition)

#### Tips Membaca TMA

- **Looming Flash Flood**: Jika garis naik tajam dalam waktu singkat
- **Peringatan Dini**: Monitor tren naik = mulai prepare evacuation
- **Recovery Time**: Lihat berapa lama garis turun untuk kembali normal

---

### 3️⃣ 🌧️ Curah Hujan Realtime (Rainfall Chart)

**Tujuan**: Monitor curah hujan (mm) realtime

#### Interpretasi Rainfall

- **Spike naik**: Hujan deras sedang berlangsung
- **Spike tinggi**: Intensitas tinggi = potensi banjir meningkat
- **Spike bertubi-tubi**: Presipitasi berkelanjutan = accumulative risk

#### Panduan Curah Hujan

- **0-10 mm**: Hujan ringan
- **10-20 mm**: Hujan sedang
- **20-50 mm**: Hujan lebat
- **> 50 mm**: Hujan sangat lebat (⚠️ danger zone)

#### Korelasi dengan TMA

- **Rainfall naik** → TMA naik (dengan delay 1-3 jam)
- **Rainfall turun** → TMA masih naik (momentum)
- **Rainfall = 0** → TMA mulai turun (gradual)

---

### 4️⃣ 🛰️ PSAT vs PGRO — Scatter Plot

**Tujuan**: Validasi akurasi prediksi satelit (PSAT) terhadap ground truth (PGRO)

#### Interpretasi Scatter

- **X-axis**: PSAT (Presipitasi dari satelit) dalam mm
- **Y-axis**: PGRO (Presipitasi dari stasiun ground) dalam mm
- **Dots/Points**: Setiap titik = satu data point
- **Trend Line**: Garis yang menunjukkan korelasi

#### Arti Tren Line

- **Garis mendekati 45° (1:1)**: PSAT dan PGRO cocok (akurat)
- **Garis di atas 45°**: PSAT underestimate (terlalu rendah)
- **Garis di bawah 45°**: PSAT overestimate (terlalu tinggi)

#### Statistics

- **R²**: Kuadrat korelasi (0-1)
  - R² > 0.8: Sangat baik ✅
  - R² 0.6-0.8: Baik
  - R² < 0.6: Kurang baik ⚠️

- **RMSE**: Root Mean Square Error (mm)
  - Semakin kecil = semakin akurat
  - Jika RMSE = 5mm dan rata-rata = 30mm: error = 17% → acceptable

- **n**: Jumlah data points yang digunakan

#### Mengubah Mode Regresi

```text
Dropdown "Intercept:"
├─ Lewati nol (β₀=0)     — Model harus lewat origin [0,0]
└─ Bebas (OLS)           — Model non-constrained
```

Klik "⟳ Hitung Ulang" untuk recalculate dengan mode baru.

---

### 5️⃣ 🧱 Bukaan Pintu — Status Siaga

**Tujuan**: Monitor persentase bukaan pintu air (Batang)

#### Status Badge

- 🟢 **Normal 0%**: Pintu sepenuhnya tertutup
- 🟡 **Siaga 3 50-74%**: Pintu mulai dibuka
- 🟠 **Siaga 2 75-99%**: Pintu buka besar
- 🔴 **Siaga 1 100%**: Pintu penuh terbuka

#### Interpretasi Gate

- **Closed (0%)**: Air dalam kondisi normal, tidak perlu outflow extra
- **Partially open (50%)**: Mulai release air untuk control level
- **Mostly open (75%)**: Aggressive release, flooding expected nearby
- **Fully open (100%)**: Emergency flush, severe flooding risk downstream

#### Tren Gate

- **Jika naik**: Operator membuka pintu lebih → flooding expected
- **Jika turun**: Flooding subsiding, gate gradually closing

---

### 6️⃣ 🗺️ Tabel Luas & Durasi Genangan

**Tujuan**: Breakdown detail genangan per kecamatan

#### Kolom Tabel

| Kolom | Arti | Unit |
| --- | --- | --- |
| **Kecamatan** | Nama area | - |
| **Luas (Ha)** | Luasan genangan | Hektar |
| **Kedalaman (m)** | Rata-rata kedalaman | Meter |
| **Kecepatan (m/det)** | Kecepatan aliran air | Meter/detik |
| **Status** | Siaga level | Siaga 1-4 |

#### Interpretasi Tabel

- **Luas > 500 Ha**: Banjir area luas
- **Luas 100-500 Ha**: Moderate flooding
- **Luas < 100 Ha**: Minor flooding

- **Kedalaman > 1m**: Sangat berbahaya ⚠️
- **Kedalaman 0.5-1m**: Berbahaya
- **Kedalaman < 0.5m**: Masih aman

- **Kecepatan > 1 m/det**: Aliran cepat, bahaya terseret
- **Kecepatan 0.3-1 m/det**: Aliran sedang
- **Kecepatan < 0.3 m/det**: Aliran lambat

---

### 7️⃣ 🔬 Statistik Kalibrasi

**Tujuan**: Metrik performa model prediksi

#### Metrik Umum

| Metrik | Penjelasan | Ideal |
| --- | --- | --- |
| **MAE** | Mean Absolute Error (mm) | < 10 |
| **RMSE** | Root Mean Squared Error (mm) | < 15 |
| **R²** | Coefficient of Determination (0-1) | > 0.8 |
| **MAPE** | Mean Absolute Percentage Error (%) | < 20% |
| **NSE** | Nash-Sutcliffe Efficiency (0-1) | > 0.7 |

#### Interpretasi Metrik

- **R² = 0.9**: Model sangat akurat ✅
- **R² = 0.7**: Model cukup baik
- **R² = 0.5**: Model perlu improvement
- **R² < 0.3**: Model perlu revisi ⚠️

---

### 8️⃣ 📅 Grafik Garis Multi-Series (3 Chart)

#### A. Psat–Pgro (Data Lapangan)

- Overlay dua series: PSAT (satelit) vs PGRO (ground)
- Menunjukkan **sejarah** observasi satelit vs ground
- Kurva serupa = satelit reliable ✅

#### B. Simulasi Pgro (2020-2023)

- Hasil simulasi model dari tahun 2020-2023
- Validasi historical data dengan model simulation
- Compare P_sat vs P-gro simulasi

#### C. Prediksi Psat–Pgro (2024-2028)

- **Forecast** untuk masa depan (2024-2028)
- Menunjukkan antisipasi model untuk presipitasi mendatang
- Planning & preparation untuk potensi banjir

---

### 9️⃣ 📊 Overlay Evaluasi Pgro (1 Tahun Terakhir)

**Tujuan**: Evaluasi akurasi prediksi vs realitas (last 12 months)

#### Statistics Shown

- **MAE**: Mean absolute error dalam mm
- **MAPE**: Percentage error
- **n**: Jumlah data point yang dibandingkan

#### Interpretasi Grafik

- **Garis merah** (Asli): Actual rainfall measured
- **Garis hijau** (Prediksi): Model prediction
- **Jika overlap**: Prediksi akurat ✅
- **Jika terpisah jauh**: Prediksi kurang akurat ⚠️

#### Use Case

Lihat performance model dalam 1 tahun terakhir:

- Apakah model meningkat akurasi?
- Ada event tertentu yang model miss?

---

### 🔟 📅 Prediksi Pgro: 2024 vs 2025

**Tujuan**: Perbandingan forecast tahun 2024 vs 2025

#### Interpretasi Forecast

- Jika 2025 lebih tinggi dari 2024 → ekspektasi presipitasi lebih tinggi
- Jika 2025 lebih rendah dari 2024 → ekspektasi presipitasi lebih rendah
- Plateau → presipitasi stabil antar tahun

---

## Interpretasi Data

### Kapan Harus Alert?

#### 🔴 CRITICAL (Evakuasi Segera)

- TMA > threshold kritis ATAU
- Rainfall > 50 mm/jam ATAU
- Gate fully open (100%) ATAU
- Flood depth > 1m di > 2 kecamatan

**Action**: Trigger emergency evacuation protocol

#### 🟠 WARNING (Siap Siaga)

- TMA trending up tajam ATAU
- Rainfall > 30 mm/jam ATAU
- Gate partially open (75%+) ATAU
- Flood depth 0.5-1m di areas

**Action**: Prepare evacuation teams, alert public

#### 🟡 CAUTION (Monitor Closely)

- TMA rising slowly ATAU
- Rainfall 15-30 mm/jam ATAU
- Gate opening (50-75%) ATAU
- Flood depth 0.3-0.5m

**Action**: Issue flood watch, prepare backup systems

#### 🟢 NORMAL (Safe)

- TMA stable or falling ATAU
- Rainfall < 15 mm/jam ATAU
- Gate closed ATAU
- Flood depth < 0.3m atau 0 Ha

**Action**: Continue monitoring, no action needed

---

## FAQ / Troubleshooting

### Q: Dashboard tidak menampilkan data

**A**:

1. Cek internet connection (dashboard butuh fetch CSV dari server)
2. Klik tombol "⟳ Refresh" untuk force update
3. Tunggu 2-5 detik untuk loading selesai
4. Cek "Last updated" timestamp — apakah sudah baru?

### Q: Grafik berubah-ubah terus

**A**:

- Ini normal! Dashboard auto-refresh setiap 5 menit dengan data terbaru
- Bisa disable di settings (advanced users)

### Q: Bagaimana cara export data?

**A**:

- Untuk saat ini, tidak ada export built-in
- Klik kanan grafik → "Save Image As" (screenshot)
- Data original di Google Sheets → bisa download .xlsx dari sana

### Q: Map zoom/pan tidak responsif

**A**:

- Pastikan mouse dalam map area sebelum scroll zoom
- Reset zoom: Ctrl+0 (browser reset)
- Try different browser

### Q: Statistics tidak match dengan expectation saya

**A**:

- Check source data di Google Sheets (mungkin ada update)
- Verify column names sesuai
- Contact administrator untuk verify data quality

### Q: Berapa sering data diupdate?

**A**:

- Auto-refresh setiap 5 menit
- Untuk update manual, klik "⟳ Refresh" anytime
- Data original source (GSheets) bisa updated real-time atau batch

### Q: Bisakah saya customize tampilan?

**A**:

- Advanced users: edit CSS dalam HTML file
- Beginner users: contact administrator untuk mod requests

---

**Last Updated**: February 2026
