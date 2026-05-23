# Cara Pakai Notebook PiL ESP32

1. Simpan `pil_esp32_plot_rmse.ipynb` di folder yang sama dengan 5 file CSV.
2. Buka dengan Jupyter Notebook, JupyterLab, VS Code, atau Google Colab.
3. Jalankan semua cell dari atas sampai bawah.
4. Output otomatis dibuat:
   - `hasil_rmse_pil_esp32.csv`
   - `laporan_hasil_pil_esp32.md`
   - folder `plots_pil_esp32`
   - folder `detail_output_pil_esp32`

Catatan:
- Notebook memakai parameter yang sama dengan `main.cpp`.
- Default `STRICT_CPP_FILTER = True` agar mendekati perilaku kode ESP32.
- Jika data CSV memiliki arus negatif asli, ubah `STRICT_CPP_FILTER = False` agar baris negatif tidak ikut terhapus.
