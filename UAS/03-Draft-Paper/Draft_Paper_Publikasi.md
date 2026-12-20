# Komparasi Algoritma Random Forest dan Logistic Regression dengan Teknik SMOTE untuk Prediksi Risiko Gagal Bayar Pinjaman

**Dimas Galih Giovan**  
Program Studi Informatika, UPN "Veteran" Jawa Timur 
Email: 23081010169@student.upnjatim.ac.id

## Abstrak
Ketidakseimbangan distribusi kelas (*class imbalance*) pada data historis pengajuan pinjaman sering menyebabkan model klasifikasi standar bias terhadap kelas mayoritas sehingga kurang sensitif mendeteksi pengajuan berisiko. Penelitian ini membandingkan kinerja model linear (*Logistic Regression*) dan model *ensemble* (*Random Forest*) pada dataset publik *Loan Prediction* (614 baris, 13 atribut; 68,73% disetujui/lancar dan 31,27% ditolak/berisiko). Untuk mencegah kebocoran data (*data leakage*), pembagian data *stratified* 80:20 dilakukan sebelum seluruh tahapan imputasi nilai kosong, normalisasi `StandardScaler`, dan penyeimbangan kelas menggunakan *Synthetic Minority Over-sampling Technique* (SMOTE) yang diterapkan secara eksklusif pada data latih. Dengan kelas minoritas (`0` / Berisiko) sebagai fokus evaluasi, hasil pengujian pada 123 data uji menunjukkan bahwa SMOTE meningkatkan *Recall* deteksi risiko dari **0,5789 menjadi 0,6579** pada *Logistic Regression* (+7,90 poin persen) dan dari **0,5526 menjadi 0,6053** pada *Random Forest* (+5,27 poin persen). Skenario **Logistic Regression + SMOTE** mencapai pemisahan kelas terbaik (**ROC-AUC = 0,8703**), sedangkan **Logistic Regression tanpa SMOTE** mempertahankan **Accuracy (0,8618)**, **Precision (0,9565)**, dan **F1-Score (0,7213)** tertinggi.

**Kata Kunci:** *Credit Risk Prediction, Imbalanced Data, Logistic Regression, Random Forest, SMOTE.*

## I. Pendahuluan
Pertumbuhan layanan keuangan digital menuntut sistem penilaian kelayakan kredit yang cepat, objektif, dan mampu menekan risiko gagal bayar. Pada data historis pengajuan pinjaman, jumlah pemohon dengan status lancar umumnya jauh melampaui pemohon yang ditolak atau berisiko. Ketimpangan kelas ini membuat algoritma klasifikasi cenderung mengutamakan kelas mayoritas untuk memperoleh *Accuracy* tinggi, namun menghasilkan tingkat kegagalan deteksi yang besar terhadap kasus berisiko.

Penelitian ini bertujuan mengevaluasi dampak penerapan SMOTE secara ketat hanya pada data latih (*anti-leakage*) serta membandingkan kinerja *Logistic Regression* dan *Random Forest* dalam mendeteksi kelas minoritas (`Loan_Status = N`, sebagai proksi pengajuan ditolak/berisiko).

## II. Tinjauan Pustaka dan Research Gap
Teknik *oversampling* sintetis SMOTE yang diperkenalkan oleh Chawla et al. [1] membentuk sampel minoritas baru melalui interpolasi antar-tetangga terdekat di ruang fitur, sementara *Random Forest* [2] populer pada data tabular melalui agregasi pohon keputusan. Pada kasus ketimpangan kelas, He dan Garcia [4] menegaskan bahwa metrik *Accuracy* standar dapat menutupi kegagalan deteksi pada kelas minoritas, dan Fernández et al. [5] meninjau berbagai tantangan penerapan SMOTE termasuk pada fitur campuran. Selain itu, Vandewiele et al. [6] serta Kapoor dan Narayanan [7] membuktikan bahwa *oversampling* atau prapemrosesan sebelum *train-test split* memicu *data leakage* yang menghasilkan estimasi performa terlalu optimistis.

