# Analisis Pola dan Prediksi Magnitudo Gempa Bumi (Periode 2000–2016 — Clean Seismic Stations)

Proyek ini menganalisis karakteristik kejadian gempa bumi signifikan secara global dan mengembangkan model regresi untuk mengestimasi nilai `Magnitude` berdasarkan karakteristik lokasi, kedalaman hiposenter, dan jumlah stasiun seismik pencatat kedalaman (`Depth Seismic Stations`).

> **Catatan Ruang Lingkup:** Model ini merupakan **estimasi retrospektif** berdasarkan kejadian gempa yang sudah tercatat dalam katalog seismik, **bukan** sistem peramalan waktu/lokasi gempa di masa mendatang dan **bukan** sistem peringatan dini (*early warning system*).

---

## Latar Belakang Penyempurnaan Data (2000–2016 & Drop Missing)

Pada eksperimen sebelumnya menggunakan seluruh katalog 1965–2016 (23.226 baris valid), sekitar **69,5% baris (16.146 data)** tidak memiliki nilai pada kolom `Depth Seismic Stations` (terutama pada era 1965–1999 dan perubahan pelaporan katalog tahun 2014–2016). Ketika nilai kosong sebanyak itu diimputasi menggunakan satu angka median konstan, sinyal dari fitur yang paling relevan menjadi tumpul sehingga model regresi hanya menghasilkan **Test R² = 0,0565** (5,65%).

Pada versi final di folder ini dilakukan dua perbaikan metodologis utama:
1. **Pembatasan periode ke tahun 2000–2016** (era jaringan instrumen seismik modern: 8.742 kejadian `Earthquake` valid).
2. **Penghapusan (*drop*) baris dengan `Depth Seismic Stations` kosong** (1.746 baris *missing* dihapus, menyisakan **6.996 baris bersih** dengan `0` *missing value* tanpa nilai imputasi buatan).

---

## Fitur, Target, dan Pembagian Data

### Fitur dan Target
| Jenis | Atribut | Keterangan |
| :--- | :--- | :--- |
| **Fitur (`X`)** | `Latitude`, `Longitude`, `Depth`, `Depth Seismic Stations` | Seluruh fitur numerik, lengkap (`0` *missing*), distandardisasi dengan `StandardScaler` (*fit* hanya pada *training set*) |
| **Target (`y`)** | `Magnitude` | Nilai magnitudo gempa kontinu (rentang 5,50 – 9,10) |
| **Atribut Waktu** | `Date`, `Time`, `Year`, `Month`, `Hour` | Hanya digunakan untuk filter periode 2000–2016 dan visualisasi EDA (tidak masuk fitur model) |

### Pembagian Data (*Random Split* — `random_state=42`)
| Subset | Proporsi | Jumlah Data | Peran |
| :--- | :---: | :---: | :--- |
| **Training** | 70% | 4.897 | Melatih parameter `StandardScaler` dan kandidat model |
| **Validation** | 15% | 1.049 | Membandingkan kandidat model & memilih *hyperparameter* terbaik (berdasarkan MAE) |
| **Testing** | 15% | 1.050 | Evaluasi akhir satu kali secara objektif |
| **Total** | **100%** | **6.996** | Kejadian `Earthquake` 2000–2016 dengan stasiun tercatat lengkap |

---

## Hasil Utama dan Perbandingan Eksperimen

Kandidat model yang diuji meliputi `DummyRegressor (mean)`, `LinearRegression (OLS)`, dan `Ridge Regression` (`alpha` = 0.1, 1.0, 10.0, 100.0). Berdasarkan MAE terendah pada *validation set*, model terbaik yang terpilih adalah **`Ridge Regression (alpha=10.0)`**.

### 1. Evaluasi Model Final (`Ridge Regression, alpha=10.0`)
| Tahap Evaluasi | MAE | RMSE | R² |
| :--- | :---: | :---: | :---: |
| **Validation Set (n = 1.049)** | 0,2609 | 0,3663 | 0,2816 |
| **Testing Set (n = 1.050)** | **0,2391** | **0,3282** | **0,2563** |
| **Testing Baseline (`DummyRegressor`)** | 0,2895 | 0,3808 | -0,0014 |

### 2. Perbandingan Sebelum vs Sesudah Pembatasan 2000–2016 & Drop Missing
| Aspek / Metrik | Pendekatan Sebelumnya<br>*(1965–2016, Imputasi Median)* | Hasil Akhir Folder Ini<br>*(2000–2016, Drop Missing)* | Perubahan |
| :--- | :---: | :---: | :---: |
| **Jumlah Data Bersih** | 23.226 *(16.146 diimputasi)* | **6.996** *(0 missing)* | Data 100% observasi asli |
| **Model Terpilih (Val)** | Linear Regression (OLS) | **Ridge Regression (`alpha=10.0`)** | — |
| **Validation MAE / RMSE / R²** | 0,3038 / 0,4150 / 0,0726 | **0,2609 / 0,3663 / 0,2816** | R² Val naik +0,2090 |
| **Testing MAE** | 0,3028 | **0,2391** | **Turun 21,0%** |
| **Testing RMSE** | 0,4100 | **0,3282** | **Turun 20,0%** |
| **Testing R²** | 0,0565 | **0,2563** | **Naik ~4,5× lipat** |
| **Koef. `Depth Seismic Stations`** | +0,1032 | **+0,2586** | **Naik ~2,5× lipat** |

