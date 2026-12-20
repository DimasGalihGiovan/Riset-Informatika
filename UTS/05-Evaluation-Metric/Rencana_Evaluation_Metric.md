# Rencana Evaluation Metric

Karena dataset pengajuan pinjaman memiliki proporsi kelas yang tidak seimbang (`68,73%` vs `31,27%`), evaluasi tidak hanya bergantung pada *Accuracy*, tetapi juga menekankan kemampuan model mendeteksi kelas minoritas.

> **Konvensi Kelas Positif:** Pada eksperimen ini, kelas minoritas **Berisiko / Ditolak (`0`)** ditetapkan sebagai kelas positif evaluasi (`pos_label=0` dan sumbu TPR pada kurva ROC).
> * **TP (True Positive):** Pengajuan berisiko (`0`) berhasil diprediksi berisiko (`0`).
> * **FN (False Negative):** Pengajuan berisiko (`0`) lolos diprediksi lancar (`1`).
> * **FP (False Positive):** Pengajuan lancar (`1`) salah ditandai berisiko (`0`).
> * **TN (True Negative):** Pengajuan lancar (`1`) tepat diprediksi lancar (`1`).

## 1. Metrik Berbasis Confusion Matrix
* **Accuracy:** Mengukur rasio seluruh prediksi benar terhadap total sampel.
  $$\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}$$
* **Precision (Kelas Berisiko):** Ketepatan model saat menandai suatu pengajuan sebagai berisiko (menekan salah alarm pada nasabah lancar).
  $$\text{Precision} = \frac{TP}{TP + FP}$$
* **Recall / Sensitivity (Kelas Berisiko):** Proporsi kasus berisiko yang berhasil tertangkap oleh model (krusial untuk mitigasi risiko kredit).
  $$\text{Recall} = \frac{TP}{TP + FN}$$
* **F1-Score (Kelas Berisiko):** Rata-rata harmonik dari *Precision* dan *Recall*.
  $$\text{F1-Score} = 2 \times \frac{\text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}}$$

## 2. Metrik Kurva Probabilitas
* **ROC-AUC:** Mengukur kemampuan model memisahkan kelas Berisiko (`0`) dan Lancar (`1`) di berbagai ambang batas (*threshold*) probabilitas; nilai mendekati `1,0` menunjukkan pemisahan kelas yang sangat baik.
