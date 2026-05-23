# Laporan Hasil Perhitungan RMSE PiL ESP32 dengan Polinomial OCV Orde 6

Tanggal generate laporan: `2026-05-24 03:02:36`

## 1. Tujuan Analisis

Analisis ini menjalankan ulang logika pada `main.cpp` menggunakan Python Notebook untuk melihat grafik yang terjadi pada proses estimasi SoC baterai. Metode yang dibandingkan adalah Coulomb Counting dan Extended Kalman Filter. Model tegangan menggunakan ECM 1-RC Thevenin dan fungsi OCV berbasis polinomial orde 6.

## 2. Dataset yang Digunakan

- `h-charge_rest_60m.csv` dengan mode `charge`
- `h-DCC-4.4A-2.5V.csv` dengan mode `discharge`
- `h-Dynamic_Profiling_(Urban Load).csv` dengan mode `discharge`
- `h-charging_7.33A-rest 2h.csv` dengan mode `mixed`
- `h-DCC_4.4A_2.5V-CCV_6.6_3.65V-DCC_4.4A_2.5V.csv` dengan mode `mixed`

## 3. Konfigurasi Parsing Data

- Folder kerja: `c:\Users\zenaj\Documents\Courses\Sms 8\Simulasi-Cell-B\Simulasi Proccessor In the Loop\pil-soc\data`
- Filter mengikuti `main.cpp`: `True`
- Jika filter bernilai `True`, baris yang mengandung karakter `*` atau `-` akan dilewati.
- Catatan penting: filter `-` dapat menghapus baris valid jika data mentah memiliki arus negatif.

## 4. Parameter Kapasitas Baterai

- `Q_AH` = `20.798555`
- `Q_COULOMB` = `74874.8` As
- `INITIAL_SOC_TRUE` = `0.9414`
- `INITIAL_MEMORY_LOSS` = `0.1`
- `INITIAL_SOC_ALGORITHM` = `0.8414`

## 5. Koefisien Polinomial OCV-SoC Orde 6

Rumus:

```text
OCV(z) = p0 + p1*z + p2*z^2 + p3*z^3 + p4*z^4 + p5*z^5 + p6*z^6
```

- `p0` = `2.664967`
- `p1` = `9.485166`
- `p2` = `-58.074182`
- `p3` = `169.872070`
- `p4` = `-250.913864`
- `p5` = `179.845768`
- `p6` = `-49.353787`

## 6. Lookup Table ECM 1-RC Thevenin

| SoC | R0 (Ohm) | R1 (Ohm) | C1 (F) |
| :--- | :--- | :--- | :--- |
| 0.000000 | 0.006050 | 0.009500 | 11281.150000 |
| 0.090902 | 0.002800 | 0.002506 | 20591.860000 |
| 0.204618 | 0.002800 | 0.002207 | 24841.480000 |
| 0.318054 | 0.002900 | 0.002212 | 15061.400000 |
| 0.431697 | 0.002700 | 0.002372 | 20897.750000 |
| 0.545421 | 0.002400 | 0.002436 | 19607.700000 |
| 0.659070 | 0.002900 | 0.002374 | 15177.970000 |
| 0.772787 | 0.002200 | 0.002345 | 16580.740000 |
| 0.886430 | 0.002800 | 0.002684 | 24189.080000 |

## 7. Parameter Noise EKF

- `Q_NOISE_00` = `1e-06`
- `Q_NOISE_11` = `0.0001`
- `R_NOISE_BASE` = `0.0002`
- `P_INIT[0][0]` = `0.1`
- `P_INIT[1][1]` = `0.01`

## 8. Hasil RMSE

| Nama Dataset | Mode | Total Sampel | Baris Skip | RMSE SoC CC (%) | RMSE SoC EKF (%) | RMSE Tegangan EKF (mV) | Final SoC Referensi | Final SoC CC | Final SoC EKF |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| h-charge_rest_60m.csv | charge | 10031 | 0 | 2.6234 | 45.6078 | 11.0128 | 1.0000 | 1.0000 | 1.0000 |
| h-DCC-4.4A-2.5V.csv | discharge | 8512 | 0 | 9.3508 | 2.7925 | 3.5570 | 0.0000 | 0.0000 | 0.0000 |
| h-Dynamic_Profiling_(Urban Load).csv | discharge | 6592 | 0 | 8.9756 | 2.4269 | 4.1277 | 0.0000 | 0.0000 | 0.0000 |
| h-charging_7.33A-rest 2h.csv | mixed | 11889 | 0 | 4.8204 | 30.2132 | 23.7221 | 1.0000 | 1.0000 | 0.9922 |
| h-DCC_4.4A_2.5V-CCV_6.6_3.65V-DCC_4.4A_2.5V.csv | mixed | 15746 | 0 | 2.5366 | 39.8193 | 25.8229 | 1.0000 | 1.0000 | 0.2636 |

## 9. File Detail Output

