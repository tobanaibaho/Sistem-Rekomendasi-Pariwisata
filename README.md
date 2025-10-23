<<<<<<< HEAD
# 🏨 Sistem Rekomendasi Hotel Bali — Content-Based Filtering
![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)  
![Python](https://img.shields.io/badge/Python-3.9%2B-green.svg)  
![Streamlit](https://img.shields.io/badge/Framework-Streamlit-red.svg)

Proyek ini adalah **Sistem Rekomendasi Hotel** berbasis **Content-Based Filtering** menggunakan *Natural Language Processing (NLP)* dan *Machine Learning*.  
Aplikasi ini dikembangkan dengan **Streamlit** sebagai antarmuka interaktif dan memanfaatkan data ulasan hotel untuk memberikan rekomendasi hotel serupa di wilayah Bali.

---

## 📌 Deskripsi Proyek

Sistem ini memanfaatkan **ulasan pengguna (user reviews)** untuk mencari kemiripan antar hotel.  
Dengan teknik **TF-IDF Vectorization** dan **Cosine Similarity**, sistem dapat menilai seberapa mirip dua hotel berdasarkan teks ulasan mereka.  
Selain itu, dilakukan **Clustering (K-Means)** untuk mengelompokkan hasil rekomendasi agar pengguna lebih mudah memahami pola kemiripan hotel.

---

## 🚀 Fitur Utama

- 🧠 **Content-Based Filtering**  
  Menggunakan TF-IDF dan Cosine Similarity untuk merekomendasikan hotel berdasarkan kesamaan konten ulasan.

- 🔠 **Preprocessing Bahasa Indonesia**  
  Menggunakan *Sastrawi* untuk stemming dan stopword removal.

- 📊 **Visualisasi Interaktif**  
  Menggunakan *Streamlit* dan *Plotly* untuk menampilkan hasil rekomendasi dan grafik *Elbow Method* secara dinamis.

- 📈 **Clustering Rekomendasi**  
  Mengelompokkan hasil rekomendasi berdasarkan tingkat kemiripan dengan metode *K-Means*.

---

## 🧩 Arsitektur dan Teknologi

| Komponen | Deskripsi |
|-----------|------------|
| **Bahasa Pemrograman** | Python 3.x |
| **Framework UI** | Streamlit |
| **Machine Learning Library** | scikit-learn |
| **Deep Learning (Optional)** | TensorFlow, Keras |
| **Text Processing** | Sastrawi (Stemming, Stopword Removal) |
| **Visualisasi** | Matplotlib, Seaborn, Plotly |

---

## 🧠 Cara Kerja Singkat

### Preprocessing Ulasan

Mengubah teks menjadi huruf kecil

Melakukan stemming dan menghapus stopwords

### TF-IDF Vectorization

Mengubah teks menjadi representasi numerik berbasis frekuensi kata

### Cosine Similarity

Mengukur tingkat kemiripan antar hotel berdasarkan vektor ulasan

### Content-Based Recommendation

Menampilkan daftar hotel dengan skor kemiripan tertinggi

### K-Means Clustering

Mengelompokkan hasil rekomendasi untuk analisis tambahan

---
=======
# Sistem-Rekomendasi-Pariwisata
>>>>>>> a9edfdab58da538ec0b1f3cd68ddb0f26ea1c426