Sejumlah penelitian terapan terbaru telah mengeksplorasi prediksi kelayakan dan risiko gagal bayar pinjaman. Yulianti et al. [8] membandingkan *Logistic Regression* dan *Random Forest* dengan SMOTE pada dataset berskala besar *Home Credit*, Putra et al. [9] menguji SMOTE dan SMOTE-ENN pada keluarga algoritma *boosting* dengan tahapan *resampling* yang mendahului pembagian 80:20, Kang et al. [10] mengevaluasi model *tree-based* dan *ensemble* dengan SMOTE pada 148.670 baris data tanpa *baseline* linear *Logistic Regression*, sedangkan Lucretia dan Hermanto [11] menerapkan pendekatan *cost-sensitive* pada *Random Forest*. Penelitian ini mengisi celah tersebut dengan membandingkan model linear (*Logistic Regression*) dan *ensemble* (*Random Forest*) dalam empat skenario terkontrol (tanpa vs dengan SMOTE) pada dataset skala kecil berfitur campuran (614 baris), menerapkan seluruh proses imputasi, *scaling*, dan SMOTE secara ketat hanya pada data latih (*anti-leakage*), serta mengevaluasi fokus pada kelas minoritas (`0` / Berisiko).

## III. Metodologi Penelitian
1. **Dataset dan Eksplorasi Awal:** Penelitian menggunakan *Loan Prediction Problem Dataset* (*Dream Housing Finance*, Kaggle) [3] sebanyak 614 baris dan 13 atribut, dengan proporsi target `Y` (disetujui/lancar) sebanyak 422 data (68,73%) dan `N` (ditolak/berisiko) sebanyak 192 data (31,27%). Terdapat 149 sel kosong pada 7 kolom (`Credit_History`: 50; `Self_Employed`: 32; `LoanAmount`: 22; `Dependents`: 15; `Loan_Amount_Term`: 14; `Gender`: 13; `Married`: 3). Statistik fitur `LoanAmount` memperlihatkan distribusi miring ke kanan (*mean* = 146,41; *median* = 128,00; *max* = 700,00).
2. **Pembagian Data Anti-Leakage:** Kolom `Loan_ID` dihapus dan label `Loan_Status` dipetakan menjadi `1` (Lancar) dan `0` (Berisiko). Mengacu pada prinsip pencegahan kebocoran data [6], [7], data dibagi terlebih dahulu menggunakan *stratified split* 80:20 (`random_state=42`) menghasilkan 491 data latih (`1`: 337; `0`: 154) dan 123 data uji murni (`1`: 85; `0`: 38).
3. **Imputasi, Encoding, dan Normalisasi:** Seluruh `SimpleImputer` di-*fit* hanya pada `X_train`: modus untuk fitur kategorikal teks (`Gender`: `'Male'`, `Married`: `'Yes'`, `Dependents`: `'0'`, `Education`: `'Graduate'`, `Self_Employed`: `'No'`, `Property_Area`: `'Semiurban'`) serta kategorikal/diskrit numerik (`Credit_History`: `1,0`; `Loan_Amount_Term`: `360,0`), dan median untuk fitur numerik kontinu (`ApplicantIncome`: `3859,0`; `CoapplicantIncome`: `1032,0`; `LoanAmount`: `128,0`). Nilai kosong tersisa menjadi 0 pada data latih maupun uji. Setelah itu, dilakukan pemetaan biner, konversi `'3+'` menjadi `3` pada `Dependents`, *One-Hot Encoding* (`drop_first=True`) pada `Property_Area` (menghasilkan 12 fitur), dan normalisasi `StandardScaler` (*fit* hanya pada data latih).
4. **SMOTE:** `SMOTE(random_state=42)` [1] diterapkan khusus pada `X_train_scaled` sehingga distribusi data latih seimbang menjadi 337 sampel kelas `1` dan 337 sampel kelas `0`. Normalisasi dilakukan sebelum SMOTE agar fitur berskala besar (`ApplicantIncome` hingga 81.000) tidak mendominasi perhitungan jarak tetangga terdekat.
5. **Skenario Pemodelan dan Evaluasi:** Empat skenario dilatih menggunakan `LogisticRegression(random_state=42)` dan `RandomForestClassifier(n_estimators=100, max_depth=6, random_state=42)` [2] pada data latih sebelum dan sesudah SMOTE. Evaluasi difokuskan pada kelas minoritas **Berisiko (`0`)** sebagai kelas positif (`pos_label=0`), termasuk perhitungan probabilitas kolom kelas `0` pada kurva ROC-AUC.

## IV. Hasil dan Pembahasan
Hasil evaluasi keempat skenario pada 123 sampel data uji dirangkum pada Tabel 1 dan Tabel 2.

**Tabel 1. Perbandingan Kinerja Model pada Data Uji (Fokus Kelas Berisiko = `0`)**