- `h-charge_rest_60m.csv` → `detail_output_pil_esp32/h-charge_rest_60m_detail_output.csv`
- `h-DCC-4.4A-2.5V.csv` → `detail_output_pil_esp32/h-DCC-4.4A-2.5V_detail_output.csv`
- `h-Dynamic_Profiling_(Urban Load).csv` → `detail_output_pil_esp32/h-Dynamic_Profiling_Urban_Load__detail_output.csv`
- `h-charging_7.33A-rest 2h.csv` → `detail_output_pil_esp32/h-charging_7.33A-rest_2h_detail_output.csv`
- `h-DCC_4.4A_2.5V-CCV_6.6_3.65V-DCC_4.4A_2.5V.csv` → `detail_output_pil_esp32/h-DCC_4.4A_2.5V-CCV_6.6_3.65V-DCC_4.4A_2.5V_detail_output.csv`

## 10. File Plot yang Dihasilkan

- Kurva OCV: `plots_pil_esp32/00_ocv_vs_soc.png`
- Turunan OCV: `plots_pil_esp32/00_docv_dsoc.png`
- Ringkasan RMSE SoC: `plots_pil_esp32/summary_rmse_soc_cc_vs_ekf.png`
- Ringkasan RMSE Tegangan: `plots_pil_esp32/summary_rmse_voltage_ekf.png`
- Dataset `h-charge_rest_60m.csv`:
  - `current`: `plots_pil_esp32/h-charge_rest_60m_01_current_profile.png`
  - `voltage`: `plots_pil_esp32/h-charge_rest_60m_02_voltage_meas_vs_pred.png`
  - `soc`: `plots_pil_esp32/h-charge_rest_60m_03_soc_comparison.png`
  - `soc_error`: `plots_pil_esp32/h-charge_rest_60m_04_soc_error.png`
  - `voltage_error`: `plots_pil_esp32/h-charge_rest_60m_05_voltage_error.png`
  - `kalman_gain`: `plots_pil_esp32/h-charge_rest_60m_06_kalman_gain.png`
- Dataset `h-DCC-4.4A-2.5V.csv`:
  - `current`: `plots_pil_esp32/h-DCC-4.4A-2.5V_01_current_profile.png`
  - `voltage`: `plots_pil_esp32/h-DCC-4.4A-2.5V_02_voltage_meas_vs_pred.png`
  - `soc`: `plots_pil_esp32/h-DCC-4.4A-2.5V_03_soc_comparison.png`
  - `soc_error`: `plots_pil_esp32/h-DCC-4.4A-2.5V_04_soc_error.png`
  - `voltage_error`: `plots_pil_esp32/h-DCC-4.4A-2.5V_05_voltage_error.png`
  - `kalman_gain`: `plots_pil_esp32/h-DCC-4.4A-2.5V_06_kalman_gain.png`
- Dataset `h-Dynamic_Profiling_(Urban Load).csv`:
  - `current`: `plots_pil_esp32/h-Dynamic_Profiling_Urban_Load__01_current_profile.png`
  - `voltage`: `plots_pil_esp32/h-Dynamic_Profiling_Urban_Load__02_voltage_meas_vs_pred.png`
  - `soc`: `plots_pil_esp32/h-Dynamic_Profiling_Urban_Load__03_soc_comparison.png`
  - `soc_error`: `plots_pil_esp32/h-Dynamic_Profiling_Urban_Load__04_soc_error.png`
  - `voltage_error`: `plots_pil_esp32/h-Dynamic_Profiling_Urban_Load__05_voltage_error.png`
  - `kalman_gain`: `plots_pil_esp32/h-Dynamic_Profiling_Urban_Load__06_kalman_gain.png`
- Dataset `h-charging_7.33A-rest 2h.csv`:
  - `current`: `plots_pil_esp32/h-charging_7.33A-rest_2h_01_current_profile.png`
  - `voltage`: `plots_pil_esp32/h-charging_7.33A-rest_2h_02_voltage_meas_vs_pred.png`
  - `soc`: `plots_pil_esp32/h-charging_7.33A-rest_2h_03_soc_comparison.png`
  - `soc_error`: `plots_pil_esp32/h-charging_7.33A-rest_2h_04_soc_error.png`
  - `voltage_error`: `plots_pil_esp32/h-charging_7.33A-rest_2h_05_voltage_error.png`
  - `kalman_gain`: `plots_pil_esp32/h-charging_7.33A-rest_2h_06_kalman_gain.png`
- Dataset `h-DCC_4.4A_2.5V-CCV_6.6_3.65V-DCC_4.4A_2.5V.csv`:
  - `current`: `plots_pil_esp32/h-DCC_4.4A_2.5V-CCV_6.6_3.65V-DCC_4.4A_2.5V_01_current_profile.png`
  - `voltage`: `plots_pil_esp32/h-DCC_4.4A_2.5V-CCV_6.6_3.65V-DCC_4.4A_2.5V_02_voltage_meas_vs_pred.png`
  - `soc`: `plots_pil_esp32/h-DCC_4.4A_2.5V-CCV_6.6_3.65V-DCC_4.4A_2.5V_03_soc_comparison.png`
  - `soc_error`: `plots_pil_esp32/h-DCC_4.4A_2.5V-CCV_6.6_3.65V-DCC_4.4A_2.5V_04_soc_error.png`
  - `voltage_error`: `plots_pil_esp32/h-DCC_4.4A_2.5V-CCV_6.6_3.65V-DCC_4.4A_2.5V_05_voltage_error.png`
  - `kalman_gain`: `plots_pil_esp32/h-DCC_4.4A_2.5V-CCV_6.6_3.65V-DCC_4.4A_2.5V_06_kalman_gain.png`

