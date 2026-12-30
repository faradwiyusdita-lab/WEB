# Dashboard Analisis Prediksi Produksi Padi Lampung

Aplikasi Streamlit untuk analisis regresi linear berganda (OLS) produksi padi berdasarkan curah hujan dan luas panen di Provinsi Lampung tahun 2023, 2024, dan 2025.

## Fitur
- Tombol pilihan tahun 2023, 2024, dan 2025.
- Peta persebaran produksi padi langsung tersedia untuk setiap tahun; tidak memerlukan unggahan GeoJSON.
- Peta dan grafik memakai gambar output dari notebook Google Colab.
- Grafik aktual vs prediksi, kesesuaian OLS, ringkasan produksi dan MAPE.
- Grafik interaktif, tabel data, statistik deskriptif, evaluasi model, dan simulasi prediksi.
- Unduh data hasil analisis ke CSV.

## Menjalankan secara lokal
```bash
pip install -r requirements.txt
streamlit run app.py
```

## Deploy melalui GitHub dan Streamlit Community Cloud
1. Buat repository GitHub baru.
2. Unggah `app.py`, `requirements.txt`, `README.md`, dan folder `assets/` secara utuh.
3. Buka https://share.streamlit.io/ dan hubungkan akun GitHub.
4. Pilih repository, branch `main`, dan main file `app.py`.
5. Klik Deploy.

**Penting:** Folder `assets/` harus ikut diunggah karena berisi peta dan grafik output Colab yang ditampilkan otomatis oleh aplikasi.

## Struktur folder
```text
web_regresi_padi_lampung/
├── app.py
├── requirements.txt
├── README.md
└── assets/
    ├── grafik_evaluasi_ols_2023_2025.png
    ├── grafik_ringkasan_ols_2023_2025.png
    ├── peta_lampung_2023.png
    ├── peta_lampung_2024.png
    └── peta_lampung_2025.png
```
