# 1. PENGANTAR

Hi! Akhirnya, perjuangan Anda bersama Diana dan Bilqis hampir selesai! Untuk mendapatkan sertifikat dan membuktikan pemahaman terhadap materi yang telah dipelajari dalam kelas ini, Anda perlu menyelesaikan proyek akhir ini.   

Dengan bangga dan senang, kami mengucapkan selamat datang pada tahap submission akhir dari proyek machine learning! Di sini, Anda akan mengaplikasikan pengetahuan tentang supervised dan unsupervised learning secara bersamaan dalam sebuah proyek nyata.   

Pada proyek ini, Anda akan membangun model machine learning dengan pendekatan supervised dan unsupervised learning. Anda dapat memilih dari beberapa dataset tanpa label yang kami sediakan atau mencarinya sendiri sesuai dengan preferensi masing-masing.   

Langkah pertama adalah menerapkan teknik unsupervised learning, khususnya clustering, untuk menghasilkan label atau kelas pada dataset tersebut. Setelah mendapatkan label atau kelas dari proses clustering, Anda akan menggabungkan informasi ini dengan dataset asli.   

Dengan dataset yang telah dilengkapi dengan label atau kelas, Anda akan menerapkan metode supervised learning, yaitu klasifikasi, untuk mengembangkan model yang mampu memprediksi kelas berdasarkan fitur yang ada. Proyek ini dirancang untuk menilai kemampuan Anda dalam mengintegrasikan kedua metode tersebut dan memecahkan masalah yang relevan dengan teknik machine learning yang telah dipelajari.

# 2. 

Submission ini mencakup dua tahap utama, yaitu Clustering dan Klasifikasi, dengan kriteria serta urutan kerja sebagai berikut.

Catatan: Disarankan menggunakan scikit-learn versi 1.7.0 agar tidak terjadi conflict ketika pemeriksaan.   

Kriteria 1: Memuat Dataset dan Melakukan Exploratory Data Analysis (EDA)
Menampilkan dataset menggunakan function head().   

Menampilkan informasi dataset dengan info().   

Menampilkan statistik deskriptif dataset dengan menjalankan describe() untuk mendapatkan ringkasan data.   

Reject (0 pts)   

Tidak menampilkan dataset menggunakan function head().   

Tidak menampilkan informasi dataset dengan info().   

Tidak menampilkan statistik deskriptif dataset dengan menjalankan describe() untuk mendapatkan ringkasan data.   

Cell code tidak memiliki output pada kode yang seharusnya menampilkan output atau mengalami error.   

Basic (2 pts)   

Menampilkan dataset menggunakan function head().   

Menampilkan informasi dataset dengan info().   

Menampilkan statistik deskriptif dataset dengan menjalankan describe() untuk mendapatkan ringkasan data.   

Skilled (3 pts)   

Semua ketentuan pada Basic terpenuhi.   

Menampilkan matriks korelasi.   

Menampilkan histogram untuk semua kolom dalam dataset, baik itu bertipe numerik maupun kategorikal.   

Advanced (4 pts)   

Semua ketentuan pada Skilled terpenuhi.   

Visualisasi yang dilakukan tidak memiliki label yang overlap.   

Kriteria 2: Pembersihan dan Pra Pemrosesan Data
Mengecek dataset menggunakan isnull().sum() dan duplicated().sum().   

Menangani data yang hilang menggunakan dropna().   

Menghapus data duplikat menggunakan drop_duplicates().   

Melakukan drop pada kolom yang memiliki keterangan ID, Address, dan Date seperti TransactionID, AccountID, DeviceID, IPAddress, MerchantID, dan TransactionDate.   

Melakukan feature encoding menggunakan LabelEncoder() untuk fitur kategorikal.

Reject (0 pts)

Tidak mengecek dataset menggunakan isnull().sum() dan duplicated().sum().   

Tidak menangani data yang hilang menggunakan dropna().   

Tidak menghapus data duplikat menggunakan drop_duplicates().   

Melakukan drop pada kolom yang memiliki keterangan ID, Address, dan Date.   

Tidak melakukan feature encoding menggunakan LabelEncoder() untuk fitur kategorikal.   

Basic (2 pts)   

Mengecek dataset menggunakan isnull().sum() dan duplicated().sum().   

Menangani data yang hilang menggunakan dropna().   

Menghapus data duplikat menggunakan drop_duplicates().   

