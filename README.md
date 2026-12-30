# PROJEK-KELOMPOK-
Analisis Segmentasi Pelanggan Retail Menggunakan RFM dan K-Means Clustering
Kelompok 1
Anggota Kelompok:
1. Fearda Agnessiya Putri Dardiri
2. Lufita Setiati
3. Nayla Nurul Faizah 
Deskripsi Proyek
Proyek ini bertujuan melakukan segmentasi pelanggan pada data transaksi retail berdasarkan perilaku pembelian. Segmentasi dilakukan untuk membantu memahami karakteristik pelanggan dan memberikan dasar dalam menyusun strategi pemasaran yang lebih terarah.

Analisis menggunakan pendekatan RFM (Recency, Frequency, Monetary) yang dikembangkan dengan beberapa fitur perilaku pelanggan lainnya, kemudian pelanggan dikelompokkan menggunakan algoritma K-Means Clustering.
Tujuan
- Mengelompokkan pelanggan berdasarkan pola dan perilaku pembelian.
- Mengidentifikasi karakteristik dari setiap kelompok pelanggan.
- Mengetahui perbedaan tingkat aktivitas, frekuensi transaksi, dan nilai pembelian pelanggan.
- Menyusun rekomendasi strategi pemasaran berdasarkan karakteristik setiap cluster.
Dataset
Notebook membaca dataset transaksi dari file data.csv yang disimpan di Google Drive.

Beberapa kolom yang digunakan dalam analisis antara lain:
Kolom	Keterangan
InvoiceNo	Nomor transaksi
StockCode	Kode produk
Description	Deskripsi produk
Quantity	Jumlah produk dalam transaksi
InvoiceDate	Tanggal transaksi
UnitPrice	Harga satuan produk
CustomerID	Identitas pelanggan
Country	Negara pelanggan
Kolom TotalPrice dibuat dengan perhitungan Quantity × UnitPrice.
Catatan: File dataset tidak disertakan dalam repository ini. Siapkan data.csv secara terpisah dan sesuaikan lokasi pembacaannya pada notebook.

Metode dan Tahapan Analisis
1. Business Understanding
Mengidentifikasi kebutuhan segmentasi pelanggan untuk mendukung pemasaran yang lebih terarah dan meningkatkan retensi pelanggan.
2. Data Mining
Memuat dan memahami data transaksi melalui pemeriksaan struktur data, lima baris pertama, informasi kolom, serta statistik deskriptif.
3. Data Cleaning
Tahap pembersihan data meliputi:
- Menghitung nilai transaksi pada kolom TotalPrice.
- Menghapus baris dengan CustomerID kosong.
- Menghapus data duplikat.
- Menghapus transaksi dengan Quantity atau UnitPrice bernilai nol maupun negatif.
- Memeriksa ringkasan jumlah data sebelum dan sesudah pembersihan.
4. Data Exploration
Melakukan eksplorasi data, antara lain:
- Analisis pendapatan berdasarkan negara.
- Analisis lima negara dengan pendapatan tertinggi.
- Analisis produk pada negara dengan pendapatan tertinggi.
- Analisis statistik deskriptif dan korelasi.
- Visualisasi tren transaksi dan pendapatan bulanan.
5. Feature Engineering
Membentuk fitur perilaku pelanggan berdasarkan CustomerID, yaitu:
- Recency: jumlah hari sejak transaksi terakhir pelanggan.
- Purchase Frequency: jumlah transaksi unik pelanggan.
- Total Spending: total nilai pembelian pelanggan.
- Tenure: rentang waktu antara transaksi pertama dan terakhir pelanggan.
- Average Ticket Size: rata-rata nilai transaksi.
- Average Basket Size: rata-rata jumlah item per transaksi.
- Product Diversity: jumlah jenis produk berbeda yang dibeli.
6. Preprocessing
Melakukan penanganan outlier menggunakan metode IQR dengan pembatasan nilai (capping), standardisasi fitur, dan reduksi dimensi menggunakan Principal Component Analysis (PCA). PCA diterapkan dengan mempertahankan total variansi yang dijelaskan sebesar minimal 95%.
7. Modeling
Menggunakan algoritma K-Means Clustering untuk mengelompokkan pelanggan. Elbow Method dan Silhouette Score digunakan sebagai bahan evaluasi jumlah cluster. Pada notebook, model akhir ditetapkan menggunakan 4 cluster.
8. Visualisasi dan Analisis Cluster
Hasil clustering dianalisis melalui:
- Visualisasi sebaran cluster pada ruang PCA.
- Tabel kontribusi fitur terhadap principal components.
- Profil rata-rata karakteristik setiap cluster.
- Radar chart profil cluster.
- Distribusi jumlah pelanggan pada setiap cluster.
- Boxplot perbandingan fitur antar-cluster.
9. Interpretasi dan Rekomendasi
Setiap cluster diinterpretasikan berdasarkan karakteristik perilaku pelanggan. Notebook juga menghasilkan rekomendasi strategi pemasaran, seperti program loyalitas, cross-selling, kampanye win-back, onboarding pelanggan baru, dan peningkatan engagement.
Tools dan Library
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
Algoritma dan teknik yang digunakan:
- RFM dan fitur perilaku pelanggan
- Interquartile Range (IQR) untuk penanganan outlier
- StandardScaler
- Principal Component Analysis (PCA)
- K-Means Clustering
- Elbow Method
- Silhouette Score
Cara Menjalankan
1. Buka notebook PEOJEK_KELOMPOK_1.ipynb melalui Google Colab.
2. Siapkan file dataset data.csv di Google Drive.
3. Sesuaikan path pada bagian pembacaan dataset agar mengarah ke lokasi data.csv milik Anda.
4. Jalankan setiap cell notebook secara berurutan.
5. Periksa hasil pembersihan data, eksplorasi, pemodelan, visualisasi, dan interpretasi cluster.
Hasil yang Diharapkan
Proyek menghasilkan empat kelompok pelanggan berdasarkan kemiripan perilaku pembelian. Setiap kelompok dianalisis untuk memahami tingkat kebaruan transaksi, frekuensi pembelian, total pengeluaran, serta karakteristik transaksi lainnya. Hasil segmentasi dapat digunakan sebagai dasar penyusunan strategi pemasaran yang lebih sesuai dengan karakteristik pelanggan.

Catatan: Jumlah cluster akhir pada notebook ditetapkan sebanyak empat. Interpretasi dan nama segmen perlu dibaca berdasarkan hasil profil cluster yang diperoleh saat notebook dijalankan.
Struktur Repository
PROJECT-KELOMPOK-1/
├── PEOJEK_KELOMPOK_1.ipynb
└── README.md
