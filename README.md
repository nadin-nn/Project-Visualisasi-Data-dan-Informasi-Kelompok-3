# Analisis Perkembangan dan Persebaran Kemiskinan di Jawa Tengah

**Berdasarkan Indikator P0, TPT, IPM, dan PDRB per Kapita ADHK (2021–2025)**

Proyek Mata Kuliah **Visualisasi Data dan Informasi**
Program Studi Statistika, Fakultas Matematika dan Ilmu Pengetahuan Alam
Universitas Jenderal Soedirman, Purwokerto, 2026

**Kelompok 3 Statistika A**

---

## Deskripsi Proyek

Proyek ini menganalisis kondisi kemiskinan di **35 kabupaten/kota Provinsi Jawa Tengah** selama periode **2021–2025** menggunakan visualisasi data dan regresi linear berganda dengan bahasa pemrograman **R**.

Indikator utama yang digunakan adalah Persentase Penduduk Miskin (**P0**), yang dikaji bersama Tingkat Pengangguran Terbuka (**TPT**), Indeks Pembangunan Manusia (**IPM**), dan PDRB per kapita atas dasar harga konstan (**ADHK**). Data bersumber dari Badan Pusat Statistik (BPS) dan terdiri atas 175 observasi (35 kabupaten/kota selama 5 tahun).

Proyek ini menjawab empat pertanyaan:

1. Bagaimana perkembangan rata-rata P0 di Jawa Tengah selama 2021–2025?
2. Bagaimana perbandingan P0 antar 35 kabupaten/kota pada tahun 2025?
3. Bagaimana hubungan IPM dengan P0 pada tahun 2025?
4. Bagaimana hubungan IPM, TPT, dan PDRB per kapita ADHK dengan P0 berdasarkan regresi linear berganda tahun 2025?

## Tujuan SDGs yang Dipilih

**SDG 1: Tanpa Kemiskinan (*No Poverty*)**, dengan fokus pada **Target 1.2**: mengurangi setidaknya setengah proporsi laki-laki, perempuan, dan anak-anak dari segala usia yang hidup dalam kemiskinan dalam semua dimensinya sesuai definisi nasional pada tahun 2030.

Hasil analisis juga berkaitan dengan SDG 8 (Pekerjaan Layak dan Pertumbuhan Ekonomi) dan SDG 10 (Berkurangnya Kesenjangan).

## Anggota Kelompok

| No | Nama | NIM |
|----|------|-----|
| 1 | Auryn Nathan Fauzia | K1D025016 |
| 2 | Faisal Syafiq Dilla | K1D025017 |
| 3 | Avona Febrary | K1D025031 |
| 4 | Aisha Nadin Dyandra | K1D025039 |
| 5 | Muhamad Aji Firmansyah | K1D025041 |

Pembagian tugas dan kontribusi tiap anggota dijelaskan pada Lampiran 3 laporan dan dapat ditelusuri melalui riwayat *commit* repositori ini.

## Data dan Variabel

| Variabel | Keterangan |
|----------|------------|
| `P0` | Persentase penduduk miskin (%) |
| `TPT` | Tingkat Pengangguran Terbuka (%) |
| `IPM` | Indeks Pembangunan Manusia |
| `PDRB per Kapita ADHK` | PDRB per kapita atas dasar harga konstan (ribu rupiah) |

Data digabung dalam satu berkas Excel dengan kolom kabupaten/kota, tahun, P0, TPT, IPM, dan PDRB per kapita ADHK. Analisis tren memakai data 2021–2025, sedangkan perbandingan wilayah, *scatter plot*, dan regresi memakai data **cross-section tahun 2025** (n = 35).

## Visualisasi

| Visualisasi | Tujuan |
|-------------|--------|
| Diagram garis | Tren rata-rata P0 Jawa Tengah 2021–2025 |
| Diagram batang horizontal | Perbandingan P0 antar 35 kabupaten/kota tahun 2025, diurutkan dan diberi garis rata-rata provinsi |
| *Scatter plot* | Hubungan IPM dan P0 tahun 2025 dengan garis tren dan interval kepercayaan 95% |
| QQ-plot dan *residual vs fitted* | Pemeriksaan asumsi regresi |
| Poster infografis | Ringkasan temuan proyek (dibuat dengan Canva) |

