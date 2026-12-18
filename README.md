# Analisis Pola dan Prediksi Magnitudo Gempa Bumi

Proyek ini menganalisis karakteristik kejadian gempa bumi signifikan secara global dan mengembangkan model regresi untuk mengestimasi nilai `Magnitude` berdasarkan karakteristik kejadian seismik yang telah tercatat. Analisis dilakukan menggunakan Python mengikuti alur kerja Data Science (**Business Understanding → Data Gathering & Understanding → Exploratory Data Analysis (EDA) → Cleaning & Preprocessing → Modelling → Evaluation → Conclusion**).

> **Catatan:** Proyek ini merupakan **estimasi retrospektif** berdasarkan data gempa yang sudah tercatat dalam katalog seismik, **bukan** sistem untuk meramalkan kapan atau di mana gempa akan terjadi di masa depan dan **bukan** sistem peringatan dini (*early warning system*).

## Ringkasan Proyek

Dataset awal yang digunakan adalah **Significant Earthquakes, 1965–2016** (23.412 baris, 21 kolom) yang bersumber dari Kaggle / USGS Earthquake Database. Berdasarkan hasil audit kelengkapan data, pencatatan sensor `Depth Seismic Stations` kosong pada ~69,69% katalog global (terutama era 1965–1999 serta penghentian pelaporan atribut tersebut pada katalog sejak Agustus 2013). Oleh karena itu, pemodelan difokuskan pada kejadian bertipe `Earthquake` periode **2000–2016** dengan nilai `Depth Seismic Stations` tercatat lengkap (*drop missing values*, tanpa imputasi sintetis) sehingga diperoleh **6.996 baris bersih**.

Ruang lingkup pekerjaan meliputi:

1. **Business & Data Understanding:** merumuskan masalah dan tujuan proyek, memeriksa struktur 21 atribut, tipe data, *missing values* (global 1965–2016 dan khusus 2000–2016), duplikasi, validitas koordinat/waktu/kedalaman, *outlier* (metode IQR), serta analisis bias dan keterbatasan katalog.
2. **Exploratory Data Analysis (EDA):** mengeksplorasi pola temporal kejadian tahunan dan ketersediaan `Depth Seismic Stations`, distribusi magnitudo dan kedalaman, persebaran spasial episentrum global, serta hubungan kedalaman dan jumlah stasiun terhadap magnitudo.
3. **Cleaning & Preprocessing:** memfilter kejadian `Earthquake`, memvalidasi *timestamp* dan batas kedalaman (`Depth >= 0 km`), membatasi periode **2000–2016**, menghapus baris dengan `Depth Seismic Stations` kosong, melakukan seleksi fitur melalui korelasi Spearman dan pemeriksaan multikolinearitas (VIF), membagi data secara acak (*random split* 70%/15%/15%), serta menstandardisasi fitur (`StandardScaler`) tanpa kebocoran data (*data leakage*).
4. **Modelling:** melatih dan membandingkan `DummyRegressor` (*baseline*), `LinearRegression (OLS)`, dan `Ridge Regression` (`alpha` = 0.1, 1.0, 10.0, 100.0), serta menganalisis bobot koefisien terstandardisasi.
5. **Evaluation & Conclusion:** memilih model terbaik berdasarkan MAE pada *validation set*, menguji performa akhir pada *testing set* (MAE, RMSE, R²), menganalisis distribusi residual dan kesalahan prediksi per kategori magnitudo, serta merumuskan kesimpulan dan keterbatasan penelitian.

### Fitur dan Target

| Jenis | Atribut | Keterangan |
|---|---|---|
| **Fitur (`X`)** | `Latitude`, `Longitude`, `Depth`, `Depth Seismic Stations` | Seluruh fitur numerik lengkap (`0` *missing*), distandardisasi dengan `StandardScaler` (*fit* hanya pada *training set*) |
| **Target (`y`)** | `Magnitude` | Nilai magnitudo gempa kontinu (rentang 5,50 – 9,10) |
| **Atribut Waktu** | `Date`, `Time`, `Year`, `Month`, `Hour` | Digunakan untuk eksplorasi temporal dan pemfilteran periode 2000–2016 (tidak dimasukkan sebagai fitur prediktor model) |

### Pembagian Data

Data bersih (**6.996 baris**) dibagi menggunakan *random split* (`random_state=42`) menjadi tiga subset yang saling lepas (*disjoint*), dan parameter prapemrosesan hanya dipelajari dari *training set* untuk mencegah *data leakage*.

| Subset | Proporsi | Jumlah Data | Peran |
|---|---:|---:|---|
| **Training** | 70% | 4.897 | Melatih parameter `StandardScaler` dan seluruh kandidat model |
| **Validation** | 15% | 1.049 | Membandingkan kandidat model dan memilih parameter `alpha` terbaik (berdasarkan MAE) |
| **Testing** | 15% | 1.050 | Evaluasi akhir satu kali secara objektif |
| **Total** | **100%** | **6.996** | Kejadian `Earthquake` 2000–2016 dengan catatan stasiun lengkap |

