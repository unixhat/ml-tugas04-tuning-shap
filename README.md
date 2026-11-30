# Tugas 04: Hyperparameter Tuning dan SHAP

[![notebook](https://github.com/unixhat/ml-tugas04-tuning-shap/actions/workflows/notebook.yml/badge.svg)](https://github.com/unixhat/ml-tugas04-tuning-shap/actions/workflows/notebook.yml)

**Bahasa Indonesia** · [English](#english)

Tuning hyperparameter model terbaik, pemilihan threshold, dan penjelasan model dengan SHAP.

Tugas mata kuliah Pembelajaran Mesin, Universitas Nusa Mandiri, kelas 12.8A.12, Kelompok 01: Heriyanto (12250129) dan
Ahmad Faozi (12250156). Dikumpulkan 22 Oktober 2026.

Masalah prediksi yang sama sejak Tugas 02: dari nilai rapor tahun ajaran *t*, apakah seorang siswa akan masuk 25% nilai
terendah angkatannya pada semester ganjil *t+1*? Klasifikasi biner, y = 1 berisiko, y = 0 aman.

### Data

Data asli adalah leger nilai rapor anonim dari sekolah mitra penelitian. Data itu menyangkut anak di bawah umur, jadi
**tidak dipublikasikan**, begitu pula model terlatih dan hasil olahannya. Tanpa file data, notebook berjalan dalam
**mode demo** dengan data sintetis. Mode demo dibuat oleh `data_demo.py` (data sintetis dengan kolom yang sama). Angka dari mode demo bukan hasil penelitian; hasil sebenarnya ada di
laporan yang dikumpulkan ke dosen.

Notebook di repo ini sama dengan yang dikumpulkan, kecuali nama sekolah yang diganti "sekolah mitra penelitian" dan tambahan mode demo.

### Menjalankan

- **Colab:** buka `Tugas04_Kelompok01_Tuning_SHAP.ipynb`, unggah file data (kalau punya akses) lewat panel Files, lalu Runtime > Run all.
- **Lokal:**

```bash
pip install -r requirements.txt jupyter
jupyter nbconvert --to notebook --execute "Tugas04_Kelompok01_Tuning_SHAP.ipynb" --output executed.ipynb
```

### Pengujian

GitHub Actions menjalankan seluruh notebook dengan data demo di setiap push; notebook hasil eksekusi bisa diunduh dari
artifact `executed-notebook`.

---

## English

Hyperparameter tuning of the best models, threshold selection and model explanation with SHAP.

Coursework for Machine Learning (Pembelajaran Mesin), Universitas Nusa Mandiri, class 12.8A.12, Group 01: Heriyanto
(12250129) and Ahmad Faozi (12250156). Submitted on 22 October 2026.

The prediction problem is the same since Assignment 02: from a student's report-card scores in school year *t*, will the
student fall into the bottom 25% of their cohort in the odd semester of *t+1*? Binary classification, y = 1 at risk,
y = 0 safe.

### Data

The real data is an anonymised report-card ledger from a partner school. It concerns minors, so it is **not published**,
and neither are trained models or derived outputs. Without the data file the notebook runs in **demo mode** on synthetic
data. Demo mode comes from `data_demo.py` (synthetic data with the same columns). Numbers from demo mode are not research results; the real results are in the report submitted to the
lecturer.

The notebook here is the submitted one, except that the school's name is replaced with "partner school" and demo mode is added.

### Running

- **Colab:** open `Tugas04_Kelompok01_Tuning_SHAP.ipynb`, upload the data file (if you have access) through the Files panel, then Runtime > Run all.
- **Local:**

```bash
pip install -r requirements.txt jupyter
jupyter nbconvert --to notebook --execute "Tugas04_Kelompok01_Tuning_SHAP.ipynb" --output executed.ipynb
```

### Testing

GitHub Actions runs the whole notebook on demo data on every push; the executed notebook is available as the
`executed-notebook` artifact.