Melakukan drop pada kolom yang memiliki keterangan ID, Address, dan Date seperti TransactionID, AccountID, DeviceID, IPAddress, MerchantID, dan TransactionDate.   

Melakukan feature encoding menggunakan LabelEncoder() untuk fitur kategorikal.   

Skilled (3 pts)

Semua ketentuan pada kategori Basic terpenuhi.

Melakukan Handling Outlier menggunakan metode drop.

Melakukan feature scaling menggunakan StandardScaler() untuk fitur numerik.

Advanced (4 pts)

Semua ketentuan pada kategori Skilled terpenuhi.

Melakukan binning data berdasarkan kondisi rentang nilai pada fitur numerik, lakukan pada satu sampai dua fitur numerik. Silahkan lakukan encode hasil binning tersebut menggunakan LabelEncoder.   

Kriteria 3: Membangun Model Clustering
Menggunakan dataset yang sudah dilakukan preprocessing.   

Melakukan visualisasi Elbow Method untuk menentukan jumlah cluster terbaik menggunakan KElbowVisualizer().   

Menggunakan algoritma K-Means Clustering dengan sklearn.cluster.KMeans().   

Menjalankan cell code joblib.dump() dengan nama model_clustering agar reviewer dapat secara otomatis menilai evaluasi model anda.   

Reject (0 pts)   

Tidak menggunakan dataset yang sudah dilakukan preprocessing.   

Tidak melakukan visualisasi Elbow Method menggunakan KElbowVisualizer().   

Tidak menggunakan algoritma K-Means Clustering.   

Tidak menjalankan cell code joblib.dump() dengan nama model_clustering.   

Basic (2 pts)   

Melakukan visualisasi Elbow Method menggunakan KElbowVisualizer().   

Menggunakan algoritma K-Means Clustering.   

Menjalankan cell code joblib.dump() dengan nama model_clustering.

Skilled (3 pts)

Semua ketentuan pada kategori Basic terpenuhi.

Menghitung dan menampilkan nilai Silhouette Score.

Membuat visualisasi hasil clustering.

Advanced (4 pts)

Semua ketentuan pada kategori Skilled terpenuhi.

Membangun model menggunakan PCA.

Simpan model PCA sebagai perbandingan dengan menjalankan cell code ini: joblib.dump(model,"PCA_model_clustering.h5").   

Kriteria 4: Interpretasi Hasil Clustering
Menampilkan dan menuliskan analisis deskriptif minimal mean, min, atau max (sangat direkomendasikan menuliskan semuanya) untuk fitur numerik.   

Menjelaskan karakteristik tiap cluster berdasarkan hasil proses agregasi.   

Mengekspor data training dari proses preprocessing beserta data hasil clustering dan berikan nama untuk kolom tersebut yaitu Target.   

Reject (0 pts)   

Tidak menjelaskan karakteristik tiap cluster berdasarkan rentangnya.   

Tidak mengekspor data training dari proses preprocessing beserta data hasil clustering dan tidak mengatur nama untuk kolom tersebut yaitu Target.   

Basic (2 pts)   

Menampilkan dan menuliskan analisis deskriptif minimal mean, min, atau max (sangat direkomendasikan menuliskan semuanya) untuk fitur numerik.   

Menjelaskan karakteristik tiap cluster berdasarkan hasil proses agregasi.   

Mengekspor data training dari proses preprocessing beserta data hasil clustering dan berikan nama untuk kolom tersebut yaitu Target.   

Skilled (3 pts)   

Semua ketentuan pada kategori Basic terpenuhi.   

Mengembalikan data yang telah di encode dan scale dengan menggunakan metode inverse_transform().   

Menampilkan dan menuliskan analisis deskriptif pada kedua jenis fitur:

Numerik: minimal mean, min, atau max (sangat direkomendasikan menuliskan semuanya).   

Kategorikal: minimal salah satu (sangat direkomendasikan menuliskan semuanya).   

Menjelaskan karakteristik tiap cluster berdasarkan hasil proses agregasi.   

Advanced (4 pts)   

Semua ketentuan pada kategori Skilled terpenuhi.   

Mengintegrasikan kembali data yang telah di-inverse dengan hasil cluster (kolom target).   

Menyimpan data hasil inverse dan kolom Target ke dalam file data_clustering_inverse.csv.   

Kriteria 5: Membangun Model Klasifikasi
  