### Hasil Utama

Model terbaik yang terpilih berdasarkan MAE terendah pada *validation set* adalah **`Ridge Regression` dengan `alpha = 10.0`**.

| Tahap / Skema Evaluasi | MAE | RMSE | R² |
|---|---:|---:|---:|
| **Validation — Ridge `alpha=10.0`** | 0,2609 | 0,3663 | 0,2816 |
| **Testing — Ridge `alpha=10.0`** | **0,2391** | **0,3282** | **0,2563** |
| **Testing — Baseline `DummyRegressor` (mean)** | 0,2895 | 0,3808 | -0,0014 |
| *Referensi Sebelumnya — Testing OLS (1965–2016, Imputasi Median)* | *0,3028* | *0,4100* | *0,0565* |

Hasil pengujian menunjukkan bahwa pembatasan periode ke **2000–2016** dan penghapusan *missing value* pada `Depth Seismic Stations` secara signifikan meningkatkan performa model: pada *testing set*, MAE turun **17,4%** dibanding *baseline* `DummyRegressor` (dan turun **21,0%** dibanding pendekatan imputasi median periode penuh), dengan nilai **R² = 0,2563** (mampu menjelaskan 25,63% variasi magnitudo tanpa indikasi *overfitting*). Fitur paling berpengaruh adalah `Depth Seismic Stations` (Spearman `r = 0,4352`, koefisien terstandardisasi `+0,2586`), yang merepresentasikan efek observasional (*reverse causality*): semakin besar magnitudo gempa, semakin luas jangkauan rambat gelombangnya sehingga terekam oleh lebih banyak stasiun seismik global. Model bekerja sangat akurat pada gempa sedang M 5,5–5,9 (MAE `0,1932`) dan kuat M 6,0–6,9 (MAE `0,2851`), namun masih cenderung meremehkan (*underestimate*) kejadian gempa ekstrem M ≥ 7,0 (MAE `1,0849`).

## Anggota Kelompok dan Kontribusi

| No. | Nama | NIM | Kontribusi |
|---:|---|---|---|
| 1 | Lathiva Safina Almasea | 123240226 | Mengerjakan tahap Exploratory Data Analysis (EDA), meliputi analisis pola temporal kejadian gempa dan ketersediaan `Depth Seismic Stations`, distribusi magnitudo dan kedalaman, pemetaan persebaran spasial episentrum, analisis hubungan kedalaman dan jumlah stasiun terhadap magnitudo, pembuatan seluruh visualisasi EDA, serta penyusunan dan penulisan laporan. |
| 2 | Karina Sulistya Dewi | 123240227 | Mengerjakan tahap Modelling, Evaluation, dan Conclusion, meliputi pelatihan serta perbandingan `DummyRegressor` (*baseline*), `Linear Regression` (OLS), dan `Ridge Regression`, pemilihan `alpha` pada *validation set*, analisis koefisien terstandardisasi, evaluasi akhir pada *testing set* (MAE, RMSE, R²), analisis residual dan kesalahan per kategori magnitudo, serta pengecekan dan peninjauan akhir laporan. |
| 3 | M. Ahsan R.S. | 123240246 | Mengerjakan tahap Data Preparation dan Preprocessing, meliputi pembersihan data (filter kejadian `Earthquake`, validasi waktu dan kedalaman, pembatasan periode 2000–2016, penghapusan *missing value*), seleksi fitur melalui korelasi Spearman dan VIF, pembagian data latih, validasi, dan uji (70%/15%/15%) dengan pencegahan *data leakage*, standardisasi fitur, serta pengecekan konsistensi hasil dan isi laporan. |
| 4 | Faiz Maulana Budiaji | 123240249 | Mengerjakan tahap Business Understanding dan Data Understanding, meliputi perumusan masalah dan tujuan proyek, identifikasi sumber dan struktur dataset, pemeriksaan tipe data, audit *missing value*, duplikasi, validitas nilai, deteksi *outlier* (metode IQR), analisis bias dan keterbatasan katalog, serta penyusunan dan penulisan laporan. |

## Sumber Data

