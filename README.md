# Prediksi Kurs USD/IDR Bulanan Menggunakan ARIMA dan Ridge Regression

**Apakah indikator ekonomi meningkatkan akurasi?**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/IdhoStillLearning/Price-predict-for-IDR-USD_I-Smile_Reaserch_Presentation/blob/main/Prediksi_Kurs_USD_IDR.ipynb)

## Ringkasan

Proyek ini memprediksi **rata-rata kurs USD/IDR satu bulan ke depan** menggunakan data bulanan April 2016 – November 2026. Dua pendekatan dibandingkan, yaitu ARIMA dan Ridge Regression, dengan metode Naive (kurs bulan depan sama dengan bulan ini) sebagai pembanding dasar.

**Temuan utama:** Ridge Regression yang hanya memakai riwayat kurs memberikan kesalahan terkecil. Penambahan suku bunga The Fed, BI-Rate, dan harga minyak Brent **tidak meningkatkan akurasi** pada data dan model ini.

## Dataset

| Data | File | Sumber |
|---|---|---|
| Kurs USD/IDR (rata-rata bulanan) | `CCUSMA02IDM618N.csv` | [FRED](https://fred.stlouisfed.org/series/CCUSMA02IDM618N) |
| Suku bunga The Fed (bulanan) | `FEDFUNDS.csv` | [FRED](https://fred.stlouisfed.org/series/FEDFUNDS) |
| Harga minyak Brent (bulanan) | `MCOILBRENTEU.csv` | [FRED](https://fred.stlouisfed.org/series/MCOILBRENTEU) |
| BI-Rate (per pengumuman) | `BI-7Day-RR.xlsx` | [Bank Indonesia](https://www.bi.go.id/id/statistik/indikator/bi-rate.aspx) |

Periode dimulai April 2016 mengikuti ketersediaan data BI 7-Day Reverse Repo Rate.

## Metodologi

1. **Penggabungan data:** BI-Rate diubah menjadi data bulanan (memakai pengumuman terakhir tiap bulan), lalu digabung dengan tiga data lainnya.
2. **EDA:** tren, distribusi, volatilitas, serta korelasi nilai asli dan perubahan bulanan.
3. **Feature engineering:**
   - Riwayat kurs: perubahan bulan ini, perubahan bulan lalu, dan jarak dari rata-rata 3 bulan.
   - Ekonomi: selisih BI-Rate dan The Fed, perubahan BI-Rate, perubahan The Fed, dan perubahan harga Brent.
4. **Pembagian data kronologis:** 90 baris latih (target Juli 2016 – Desember 2023) dan 35 baris uji (target Januari 2024 – November 2026).
5. **Pemodelan:** order ARIMA dipilih dengan AIC dan `alpha` Ridge dipilih dengan `TimeSeriesSplit`, keduanya hanya pada data latih.
6. **Evaluasi walk-forward:** model dilatih ulang setiap bulan memakai data yang sudah tersedia saat itu.

Model Ridge memprediksi **perubahan** kurs, kemudian hasilnya ditambahkan ke kurs bulan berjalan.

## Hasil pada Data Uji

| Model | MAE (Rp) | RMSE (Rp) | MAPE | Akurasi arah |
|---|---|---|---|---|
| **Ridge (riwayat kurs)** | **153,9** | **195,7** | **0,93%** | 68,6% |
| Ridge (kurs + ekonomi) | 156,6 | 200,5 | 0,95% | 77,1% |
| Naive | 176,3 | 217,5 | 1,06% | – |
| ARIMA(0,1,2) | 181,2 | 223,5 | 1,09% | 40,0% |

Catatan untuk membaca hasil:

- Keunggulan Ridge atas Naive masih berupa indikasi karena data uji hanya 35 bulan.
- Selalu menebak "naik" sudah menghasilkan akurasi arah 74,3% pada periode uji. Ridge (kurs + ekonomi) hanya menangkap 1 dari 9 bulan turun.

## Cara Menjalankan

**Google Colab:** klik tombol *Open In Colab* di atas, lalu pilih **Runtime → Run all**.

**Lokal:**

```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels scipy openpyxl jupyter
jupyter notebook Prediksi_Kurs_USD_IDR.ipynb
```

## Struktur Repository

```
.
├── Datasets/
│   ├── BI-7Day-RR.xlsx
│   ├── CCUSMA02IDM618N.csv
│   ├── FEDFUNDS.csv
│   └── MCOILBRENTEU.csv
├── Prediksi_Kurs_USD_IDR.ipynb
└── README.md
```

## Keterbatasan

- Jumlah data sedikit (125 baris siap model).
- Kurs yang dipakai adalah rata-rata bulanan, sehingga hasilnya belum tentu berlaku untuk kurs harian atau akhir bulan.
- Hanya tiga indikator ekonomi. Inflasi, cadangan devisa, arus modal, dan sentimen berita tidak disertakan.
- Sebagian besar kurs pada periode uji berada di atas rentang data latih.

> Proyek ini dibuat untuk keperluan akademik dan **bukan saran keuangan**.

## Penulis

**Ridho Darmawan** (101032400004)
S1 Teknik Komputer, Telkom University
