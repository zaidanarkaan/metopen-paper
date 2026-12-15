# TUGAS PERTEMUAN 1 – BEDAH KOMPONEN AWAL

**Diajukan untuk memenuhi tugas mata kuliah Metodologi Penelitian Praktikum**

**Oleh:**

| NIM | Nama |
|---|---|
| 241524017 | Muhammad Arrafi Reva R.A. |
| 241524031 | Zaidan Arkan Azharuddya A. |

Program Studi Sarjana Terapan Teknik Informatika
Jurusan Teknik Komputer dan Informatika
Politeknik Negeri Bandung
2026

---

## Daftar Isi

1. [Domain spesifik minat](#1-domain-spesifik-minat)
2. [Pertanyaan awal penelitian](#2-pertanyaan-awal-penelitian)
3. [Mengapa memerlukan penelitian ilmiah](#3-mengapa-memerlukan-penelitian-ilmiah)

---

## 1. Domain Spesifik Minat

*Computer Vision*, khususnya pencarian kemiripan citra (*visual image retrieval*) berbasis vektor fitur (*embedding*) pada tangkapan layar game strategi (*Clash of Clans*). Citra layout base diubah menjadi vektor fitur menggunakan model *pre-trained* (CNN atau Vision Transformer seperti DINOv2) untuk menemukan base referensi yang mirip dan merekomendasikan komposisi pasukan yang berhasil meraih 3 bintang pada satu level Town Hall (TH) terpilih.

## 2. Pertanyaan Awal Penelitian

Sejauh mana sistem pencarian kemiripan citra (*visual retrieval*) berbasis model *pre-trained* dapat merekomendasikan komposisi pasukan yang berhasil 3 bintang dari screenshot base pada satu level Town Hall (TH), dibandingkan baseline kelas mayoritas?

## 3. Mengapa Memerlukan Penelitian Ilmiah?

Pertanyaan ini tidak memiliki jawaban siap pakai dan tidak cukup diselesaikan melalui tutorial implementasi biasa karena alasan berikut:

1. **Belum tersedia dataset publik yang sesuai.** Belum ada dataset terbuka yang memasangkan screenshot layout base dengan komposisi pasukan yang berhasil meraih 3 bintang. Dataset harus dikumpulkan dan dilabeli sendiri dengan protokol yang konsisten.
2. **Memerlukan evaluasi terkontrol terhadap baseline.** Sistem *visual retrieval* harus diuji secara objektif apakah benar-benar mengungguli tebakan paling umum (baseline kelas mayoritas) memakai metrik baku (Top-1 Accuracy, Top-3 Accuracy, dan Macro-F1) serta uji signifikansi statistik (uji McNemar pada $\alpha = 0,05$).
3. **Terdapat risiko bias dan kebocoran data (*data leakage*) yang harus dikendalikan:**
   - *Data leakage*: *layout* base atau kreator video yang sama tidak boleh muncul di database referensi sekaligus di data uji, serta elemen HUD (bar pasukan bawah dan identitas pemain) harus dipotong/ditutup agar model tidak membaca label dari ikon pasukan.
   - **Bias sumber video**: video di platform publik cenderung didominasi serangan sukses oleh pemain terampil.
   - **Faktor non-visual**: level *hero*, *equipment*, isi *Clan Castle*, dan keterampilan pemain tidak terlihat pada screenshot base.
4. **Penetapan konteks berbasis bukti empiris.** Pemilihan level TH didasarkan pada analisis data hasil serangan dari Supercell Developer API, bukan sekadar asumsi peneliti.
5. **Menuntut keterulangan (*reproducibility*).** Protokol pelabelan, skema pembagian data, kode eksperimen, serta *random seed* harus terdokumentasi agar penelitian dapat dinilai dan diulang oleh pihak lain.
