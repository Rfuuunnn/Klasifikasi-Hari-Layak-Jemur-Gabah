# Klasifikasi Hari Layak Jemur Gabah di Kabupaten Konawe

Proyek UAS Kecerdasan Buatan (EEA63032). Sistem ini mengklasifikasikan apakah suatu hari **layak untuk menjemur gabah** berdasarkan data cuaca harian Kabupaten Konawe, lalu memberi rekomendasi dengan tingkat keyakinan.

Metode: **QDA** dan **Nearest Centroid** (machine learning klasik), digabung dengan **forward chaining** dan **certainty factor** (penalaran berbasis aturan).

## Masalah
Gabah yang dijemur pada hari berawan atau hujan menjadi lembap, berjamur, dan harga jualnya turun. Petani umumnya memilih hari jemur dari kebiasaan dan perkiraan pribadi. Sistem ini membantu mengambil keputusan berdasarkan data cuaca.

## Data
| Keterangan | Isi |
|---|---|
| Sumber | [Open-Meteo](https://open-meteo.com) (Historical Weather API) |
| Lisensi | CC BY 4.0 |
| Lokasi | 3,75°S 122,00°E (Konawe) |
| Periode | 1 Januari 2015 - 30 November 2026 |
| Jumlah data | 4.352 hari (tanpa nilai kosong dan tanpa duplikat) |
| Berkas | `data/` (atau unduh sendiri dari Open-Meteo dengan koordinat di atas) |

Variabel harian: suhu maksimum dan minimum, kecepatan angin maksimum, radiasi gelombang pendek, curah hujan, jam hujan, durasi sinar matahari, kelembapan relatif rata-rata, dan tutupan awan.

**Label** dibuat dari aturan: hari dinyatakan *layak jemur* bila curah hujan < 5 mm **dan** kelembapan rata-rata < 80%. Hasil: 687 hari layak (15,8%) dan 3.665 hari tidak layak (84,2%).

## Metode
1. **Fitur (9):** suhu maksimum, suhu minimum, kecepatan angin, radiasi, durasi sinar matahari, tutupan awan, bulan, hari ke-n dalam tahun, hari dalam seminggu. Curah hujan, jam hujan, dan kelembapan **dikeluarkan** dari fitur karena dipakai membuat label (mencegah kebocoran).
2. **Pembagian data:** 90:10 berstrata, `random_state=42` (3.916 latih, 436 uji).
3. **Preprocessing:** `StandardScaler` (numerik) dan `OneHotEncoder` (bulan, hari).
4. **Penyeimbangan kelas:** SMOTE, diterapkan hanya pada data latih di dalam pipeline (juga di dalam tiap lipatan validasi silang).
5. **Model:** QDA dan Nearest Centroid.
6. **Evaluasi:** validasi silang 5-fold pada data latih, lalu confusion matrix, presisi, recall, dan F1 (kelas Layak) pada data uji.

## Hasil
Data uji 436 hari (367 tidak layak, 69 layak). Presisi, recall, dan F1 untuk kelas *Layak*.

| Model | Akurasi | Presisi | Recall | F1 | F1 validasi silang (5-fold) |
|---|---|---|---|---|---|
| QDA | 0,856 | 0,523 | 1,000 | 0,687 | 0,560 ± 0,063 |
| Nearest Centroid | 0,883 | 0,579 | 0,957 | 0,721 | 0,696 ± 0,023 |

Nearest Centroid lebih baik dan lebih stabil antar lipatan. Presisi kelas Layak sekitar 0,58, artinya sekitar 4 dari 10 prediksi "layak" keliru (lihat bagian Etika).

## Sistem pakar (forward chaining + certainty factor)
- **15 aturan IF-THEN** dalam dua tingkat: tingkat 1 mengubah data cuaca menjadi fakta perantara (langit cerah, sinar cukup, radiasi tinggi, dan seterusnya), tingkat 2 menyimpulkan `layak_jemur` dari fakta tersebut.
- Mesin inferensi mengulang sampai tidak ada aturan baru yang terpicu.
- CF kesimpulan = CF aturan × CF premis terkecil. CF beberapa aturan digabung dengan rumus MYCIN.
- Ambang (misalnya "awan rendah") dihitung dari persentil data latih.
- **Gabungan dengan model:** peluang model diubah menjadi `CF_model = 0,6 × (2p - 1)`, lalu digabung dengan CF aturan menjadi `CF_akhir`. `CF_akhir >= 0,3` berarti layak, `<= -0,3` tidak layak, selain itu *perlu diperiksa*.

## Aplikasi
Antarmuka Gradio (slider cuaca, hasil rekomendasi, meter keyakinan, dan daftar aturan terpicu).

Menjalankan di Google Colab:
1. Buka `klasifikasi_jemur_gabah.ipynb` di Colab.
2. Unggah berkas CSV Open-Meteo, lalu sesuaikan `FILE_PATH` di sel pemuatan data.
3. Jalankan semua sel (**Runtime → Run all**). Tautan aplikasi muncul di sel "Aplikasi Gradio".

Atau lokal: `pip install -r requirements.txt` lalu jalankan notebook dengan Jupyter.

## Etika dan keterbatasan
- **Bias dan keterbatasan data:** data historis Open-Meteo berasal dari model reanalisis (bukan sensor lapangan) dan hanya satu titik koordinat. Label dibuat dari aturan buatan sendiri, dan kelas tidak seimbang (15,8% layak).
- **Privasi:** hanya data cuaca publik, tidak ada data pribadi (sesuai UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi).
- **Risiko salah prediksi:** sekitar 42% prediksi "layak" keliru (presisi 0,58), sehingga gabah bisa terkena hujan.
- **Mitigasi:** sistem menampilkan tingkat keyakinan dan zona *perlu diperiksa*, dan pengguna tetap diminta memeriksa langit dan prakiraan cuaca setempat. Sistem adalah alat bantu keputusan, bukan jaminan.
- **SDGs:** SDG 2 (Tanpa Kelaparan) dan SDG 13 (Penanganan Perubahan Iklim).

## Struktur repositori
```
.
├── README.md
├── requirements.txt
├── PERNYATAAN_PENGGUNAAN_AI.md
├── klasifikasi_jemur_gabah.ipynb   # notebook utama
├── data/                            # CSV Open-Meteo (atau tautan sumbernya)
└── eksplorasi/                      # notebook eksplorasi awal
```

## Penulis
- Nama: **[isi nama]**
- NIM: **[isi NIM]**
- Program studi: **[isi program studi]**
- Dosen pengampu: Rizal Adi Saputra, S.T., M.Kom.

## Lisensi
- Data: Open-Meteo, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Sertakan atribusi ke Open-Meteo bila data dipakai ulang.
- Kode: **[isi lisensi, misalnya MIT]**
