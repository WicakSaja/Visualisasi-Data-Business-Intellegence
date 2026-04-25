# 📊 Analisis dan Visualisasi Data Superstore

![Python](https://img.shields.io/badge/Python-3.7%2B-blue)
![Data Analysis](https://img.shields.io/badge/Focus-Data%20Visualization-brightgreen)
![Libraries](https://img.shields.io/badge/Libraries-Pandas%20%7C%20Seaborn%20%7C%20Plotly-orange)

## 📌 Deskripsi Proyek
Proyek ini melakukan eksplorasi data (*Exploratory Data Analysis*) pada dataset transaksi Superstore. Tujuan utamanya adalah untuk mengidentifikasi tren penjualan, distribusi geografis, dan performa profitabilitas produk untuk memberikan insight strategis bagi manajemen.

## 🛠️ Tech Stack & Dataset
### Dataset
Dataset ini berisi data transaksi retail (2014-2017) yang mencakup:
- **Informasi Logistik:** Order Date, Ship Date, Ship Mode.
- **Profil Pelanggan:** Segment, City, State, Region.
- **Detail Produk:** Category, Sub-Category, Product Name.
- **Metrik Finansial:** Sales, Quantity, Discount, Profit.

### Library Utama
- **Pandas**: Manipulasi dan pembersihan data.
- **Matplotlib & Seaborn**: Visualisasi statis dengan desain konsisten.
- **Plotly Express**: Visualisasi peta interaktif (Choropleth).

## 🗂️ Struktur Proyek
1. **Import Data**: Menghubungkan Google Drive dan memuat dataset mentah.
2. **Preprocessing**:
   - Konversi tipe data `Order Date` ke datetime.
   - Ekstraksi fitur `Year` dan `YearMonth`.
   - Mapping nama State ke kode ISO untuk visualisasi peta.
3. **Data Visualization**:
   - **Line Chart**: Tren penjualan bulanan (2014-2017).
   - **Bar Chart**: Perbandingan penjualan per Kategori dan Sub-Kategori.
   - **Choropleth Map**: Distribusi penjualan di seluruh negara bagian AS.
   - **Scatter Plot**: Analisis korelasi antara Sales dan Profit (Profitability Analysis).

## 🚀 Insight Utama
- **Musiman (Seasonality)**: Penjualan secara konsisten memuncak pada Kuartal 4 (November-Desember).
- **Dominasi Wilayah**: California dan New York merupakan penyumbang pendapatan terbesar.
- **Masalah Profitabilitas**: Sub-kategori **Tables** memiliki volume penjualan tinggi namun profit negatif (rugi), memerlukan evaluasi strategi harga atau biaya operasional.
