# Prediksi PM2.5 Satu Jam ke Depan di 31 Kota Indonesia: Random Forest vs XGBoost

Kode eksperimen untuk paper *"Perbandingan Random Forest dan XGBoost untuk Prediksi Konsentrasi PM2.5 Satu Jam ke Depan pada 31 Kota di Indonesia"*.

Penelitian ini membandingkan **Random Forest** dan **XGBoost** untuk memprediksi PM2.5 pada jam berikutnya (*t+1*) di 31 kota Indonesia. Kedua model berupa satu model global untuk semua kota, dengan pembagian data kronologis dan baseline *persistence* sebagai acuan.

## Ringkasan hasil

Data uji: Desember 2025 – November 2026 (271.529 jam). Nilai ± adalah simpangan baku dari 3 seed.

| Skenario | Persistence RMSE | RF RMSE | XGBoost RMSE | RF R² | XGBoost R² |
|---|---|---|---|---|---|
| Semua data | 19,41 | 43,86 ± 0,08 | 44,33 ± 0,06 | 0,564 | 0,555 |
| Tanpa jam PM2.5 > 500 µg/m³ | 9,01 | **7,25** | 8,10 | **0,950** | 0,938 |
| Tanpa Palangka Raya | 7,26 | **6,21** | 6,98 | **0,954** | 0,942 |

Temuan utama:
- Episode kebakaran Palangka Raya (Sep–Okt 2026, maks. 3.256 µg/m³) hanya muncul di data uji. Kedua model tidak bisa memprediksi di atas rentang data latih (maks. 568 µg/m³), sehingga kalah dari persistence pada evaluasi keseluruhan.
- Di luar episode tersebut, RF dan XGBoost lebih baik daripada persistence di 24 dan 23 dari 31 kota.
- Perbedaan RF dan XGBoost antarkota tidak signifikan (Wilcoxon, p = 0,48). Menurut uji Diebold–Mariano (loss absolut), RF unggul signifikan di 13 kota dan XGBoost di 5 kota.
- XGBoost dilatih sekitar 3× lebih cepat (88 detik vs 260 detik).

## Data

Dataset: **Indonesia Air Quality: Hourly PM2.5, 31 Cities** oleh D. Silalahi, Kaggle, lisensi CC BY 4.0
<https://www.kaggle.com/datasets/danielaijdkx/indonesia-air-quality-hourly-pm25>

Nilai PM2.5 berasal dari Open-Meteo Air Quality API, yang bersumber dari prakiraan komposisi atmosfer global Copernicus Atmosphere Monitoring Service (CAMS) dengan resolusi sekitar 45 km. Nilai ini adalah **estimasi model, bukan pengukuran stasiun**. Dataset diperbarui harian; penelitian ini memakai versi yang diunduh pada 3 Desember 2026, dengan data dipotong pada 30 November 2026 23:00 UTC.

Dataset tidak disertakan di repo ini. Unduh dari Kaggle, lalu letakkan file berikut di folder `Dataset/` **satu tingkat di atas folder induk repo**. Notebook membaca data dari `../../Dataset`:

```
<folder kerja>/
├── Dataset/
│   ├── idn_air_quality_hourly.parquet
│   ├── idn_air_quality_daily.csv
│   └── cities.csv
└── <folder>/
    └── pm25-nowcasting-indonesia/   ← repo ini
```

Kalau struktur folder Anda berbeda, ubah variabel `DATA_DIR` di sel konfigurasi notebook 01 dan 02.

## Struktur repo

| File / folder | Isi |
|---|---|
| `01_eda_data_quality.ipynb` | Pemeriksaan kualitas data, statistik per kota, anomali, autokorelasi, pola diurnal dan musiman |
| `02_preprocessing_feature_engineering.ipynb` | Target *t+1*, 57 fitur (lag, rolling, polutan, waktu, *one-hot* kota), split kronologis, cek kebocoran data |
| `03_modelling_rf_xgboost.ipynb` | Baseline persistence, *random search* RF dan XGBoost (20 iterasi masing-masing), refit 3 seed, *permutation importance* |
| `04_evaluasi_analisis.ipynb` | Metrik global, per kota, per wilayah, per kategori konsentrasi, uji Wilcoxon dan Diebold–Mariano (Holm), analisis sensitivitas, gambar |
| `outputs/tables/` | Semua tabel hasil (CSV/JSON) |
| `outputs/figures/` | Semua gambar EDA dan hasil |
| `outputs/*.json` | Ringkasan EDA, hasil, dan versi lingkungan |
| `requirements.txt` | Paket Python |

Folder `outputs/data/` dan `outputs/models/` tidak disertakan karena ukurannya besar. Keduanya dibuat ulang saat notebook dijalankan.

## Desain eksperimen

- **Target:** PM2.5 pada jam *t+1*. Semua fitur hanya memakai informasi sampai jam *t*.
- **Split kronologis**, dengan batas UTC yang sama untuk semua kota:
  - Latih: 5 Agu 2022 – 31 Mei 2025
  - Validasi: 1 Jun – 30 Nov 2025
  - Uji: 1 Des 2025 – 30 Nov 2026
- **Tuning:** *random search* 20 kombinasi per model pada 20% sampel data latih, dipilih berdasarkan RMSE validasi. XGBoost memakai *early stopping*.
- **Model final:** dilatih ulang pada data latih + validasi dengan seed 42, 7, dan 2024, lalu dievaluasi sekali pada data uji.
- **Metrik:** MAE, RMSE, R², dan *skill score* terhadap persistence.

## Menjalankan ulang

Diuji dengan Python 3.12 di Windows 11 (Ryzen 7 5800H, RAM 16 GB). Notebook 03 butuh sekitar 1–2 jam; notebook lainnya selesai dalam hitungan menit.

```powershell
py -3.12 -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m ipykernel install --user --name pm25-paper --display-name "Python (pm25-paper)"
```

Jalankan notebook berurutan (01 → 04) dengan kernel **Python (pm25-paper)**, atau lewat baris perintah:

```powershell
foreach ($nb in "01_eda_data_quality","02_preprocessing_feature_engineering","03_modelling_rf_xgboost","04_evaluasi_analisis") {
  .venv\Scripts\jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.kernel_name=pm25-paper --ExecutePreprocessor.timeout=-1 "$nb.ipynb"
}
```

Versi paket yang dipakai untuk hasil di atas tercatat di `outputs/env.json` (pandas 3.1.2, scikit-learn 1.9.1, xgboost 3.4.1).

## Keterbatasan

- Data berupa estimasi CAMS, bukan pengukuran stasiun. Lonjakan perubahan PM2.5 pada pukul 00 dan 12 UTC kemungkinan berasal dari siklus pembaruan prakiraan CAMS.
- Model berbasis pohon tidak dapat mengekstrapolasi di atas rentang data latih.
- XGBoost mencapai batas 2.000 pohon, dan ruang pencarian RF dibatasi oleh kapasitas memori 16 GB.
- Belum memakai variabel meteorologi, dan horizon prediksi hanya satu jam.

## Sitasi

Paper sedang dalam proses penulisan. Sitasi akan ditambahkan setelah terbit.