- **Nama dataset:** Significant Earthquakes, 1965–2016 (`usgs/earthquake-database`).
- **Sumber:** Kaggle / USGS Earthquake Database (https://www.kaggle.com/datasets/usgs/earthquake-database).
- **Periode katalog mentah:** 1965–2016 (23.412 baris, 21 kolom).
- **Cakupan pemodelan final:** Kejadian bertipe `Earthquake` bermagnitudo signifikan (M ≥ 5,5) pada periode **2000–2016** dengan atribut `Depth Seismic Stations` tercatat lengkap (**6.996 baris**).

Notebook menggunakan satu berkas input tunggal bernama `database.csv` untuk seluruh tahapan analisis (dilengkapi deteksi otomatis lokasi berkas `database.csv` maupun `../database.csv`).

## Teknologi dan Library

Proyek dikembangkan menggunakan Python dengan library berikut:

- `pandas` — membaca, membersihkan, dan mengolah data tabular.
- `numpy` — komputasi numerik.
- `matplotlib` dan `seaborn` — pembuatan grafik EDA dan evaluasi model.
- `scikit-learn` — *pipeline* standardisasi (`StandardScaler`), pembagian data, pemodelan regresi (`DummyRegressor`, `LinearRegression`, `Ridge`), dan metrik evaluasi.
- `statsmodels` — perhitungan *Variance Inflation Factor* (VIF) untuk pemeriksaan multikolinearitas.

## Panduan Menjalankan Proyek

### 1. Persiapan

Pastikan Python telah terpasang. Disarankan menggunakan *virtual environment* agar dependensi proyek terisolasi.

Clone repository:

```bash
git clone <URL_REPOSITORY>
cd <NAMA_FOLDER_REPOSITORY>
```

Atau unduh repository sebagai ZIP, lalu ekstrak ke folder kerja.

### 2. Siapkan Dataset

Pastikan berkas `database.csv` berada di folder yang sama dengan notebook:

```text
Data Science/
├── Analisis_Pola_Prediksi_Magnitudo_Gempa_2000_2016_FINAL.ipynb
├── database.csv
├── Presentasi_Analisis_Prediksi_Magnitudo_Gempa_2000_2016.pptx
└── README.md
```

### 3. Buat Virtual Environment (Opsional)

Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 4. Instal Library

Jalankan perintah berikut pada terminal:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels jupyter
```

### 5. Jalankan Notebook

Dari folder proyek, jalankan:

```bash
jupyter notebook
```

Buka berkas `Analisis_Pola_Prediksi_Magnitudo_Gempa_2000_2016_FINAL.ipynb`, kemudian jalankan seluruh sel secara berurutan dari awal hingga akhir (*Run All*). Alternatifnya, notebook juga dapat dibuka dan dijalankan melalui Visual Studio Code dengan ekstensi Jupyter.

### 6. Periksa Hasil

Saat dijalankan penuh, notebook menghasilkan analisis eksploratif, audit kualitas data, *preprocessing*, pelatihan model, evaluasi, serta menyimpan berkas keluaran berikut ke folder kerja:

- Dataset hasil olahan: `gempa_clean_2000_2016.csv` dan `dataset_gempa_final_2000_2016.csv`
- Visualisasi EDA: `gambar_z_kejadian_per_tahun.png`, `gambar_x_histogram_magnitudo.png`, `gambar_y_distribusi_kedalaman.png`, `gambar_w_sebaran_spasial.png`, `gambar_v_depth_vs_magnitudo.png`
- Visualisasi korelasi & fitur: `gambar_u_korelasi_fitur_magnitude.png`, `gambar_korelasi_fitur_magnitude.png`, `gambar_heatmap_korelasi_antarfitur.png`
- Visualisasi pemodelan & evaluasi: `gambar_perbandingan_model_validation.png`, `gambar_koefisien_model_terpilih.png`, `gambar_aktual_vs_prediksi_test.png`, `gambar_analisis_residual_test.png`, `gambar_mae_per_kategori_magnitudo.png`

## Catatan dan Keterbatasan

1. **Batas bawah magnitudo katalog:** Dataset hanya mencakup gempa signifikan (M ≥ 5,5) sehingga distribusi target menceng ke kanan (*right-skewed*) dan model tidak mewakili aktivitas gempa bermagnitudo kecil.
2. **Cakupan temporal efektif 2000–pertengahan 2013:** Karena katalog USGS hampir berhenti melaporkan nilai `Depth Seismic Stations` sejak Agustus 2013 (>99% kosong pada 2014–2016), penghapusan *missing value* menyisakan 8 kejadian dari tahun 2014–2016 sehingga data bersih secara efektif merepresentasikan jaringan pencatatan periode Januari 2000 – Juli 2013.
3. **Sifat *post-event feature* dan hubungan asosiatif:** `Depth Seismic Stations` baru diketahui setelah gelombang gempa selesai direkam oleh jaringan stasiun global, sementara parameter fisik penyebab magnitudo (luas bidang patahan, besar pergeseran/*slip*, dan kekakuan batuan) tidak tersedia di katalog ini.
4. **Underestimation pada gempa ekstrem (M ≥ 7,0):** Keterbatasan jumlah sampel ekstrem (2,29% data uji) serta efek saturasi jumlah stasiun seismik global membuat model regresi linear memprediksi dalam rentang `5,26 – 6,60` dan cenderung *underestimate* pada kejadian gempa M ≥ 7,0.
5. **Batas penggunaan:** Model ini tidak boleh digunakan sebagai peramalan waktu/lokasi gempa di masa mendatang ataupun sebagai sistem peringatan dini (*early warning system*).

---

**Dokumen proyek:** Analisis Pola dan Prediksi Magnitudo Gempa Bumi Berdasarkan Karakteristik Kejadian Seismik Global (Periode 2000–2016, Tanpa Imputasi Stasiun Seismik).
