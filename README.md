# Analisis Sentimen Ulasan Tring! by Pegadaian Menggunakan SVM

## Ringkasan
Repository ini berisi eksperimen analisis sentimen terhadap ulasan pengguna aplikasi **Tring! by Pegadaian** di Google Play Store. Notebook melakukan pengambilan ulasan, pelabelan sentimen berbasis leksikon InSet (dengan fallback berbasis rating), preprocessing teks Bahasa Indonesia, ekstraksi fitur TF-IDF, serta klasifikasi menggunakan Support Vector Machine (SVM).

Fokus eksperimen adalah membandingkan representasi fitur **TF-IDF Unigram** dan **TF-IDF Unigram + Bigram**.

## Tujuan
- Mengumpulkan ulasan aplikasi Tring! by Pegadaian berbahasa Indonesia.
- Mengelompokkan ulasan menjadi sentimen positif, negatif, dan netral melalui pendekatan leksikon.
- Membersihkan dan menormalisasi teks sebelum pemodelan.
- Membandingkan performa SVM dengan fitur TF-IDF unigram dan unigram-bigram.
- Menampilkan distribusi data, confusion matrix, dan visualisasi kata.

## Alur Analisis
1. **Scraping data** — mengambil hingga 2.000 ulasan terbaru menggunakan `google-play-scraper`.
2. **Pembersihan data** — menghapus duplikasi dan ulasan kosong.
3. **Pelabelan sentimen** — menggunakan bobot kata positif dan negatif dari InSet. Jika skor leksikon bernilai nol, rating digunakan sebagai fallback.
4. **Preprocessing** — cleaning, case folding, penghapusan karakter berulang, normalisasi slang, tokenisasi, stopword removal, dan stemming Sastrawi.
5. **EDA dan analisis teks** — distribusi rating/sentimen, kata yang sering muncul, dan word cloud.
6. **Ekstraksi fitur** — TF-IDF unigram serta TF-IDF unigram-bigram.
7. **Klasifikasi** — SVM linear dengan `C=1.0`, `probability=True`, dan `class_weight='balanced'`.
8. **Evaluasi** — accuracy, precision, recall, weighted F1-score, classification report, confusion matrix, dan eksperimen 10-fold cross-validation.

## Hasil Eksperimen
Berdasarkan output yang tersimpan pada notebook:

| Metrik | SVM + TF-IDF Unigram | SVM + TF-IDF Unigram-Bigram |
|---|---:|---:|
| Accuracy | 72.54% | 75.41% |
| Weighted Precision | 0.7338 | 0.7572 |
| Weighted Recall | 0.7254 | 0.7541 |
| Weighted F1-score | 0.7276 | 0.7552 |
| Jumlah fitur | 407 | 605 |
| 10-fold CV accuracy (mean) | 0.7739 | 0.7730 |

Pada pembagian train-test yang digunakan notebook, model SVM dengan TF-IDF unigram-bigram memperoleh weighted F1-score lebih tinggi. Namun, rata-rata akurasi cross-validation yang tercatat sedikit lebih tinggi pada unigram.

**Catatan interpretasi:** label sentimen dibentuk secara otomatis menggunakan leksikon, bukan anotasi manual. Karena itu, metrik model mengukur kesesuaian terhadap label hasil proses tersebut dan tidak otomatis merepresentasikan kualitas pemahaman sentimen manusia.

## Teknologi
- Python
- pandas, NumPy
- NLTK
- PySastrawi / Sastrawi
- google-play-scraper
- scikit-learn
- Matplotlib, Seaborn
- WordCloud
- SciPy

## Menjalankan Notebook
Notebook disiapkan untuk lingkungan Google Colab/Jupyter.

1. Clone repository.
2. Instal dependensi:
   ```bash
   pip install -r requirements.txt
   ```
3. Buka notebook di Google Colab atau Jupyter.
4. Jalankan cell secara berurutan dari awal.
5. Notebook mengakses Google Play untuk mengambil ulasan dan mengunduh kamus InSet dari sumber eksternal, sehingga koneksi internet diperlukan.

## Struktur Repository
```text
tring-sentiment-analysis-svm/
├── README.md
├── requirements.txt
├── .gitignore
└── 2404140072_Data_Scrapping-SVM.ipynb
```

## Keterbatasan dan Reproducibility
- Jumlah dan isi ulasan dapat berubah karena data diambil secara langsung dari Google Play.
- Hasil dapat berbeda jika data ulasan, versi library, atau sumber leksikon berubah.
- Notebook menyimpan beberapa file CSV dan PNG sebagai output saat cell terkait dijalankan.
- Prosedur cross-validation pada notebook perlu ditinjau ulang sebelum hasilnya digunakan sebagai estimasi generalisasi final: TF-IDF telah dipelajari sebelum cross-validation dan data train-test digabung kembali untuk evaluasi tersebut. Untuk evaluasi yang lebih ketat, letakkan vectorizer dan classifier dalam pipeline dan lakukan cross-validation pada data mentah per fold.
- Sebagian kecil kelas netral dikeluarkan dari pemodelan karena hanya memiliki satu sampel pada hasil yang tercatat.

## Data dan Privasi
Notebook mengambil ulasan publik dari Google Play. Periksa ketentuan platform dan kebijakan penggunaan data sebelum membagikan hasil scraping. Hindari memublikasikan username atau data lain yang tidak diperlukan.

## Kredit
Dibuat sebagai proyek pembelajaran/penerapan text mining dan machine learning. Kamus sentimen InSet digunakan sebagai sumber leksikon eksternal; lihat repository [InSet](https://github.com/fajri91/InSet).

## Lisensi
Belum ditentukan. Tambahkan file LICENSE setelah memilih lisensi yang sesuai.
