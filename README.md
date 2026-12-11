# Pemodelan Pengaruh Pola Belajar, Durasi Tidur, dan Gaya Hidup terhadap Indeks Prestasi Kumulatif (IPK) Mahasiswa Menggunakan Graph Attention Network (GAT)

## Deskripsi Proyek

Proyek ini bertujuan untuk memprediksi Indeks Prestasi Kumulatif (IPK) atau *Grade Point Average* (GPA) mahasiswa berdasarkan pola belajar dan gaya hidup sehari-hari menggunakan **Graph Attention Network (GAT)** dalam skema **node regression**.

Mahasiswa direpresentasikan sebagai node dalam *lifestyle similarity graph*, sedangkan edge merepresentasikan kemiripan pola belajar dan gaya hidup antar-mahasiswa. Struktur graf dibangun menggunakan metode **K-Nearest Neighbors (KNN) dengan k = 7**, melalui dua pendekatan pengukuran, yaitu **Cosine Similarity** dan **Euclidean Distance**. Graf yang terbentuk digunakan oleh GAT untuk melakukan *message passing* dan memprediksi GPA mahasiswa dengan mempertimbangkan fitur node serta informasi dari node-node tetangganya.

Penelitian ini juga mengeksplorasi pengaruh desain arsitektur GAT, khususnya mekanisme penggabungan multi-head attention (*concatenation* dan *average*) serta agregasi representasi antar-layer (*layer pooling* dan tanpa *layer pooling*), terhadap performa prediksi.

## Dataset

Dataset yang digunakan adalah **Student Lifestyle Dataset** yang diperoleh dari Kaggle.

- **Sumber:** [Student Lifestyle Dataset](https://www.kaggle.com/datasets/steve1215rogg/student-lifestyle-dataset/data)
- **Nama file:** `student_lifestyle_dataset.csv`
- **Jumlah data:** 2.000 mahasiswa
- **Jumlah fitur input model:** 8 fitur
- **Target prediksi:** `GPA`

Dataset mencakup informasi durasi belajar, aktivitas ekstrakurikuler, durasi tidur, aktivitas sosial, aktivitas fisik, dan tingkat stres mahasiswa.

### Fitur Node

Setiap node mahasiswa direpresentasikan oleh 8 fitur input:

- `Study_Hours_Per_Day`
- `Extracurricular_Hours_Per_Day`
- `Sleep_Hours_Per_Day`
- `Social_Hours_Per_Day`
- `Physical_Activity_Hours_Per_Day`
- `Stress_Level_High`
- `Stress_Level_Low`
- `Stress_Level_Moderate`

Lima fitur numerik distandardisasi menggunakan `StandardScaler`, sedangkan `Stress_Level` diubah menjadi tiga fitur melalui *One-Hot Encoding*.

- `Student_ID` digunakan sebagai identitas node, bukan fitur input model.
- `GPA` digunakan sebagai target prediksi, bukan fitur input maupun dasar konstruksi graf.

## Metode

Tahapan utama dalam penelitian ini meliputi:

1. **Data Preprocessing** — Memeriksa data dan mempersiapkan fitur node melalui standardisasi fitur numerik dan *One-Hot Encoding* untuk `Stress_Level`.
2. **Graph Construction** — Membangun graf kemiripan gaya hidup menggunakan KNN (`k = 7`) dengan dua pendekatan, yaitu Cosine Similarity dan Euclidean Distance. Graf dibuat simetris sebagai graf tidak berarah, lalu direpresentasikan secara dua arah untuk kebutuhan *message passing*.
3. **Exploratory Network Analysis (ENA)** — Menganalisis struktur graf melalui jumlah node dan edge, density dan sparsity, statistik serta distribusi degree node, degree centrality, connected components, isolated nodes, dan visualisasi struktur graf pada sampel 100 node yang dipilih menggunakan BFS dari komponen terbesar.
4. **Model Development** — Mengimplementasikan GAT untuk tugas node regression dengan multi-head attention, residual connection, dan layer normalization.
5. **Architecture Experiments** — Membandingkan variasi metrik graf (Cosine Similarity dan Euclidean Distance), penggabungan multi-head attention (*concatenation* dan *average*), serta penggunaan *layer pooling* dan tanpa *layer pooling*.
6. **Model Evaluation** — Mengevaluasi performa model menggunakan MSE, RMSE, MAE, dan R² Score. Pemilihan konfigurasi model dilakukan berdasarkan performa data validasi, kemudian performa konfigurasi terpilih dievaluasi pada data test.
7. **Attention Analysis** — Menelusuri *attention weights* pada model untuk mengamati pola hubungan antar-node yang memperoleh bobot perhatian lebih tinggi.

## Eksperimen dan Baseline

Baseline penelitian menggunakan konfigurasi awal GAT (**Exp-1**):

- **Graph metric:** Cosine Similarity
- **KNN:** `k = 7`
- **Multi-head attention merge:** Concatenation
- **Layer pooling:** Tidak digunakan

Konfigurasi baseline tersebut dibandingkan dengan variasi eksperimen GAT lainnya. Perbandingan ini bertujuan mengevaluasi pengaruh konstruksi graf dan pilihan arsitektur terhadap hasil prediksi. Baseline ini merupakan **baseline antar-konfigurasi GAT**, bukan model pembanding non-graf seperti Linear Regression atau Random Forest.

## Hasil Kemajuan

Berdasarkan laporan kemajuan proyek, hasil yang tercatat adalah:

| Konfigurasi | Test MSE | Test RMSE | Test MAE | Test R² |
|---|---:|---:|---:|---:|
| Baseline (Exp-1: Cosine, Concat, tanpa Layer Pooling) | 0.0362 | 0.1904 | 0.1550 | 0.5730 |
| Model terbaik yang dilaporkan (Exp-6: Euclidean, Concat, dengan Layer Pooling) | 0.0360 | 0.1898 | 0.1535 | 0.5756 |

Hasil tersebut merupakan hasil kemajuan yang tercantum pada laporan proyek dan dapat diperbarui apabila eksperimen atau evaluasi lanjutan menghasilkan temuan baru.

## Informasi Akademik

- **Program Studi:** S1 Sains Data
- **Fakultas:** Matematika dan Ilmu Pengetahuan Alam
- **Universitas:** Universitas Negeri Surabaya
- **Mata Kuliah:** Graf Sains Data

Proyek ini dikembangkan sebagai bagian dari tugas proyek mata kuliah Graf Sains Data di Universitas Negeri Surabaya.
