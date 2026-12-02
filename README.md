# Prediksi Kekuatan Tekan Beton dengan Regresi Linear Berganda

## Deskripsi Proyek
Proyek ini bertujuan untuk memprediksi kekuatan tekan beton (*Concrete Compressive Strength*) menggunakan metode **Multiple Linear Regression (Regresi Linear Berganda)**.

Analisis dilakukan dengan memanfaatkan beberapa komposisi material penyusun beton serta umur beton untuk mengetahui pengaruhnya terhadap kekuatan tekan beton.

## Dataset
Dataset yang digunakan adalah **Concrete Compressive Strength** yang bersumber dari UCI Machine Learning Repository (Yeh, 1998).

Dataset ini berisi informasi mengenai komposisi material beton dan kekuatan tekan yang dihasilkan.

## Tujuan Analisis
- Memahami karakteristik dan pola data melalui Exploratory Data Analysis (EDA).
- Melakukan preprocessing untuk mempersiapkan data.
- Membangun model prediksi menggunakan Regresi Linear Berganda.
- Membandingkan model dengan variabel umur asli dan transformasi log(age).
- Mengevaluasi performa model dan melakukan validasi silang.

## Tahapan Pengerjaan
1. Persiapan dan pemuatan data.
2. Inspeksi awal.
3. Pemeriksaan dan penghapusan data duplikat.
4. Exploratory Data Analysis (EDA).
5. Preprocessing (outlier dan transformasi log(age)).
6. Pembagian data latih dan data uji.
7. Pemeriksaan multikolinearitas menggunakan Variance Inflation Factor (VIF).
8. Pemodelan regresi linear dengan variabel asli.
9. Pemodelan regresi linear dengan transformasi log(age).
10. Evaluasi model dan diagnostik residual.
11. Validasi silang 5-fold.
12. Penyajian hasil analisis.

## Tools & Libraries
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels

## Metode
**Multiple Linear Regression**

Evaluasi model dilakukan menggunakan metrik:
- R² (Coefficient of Determination)
- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)

## Hasil dan Kesimpulan
Bagian ini akan dilengkapi dengan hasil evaluasi model, perbandingan performa kedua model, serta kesimpulan berdasarkan hasil analisis.

## Author
Dewangga

---

*This project is part of my learning journey in data analytics and machine learning.*