## Ringkasan Temuan

- **Tren:** rata-rata P0 turun dari **11,39% (2021)** menjadi **9,19% (2025)**, atau sekitar 2,2 poin persentase.
- **Antarwilayah (2025):** P0 tertinggi di Kabupaten Brebes (14,15%), Kebumen (13,58%), dan Wonosobo (13,34%); terendah di Kota Semarang (3,80%), Kota Salatiga (4,20%), dan Kota Magelang (5,68%). Sebanyak 17 kabupaten berada di atas rata-rata provinsi.
- **IPM dan P0:** korelasi **−0,675**, yaitu hubungan negatif yang cukup kuat.
- **Regresi linear berganda (2025):** model signifikan secara simultan (F = 9,974; p = 9,303 × 10⁻⁵) dengan R² = 0,4912 dan R² *adjusted* = 0,4419. Secara parsial, IPM, ln(PDRB), dan TPT belum signifikan pada taraf 5%.
- **Uji asumsi:** residual normal (Shapiro-Wilk p = 0,3119), ragam residual konstan (Breusch-Pagan p = 0,2196), dan tidak ada multikolinearitas serius (VIF ≤ 3,47).

Hasil dibaca sebagai keterkaitan antarvariabel, bukan hubungan sebab-akibat.

## Struktur Repositori

> Sesuaikan nama berkas dengan isi repositori.

```
Project-Visualisasi-Data-dan-Informasi-Kelompok-3/
├── README.md
├── data/
│   └── [nama_dataset].xlsx
├── code/
│   └── [nama_script].R
├── output/
│   ├── line_chart.png
│   ├── bar_chart.png
│   ├── scatter_plot.png
│   ├── qq_plot.png
│   └── residual_vs_fitted.png
├── infografis/
│   └── [poster_infografis].png
├── laporan/
│   └── [Laporan_Kelompok_3].pdf
└── slides/
    └── [presentasi].pptx
```

## Petunjuk Menjalankan Kode R

**Prasyarat:** [R](https://cran.r-project.org/) dan [RStudio](https://posit.co/download/rstudio-desktop/).

1. Unduh atau kloning repositori ini:
   ```bash
   git clone https://github.com/nadin-nn/Project-Visualisasi-Data-dan-Informasi-Kelompok-3.git
   ```
2. Buka RStudio, lalu buka script R di folder `code/`.
3. Pasang *package* yang dibutuhkan (cukup sekali):
   ```r
   install.packages(c("readxl", "dplyr", "tidyr", "ggplot2", "lmtest", "car"))
   ```
4. Atur *working directory* ke folder utama repositori (*Session > Set Working Directory > Choose Directory*), atau buka repositori sebagai RStudio Project, agar jalur berkas dataset terbaca.
5. Pastikan jalur berkas pada perintah `read_excel()` di script sesuai dengan lokasi dataset di folder `data/`.
6. Jalankan script dari atas ke bawah (*Ctrl + Shift + Enter* untuk seluruh script, atau *Ctrl + Enter* per baris). Urutan prosesnya:
   - impor data, pemeriksaan struktur, *missing value*, dan duplikat
   - konversi tipe data dan statistik deskriptif
   - pembuatan tiga visualisasi (diagram garis, batang, dan *scatter plot*)
   - regresi linear berganda dan uji asumsi (Shapiro-Wilk, Breusch-Pagan, VIF)

### Package R yang Digunakan

| Package | Kegunaan |
|---------|----------|
| `readxl` | Membaca data dari berkas Excel |
| `dplyr` | Pengolahan data |
| `tidyr` | Merapikan data dan menghapus data kosong |
| `ggplot2` | Pembuatan visualisasi |
| `lmtest` | Uji Breusch-Pagan |
| `car` | Perhitungan VIF |

Fungsi bawaan R seperti `lm()`, `summary()`, `shapiro.test()`, `qqnorm()`, dan `qqline()` dipakai untuk regresi dan uji asumsi.

## Dokumentasi Penggunaan AI

Penggunaan alat bantu AI selama pengerjaan proyek didokumentasikan pada Lampiran 2 laporan.

## Referensi

Daftar pustaka lengkap tersedia pada laporan di folder `laporan/`. Sumber data: Badan Pusat Statistik (BPS) dan BPS Provinsi Jawa Tengah.
