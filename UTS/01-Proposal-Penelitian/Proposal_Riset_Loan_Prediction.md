# Proposal Riset : Komparasi Algoritma Random Forest dan Logistic Regression dengan Teknik SMOTE untuk Prediksi Risiko Gagal Bayar Pinjaman

## 1. Latar Belakang
Pertumbuhan layanan keuangan digital (*FinTech*) dan pinjaman mikro menuntut sistem penilaian kelayakan kredit yang cepat dan akurat untuk meminimalkan risiko gagal bayar (*loan default*). Namun, data historis pengajuan pinjaman umumnya bersifat tidak seimbang (*imbalanced dataset*), di mana jumlah peminjam yang disetujui/lancar jauh lebih banyak dibandingkan pengajuan yang ditolak/berisiko. Pada dataset publik *Loan Prediction*, label `N` (pengajuan ditolak) digunakan sebagai proksi kelas berisiko. Kondisi ketimpangan kelas ini sering menyebabkan model *Machine Learning* standar bias terhadap kelas mayoritas sehingga kurang sensitif mendeteksi pengajuan yang berisiko.

## 2. Rumusan Masalah
1. Bagaimana pengaruh penerapan teknik *Synthetic Minority Over-sampling Technique* (SMOTE) secara terisolasi pada data latih dalam mengatasi ketidakseimbangan kelas pada dataset pengajuan pinjaman?
2. Bagaimana perbandingan performa algoritma *Random Forest* dan *Logistic Regression* (ditinjau dari *Accuracy, Precision, Recall, F1-Score,* dan *ROC-AUC* pada kelas minoritas) sebelum dan sesudah penerapan SMOTE?

## 3. Tujuan Penelitian
* Menerapkan alur *preprocessing* bebas kebocoran data (*anti-leakage*), termasuk imputasi nilai kosong, normalisasi, dan SMOTE yang hanya di-*fit* pada data latih.
* Membandingkan kinerja klasifikasi *Logistic Regression* dan *Random Forest* dalam mendeteksi kelas minoritas (`Loan_Status = N`, berisiko/ditolak).
* Menentukan kombinasi metode terbaik sesuai prioritas mitigasi risiko atau ketepatan persetujuan kredit.

## 4. Metodologi Penelitian
1. **Pengumpulan Data:** Menggunakan dataset publik *Loan Prediction Problem Dataset* berformat `.csv` dari Kaggle (614 baris, 13 atribut).
2. **Data Splitting (80:20):** Membuang `Loan_ID`, memetakan target (`Y` = `1` Lancar, `N` = `0` Berisiko), lalu membagi data secara *stratified* sebelum transformasi statistik apa pun untuk mencegah *data leakage*.
3. **Preprocessing Anti-Leakage:** Imputasi nilai kosong (modus untuk fitur kategorikal dan biner/diskrit seperti `Credit_History` serta `Loan_Amount_Term`; median untuk fitur numerik kontinu `ApplicantIncome`, `CoapplicantIncome`, `LoanAmount`) di-*fit* khusus pada `X_train`. Dilanjutkan *encoding* biner, *One-Hot Encoding* (`drop_first=True`) pada `Property_Area`, dan normalisasi `StandardScaler` (*fit* hanya pada `X_train`).
4. **Resampling (SMOTE):** Menerapkan SMOTE khusus pada data latih yang telah dinormalisasi (`X_train_scaled`), sedangkan data uji dibiarkan sesuai distribusi asli.
5. **Modeling & Evaluasi:** Melatih 4 skenario (*Logistic Regression* dan *Random Forest*, masing-masing tanpa dan dengan SMOTE) lalu mengevaluasi pada data uji menggunakan *Confusion Matrix*, *Accuracy, Precision, Recall, F1-Score* (kelas positif = `0` / Berisiko), dan kurva *ROC-AUC*.
