# 🫀 Sistem Prediksi Risiko Penyakit Jantung (Heart Disease Detection)
**Capstone Project - Kecerdasan Buatan (Machine Learning)** **Tahun Akademik 2025/2026**

---

## 👥 Profil Kelompok 6
- **Dea Ananda**
- **Haikal Jibran Al-Ghiffary**
- **Kevin Satria Pratama**

---

## 📋 Deskripsi & Tugas Proyek
Proyek ini berfokus pada sub-topik **Machine Learning** dengan studi kasus **Klasifikasi Risiko Penyakit Jantung**. Tugas utama kami adalah membangun sebuah sistem klasifikasi biner (*Binary Classification*) yang mampu menentukan apakah seorang pasien masuk ke dalam kategori:
1. **Berisiko (Target 1)**: Pasien menunjukkan indikasi medis adanya penyakit jantung.
2. **Tidak Berisiko (Target 0)**: Pasien tidak menunjukkan indikasi medis penyakit jantung.

Sistem ini dirancang untuk membantu tenaga medis melakukan skrining awal yang cepat dan akurat berdasarkan rekam medis pasien.

### 🩸 Fitur Medis (Input Data)
Model dilatih menggunakan 13 fitur klinis utama dari **Heart Disease UCI Dataset** sebagai dasar pengambilan keputusan:
- **Karakteristik Pasien**: Usia (`age`) dan Jenis Kelamin (`sex`).
- **Gejala Klinis**: Tipe nyeri dada (`cp`), tekanan darah saat istirahat (`trestbps`), dan kadar kolesterol serum (`chol`).
- **Data Fisiologis**: Kadar gula darah puasa (`fbs`), hasil elektrokardiogram istirahat (`restecg`), dan detak jantung maksimum (`thalach`).
- **Indikator Fisik & Tes**: Angina akibat olahraga (`exang`), depresi ST/Oldpeak (`oldpeak`), kemiringan segmen ST (`slope`), jumlah pembuluh darah utama (`ca`), dan jenis Thalassemia (`thal`).

---

## 🔬 Metodologi (Pipeline Machine Learning)
Kami menerapkan langkah-langkah *end-to-end* berikut:

1. **Eksplorasi Data (EDA)**: Melakukan pengecekan kualitas data (tidak ada *missing values*), menangani 1 baris data duplikat, dan menganalisis korelasi antar fitur medis.
2. **Preprocessing**:
   - **Feature Engineering**: Mengelompokkan usia pasien ke dalam kategori spesifik (Muda, Paruh Baya, Lansia) untuk melihat pola risiko berbasis usia.
   - **Data Splitting**: Membagi data menjadi 80% untuk pelatihan (*Training Set*) dan 20% untuk pengujian (*Testing Set*).
   - **Feature Scaling**: Menerapkan `StandardScaler` untuk menormalisasi skala data, terutama untuk mengoptimalkan kinerja algoritma Logistic Regression.
3. **Modeling**: Membandingkan dua algoritma berbeda:
   - **Logistic Regression**: Sebagai model *baseline* untuk melihat probabilitas linear.
   - **Decision Tree Classifier**: Untuk menangkap pola keputusan non-linear yang lebih kompleks di dalam riwayat medis pasien.

---

## 📈 Analisis Hasil & Evaluasi
Mengingat ukuran dataset yang kecil (303 pasien), evaluasi dilakukan secara komprehensif menggunakan matriks kebingungan (*Confusion Matrix*).

### Perbandingan Kinerja Model
| Metrik Evaluasi | Logistic Regression | Decision Tree Classifier |
| :--- | :---: | :---: |
| **Accuracy** | 78.69% | 80.33% |
| **Recall (Prioritas Medis)** | 87.88% | **96.97%** |
| **Precision** | 76.32% | 74.42% |
| **F1-Score** | 81.69% | 84.21% |

### 🎯 Mengapa Recall Menjadi Fokus Utama?
Dalam dunia medis, kegagalan mendeteksi pasien yang sebenarnya sakit (*False Negative*) jauh lebih berisiko dan berbahaya daripada salah menduga pasien sehat sebagai sakit (*False Positive*). Dengan skor **Recall 96.97%**, model **Decision Tree** dipilih sebagai model terbaik karena berhasil mendeteksi hampir seluruh pasien berisiko.

### 🔍 Analisis Kesalahan (Error Analysis)
Dari hasil evaluasi, *Logistic Regression* memunculkan 4 kasus *False Negative*. Analisis kami menunjukkan bahwa model linear ini cenderung gagal mendeteksi pasien yang tidak menunjukkan gejala nyeri dada yang parah (`cp=0`), meskipun indikator lain seperti kolesterol sangat tinggi. Keterbatasan ini berhasil diatasi oleh *Decision Tree Classifier* yang mampu membuat cabang keputusan berlapis sehingga hanya menghasilkan 1 kasus *False Negative*.

---

## 📁 Struktur Direktori
- `heart.csv`: Dataset primer.
- `notebook_kelompok6.ipynb`: Kode sumber lengkap (EDA, Preprocessing, Modeling, Evaluasi).
- `README.md`: Dokumentasi teknis repositori.

---

## 🛠️ Instalasi & Penggunaan
1. Pastikan Python 3.x terinstal.
2. Instal pustaka pendukung dengan menjalankan perintah berikut di terminal:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn
