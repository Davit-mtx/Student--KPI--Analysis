# Student Performance Analysis

Analisis faktor yang berkaitan dengan indeks performa siswa menggunakan Python dan Power BI.

![Dashboard analisis performa siswa](Images/Dashboard.png)

## Pertanyaan analisis

- Faktor mana yang paling berkaitan dengan `performance_index`?
- Apakah peserta ekstrakurikuler memiliki performa yang berbeda?

## Temuan utama

| Temuan | Hasil |
|---|---|
| Nilai sebelumnya berkorelasi paling kuat | r = 0,91 |
| Jam belajar berkorelasi sedang | r = 0,37 |
| Jam tidur dan latihan soal berkorelasi sangat lemah | r = 0,05 dan 0,04 |
| Peserta ekstrakurikuler unggul tipis | 55,68 vs 54,75 (+0,93 poin) |
| Uji Welch t-test ekstrakurikuler | t = 2,41; p = 0,016 |

Perbedaan antar kelompok ekstrakurikuler signifikan secara statistik, tetapi kecil secara praktis. Nilai sebelumnya dan jam belajar jauh lebih erat kaitannya dengan performa dibanding ekstrakurikuler.

## Data

Data berasal dari dataset **sintetis** [Student Performance (Multiple Linear Regression)](https://www.kaggle.com/datasets/nikhil7280/student-performance-multiple-linear-regression) di Kaggle, dalam versi yang memuat `student_id` dan nilai kosong.

| Kolom | Keterangan |
|---|---|
| `student_id` | ID siswa |
| `hours_studied` | Jam belajar |
| `previous_score` | Nilai sebelumnya |
| `extracurricular_activities` | Ikut ekstrakurikuler (Yes/No) |
| `sleep_hours` | Jam tidur |
| `sample_question` | Jumlah latihan soal |
| `performance_index` | Indeks performa (target) |

## Tahapan

1. **Data understanding:** data mentah berisi 10.007 baris dan 7 kolom.
2. **Data cleaning:** baris tanpa `performance_index` dihapus; `previous_score` yang kosong diisi dengan KNN Imputer (k = 5). Hasil: 9.958 baris.
3. **Pemeriksaan kualitas:** duplikasi baris, konsistensi kategori, dan outlier.
4. **Exploratory data analysis:** distribusi, scatter plot, matriks korelasi, dan boxplot.
5. **Uji hipotesis:** Welch t-test.
6. **Visualisasi:** dashboard interaktif di Power BI.

![Matriks korelasi](Images/Heatmap%20correlation.png)

## Isi dashboard

- KPI: rata-rata indeks performa (55,21), jumlah ID siswa unik (9.951), siswa dengan indeks > 75 (1.705), dan rata-rata jam belajar kelompok tersebut (6,75).
- Filter: ekstrakurikuler dan jam belajar.
- Visual: nilai sebelumnya, jam belajar, serta partisipasi dan performa ekstrakurikuler.

## Struktur folder

```
Dashboard/         file Power BI
Data/Raw/          data mentah
Data/Processed/    data hasil cleaning
Images/            screenshot dashboard dan heatmap
Notebook/          analisis Python
```

## Cara menjalankan

```bash
pip install "pandas<3" matplotlib seaborn scipy scikit-learn jupyter
```

1. Buka `Notebook/main.ipynb`, lalu jalankan semua sel. Path data relatif terhadap folder `Notebook/`: data mentah dibaca dari `../Data/Raw/`, data bersih disimpan ke `../Data/Processed/`.
2. Buka file `.pbix` di folder `Dashboard/` dengan Power BI Desktop.

## Keterbatasan

- Data sintetis, sehingga temuan tidak mewakili siswa nyata.
- Korelasi tidak membuktikan hubungan sebab-akibat.

## Tools

Python (pandas, Matplotlib, Seaborn, SciPy, scikit-learn) dan Power BI.