Menggunakan train_test_split() untuk melakukan pembagian dataset.

Membangun model dengan algoritma Decision Tree.   

Menjalankan cell code joblib.dump() dengan nama decision_tree_model.h5 agar reviewer dapat secara otomatis menilai evaluasi model anda.   

Rejected (0 pts)   

Tidak menggunakan penamaan terformat pada target dari dataset yaitu Target.   

Tidak menggunakan train_test_split() untuk melakukan pembagian dataset.   

Tidak membangun model dengan algoritma Decision Tree.   

Tidak menjalankan cell code joblib.dump() dengan nama decision_tree_model.h5.   

Basic (2 pts)   

Menggunakan penamaan terformat pada target dari dataset hasil clustering yaitu Target. (Apabila menerapkan kriteria advanced di kriteria 4, gunakan data_clustering_inverse.csv).   

Menggunakan train_test_split() untuk melakukan pembagian dataset.   

Membangun model dengan algoritma Decision Tree.   

Menjalankan cell code joblib.dump() dengan nama decision_tree_model.h5.   

Skilled (3 pts)   

Semua ketentuan pada kategori Basic terpenuhi.   

Mencoba setidaknya satu algoritma klasifikasi selain Decision Tree.   

Menampilkan hasil evaluasi akurasi, presisi, recall, dan F1-Score pada seluruh algoritma yang sudah dibuat.   

Menjalankan cell code joblib.dump() dengan nama explore_<Nama Algoritma>_classification.   

Advanced (4 Poin)   

Semua ketentuan pada kategori Skilled terpenuhi.   

Melakukan hyperparameter tuning pada salah satu model klasifikasi yang dibuat.   

Menjalankan cell code joblib.dump() dengan nama tuning_classification.

# 3. Tips And Trick

1. Tips untuk menyelesaikan Kriteria Wajib projek Clustering, berikut ini adalah urutan dalam pengerjaannya:

Mulai

Memproses Data (Memuat Dataset dan EDA)

Pembersihan Data (Menangani missing value dan duplikat)

Pra-Pemrosesan Data (Drop kolom yang tidak diperlukan dan Feature Encoding)

Menentukan Jumlah Cluster K (Menggunakan Elbow Method dengan KElbowVisualizer)

Menggunakan Nilai K dalam Membangun Model (K-Means Clustering)

Evaluasi Model (Menyimpan model dengan joblib.dump)

Inversi Feature (Opsional untuk analisis lebih mendalam)

Interpretasi Hasil (Analisis deskriptif dan ekspor data dengan kolom Target)

2. Kemudian untuk menyelesaikan Kriteria Wajib projek Klasifikasi, berikut ini adalah tips urutan dalam pengerjaannya:

Membagi Dataset (Menggunakan train_test_split)

Membangun Model Klasifikasi (Menggunakan algoritma Decision Tree)

Evaluasi dan Simpan Model (Menjalankan joblib.dump dengan nama decision_tree_model.h5)

# 4. Ketentuan Berkas

Beberapa poin ini perlu diperhatikan ketika mengirimkan berkas submission salah satunya menggunakan bahasa pemrograman Python. Lalu dokumen yang dikumpulkan adalah:

Notebook clustering dengan format .ipynb.
Template Clustering: [Clustering] Submission Akhir BMLP_Your Name.ipynb
Notebook klasifikasi dengan format .ipynb.
Template Klasifikasi: [Klasifikasi] Submission Akhir BMLP_Your Name.ipynb
Tiga model machine learning berformat .h5, sebuah filet hasil clustering dengan dua model sebagai dokumen model mandatory, yaitu model_clustering dan decision_tree_model. Kemudian satu model machine learning dengan nama best_model_classification sebagai opsional.
Mengirimkan pekerjaan Anda dalam 1 folder yang telah di-zip.
File .ipynb yang dikirim telah dijalankan terlebih dahulu sehingga output ada tanpa reviewer perlu menjalankan ulang notebook.
BMLP_Nama-siswa.zip
├── [Clustering]_Submission_Akhir_BMLP_Your_Name.ipynb
├── [Klasifikasi]_Submission_Akhir_BMLP_Your_Name.ipynb
├── model_clustering.h5
├── PCA_model_clustering.h5 (Opsional)
├── decision_tree_model.h5
├── explore_<Nama Algoritma>_classification.h5 (Opsional)
├── tuning_classification.h5 (Opsional)
├── data_clustering.csv
├── data_clustering_inverse.csv (Opsional)
Struktur atau urutan Code Cell Intruksi Wajib di setiap Notebook.

