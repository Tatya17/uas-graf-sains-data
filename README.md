# Pemodelan Pengaruh Pola Belajar, Durasi Tidur, dan Gaya Hidup terhadap Indeks Prestasi Kumulatif (IPK) Mahasiswa Menggunakan Graph Attention Network (GAT)

## Deskripsi Proyek

Proyek ini bertujuan untuk memprediksi Indeks Prestasi Kumulatif (IPK) atau Grade Point Average (GPA) mahasiswa berdasarkan pola belajar dan gaya hidup sehari-hari menggunakan metode **Graph Attention Network (GAT)**.

Penelitian ini merepresentasikan mahasiswa dalam bentuk graf berdasarkan kemiripan pola gaya hidup (*lifestyle similarity graph*). Hubungan antar-mahasiswa dibangun menggunakan **Cosine Similarity** dan **K-Nearest Neighbors (KNN)**. Selanjutnya, Graph Attention Network digunakan untuk mempelajari hubungan antar-node dan menghasilkan prediksi nilai GPA mahasiswa.

## Dataset

Dataset yang digunakan adalah **Student Lifestyle Dataset** yang diperoleh dari Kaggle.

- **Sumber:** [Student Lifestyle Dataset](https://www.kaggle.com/datasets/steve1215rogg/student-lifestyle-dataset/data)
- **Jumlah data:** 2.000 mahasiswa
- **Format:** CSV
- **Target prediksi:** GPA

Dataset mencakup informasi mengenai durasi belajar, aktivitas ekstrakurikuler, durasi tidur, aktivitas sosial, aktivitas fisik, dan tingkat stres mahasiswa.

## Metode

Tahapan utama dalam penelitian ini meliputi:

1. **Data Preprocessing** – Membersihkan dan mempersiapkan data serta melakukan transformasi fitur.
2. **Graph Construction** – Membentuk graf kemiripan antar-mahasiswa menggunakan Cosine Similarity dan KNN (`k = 5`).
3. **Model Development** – Mengimplementasikan Graph Attention Network (GAT) untuk memprediksi GPA mahasiswa.
4. **Model Evaluation** – Mengevaluasi performa model menggunakan metrik RMSE, MAE, dan R² Score serta membandingkannya dengan metode lain.


## Informasi Akademik

- **Program Studi:** S1 Sains Data
- **Fakultas:** Matematika dan Ilmu Pengetahuan Alam
- **Universitas:** Universitas Negeri Surabaya
- **Mata Kuliah:** Graf Sains Data

---

*Proyek ini dikembangkan sebagai bagian dari tugas akhir semester mata kuliah Graf Sains Data, Universitas Negeri Surabaya.*
