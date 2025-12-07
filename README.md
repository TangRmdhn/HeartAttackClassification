# 🫀 Heart Attack Classification

Proyek ini bertujuan untuk membangun model Machine Learning yang dapat memprediksi risiko penyakit jantung (*Heart Failure*) berdasarkan data klinis pasien. Proyek ini mencakup tahapan analisis data eksploratif (EDA), pemrosesan data, pelatihan model, dan evaluasi performa.

## 📊 Tentang Dataset

Dataset yang digunakan adalah **Heart Failure Prediction Dataset** yang menggabungkan 5 dataset jantung terpisah menjadi satu (Cleveland, Hungarian, Switzerland, Long Beach VA, dan Stalog).

**Sumber:** [Kaggle - Heart Failure Prediction Dataset](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction)

### Atribut Data:
* **Age:** Umur pasien.
* **Sex:** Jenis kelamin (M/F).
* **ChestPainType:** Tipe nyeri dada (TA, ATA, NAP, ASY).
* **RestingBP:** Tekanan darah saat istirahat (mm Hg).
* **Cholesterol:** Serum kolesterol (mm/dl).
* **FastingBS:** Gula darah puasa (1 jika > 120 mg/dl, 0 sebaliknya).
* **RestingECG:** Hasil elektrokardiogram (Normal, ST, LVH).
* **MaxHR:** Detak jantung maksimum.
* **ExerciseAngina:** Angina yang diinduksi olahraga (Y/N).
* **Oldpeak:** Depresi ST.
* **ST_Slope:** Kemiringan segmen ST (Up, Flat, Down).
* **HeartDisease:** Target (1: Penyakit Jantung, 0: Normal).

## 🛠️ Alur Kerja (Workflow)

1.  **Data Loading & EDA:**
    * Memeriksa distribusi target (seimbang/imbalance).
    * Analisis korelasi antar fitur numerik.
    * Visualisasi distribusi umur terhadap risiko penyakit.
2.  **Preprocessing:**
    * **One-Hot Encoding:** Mengubah fitur kategorikal (seperti `Sex`, `ChestPainType`, `ST_Slope`) menjadi format numerik.
    * **Scaling:** Normalisasi fitur numerik menggunakan `StandardScaler` (khusus untuk Logistic Regression).
3.  **Modeling:**
    * **Random Forest Classifier:** Model *ensemble* yang kuat terhadap data non-linear.
    * **Logistic Regression:** Model linear yang diuji dengan data yang sudah discaling.
4.  **Evaluation:** Menggunakan metrik Akurasi, Confusion Matrix, dan Classification Report.

## 📈 Hasil Evaluasi

Berikut perbandingan performa model pada data uji (Test Set):

| Model | Akurasi | Keterangan |
| :--- | :--- | :--- |
| **Logistic Regression** | **~88.5%** | Performansi sedikit lebih tinggi dengan *scaling*. |
| **Random Forest** | ~87.5% | Stabil dan kuat tanpa perlu *scaling* data. |

**Kesimpulan:** Kedua model memberikan hasil yang sangat baik dengan akurasi di atas 87%. Logistic Regression sedikit lebih unggul dalam eksperimen ini, namun Random Forest tetap menjadi pilihan yang solid karena kemampuannya menangani data kompleks tanpa banyak *preprocessing*.

## 🔮 Fitur Prediksi

Proyek ini menyertakan skrip untuk memprediksi data pasien baru secara *real-time*. Sistem akan otomatis menyesuaikan format input (seperti *dummy variables*) agar sesuai dengan format data pelatihan sebelum melakukan prediksi.

```python
# Contoh Output Prediksi
Prediksi Kelas: 0 (Sehat)
Probabilitas Risiko: 3.00%
```

💻 Cara Menjalankan
Instalasi Library

```Bash
pip install pandas numpy matplotlib seaborn scikit-learn kagglehub

```
Jalankan Notebook Buka file Heart_Attack_Classification.ipynb di Jupyter Notebook atau Google Colab dan jalankan seluruh sel.

Dibuat oleh Bintang Ramadhan sebagai bagian dari portofolio Data Science di bidang Kesehatan.