## 11. Variabel Utama pada File Detail Output

- `time_s`: waktu pengujian dalam detik.
- `dt`: selisih waktu antar sampel.
- `current_raw`: arus mentah dari CSV.
- `current_used`: arus setelah disesuaikan dengan mode charge, discharge, atau mixed.
- `voltage_meas`: tegangan terukur dari CSV.
- `soc_true`: SoC referensi hasil integrasi dari initial SOC.
- `soc_cc`: estimasi SoC menggunakan Coulomb Counting.
- `soc_ekf`: estimasi SoC menggunakan EKF.
- `v_rc`: tegangan polarisasi RC.
- `voltage_pred`: tegangan prediksi EKF.
- `err_soc_cc`: error SoC Coulomb Counting terhadap SoC referensi.
- `err_soc_ekf`: error SoC EKF terhadap SoC referensi.
- `err_voltage`: error tegangan, yaitu tegangan terukur dikurangi tegangan prediksi.
- `R0`, `R1`, `C1`: parameter ECM hasil interpolasi terhadap SoC.
- `tau`: konstanta waktu RC.
- `alpha`: faktor eksponensial RC.
- `OCV_pred`: nilai OCV hasil polinomial.
- `h0_dOCV_dSOC`: turunan OCV terhadap SoC yang dipakai sebagai Jacobian.
- `R_eff`: measurement noise efektif.
- `K0`, `K1`: Kalman Gain.
- `innovation_error_v`: inovasi tegangan pada update EKF.

## 12. Catatan Kritis

1. Nilai `soc_true` pada notebook ini bukan hasil pengukuran SoC laboratorium langsung. Nilai tersebut dibentuk dari `INITIAL_SOC_TRUE` dan integrasi arus, sama seperti pendekatan pada `main.cpp`.
2. Jika CSV asli memiliki arus negatif, penggunaan filter `line.indexOf("-") >= 0` pada `main.cpp` berisiko membuang data valid.
3. RMSE SoC EKF yang lebih kecil dari Coulomb Counting menunjukkan EKF membantu koreksi estimasi menggunakan tegangan, tetapi kesimpulan ini tetap bergantung pada kualitas fungsi OCV, parameter ECM, dan noise tuning.
4. RMSE tegangan yang besar dapat menunjukkan mismatch antara model ECM, parameter R0/R1/C1, kurva OCV, atau noise measurement.
5. Dataset mixed lebih sensitif terhadap logika perubahan fase charging karena fase charging hanya diaktifkan saat `voltage <= 2.65`.

## 13. Format Ringkas untuk Dikirim ke ChatGPT

```text
Saya menjalankan notebook PiL ESP32 untuk membandingkan Coulomb Counting dan EKF.
Berikut hasil RMSE:

| Nama Dataset | Mode | Total Sampel | Baris Skip | RMSE SoC CC (%) | RMSE SoC EKF (%) | RMSE Tegangan EKF (mV) | Final SoC Referensi | Final SoC CC | Final SoC EKF |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| h-charge_rest_60m.csv | charge | 10031 | 0 | 2.6234 | 45.6078 | 11.0128 | 1.0000 | 1.0000 | 1.0000 |
| h-DCC-4.4A-2.5V.csv | discharge | 8512 | 0 | 9.3508 | 2.7925 | 3.5570 | 0.0000 | 0.0000 | 0.0000 |
| h-Dynamic_Profiling_(Urban Load).csv | discharge | 6592 | 0 | 8.9756 | 2.4269 | 4.1277 | 0.0000 | 0.0000 | 0.0000 |
| h-charging_7.33A-rest 2h.csv | mixed | 11889 | 0 | 4.8204 | 30.2132 | 23.7221 | 1.0000 | 1.0000 | 0.9922 |
| h-DCC_4.4A_2.5V-CCV_6.6_3.65V-DCC_4.4A_2.5V.csv | mixed | 15746 | 0 | 2.5366 | 39.8193 | 25.8229 | 1.0000 | 1.0000 | 0.2636 |

Parameter utama:
Q_AH = 20.798555
Q_COULOMB = 74874.8
Q_NOISE_00 = 1e-06
Q_NOISE_11 = 0.0001
R_NOISE_BASE = 0.0002
P_INIT = [[0.1, 0.0], [0.0, 0.01]]
Initial SOC true = 0.9414
Initial SOC algorithm = 0.8414

Tolong analisis apakah hasil EKF saya sudah wajar, dataset mana yang bermasalah, dan bagian model mana yang perlu diperbaiki.
```
