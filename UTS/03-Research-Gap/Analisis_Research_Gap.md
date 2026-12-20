# Analisis Research Gap

## 1. Ringkasan Penelitian Terdahulu

| No | Penulis & Tahun | Jurnal / Prosiding (Status) | Fokus & Metode | Keterbatasan |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Sheikh, Goel, & Kumar (2020) | *IEEE ICESC* (`DOI: 10.1109/ICESC48915.2020.9155614`) | Prediksi persetujuan pinjaman menggunakan *Logistic Regression* dengan imputasi *mean/mode*. | Belum menerapkan penyeimbangan kelas (SMOTE) dan menekankan evaluasi pada *accuracy* di tengah potensi ketimpangan kelas. |
| 2 | Yulianti et al. (2024) | *Pseudocode*, UNIB Press — Garuda (`DOI: 10.33369/pseudocode.11.2.79-88`) | Penilaian pembayaran kredit pada dataset *Home Credit* membandingkan *Logistic Regression* dan *Random Forest* dengan SMOTE (*accuracy, precision, recall, F1, AUC*). | Berfokus pada dataset skala besar (*Home Credit*); pengujian terkendali *anti-leakage* pada dataset pengajuan pinjaman skala kecil (614 baris) masih perlu ditinjau. |
| 3 | Putra et al. (2025) | *Komputika: Jurnal Sistem Komputer* — **SINTA 4** (`DOI: 10.34010/komputika.v14i2.15485`) | Optimasi prediksi kelayakan pinjaman (dataset Kaggle) dengan SMOTE dan SMOTE-ENN pada keluarga algoritma *boosting* (terbaik: CatBoost 91,67%). | Teks metode menunjukkan *resampling* SMOTE (422 sampel per kelas) mendahului pembagian 80:20 sehingga rawan *data leakage*, dan belum membandingkan model linear vs *Random Forest*. |
| 4 | Kang et al. (2025) | *JIWE*, MMU Press — DOAJ, ASCI (`DOI: 10.33093/jiwe.2025.4.3.14`) | Prediksi gagal bayar pinjaman (148.670 baris) dengan SMOTE pada *Decision Tree, Random Forest, XGBoost,* dan *LightGBM*. | Tidak menyertakan *Logistic Regression* sebagai *baseline* linear dan bukan uji ablasi langsung (tanpa vs dengan SMOTE) pada dataset pinjaman kecil berfitur campuran. |
| 5 | Lucretia & Hermanto (2026) | *Progresif: Jurnal Ilmiah Komputer* — **SINTA 4** (`DOI: 10.35889/progresif.v22i1.3401`) | Prediksi kelayakan kredit nasabah menggunakan *Cost-Sensitive Random Forest*. | Berfokus pada pendekatan *cost-sensitive* (*algorithm-level*), belum membandingkan efek *data-level resampling* (SMOTE) antara model linear dan *ensemble*. |

## 2. Landasan Metodologis *Imbalanced Data* & *Data Leakage*
* **Ketidakseimbangan kelas & metrik evaluasi:** He & Garcia (2009) menegaskan keterbatasan metrik standar pada distribusi kelas timpang; Chawla et al. (2002) memperkenalkan SMOTE, sedangkan Fernández et al. (2018) meninjau batasannya terutama pada data berfitur campuran.
* **Kebocoran data (*data leakage*):** Vandewiele et al. (2021) dan Kapoor & Narayanan (2023) menunjukkan bahwa *oversampling* atau prapemrosesan yang dilakukan pada keseluruhan data sebelum *train-test split* menghasilkan evaluasi yang terlalu optimistis dan tidak dapat direproduksi.

