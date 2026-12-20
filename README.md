# Riset Informatika: Komparasi Algoritma Random Forest dan Logistic Regression dengan Teknik SMOTE untuk Prediksi Risiko Gagal Bayar Pinjaman

Repositori ini berisi dokumentasi lengkap tugas **UTS** dan **UAS** mata kuliah Riset Informatika.

## Identitas Mahasiswa
* **Nama:** Dimas Galih Giovan
* **NPM:** 23081010169
* **Program Studi:** Informatika 
* **Topik Riset:** Penanganan *Imbalanced Dataset* menggunakan SMOTE (*train-only, anti-leakage*) pada Klasifikasi Risiko Kelayakan Kredit

## Ringkasan Hasil Utama (Data Uji: 123 Sampel)
* **Deteksi Risiko & Pemisahan Kelas Terbaik:** *Logistic Regression + SMOTE* (**Recall = 0,6579**, **ROC-AUC = 0,8703**).
* **Akurasi & Keseimbangan Umum Terbaik:** *Logistic Regression* Tanpa SMOTE (**Accuracy = 0,8618**, **Precision = 0,9565**, **F1-Score = 0,7213**).

## Struktur Repositori
* **`UTS/`**: Dokumen perencanaan riset awal:
  1. `01-Proposal-Penelitian/` — Proposal penelitian (`Proposal_Riset_Loan_Prediction.md`).
  2. `02-Dataset-Rencana/` — Spesifikasi dataset *Loan Prediction* (614 baris, 13 kolom).
  3. `03-Research-Gap/` — Analisis penelitian terdahulu dan celah riset.
  4. `04-Research-Mind-Map/` — Diagram peta pikiran riset berbasis Mermaid.
  5. `05-Evaluation-Metric/` — Formulasi metrik *Confusion Matrix* dan *ROC-AUC* (fokus kelas `0` / Berisiko).
* **`UAS/`**: Artefak eksperimen, hasil evaluasi, draf paper, dan materi presentasi:
  1. `01-Dataset-Digunakan/` — Dataset mentah (`loan_data_raw.csv`) dan hasil *preprocessing* (`loan_data_cleaned.csv`).
  2. `02-Source-Code/` — Kode eksperimen Google Colab (`eksperimen_loan_prediction.ipynb`) beserta panduan menjalankan (`README.md`).
  3. `03-Draft-Paper/` — Draf artikel ilmiah (`Draft_Paper_Publikasi.md`) dan grafik evaluasi (`roc_curve.png`, `confusion_matrix.png`).
  4. `04-Presentasi/` — Materi slide presentasi utuh (`Presentasi_Riset_Loan_Prediction.md`).

## Sumber Dataset Utama
* **Kaggle Loan Prediction Problem Dataset:** `https://www.kaggle.com/datasets/altruistdelhite04/loan-prediction-problem-dataset`
