# Teachable Machine Python (Multi-Class)

Aplikasi desktop berbasis Python untuk mengenali **benda**, **gestur tangan**, dan **wajah** secara real-time lewat kamera. Kamu bisa merekam contoh gambar sendiri, melatih model langsung di aplikasi, lalu melihat hasil prediksinya saat itu juga, mirip konsep Google Teachable Machine tetapi berjalan di komputer sendiri.

> Proyek ini dibuat sebagai latihan belajar machine learning dan computer vision dengan Python.

## Fitur

- **Tab Benda**: rekam contoh beberapa kelas benda, latih model, lalu kenali benda lewat kamera.
- **Tab Gestur Tangan**: deteksi tangan dan landmark-nya dengan MediaPipe, lalu klasifikasikan gestur.
- **Tab Wajah**: lacak wajah dan landmark-nya.
- **Antarmuka desktop** dengan PySide6.
- [ISI: tambahkan fitur lain yang sudah jalan, misalnya efek suara atau stiker, deteksi dua tangan, dll. Hapus baris ini kalau belum ada.]

## Teknologi

| Bagian | Library |
| --- | --- |
| Antarmuka | PySide6 |
| Deteksi tangan dan wajah | MediaPipe |
| Pengolahan gambar | [ISI: OpenCV / NumPy, cek di requirements.txt] |
| Model klasifikasi | [ISI: scikit-learn / TensorFlow / lainnya, cek di ml_engine.py] |
| Manajemen paket | pip / uv |

## Struktur Proyek

```
.
├── app.py                  # Titik masuk aplikasi dan antarmuka utama
├── ml_engine.py            # Pelatihan dan prediksi model
├── hand_tracker.py         # Deteksi tangan (MediaPipe)
├── face_tracker.py         # Deteksi wajah (MediaPipe)
├── object_features.py      # Ekstraksi fitur untuk klasifikasi benda
├── download_models.py      # Mengunduh model yang dibutuhkan
├── download_hand_model.py  # Mengunduh model deteksi tangan
├── requirements.txt        # Daftar dependensi
├── pyproject.toml          # Konfigurasi proyek
└── uv.lock                 # Versi dependensi yang dikunci (uv)
```

## Cara Menjalankan

### 1. Prasyarat

- Python 3.10 atau lebih baru [ISI: sesuaikan dengan versi yang kamu pakai]
- Webcam
- Git

### 2. Clone repositori

```bash
git clone https://github.com/Pahriyann/Project-1.git
cd Project-1
```

### 3. Buat virtual environment (disarankan)

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

### 4. Install dependensi

```bash
pip install -r requirements.txt
```

Kalau memakai [uv](https://docs.astral.sh/uv/):

```bash
uv sync
```

### 5. Unduh model

```bash
python download_models.py
python download_hand_model.py
```

> [ISI: pastikan urutan dan kebutuhan kedua skrip ini benar. Cukup satu saja yang perlu dijalankan atau keduanya?]

### 6. Jalankan aplikasi

```bash
python app.py
```

## Cara Pakai

1. Pilih tab yang diinginkan (Benda, Gestur Tangan, atau Wajah).
2. Tambahkan kelas baru dan beri nama, misalnya "botol" atau "jempol".
3. Arahkan kamera, lalu rekam beberapa contoh untuk tiap kelas.
4. Latih model.
5. Lihat hasil prediksi secara real-time.

[ISI: tambahkan screenshot atau GIF demo di sini, misalnya `![Demo](docs/demo.gif)`]

## Catatan

- Akurasi bergantung pada pencahayaan dan jumlah contoh. Semakin beragam contoh yang direkam, semakin baik hasilnya.
- Pastikan kamera tidak sedang dipakai aplikasi lain.

## Rencana Pengembangan

- [ ] Dapat dijalankan via web browser agar orang dapat mengakses ini
- [ ] Dapat ngetrack jenis benda dengan jelas, dan tidak ada bug saat track benda
- [ ] Dapat ngetrack dua tangan sekaligus
- [ ] Memperbanyak hal - hal interaktif agar tidak kosong kosong bgt

## Pembuat

**Fachrian Rizkyansyah Putra**, mahasiswa Universitas Islam Indonesia, Prodi Informatika.
GitHub: [@Pahriyann](https://github.com/Pahriyann)
