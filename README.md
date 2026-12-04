Program Analisis Data Hujan dan Perhitungan Hujan Rencana

Deskripsi
Program ini merupakan aplikasi berbasis Python dengan framework Streamlit yang dirancang untuk membantu proses analisis data curah hujan, perhitungan hujan rencana, dan analisis debit banjir rencana.

Program ini dibuat untuk mempermudah proses perhitungan hidrologi, meningkatkan efisiensi analisis, serta mengurangi kemungkinan kesalahan perhitungan manual.

Fitur Program
1. Input dan pengolahan data curah hujan.
2. Analisis distribusi probabilitas:
   - Distribusi Normal
   - Distribusi Gumbel
   - Distribusi Log Normal
   - Distribusi Log Pearson III
3. Uji kesesuaian distribusi:
   - Chi-Square
   - Smirnov-Kolmogorov
4. Perhitungan hujan rencana berdasarkan periode ulang.
5. Perhitungan intensitas hujan menggunakan metode Mononobe.
6. Perhitungan debit banjir rencana menggunakan metode Nakayasu.
7. Visualisasi hasil perhitungan dan ekspor data ke Excel.

Teknologi
- Python
- Streamlit
- Pandas
- NumPy
- SciPy
- Matplotlib
- Openpyxl

Cara Menjalankan Program

Install library yang dibutuhkan:

```bash
pip install -r requirements.txt
```

Jalankan aplikasi:

```bash
streamlit run app.py
```

## Penggunaan
1. Masukkan data curah hujan.
2. Lakukan analisis distribusi dan uji kesesuaian.
3. Tentukan periode ulang hujan.
4. Masukkan parameter DAS.
5. Lakukan perhitungan intensitas hujan dan debit banjir rencana.
6. Lihat hasil analisis dan unduh hasil perhitungan.

## Pengembang
Program ini dikembangkan sebagai proyek pembelajaran pemrograman Python dalam bidang Teknik Sipil, khususnya hidrologi.