Notebook Clustering
# Import library
# Load data
# Tampilkan 5 baris pertama dengan function head.
# Tinjau jumlah baris kolom dan jenis data dalam dataset dengan info.
# Menampilkan statistik deskriptif dataset dengan menjalankan describe
# Menampilkan korelasi antar fitur (Opsional Skilled 1)
# Menampilkan histogram untuk semua kolom numerik (Opsional Skilled 1)
# Visualisasi yang lebih informatif (Opsional Advanced 1)
# Mengecek dataset menggunakan isnull().sum()
# Mengecek dataset menggunakan duplicated().sum()
# Menangani data yang hilang.
# Menghapus data duplikat.
# Melakukan drop pada kolom yang memiliki keterangan Date, id, dan IP Address
# Melakukan feature encoding menggunakan LabelEncoder() untuk fitur kategorikal.
# Last checking gunakan columns.tolist() untuk checking seluruh fitur yang ada.
# Melakukan Handling Outlier Data menggunakan metode drop.
# Melakukan feature scaling menggunakan StandardScaler() untuk fitur numerik.
# Melakukan binning data berdasarkan kondisi rentang nilai pada fitur numerik,
# Gunakan describe untuk memastikan proses clustering menggunakan dataset hasil preprocessing
# Melakukan visualisasi Elbow Method menggunakan KElbowVisualizer()
# Menggunakan algoritma K-Means Clustering
# Menyimpan model menggunakan joblib
# Menghitung dan menampilkan nilai Silhouette Score.
# Membuat visualisasi hasil clustering
# Membangun model menggunakan PCA.
# Simpan model PCA sebagai perbandingan dengan menjalankan cell code ini joblib.dump(model,"PCA_model_clustering.h5")
# Menampilkan analisis deskriptif minimal mean, min dan max untuk fitur numerik.
# Pastikan nama kolom clustering sudah diubah menjadi Target
# Simpan Data
# inverse dataset ke rentang normal untuk numerikal
# inverse dataset yang sudah diencode ke kategori aslinya.
# Lakukan analisis deskriptif minimal mean, min dan max untuk fitur numerik dan mode untuk kategorikal seperti pada basic tetapi menggunakan data yang sudah diinverse.
# Periksa kembali data yang telah di-inverse.
# Simpan Data Inverse
Notebook Klasifikasi
# Import library
# Gunakan dataset hasil clustering yang memiliki fitur Target
# Tampilkan 5 baris pertama dengan function head
### MULAI CODE OPSIONAL ###
# Menggunakan train_test_split() untuk melakukan pembagian dataset.
# Buatlah model klasifikasi menggunakan Decision Tree
# Menyimpan Model
# Melatih model menggunakan algoritma klasifikasi scikit-learn selain Decision Tree. (Contoh: RandomForestClassifier)
# Menampilkan hasil evaluasi akurasi, presisi, recall, dan F1-Score pada seluruh algoritma yang sudah dibuat.
# Menyimpan Model Selain Decision Tree
# Lakukan Hyperparameter Tuning dan Latih ulang.
# Menampilkan hasil evaluasi akurasi, presisi, recall, dan F1-Score pada algoritma yang sudah dituning.
# Menyimpan Model hasil tuning
Submission yang Tidak Sesuai Kriteria
Jika tidak sesuai dengan kriteria, submission Anda akan ditolak oleh reviewer. Berikut poin-poinnya.

Tidak melampirkan file yang diminta pada ketentuan berkas submission.
Tidak menggunakan template yang disediakan.
Menambahkan line code atau cell code yang tidak diperlukan atau diperintahkan.
Tidak memberikan penjelasan mengenai hasil clustering.
Tidak menggunakan dataset dan label dari hasil clustering.
Model klasifikasi tidak menampilkan akurasi dan F1-Score pada testing set.
Tidak diperbolehkan menggunakan platform atau metode AutoML, seperti berikut.
PyCaret
Auto-sklearn
Google Cloud AutoML 
H2O Driverless AI (dari H2O.ai)
Microsoft Azure Automated Machine Learning
TPOT (Tree-based Pipeline Optimization Tool)
DataRobot
RapidMiner Auto Model
Amazon SageMaker Autopilot
IBM Watson AutoAI
