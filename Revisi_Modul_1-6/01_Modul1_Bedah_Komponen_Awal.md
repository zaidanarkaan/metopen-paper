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

1. [Domain spesifik minat](#1-sebutkan-domain-spesifik-minat-anda)
2. [Pertanyaan awal penelitian](#2-tuliskan-satu-pertanyaan-awal-yang-menurut-anda-penting-untuk-dijawab-dalam-domain-tersebut)
3. [Mengapa memerlukan penelitian ilmiah](#3-mengapa-pertanyaan-tersebut-memerlukan-penelitian-ilmiah-dan-tidak-cukup-diselesaikan-dengan-tutorial-biasa)

---

## 1. Sebutkan domain spesifik minat Anda

Computer Vision, khususnya pencarian kemiripan citra (*visual image retrieval*) berbasis representasi fitur (*embedding*) pada tangkapan layar game strategi (*Clash of Clans*). Citra layout base diolah menjadi vektor fitur visual menggunakan model *pre-trained* (CNN atau Vision Transformer seperti DINOv2) untuk menemukan base referensi yang mirip dan merekomendasikan komposisi pasukan yang berhasil 3 bintang pada satu level Town Hall tertentu.

## 2. Tuliskan satu pertanyaan awal yang menurut Anda penting untuk dijawab dalam domain tersebut

Sejauh mana sistem pencarian kemiripan citra (*visual retrieval*) berbasis model *pre-trained* dapat merekomendasikan komposisi pasukan yang berhasil 3 bintang dari screenshot base pada satu level Town Hall (TH), dibandingkan baseline sederhana?

## 3. Mengapa pertanyaan tersebut memerlukan penelitian ilmiah dan tidak cukup diselesaikan dengan tutorial biasa?

Pertanyaan ini tidak punya jawaban siap pakai, dan tutorial biasa tidak cukup karena:

1. **Belum ada dataset publik.** Belum ada dataset yang memasangkan screenshot base dengan komposisi pasukan yang berhasil 3 bintang. Dataset harus dirancang, dikumpulkan, dan dilabeli sendiri dengan protokol yang jelas dan dapat dipertanggungjawabkan.

2. **Perlu pengujian terkontrol terhadap baseline.** Penelitian ini harus menguji apakah sistem *visual retrieval* benar-benar lebih baik daripada baseline sederhana (kelas mayoritas), dengan eksperimen terkontrol, metrik baku (Top-1 accuracy, Top-3 accuracy, dan Macro-F1), serta uji signifikansi statistik.

3. **Ada risiko validitas yang harus dikendalikan:**
   - *Data leakage*: base atau kreator yang sama tidak boleh muncul sekaligus di database referensi dan data uji.
   - *Bias data YouTube*: serangan sukses lebih sering diunggah oleh pemain yang terampil.
   - *Konsistensi pelabelan*: pengelompokan kelas komposisi pasukan harus konsisten antar sampel.
   - *Variabel pengganggu yang tidak terlihat*: level hero, *equipment/gear*, isi *Clan Castle*, dan skill pemain tidak tampak dari screenshot base.

   Tanpa perancangan ilmiah, akurasi yang tampak tinggi bisa menyesatkan.

4. **Pemilihan konteks harus berbasis bukti.** Level TH yang diteliti dipilih dari statistik hasil serangan (dikumpulkan lewat Supercell Developer API), bukan berdasarkan selera peneliti.

5. **Hasil harus bisa direplikasi dan dinilai orang lain.** Kode, *random seed*, daftar sumber video, protokol pembagian data, dan protokol anonimisasi harus didokumentasikan supaya penelitian bisa diulang, dan ini di luar cakupan tutorial.
