# Dataset Rencana Riset Kecil

## 1. Identitas & Sumber Dataset
* **Nama Dataset:** Loan Prediction Problem Dataset (*Dream Housing Finance*)
* **Platform Sumber:** Kaggle (`https://www.kaggle.com/datasets/altruistdelhite04/loan-prediction-problem-dataset`)
* **Format & Ukuran File:** Tabular `.csv` (614 baris data, 13 kolom atribut)
* **Distribusi Target (`Loan_Status`):** `Y` (Disetujui/Lancar) = 422 data (`68,73%`) | `N` (Ditolak/Berisiko) = 192 data (`31,27%`)

## 2. Struktur Fitur (Atribut) Dataset
| Nama Kolom | Tipe Data | Keterangan |
| :--- | :--- | :--- |
| `Loan_ID` | Kategorikal | ID unik pemohon pinjaman (dihapus saat pemodelan) |
| `Gender`, `Married`, `Dependents` | Kategorikal | Data demografi dan jumlah tanggungan pemohon |
| `Education`, `Self_Employed` | Kategorikal | Tingkat pendidikan dan status wiraswasta |
| `ApplicantIncome`, `CoapplicantIncome` | Numerik | Pendapatan utama pemohon dan penjamin |
| `LoanAmount`, `Loan_Amount_Term` | Numerik | Jumlah pinjaman yang diajukan dan jangka waktu (bulan) |
| `Credit_History` | Biner (0/1) | Riwayat kelayakan kredit sebelumnya |
| `Property_Area` | Kategorikal | Lokasi properti (*Urban, Semiurban, Rural*) |
| **`Loan_Status` (Target)** | **Biner (Y/N)** | **Label kelas: `Y` (Disetujui/Lancar) vs `N` (Ditolak/Berisiko sebagai proksi gagal bayar)** |
