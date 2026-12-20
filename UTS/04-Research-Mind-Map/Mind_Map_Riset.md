# Research Mind Map

```mermaid
mindmap
  root((Prediksi Risiko Pinjaman))
    Masalah dan Gap
      Data pengajuan kredit tidak seimbang
      Model standar bias ke kelas mayoritas
      Risiko data leakage saat resampling
      Minim uji ablasi linear vs RF data kecil
    Dataset Kaggle
      Loan Prediction CSV
      614 Baris dan 13 Kolom
      Target Loan Status Y dan N
    Preprocessing Anti-Leakage
      Hapus Loan_ID dan Stratified Split 80:20
      Imputasi Modus dan Median Train-Only
      Encoding dan StandardScaler Train-Only
      SMOTE Khusus Data Latih
    Eksperimen Model
      LR dan RF Tanpa SMOTE
      LR dan RF Dengan SMOTE
    Evaluation Metric
      Fokus Kelas Minoritas Berisiko 0
      Accuracy Precision Recall F1-Score
      ROC-AUC dan Confusion Matrix
```