## 3. Posisi & Kontribusi Riset Ini
Penelitian ini mengisi celah tersebut melalui protokol eksperimen yang ketat dan dapat direproduksi pada *Loan Prediction Problem Dataset* (614 baris, 13 kolom):
1. Melakukan ***stratified split* 80:20 terlebih dahulu**, lalu menerapkan imputasi, *scaling* (`StandardScaler`), dan **SMOTE secara eksklusif pada data latih** (*anti-leakage*).
2. Membandingkan secara langsung model linear (*Logistic Regression*) dan model *ensemble* (*Random Forest*, Breiman, 2001) dalam **empat skenario terkontrol** (tanpa SMOTE vs dengan SMOTE).
3. Menetapkan kelas minoritas **Berisiko / Ditolak (`0`)** sebagai fokus evaluasi utama melalui *Precision, Recall, F1-Score,* *Confusion Matrix,* dan *ROC-AUC*, alih-alih hanya mengandalkan *Accuracy*.

## 4. Daftar Pustaka 
* Breiman, L. (2001). Random Forests. *Machine Learning*, 45(1), 5–32. https://doi.org/10.1023/A:1010933404324
* Chawla, N. V., Bowyer, K. W., Hall, L. O., & Kegelmeyer, W. P. (2002). SMOTE: Synthetic Minority Over-sampling Technique. *Journal of Artificial Intelligence Research*, 16, 321–357. https://doi.org/10.1613/jair.953
* Fernández, A., García, S., Herrera, F., & Chawla, N. V. (2018). SMOTE for Learning from Imbalanced Data: Progress and Challenges, Marking the 15-year Anniversary. *Journal of Artificial Intelligence Research*, 61, 863–905. https://doi.org/10.1613/JAIR.1.11192
* He, H., & Garcia, E. A. (2009). Learning from Imbalanced Data. *IEEE Transactions on Knowledge and Data Engineering*, 21(9), 1263–1284. https://doi.org/10.1109/TKDE.2008.239
* Kang, Z. Z., Teh, S. Y., Tan, S. Y. G., & Ng, W. C. (2025). Loan Default Prediction Using Machine Learning Algorithms. *Journal of Informatics and Web Engineering*, 4(3), 232–244. https://doi.org/10.33093/jiwe.2025.4.3.14
* Kapoor, S., & Narayanan, A. (2023). Leakage and the reproducibility crisis in machine-learning-based science. *Patterns*, 4(9), 100804. https://doi.org/10.1016/j.patter.2023.100804
* Lucretia, J., & Hermanto, D. (2026). Prediksi Kelayakan Kredit Nasabah Dengan Penerapan Cost-Sensitive Random Forest. *Progresif: Jurnal Ilmiah Komputer*, 22(1), 149–157. https://doi.org/10.35889/progresif.v22i1.3401
* Putra, M. R. P., Juwariyah, S., Ridwan, M., & Marco, R. (2025). Optimasi Prediksi Kelayakan Pinjaman dengan Teknik Resampling dan Algoritma Boosting. *Komputika: Jurnal Sistem Komputer*, 14(2), 41–51. https://doi.org/10.34010/komputika.v14i2.15485
* Sheikh, M. A., Goel, A. K., & Kumar, T. (2020). An Approach for Prediction of Loan Approval Using Machine Learning Algorithm. *2020 International Conference on Electronics and Sustainable Communication Systems (ICESC)*, 490–494. https://doi.org/10.1109/ICESC48915.2020.9155614
* Vandewiele, G., Dehaene, I., Kovács, G., et al. (2021). Overly optimistic prediction results on imbalanced data: a case study of flaws and benefits when applying over-sampling. *Artificial Intelligence in Medicine*, 111, 101987. https://doi.org/10.1016/j.artmed.2020.101987
* Yulianti, T., Cahyana, A. H., Komarudin, M., Mulyani, Y., & Septama, H. D. (2024). Penilaian Pembayaran Kredit dengan Logistic Regression dan Random Forest pada Home Credit. *Pseudocode*, 11(2), 79–88. https://doi.org/10.33369/pseudocode.11.2.79-88
