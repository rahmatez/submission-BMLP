# Submission Akhir BMLP — Clustering & Klasifikasi

Proyek akhir kelas **Belajar Machine Learning Pemula (BMLP)** dari Dicoding.  
Menggabungkan **unsupervised learning** (clustering) dan **supervised learning** (klasifikasi) pada dataset transaksi perbankan.

**Author:** Rahmat Ashari  
**Repository:** [rahmatez/submission-BMLP](https://github.com/rahmatez/submission-BMLP)

---

## Ringkasan Proyek

Alur kerja proyek ini:

1. **Clustering** — Memuat dataset transaksi, melakukan EDA, preprocessing, lalu membangun model K-Means untuk menghasilkan label cluster (`Target`).
2. **Klasifikasi** — Menggunakan dataset hasil clustering sebagai label, membangun model Decision Tree dan Random Forest, termasuk hyperparameter tuning.

```
Dataset Mentah → Preprocessing → K-Means Clustering → Label (Target)
                                                          ↓
                                              Decision Tree / Random Forest
```

---

## Struktur File

| File | Keterangan |
|------|------------|
| `[Clustering]_Submission_Akhir_BMLP_Rahmat Ashari.py` | Script clustering (versi Python) |
| `[Klasifikasi]_Submission_Akhir_BMLP_Rahmat Ashari.py` | Script klasifikasi (versi Python) |
| `data_clustering.csv` | Dataset hasil clustering (fitur ter-encode) |
| `data_clustering_inverse.csv` | Dataset hasil clustering (nilai asli / inverse) |
| `model_clustering.h5` | Model K-Means |
| `PCA_model_clustering.h5` | Model K-Means berbasis PCA |
| `decision_tree_model.h5` | Model Decision Tree |
| `explore_RandomForest_classification.h5` | Model Random Forest |
| `tuning_classification.h5` | Model Random Forest hasil GridSearchCV |
| `intruction.md` | Instruksi & kriteria penilaian submission |

> File `.ipynb` (notebook) **tidak di-push ke GitHub** — disimpan lokal saja. Lihat bagian [Catatan Git](#catatan-git).

---

## Teknologi

- Python 3
- pandas, numpy
- matplotlib, seaborn
- scikit-learn
- yellowbrick
- joblib

Disarankan menggunakan **scikit-learn 1.7.0** sesuai instruksi Dicoding.

---

## Cara Menjalankan

### 1. Setup environment

```bash
python3 -m venv .venv
source .venv/bin/activate        # macOS / Linux
# .venv\Scripts\activate         # Windows

pip install pandas numpy matplotlib seaborn scikit-learn yellowbrick joblib
```

### 2. Jalankan clustering terlebih dahulu

Script ini memuat data dari Google Sheets, melakukan preprocessing, clustering, dan menyimpan output CSV serta model.

```bash
python "[Clustering]_Submission_Akhir_BMLP_Rahmat Ashari.py"
```

**Output yang dihasilkan:**
- `data_clustering.csv`
- `data_clustering_inverse.csv`
- `model_clustering.h5`
- `PCA_model_clustering.h5`

### 3. Jalankan klasifikasi

Script ini membaca `data_clustering_inverse.csv`, melakukan one-hot encoding, training, evaluasi, dan menyimpan model.

```bash
python "[Klasifikasi]_Submission_Akhir_BMLP_Rahmat Ashari.py"
```

**Output yang dihasilkan:**
- `decision_tree_model.h5`
- `explore_RandomForest_classification.h5`
- `tuning_classification.h5`

### Alternatif: Jupyter Notebook

Jika lebih nyaman di notebook, jalankan file `.ipynb` secara lokal (Run All):

1. `[Clustering]_Submission_Akhir_BMLP_Rahmat Ashari.ipynb`
2. `[Klasifikasi]_Submission_Akhir_BMLP_Rahmat Ashari.ipynb`

---

## Tahapan Clustering

- Exploratory Data Analysis (EDA): `head()`, `info()`, `describe()`
- Visualisasi: heatmap korelasi, histogram, boxplot
- Pembersihan data: `dropna()`, `drop_duplicates()`, drop kolom ID/IP/Date
- Feature encoding: `LabelEncoder`
- Outlier handling: metode IQR
- Feature scaling: `StandardScaler`
- Feature engineering: binning `CustomerAge` → `AgeGroup`
- Clustering: K-Means + Elbow Method (`KElbowVisualizer`)
- Evaluasi: Silhouette Score
- Visualisasi cluster: PCA 2D
- Interpretasi hasil: inverse transform + analisis deskriptif per cluster

---

## Tahapan Klasifikasi

- Memuat `data_clustering_inverse.csv`
- One-Hot Encoding fitur kategorikal
- Train/test split (80/20, `stratify`)
- Model: Decision Tree, Random Forest
- Evaluasi: `classification_report` (accuracy, precision, recall, F1)
- Hyperparameter tuning: `GridSearchCV` pada Random Forest
- Penyimpanan model dengan `joblib`

---

## Catatan Git

File berikut diabaikan oleh `.gitignore` dan **tidak akan di-push** ke GitHub:

- `.venv/` — virtual environment
- `.matplotlib/` — cache matplotlib
- `\[Clustering\]_Submission_Akhir_BMLP_Rahmat Ashari.ipynb`
- `\[Clustering\]_Submission_Akhir_BMLP_Your_Name.ipynb`
- `\[Klasifikasi\]_Submission_Akhir_BMLP_Rahmat Ashari.ipynb`

Notebook tetap tersedia di komputer lokal untuk keperluan submission Dicoding.

---

## Lisensi

Proyek ini dibuat sebagai submission kelas Dicoding — Belajar Machine Learning Pemula.
