# SIMUTEH – Sistem Pemeriksaan Mutu Daun Teh Berbasis Citra
Evaluasi Hasil Belajar Praktikum Computer Vision (Pertemuan 1 – 12)  
Program Studi Teknik Informatika, Fakultas Sains dan Teknologi  
Universitas Muhammadiyah Sukabumi (UMMI)

---

## Identitas Mahasiswa
- **Nama**: Muhammad Fahmi
- **NIM**: 2330511082
- **Kelas**: TI-7B
- **SEED**: 1986
- **Repository GitHub**: https://github.com/mfmd1086-beep/SIMUTEH-2330511082.git
- **Tag Versi Terakhir**: `v0.3-morfologi`
- **Daftar Tag Rilis**:
  - `v0.1-praproses` (Pertemuan 1–4)
  - `v0.2-tepi` (Pertemuan 5: Deteksi Tepi)
  - `v0.3-morfologi` (Pertemuan 6: Morfologi & Komponen Terhubung)
  - `v0.4-segmentasi` (Pertemuan 7: Segmentasi Citra & Progress Report Pra-UTS) — menyusul
  - `v0.5-fitur` (Pertemuan 9: Ekstraksi Fitur Bentuk, Warna, Tekstur & Titik Kunci) — menyusul
  - `v0.6-geometri` (Pertemuan 10: Transformasi Geometri & Pencocokan Citra) — menyusul
  - `v0.7-klasifikasi` (Pertemuan 11: Klasifikasi Citra Berbasis Fitur Rekayasa — KNN & SVM) — menyusul
  - `v0.8-cnn` (Pertemuan 12: CNN Sederhana & Transfer Learning MobileNetV2) — menyusul

---

## Deskripsi Singkat Kasus
SIMUTEH dirancang untuk membantu kelompok tani teh rakyat di Kabupaten Sukabumi menyortir mutu daun teh berdasarkan tingkat keparahan penyakit cacar daun (*blister blight*, disebabkan jamur *Exobasidium vexans*). Sistem memproses foto daun di atas nampan sortir dari kamera telepon genggam untuk menghasilkan rekomendasi kelas mutu (**Sehat**, **Ringan**, atau **Berat**) secara objektif di bawah variasi pencahayaan lapangan (normal, gelap, terang, kontras rendah, bayangan).

---

## Struktur Repositori
> Sesuaikan pohon berkas ini dengan isi repositori Anda yang sebenarnya.
```text
simuteh-2330511082/
├── data/
│   └── sintetis/              # Dataset citra sintetis + label.csv
│       ├── citra/             # Citra masukan lapangan
│       ├── bersih/            # Citra acuan tanpa gangguan
│       ├── mask_daun/         # Mask biner area daun
│       └── mask_bercak/       # Mask biner area bercak
├── notebook/
│   ├── [notebook P1–P4]       # Praproses (konfigurasi E dari Evaluasi P1–P4)
│   ├── P5_tepi.ipynb          # P5: Gradien citra, operator tepi & Canny
│   └── P6_morfologi.ipynb     # P6: Morfologi, komponen terhubung & modul bercak
├── src/
│   ├── buat_dataset_sintetis.py # Pembangkit dataset sintetis
│   ├── praproses.py             # Modul rangkaian praproses SIMUTEH (v0.1)
│   └── bercak.py                # Modul analisis bercak & klasifikasi mutu (v0.3)
├── hasil/                     # Berkas keluaran (.csv, .png, .json), termasuk param_praproses.json
├── laporan/                   # Laporan dan slide presentasi
├── requirements.txt           # Daftar pustaka Python yang dibutuhkan
└── README.md                  # Dokumentasi reprodusibilitas proyek
```

---

## Cara Menjalankan Proyek

### 1. Persiapan Lingkungan & Pustaka
Pastikan Python 3.10 atau lebih baru terpasang:
```bash
python -m venv .venv
# Windows (PowerShell):
.\.venv\Scripts\Activate.ps1
# Linux/macOS:
source .venv/bin/activate
```
Pasang dependensi:
```bash
pip install -r requirements.txt
```

### 2. Pembangkitan Dataset Sintetis
```bash
python src/buat_dataset_sintetis.py
```

### 3. Parameter Praproses
Simpan parameter praproses di `hasil/param_praproses.json` (konfigurasi E dari Evaluasi P1–P4).

### 4. Eksekusi Notebook
Jalankan secara berurutan dengan *Restart & Run All*:
1. `notebook/P5_tepi.ipynb`
2. `notebook/P6_morfologi.ipynb`

---

## Cara Menggunakan Modul Analisis Daun (`src/bercak.py`)

Modul `bercak.py` menerima citra hasil `praproses.py` dan mengembalikan kamus hasil analisis:
```python
from praproses import praproses
from bercak import analisis_daun

h = analisis_daun(praproses(img_bgr, PARAM))   # img_bgr: citra BGR

print("Jumlah bercak :", h["jumlah_bercak"])
print("Persen bercak :", h["persen_bercak"], "%")
print("Kelas mutu    :", h["kelas"])
print("Detail bercak :", h["bercak"])
```

---

## Ringkasan Hasil Evaluasi

### Pertemuan 1–4: Akuisisi & Rangkaian Praproses (`v0.1-praproses`)
- **Kanal Terpilih**: [isi kanal dan nilai KB hasil Anda].
- **Rangkaian Praproses Baku**: [isi tahapan dan parameter hasil Anda].

### Pertemuan 5: Deteksi Tepi (`v0.2-tepi`)
- **Canny kanal R sesudah praproses** (sigma 2, ambang 30/90): F1 tepi **0,972**.
- **Ambang otomatis**: ambang dari median gagal pada Gray kontras rendah; ambang persentil (q = 98) berhasil (F1 kanal R **0,988**).
- **Keputusan Pemakaian Tepi**: tepi dipakai sebagai pemeriksa batas, bukan untuk menghitung luas bercak.

### Pertemuan 6: Morfologi & Komponen Terhubung (`v0.3-morfologi`)
- **Operasi Morfologi**: opening + closing dengan elemen penstruktur elips 5×5.
- **Komponen Terhubung & Penyaringan**: konektivitas 8, `luas >= 20`, `kebulatan >= 0,5`, `rasio aspek <= 1,8`.
- **Kinerja Modul `bercak.py` (60 Citra)**:
  - Akurasi kelas mutu: **0,983**
  - Galat persen bercak: **0,335** poin
  - Korelasi persen prediksi vs acuan: **0,967**
  - Satu kesalahan klasifikasi: `teh_025`

---

## Git
```bash
git add . && git commit -m "P5: deteksi tepi dan keputusan pemakaian"
git tag v0.2-tepi
git add . && git commit -m "P6: morfologi dan bercak.py"
git tag v0.3-morfologi && git push && git push --tags
```
