# Research Mind Map

```mermaid
mindmap
  root((Prediksi Risiko Pinjaman))
    Masalah & Gap
      Kelas tidak seimbang
      Bias ke mayoritas
      Risiko data leakage
      Minim ablasi LR vs RF
    Dataset Kaggle
      Loan Prediction CSV
      614 baris, 13 kolom
      Target Y & N
    Preprocessing Anti-Leakage
      Hapus Loan_ID & Split 80:20
      Imputasi train-only
      Encoding & Scaler train-only
      SMOTE khusus latih
    Eksperimen Model
      LR & RF tanpa SMOTE
      LR & RF + SMOTE
    Evaluation Metric
      Fokus kelas 0 (Berisiko)
      Acc, Prec, Rec, F1
      ROC-AUC & Confusion Matrix
```
