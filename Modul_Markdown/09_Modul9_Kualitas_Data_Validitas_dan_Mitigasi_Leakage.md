# TUGAS PERTEMUAN 9 – PENJAMINAN KUALITAS DATA, VALIDITAS, & MITIGASI LEAKAGE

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

- [A. Checklist Kendali Mutu Data](#a-checklist-kendali-mutu-data)
- [B. Protokol Teknis Mitigasi Leakage & Audit Kualitas Data](#b-protokol-teknis-mitigasi-leakage--audit-kualitas-data)
- [C. Alur Verifikasi Kualitas Sebelum Eksperimen](#c-alur-verifikasi-kualitas-sebelum-eksperimen)

---

## A. Checklist Kendali Mutu Data

Seluruh butir kendali mutu pada Lembar Kerja Modul 09 dipenuhi secara eksplisit dan selaras dengan variabel kontrol **C1–C5** (Modul 6) serta mitigasi ancaman validitas (Modul 7):

- `[x]` **Pencegahan Data Leakage:**  
  Normalisasi citra menggunakan statistik resmi *backbone pre-trained* (tanpa menghitung rata-rata/standar deviasi dari *test set*). Seluruh penentuan parameter—mulai dari frekuensi kelas mayoritas *baseline*, penyusunan indeks database referensi, pemilihan nilai `k`, aturan *voting*, hingga penetapan 1 kandidat *backbone* terbaik untuk uji utama RQ1—dilakukan **eksklusif pada *training* dan *validation set***. Selain itu, ***HUD cropping/masking*** seragam diterapkan sebelum ekstraksi *embedding* untuk menghapus bar pasukan bawah dan identitas pemain agar model tidak membaca label target dari ikon pasukan (**C4**).
- `[x]` **Group Splitting:**  
  Partisi **70% Latih / 15% Validasi / 15% Uji** dikelompokkan secara ketat berdasarkan `base_group_id` (*layout* base unik/hasil salinan) dan `creator_id` (sumber kreator video) menggunakan *Stratified Group Split* (**C3**). Dengan demikian, tidak ada base yang identik maupun kreator yang sama muncul di database referensi sekaligus di *test set*.
- `[x]` **Penanganan Missing Values:**  
  Karena dataset berupa tangkapan layar dan metadata label, sampel yang mengalami kelengkapan hilang atau cacat visual—seperti *frame* pra-serangan terpotong/kabur, bar pasukan tidak terbaca, atau bukti 3 bintang/TH13 tidak terverifikasi—**langsung dieksklusi (dibuang) dan dicatat alasannya pada log pembersihan data**. Tidak ada imputasi nilai sintetis pada citra piksel maupun pengisian tebakan pada label kelas.
- `[x]` **Uji Reliabilitas Instrumen:**  
  Penelitian ini tidak memakai kuesioner survei (sehingga uji konsistensi internal *Cronbach's Alpha* tidak relevan). Sebagai gantinya, reliabilitas instrumen dijamin melalui dua mekanisme terukur:
  1. **Reliabilitas Pelabelan Manusia (*Inter-Rater Agreement*):** Kedua anggota tim melabeli secara independen ~20% sampel uji coba; kesepakatan minimal ditetapkan **$\ge 80\%$** (**C2**) dengan target **Cohen's Kappa ($\kappa \ge 0,75$)** sebelum pelabelan penuh dilanjutkan.
  2. **Kalibrasi Instrumen Pengukuran Waktu (*Latency*):** Pengukuran waktu inferensi menggunakan `time.perf_counter()` (dengan sinkronisasi GPU apabila memakai GPU), dijalankan pada *batch size* = 1 setelah tahap *warm-up*, serta pada kondisi perangkat keras dan lunak yang seragam (**C5**).

---

## B. Protokol Teknis Mitigasi Leakage & Audit Kualitas Data

| Titik Risiko Kualitas / Leakage | Cara Deteksi / Pemeriksaan | Tindakan Mitigasi | Bukti Audit yang Disimpan |
|---|---|---|---|
| **Kebocoran Target Visual (*HUD / Troop Bar*)** | Inspeksi acak sampel citra pasca-praproses untuk memastikan tidak ada ikon pasukan, mantra, maupun tag pemain/klan yang tersisa. | Terapkan *cropping/masking* koordinat area HUD bawah dan panel nama secara seragam pada seluruh partisi (**C4**). | Skrip *HUD masking* + contoh citra sebelum dan sesudah pembersihan. |
| **Duplikasi *Layout* Base Antar-Video** | Hitung *perceptual hash* (`pHash`) dan kemiripan *cosine* fitur antar-gambar; tinjau manual pasangan dengan kemiripan tinggi. | Gabungkan base yang sama atau salinan identik ke dalam satu `base_group_id` yang sama sebelum proses *group split* (**C3**). | Daftar pengelompokan `base_group_id` & log pengecekan duplikat. |
| **Kebocoran Kreator / Irisan Partisi** | Uji otomatis irisan himpunan `base_group_id` dan `creator_id` antar partisi *train*, *val*, dan *test*. | Terapkan *assertion* otomatis pada skrip partisi sehingga jumlah irisan antar partisi wajib bernilai nol (**C3**). | Berkas daftar partisi terkunci + output log `assert intersection == 0`. |
| **Inkonsistensi Label Kelas *Meta*** | Uji kesepakatan dua pelabel pada ~20% sampel uji coba; identifikasi kategori pasukan yang sering tertukar. | Susun kamus definisi kelas komposisi pasukan (pasukan utama + *siege*/mantra pembeda) dan selesaikan perbedaan lewat diskusi konsensus (**C2**). | Panduan pelabelan + skor kesepakatan (%) & Cohen's Kappa ($\kappa$). |

---

## C. Alur Verifikasi Kualitas Sebelum Eksperimen

Dataset dinyatakan layak masuk ke tahap eksperimen dan **Rencana Analisis Data (Modul 10)** hanya setelah melewati 4 gerbang verifikasi berurutan berikut:

1. **Gerbang Kelengkapan & Keseimbangan:** Seluruh sampel memenuhi kriteria inklusi Modul 8, cacat visual dibuang sesuai log, dan minimal 5 kelas *meta* memenuhi target jumlah sampel pasca-*pilot*.
2. **Gerbang Reliabilitas Label:** Uji coba dua pelabel mencapai kesepakatan $\ge 80\%$ dan $\kappa \ge 0,75$, sehingga aturan klasifikasi kelas pasukan terkunci.
3. **Gerbang Kebersihan Visual (*Anti-Visual Leakage*):** Seluruh screenshot telah melewati *HUD cropping/masking* seragam dan pengecekan visual acak bebas ikon pasukan maupun PII.
4. **Gerbang Penguncian Partisi (*Anti-Split Leakage*):** Berkas partisi **70/15/15** lolos cek irisan `base_group_id == 0` dan `creator_id == 0`, lalu dikunci sebelum eksekusi Modul 10.