| Skenario Model | Accuracy | Precision (0) | Recall (0) | F1-Score (0) | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 1. Logistic Regression (Tanpa SMOTE) | **0,8618** | **0,9565** | 0,5789 | **0,7213** | 0,8486 |
| 2. Random Forest (Tanpa SMOTE) | 0,8455 | 0,9130 | 0,5526 | 0,6885 | 0,8195 |
| **3. Logistic Regression + SMOTE** | 0,8130 | 0,7143 | **0,6579** | 0,6849 | **0,8703** |
| 4. Random Forest + SMOTE | 0,7967 | 0,6970 | 0,6053 | 0,6479 | 0,8189 |

**Tabel 2. Rincian Confusion Matrix pada Data Uji (38 Berisiko, 85 Lancar)**

| Skenario Model | TP (`0→0`, Risiko Tertangkap) | FN (`0→1`, Risiko Lolos) | FP (`1→0`, Salah Alarm) | TN (`1→1`, Lancar Tepat) |
| :--- | :---: | :---: | :---: | :---: |
| 1. Logistic Regression (Tanpa SMOTE) | 22 | 16 | 1 | 84 |
| 2. Random Forest (Tanpa SMOTE) | 21 | 17 | 2 | 83 |
| 3. Logistic Regression + SMOTE | **25** | **13** | 10 | 75 |
| 4. Random Forest + SMOTE | 23 | 15 | 10 | 75 |

![Perbandingan Kurva ROC-AUC](roc_curve.png)  
*Gambar 1. Perbandingan kurva ROC-AUC deteksi risiko gagal bayar pada keempat skenario.*

![Perbandingan Confusion Matrix](confusion_matrix.png)  
*Gambar 2. Perbandingan Confusion Matrix keempat skenario model pada 123 sampel data uji.*

### Pembahasan Temuan Utama
1. **Peningkatan Sensitivitas (*Recall*) Kelas Berisiko:** Sebelum SMOTE, lebih dari 42% kasus berisiko gagal terdeteksi (*Recall* 0,5789 pada *Logistic Regression* dan 0,5526 pada *Random Forest*). Penerapan SMOTE meningkatkan *Recall* menjadi **0,6579** pada *Logistic Regression* (+7,90 poin persen) dan **0,6053** pada *Random Forest* (+5,27 poin persen). Kemampuan diskriminasi probabilitas juga meningkat pada *Logistic Regression* (**ROC-AUC** naik dari 0,8486 menjadi **0,8703**), sementara pada *Random Forest* relatif stagnan (0,8195 menjadi 0,8189).
2. **Analisis *Precision-Recall Trade-off*:** Tabel 2 memperlihatkan konsekuensi langsung dari pergeseran batas keputusan. Pada *Logistic Regression*, keberhasilan menangkap **3 kasus berisiko tambahan** (22 menjadi 25) harus dibayar dengan bertambahnya **9 salah alarm** pada nasabah lancar (1 menjadi 10). Hal serupa terjadi pada *Random Forest* (+2 kasus berisiko tertangkap, +8 salah alarm). Akibatnya, *Precision*, *Accuracy*, dan sedikit nilai *F1-Score* (0,7213 → 0,6849 pada *Logistic Regression*; 0,6885 → 0,6479 pada *Random Forest*) mengalami penurunan.
3. **Model Linear vs *Ensemble* pada Dataset Kecil:** *Logistic Regression* mengungguli *Random Forest* di seluruh metrik dan skenario. Sejalan dengan catatan Kapoor dan Narayanan [7] bahwa setelah kebocoran data diperbaiki model kompleks tidak selalu mengungguli *baseline* sederhana, pada ukuran dataset terbatas (491 sampel latih) model linear menunjukkan generalisasi yang lebih stabil dibandingkan *Random Forest* yang lebih sensitif terhadap interpolasi sintetis SMOTE.

