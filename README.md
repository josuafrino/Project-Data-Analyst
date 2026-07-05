# 🎬 Netflix Originals — Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-Interactive-3F4F75?logo=plotly&logoColor=white)
![Kaggle](https://img.shields.io/badge/Kaggle-Dataset-20BEFF?logo=kaggle&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

Analisis eksplorasi data terhadap **584 Netflix Original Films** dari tahun 2015–2021, mencakup tren genre, distribusi kualitas berdasarkan skor IMDB, pola rilis konten, dan perbandingan konten berbahasa Inggris vs non-Inggris.

---

## 📋 Daftar Isi

- [Tentang Proyek](#-tentang-proyek)
- [Dataset](#-dataset)
- [Struktur Repository](#-struktur-repository)
- [Pertanyaan Analisis](#-pertanyaan-analisis)
- [Metodologi](#-metodologi)
- [Hasil & Temuan Utama](#-hasil--temuan-utama)
- [Visualisasi](#-visualisasi)
- [Library yang Digunakan](#-library-yang-digunakan)
- [Cara Menjalankan](#-cara-menjalankan)
- [Lisensi](#-lisensi)

---

## 🎯 Tentang Proyek

Proyek ini bertujuan untuk menganalisis distribusi genre film pada platform Netflix dari tahun ke tahun. Dengan memanfaatkan data yang tersedia, dilakukan pengelompokan berdasarkan tahun rilis dan genre utama untuk melihat tren serta perubahan preferensi penonton.

Analisis ini diharapkan memberikan wawasan mengenai:
- Pola produksi konten Netflix dari waktu ke waktu
- Genre dan bahasa yang mendominasi katalog Netflix Originals
- Faktor-faktor yang berkorelasi dengan kualitas konten (skor IMDB)
- Dinamika selera pasar dalam industri hiburan digital

---

## 📦 Dataset

| Atribut | Detail |
|---|---|
| **Sumber** | [Kaggle — Netflix Original Films & IMDB Scores](https://www.kaggle.com/datasets/luiscorter/netflix-original-films-imdb-scores) |
| **Jumlah baris** | 584 film |
| **Jumlah kolom** | 6 kolom asli → 13 kolom setelah preprocessing |
| **Rentang tahun** | 2015 – 2021 |
| **Missing values** | Tidak ada |

### Kolom Dataset Asli

| Kolom | Tipe | Deskripsi |
|---|---|---|
| `Title` | string | Judul film Netflix Original |
| `Genre` | string | Genre film (dapat berisi beberapa genre dipisah `/`) |
| `Premiere` | string | Tanggal tayang perdana |
| `Runtime` | integer | Durasi film dalam menit |
| `IMDB Score` | float | Skor IMDB (skala 0–10) |
| `Language` | string | Bahasa utama film |

### Kolom Hasil Feature Engineering

| Kolom Baru | Deskripsi |
|---|---|
| `Year`, `Month`, `Month_Name`, `Quarter` | Diekstrak dari kolom `Premiere` |
| `Genre_Main` | Genre utama (sebelum tanda `/`) |
| `Language_Clean` | Bahasa dinormalisasi; multi-bahasa → `Multilingual` |
| `Runtime_Cat` | Kategori durasi: Short / Medium / Long / Very Long |
| `Score_Band` | Kategori skor: Poor / Below Avg / Good / Excellent |
| `Era` | Pengelompokan era: 2015–2017, 2018–2019, 2020–2021 |
| `Lang_Group` | Kelompok bahasa: `English` vs `Non-English` |

---

## 📁 Struktur Repository

```
netflix-originals-eda/
│
├── netflix-analysis.ipynb       # Notebook utama (Kaggle)
├── NetflixOriginals.csv         # Dataset mentah
├── output/
│   ├── netflix_cleaned.csv      # Dataset setelah preprocessing
│   └── summary_stats.csv        # Tabel ringkasan statistik kunci
└── README.md
```

---

## ❓ Pertanyaan Analisis

Analisis ini dirancang untuk menjawab lima pertanyaan bisnis utama:

1. **Apakah kualitas konten Netflix meningkat dari tahun ke tahun?**
   Melihat tren rata-rata IMDB Score vs volume rilis per tahun.

2. **Genre mana yang paling konsisten menghasilkan konten berkualitas tinggi?**
   Mengukur rata-rata skor sekaligus standar deviasinya per genre.

3. **Apakah konten non-Inggris kalah kualitasnya dibanding konten Inggris?**
   Uji perbandingan distribusi skor dengan violin plot dan t-test statistik.

4. **Tema apa yang paling dominan dalam judul dan genre Netflix Originals?**
   Word cloud dari kolom `Genre` dan `Title`.

5. **Film apa saja yang terbaik dan terburuk dalam setiap genre utama?**
   Ranking Top 3 dan Bottom 3 per genre berdasarkan IMDB Score.

---

## 🔬 Metodologi

```
Raw Data (CSV)
     │
     ▼
[1] Setup & Pemahaman Data
     • Import library
     • Load & preview data
     • Cek missing values & duplikasi
     │
     ▼
[2] Data Cleaning & Preprocessing
     • Parse kolom Premiere → datetime
     • Ekstrak fitur waktu (Year, Month, Quarter)
     • Normalisasi Genre & Language
     • Feature engineering (Runtime_Cat, Score_Band, Era)
     │
     ▼
[3] Exploratory Data Analysis (EDA)
     • Distribusi IMDB Score (histogram + KDE)
     • Tren rilis per tahun & bulan
     • Top genre dan distribusi bahasa
     • Korelasi runtime vs skor IMDB
     • Heatmap skor rata-rata per genre & bahasa
     │
     ▼
[4] Analisis Mendalam
     • Tren kualitas & volume konten per tahun
     • Bubble chart: kualitas vs konsistensi per genre
     • Violin plot + t-test English vs Non-English
     • Word Cloud genre & judul
     • Ranking film per genre
     │
     ▼
[5] Visualisasi Interaktif (Plotly)
     • Scatter plot interaktif Runtime vs IMDB Score
     • Animated bar chart distribusi genre per tahun
     • Treemap hierarki Genre → Bahasa
     │
     ▼
[6] Kesimpulan & Export
     • Tabel ringkasan statistik kunci
     • Export cleaned dataset & summary stats
```

---

## 📊 Hasil & Temuan Utama

### Statistik Kunci

| Metrik | Nilai |
|---|---|
| Total film | 584 |
| Rentang tahun | 2015 – 2021 |
| Rata-rata IMDB Score | 6.27 / 10 |
| Skor tertinggi | 9.0 — *David Attenborough: A Life on Our Planet* |
| Skor terendah | 2.5 — *Enter the Anime* |
| Genre terbanyak | Documentary (159 film) |
| Bahasa terbanyak | English (401 film, ~68%) |
| Rata-rata durasi | ±94 menit |
| Korelasi Runtime–Score | r ≈ 0.19 (lemah positif) |

### Temuan Utama

**Volume konten terus meningkat pesat.**
Netflix secara agresif memperbanyak produksi Originals — dari kurang dari 20 film di tahun 2015 menjadi lebih dari 150 film di tahun 2020–2021. Puncak rilis terjadi di bulan Juli dan Desember.

**Kualitas tidak menurun meski volume meledak.**
Rata-rata IMDB Score bertahan stabil di kisaran 6.0–6.5 sepanjang 2015–2021, menunjukkan bahwa peningkatan kuantitas tidak mengorbankan kualitas secara signifikan.

**Documentary mendominasi, namun Drama lebih konsisten.**
Genre Documentary memiliki jumlah film terbanyak (159 film), tetapi genre Drama menunjukkan rata-rata skor yang lebih stabil dengan variasi lebih rendah.

**Konten non-Inggris kompetitif secara kualitas.**
Uji t-test menunjukkan perbedaan rata-rata skor antara konten Inggris dan non-Inggris tidak signifikan secara statistik (p > 0.05). Konten Korea dan Jepang bahkan cenderung mendapat skor di atas rata-rata.

**Durasi film berkorelasi lemah dengan skor IMDB (r ≈ 0.19).**
Film yang lebih panjang sedikit cenderung mendapat skor lebih tinggi, namun korelasinya terlalu lemah untuk dijadikan acuan strategi produksi.

---

## 📈 Visualisasi

Notebook ini menghasilkan **12+ visualisasi**, antara lain:

| Visualisasi | Library | Tujuan |
|---|---|---|
| Histogram + KDE IMDB Score | Seaborn | Memahami distribusi skor |
| Bar chart tren rilis per tahun | Matplotlib | Melihat pertumbuhan volume |
| Horizontal bar chart top genre | Matplotlib | Identifikasi genre dominan |
| Pie chart distribusi bahasa | Matplotlib | Proporsi konten per bahasa |
| Scatter + garis regresi | Seaborn | Korelasi runtime vs skor |
| Heatmap genre × bahasa | Seaborn | Rata-rata skor per kombinasi |
| Dual-axis line + bar chart | Matplotlib | Tren kualitas & volume |
| Bubble chart genre | Matplotlib | Kualitas vs konsistensi |
| Violin plot English vs Non-English | Seaborn | Perbandingan distribusi skor |
| Word Cloud genre & judul | WordCloud | Tema dominan |
| Scatter interaktif (hover) | Plotly | Eksplorasi per film |
| Animated bar chart timeline | Plotly | Animasi pergeseran genre |
| Treemap hierarki | Plotly | Proporsi genre → bahasa |

---

## 📚 Library yang Digunakan

```python
pandas==2.x          # Manipulasi dan analisis data
numpy                # Komputasi numerik
matplotlib           # Visualisasi statis
seaborn              # Visualisasi statistik
plotly               # Visualisasi interaktif
wordcloud            # Pembuatan word cloud
scipy                # Uji statistik (t-test)
warnings             # Suppress warnings
```

Install semua dependensi sekaligus:

```bash
pip install pandas numpy matplotlib seaborn plotly wordcloud scipy
```

---

## ▶️ Cara Menjalankan

### Di Kaggle (Direkomendasikan)

1. Buka notebook di Kaggle: [Link Notebook](#) *(ganti dengan link notebook kamu)*
2. Tambahkan dataset dari: [Netflix Original Films & IMDB Scores](https://www.kaggle.com/datasets/luiscorter/netflix-original-films-imdb-scores)
3. Klik **Run All** — semua library sudah tersedia di environment Kaggle

### Di Lokal

```bash
# Clone repository
git clone https://github.com/username/netflix-originals-eda.git
cd netflix-originals-eda

# Install dependensi
pip install pandas numpy matplotlib seaborn plotly wordcloud scipy jupyter

# Jalankan notebook
jupyter notebook netflix-analysis.ipynb
```

> **Catatan:** Pastikan path dataset pada cell pertama disesuaikan dari `/kaggle/input/...` menjadi path lokal kamu, misalnya `./NetflixOriginals.csv`.

---

## 📄 Lisensi

Proyek ini dilisensikan di bawah [MIT License](LICENSE).

Dataset bersumber dari Kaggle dan digunakan untuk keperluan edukasi dan analisis non-komersial.

---

<div align="center">
  <p>Dibuat dengan ❤️ menggunakan Python & Jupyter Notebook</p>
  <p>⭐ Jika proyek ini bermanfaat, jangan lupa beri bintang!</p>
</div>
