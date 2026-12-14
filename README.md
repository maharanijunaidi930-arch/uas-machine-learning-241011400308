# Tugas UAS Machine Learning

**Identitas Mahasiswa:**
- **Nama:** Maharani Putri Junaidi
- **NIM:** 241011400308
- **Kelas:** Reg C (05TPE005)
- **Mata Kuliah:** Machine Learning

## Ringkasan Hasil Pengerjaan

Notebook ini berisi implementasi manual (menggunakan NumPy) untuk algoritma K-Means Clustering, Principal Component Analysis (PCA), dan Q-Learning (Reinforcement Learning) tanpa menggunakan library instan seperti `scikit-learn` untuk pemodelan.

### Bagian A – K-Means Clustering (Data Kopi)
- **Jumlah Cluster (K) Terpilih:** 3
- **Metode Pemilihan K:** Elbow Method dan Silhouette Score.
- **Silhouette Score Terbaik:** 0.55
- **Kesimpulan:** Pelanggan terbagi menjadi 3 segmen (Harian Hemat, Premium Setia, dan Jarang). Data perlu di-*scaling* karena perbedaan skala yang jauh antara Kunjungan dan Belanja.

### Bagian B – PCA + K-Means (Data Smartphone)
- **Explained Variance Ratio (2 Komponen):** PC1 (44.5%) dan PC2 (34.4%). Total informasi yang disimpan ~78.9%.
- **Jumlah Komponen untuk 80% Informasi:** 4 Komponen.
- **Interpretasi PC1 & PC2:** PC1 merepresentasikan "Tingkat Kecanggihan" (Harga, RAM, Storage) dan PC2 merepresentasikan "Ukuran Fisik/Dayatahan" (Baterai, Berat, Layar).
- **Kesimpulan:** PCA berhasil mereduksi 7 fitur menjadi 2 dimensi. K-Means pada PCA menghasilkan segmen HP yang mirip dengan K-Means pada 7 fitur asli.

### Bagian C – Q-Learning (Maze/Labirin)
- **Hyperparameter:** Alpha=0.1, Gamma=0.9, Epsilon=1.0 (Decay=0.99), 500 Episode.
- **Jalur yang Dipelajari (Reward Lumpur = -10):** Robot memilih **memutar** dan menghindari lumpur untuk mencapai Goal.
- **Jumlah Langkah Jalur Optimal:** 10 langkah
- **Total Reward Jalur Optimal:** +10
- **Kesimpulan:** Agent berhasil belajar menghindari lumpur berkat *reward* penalti yang besar (-10). Eksperimen hyperparameter membuktikan bahwa Alpha yang terlalu kecil dan Epsilon Decay yang terlalu lambat membuat proses belajar menjadi tidak efisien.

### Bagian D – Pemahaman Konsep
- Penjelasan teoretis mengenai perbedaan *supervised, unsupervised,* dan *reinforcement learning*, sensitivitas *inertia*, *exploration vs exploitation*, serta pengaruh desain *reward* telah dijawab di dalam *notebook*.

### Bonus – Perbandingan dengan Scikit-Learn
- Implementasi manual (NumPy) menghasilkan nilai **Inertia** dan **Silhouette Score** yang sangat mirip dengan `scikit-learn`. Perbedaan tipis yang ada disebabkan oleh perbedaan inisialisasi awal (K-Means++ pada sklearn) dan arah *eigenvector* pada PCA.