### Keterbatasan Penelitian
* **Tipe Fitur Campuran pada SMOTE:** Sebagaimana diulas Fernández et al. [5], penerapan SMOTE standar pada fitur biner/*dummy* yang telah dinormalisasi menghasilkan nilai interpolasi kontinu di antara kategori.
* **Evaluasi *Single Split*:** Karena data uji hanya berisi 38 kasus berisiko, perubahan prediksi pada 1 sampel saja menggeser *Recall* sekitar 2,63 poin persen. Selain itu, *hyperparameter* belum dioptimasi.
* **Proksi Target:** Atribut `Loan_Status = N` pada dataset Kaggle merepresentasikan status pengajuan ditolak, bukan catatan historis kredit macet pascapencairan.

## V. Kesimpulan dan Saran
Penerapan SMOTE secara terisolasi pada data latih berhasil menaikkan sensitivitas (*Recall*) deteksi risiko gagal bayar pada kedua algoritma sekaligus mengangkat nilai *ROC-AUC* tertinggi pada *Logistic Regression*. Pemilihan model bergantung pada kebijakan risiko institusi: apabila prioritas utama adalah meminimalkan risiko gagal bayar yang lolos, **Logistic Regression + SMOTE** direkomendasikan (**Recall** 0,6579; **ROC-AUC** 0,8703); sedangkan bila ketepatan persetujuan dan *F1-Score* keseluruhan diutamakan, **Logistic Regression tanpa SMOTE** menjadi pilihan terbaik (**Accuracy** 0,8618; **Precision** 0,9565; **F1-Score** 0,7213).

Penelitian selanjutnya disarankan menggunakan `SMOTENC` untuk menangani fitur kategorikal secara tepat, validasi silang (`StratifiedKFold`), *hyperparameter* dan *threshold tuning*, serta perbandingan dengan metode *hybrid resampling* (misalnya SMOTE-Tomek).

## Daftar Pustaka
[1] N. V. Chawla, K. W. Bowyer, L. O. Hall, and W. P. Kegelmeyer, "SMOTE: Synthetic Minority Over-sampling Technique," *Journal of Artificial Intelligence Research*, vol. 16, pp. 321–357, 2002. https://doi.org/10.1613/jair.953  
[2] L. Breiman, "Random Forests," *Machine Learning*, vol. 45, no. 1, pp. 5–32, 2001. https://doi.org/10.1023/A:1010933404324  
[3] Kaggle, "Loan Prediction Problem Dataset." Diakses dari: `https://www.kaggle.com/datasets/altruistdelhite04/loan-prediction-problem-dataset`  
[4] H. He and E. A. Garcia, "Learning from Imbalanced Data," *IEEE Transactions on Knowledge and Data Engineering*, vol. 21, no. 9, pp. 1263–1284, 2009. https://doi.org/10.1109/TKDE.2008.239  
[5] A. Fernández, S. García, F. Herrera, and N. V. Chawla, "SMOTE for Learning from Imbalanced Data: Progress and Challenges, Marking the 15-year Anniversary," *Journal of Artificial Intelligence Research*, vol. 61, pp. 863–905, 2018. https://doi.org/10.1613/JAIR.1.11192  
[6] G. Vandewiele, I. Dehaene, G. Kovács, et al., "Overly optimistic prediction results on imbalanced data: a case study of flaws and benefits when applying over-sampling," *Artificial Intelligence in Medicine*, vol. 111, p. 101987, 2021. https://doi.org/10.1016/j.artmed.2020.101987  
[7] S. Kapoor and A. Narayanan, "Leakage and the reproducibility crisis in machine-learning-based science," *Patterns*, vol. 4, no. 9, p. 100804, 2023. https://doi.org/10.1016/j.patter.2023.100804  
[8] T. Yulianti, A. H. Cahyana, M. Komarudin, Y. Mulyani, and H. D. Septama, "Penilaian Pembayaran Kredit dengan Logistic Regression dan Random Forest pada Home Credit," *Pseudocode*, vol. 11, no. 2, pp. 79–88, 2024. https://doi.org/10.33369/pseudocode.11.2.79-88  
[9] M. R. P. Putra, S. Juwariyah, M. Ridwan, and R. Marco, "Optimasi Prediksi Kelayakan Pinjaman dengan Teknik Resampling dan Algoritma Boosting," *Komputika: Jurnal Sistem Komputer*, vol. 14, no. 2, pp. 41–51, 2025. https://doi.org/10.34010/komputika.v14i2.15485  
[10] Z. Z. Kang, S. Y. Teh, S. Y. G. Tan, and W. C. Ng, "Loan Default Prediction Using Machine Learning Algorithms," *Journal of Informatics and Web Engineering*, vol. 4, no. 3, pp. 232–244, 2025. https://doi.org/10.33093/jiwe.2025.4.3.14  
[11] J. Lucretia and D. Hermanto, "Prediksi Kelayakan Kredit Nasabah Dengan Penerapan Cost-Sensitive Random Forest," *Progresif: Jurnal Ilmiah Komputer*, vol. 22, no. 1, pp. 149–157, 2026. https://doi.org/10.35889/progresif.v22i1.3401