### 3. Mengapa `Depth Seismic Stations` Paling Berpengaruh?
Pada data bersih 2000–2016, `Depth Seismic Stations` memiliki korelasi Spearman tertinggi terhadap `Magnitude` (**r = 0,4352**) serta bobot koefisien terstandardisasi terbesar (**+0,2586**). Secara fisika seismologi, **bukan jumlah sensor yang menyebabkan magnitudo gempa membesar**, melainkan arah kausalitas observasionalnya terbalik (*reverse causality*):
> **Gempa bermagnitudo besar $\rightarrow$ Energi gelombang seismik merambat jauh lebih luas $\rightarrow$ Lebih banyak stasiun seismik di seluruh dunia yang menangkap sinyalnya.**

### 4. Keterbatasan (*Trade-off*)
- **Cakupan efektif 2000–2013:** Karena >99% baris tahun 2014–2016 pada katalog mentah tidak mencantumkan nilai `Depth Seismic Stations`, proses *drop missing* menyisakan hanya 8 kejadian dari tahun 2014–2016.
- **Sifat *post-event feature*:** Jumlah stasiun pencatat kedalaman baru diketahui setelah gelombang gempa selesai direkam jaringan sensor, sehingga model hanya ditujukan untuk analisis/estimasi katalog historis.
- **Underestimation pada gempa ekstrem (M ≥ 7,0):** MAE pada kelompok M 5,5–5,9 sangat rendah (**0,1932**) dan pada M 6,0–6,9 sebesar (**0,2851**), tetapi pada M ≥ 7,0 meningkat menjadi (**1,0849**) karena kelangkaan sampel ekstrem (2,29% data uji) dan batas saturasi jumlah stasiun global.

---

## Struktur Berkas di Folder Ini

```text
Hasil_Akhir_2000_2016/
├── Presentasi_Analisis_Prediksi_Magnitudo_Gempa_2000_2016.pptx    # Slide presentasi PowerPoint (15 slide 16:9 + Speaker Notes)
├── Analisis_Pola_Prediksi_Magnitudo_Gempa_2000_2016_FINAL.ipynb   # Notebook lengkap (sudah dieksekusi + Markdown lengkap)
├── README.md                                                      # Dokumentasi ringkasan hasil akhir
├── dataset_gempa_final_2000_2016.csv                              # Dataset akhir siap modeling (6.996 baris × 5 kolom)
├── gempa_clean_2000_2016.csv                                      # Dataset bersih beserta kolom datetime (6.996 baris × 6 kolom)
├── gambar_z_kejadian_per_tahun.png                                # Grafik tren kejadian tahunan & kelengkapan stasiun
├── gambar_x_histogram_magnitudo.png                               # Histogram distribusi target Magnitude (2000–2016)
├── gambar_y_distribusi_kedalaman.png                              # Histogram distribusi Depth (2000–2016)
├── gambar_w_sebaran_spasial.png                                   # Peta sebaran spasial episentrum gempa (2000–2016)
├── gambar_v_depth_vs_magnitudo.png                                # Scatter plot Depth & Depth Seismic Stations vs Magnitude
├── gambar_u_korelasi_fitur_magnitude.png                          # Bar chart korelasi Spearman fitur terhadap Magnitude
├── gambar_korelasi_fitur_magnitude.png                            # Salinan bar chart korelasi Spearman fitur terhadap Magnitude
├── gambar_heatmap_korelasi_antarfitur.png                         # Heatmap korelasi Spearman antar 4 fitur model
├── gambar_perbandingan_model_validation.png                       # Perbandingan MAE & R² seluruh kandidat pada Validation Set
├── gambar_koefisien_model_terpilih.png                            # Bobot koefisien terstandardisasi Ridge Regression (alpha=10.0)
├── gambar_aktual_vs_prediksi_test.png                             # Scatter plot Magnitude Aktual vs Prediksi pada Testing Set
├── gambar_analisis_residual_test.png                              # Plot Residual vs Prediksi & distribusi residual Testing Set
└── gambar_mae_per_kategori_magnitudo.png                          # Bar chart MAE berdasarkan kelompok kategori Magnitude
```

---

## Anggota Kelompok

| No. | Nama | NIM |
|---:|---|---|
| 1 | Lathiva Safina Almasea | 123240226 |
| 2 | Faiz Maulana B. | 123240249 |
| 3 | M. Ahsan R. S. | 123240246 |
| 4 | Karina Sulistya D | 123240227 |

---

## Cara Menjalankan Ulang Notebook

1. Pastikan pustaka Python berikut sudah terpasang:
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn statsmodels jupyter
   ```
2. Pastikan berkas `database.csv` berada di folder induk (`../database.csv`) atau salin ke dalam folder `Hasil_Akhir_2000_2016/`. Notebook sudah dilengkapi deteksi jalur otomatis (`database.csv` atau `../database.csv`).
3. Buka `Analisis_Pola_Prediksi_Magnitudo_Gempa_2000_2016_FINAL.ipynb` melalui Jupyter Notebook atau VS Code, lalu jalankan seluruh sel secara berurutan (*Run All*).
