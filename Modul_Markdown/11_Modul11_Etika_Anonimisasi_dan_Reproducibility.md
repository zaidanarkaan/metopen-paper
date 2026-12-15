# TUGAS PERTEMUAN 11 – ETIKA PENELITIAN, ANONIMISASI DATA, & REPRODUCIBILITY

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

- [A. Rencana Data Management & Reproducibility](#a-rencana-data-management--reproducibility)
- [B. Checklist Kesiapan Etika & Reproducibility](#b-checklist-kesiapan-etika--reproducibility)

---

## A. Rencana Data Management & Reproducibility

Rancangan pengelolaan data, privasi, dan keterulangan eksperimen (*reproducibility*) berikut menjawab butir **Lembar Kerja Modul 11** serta melengkapi variabel kontrol **C3–C5** (Modul 6) dan paket luaran Tahap 7 (Modul 7):

1. **URL Repositori Proyek (Git):**  
   `https://github.com/zaidanarkaan/metopen-paper`  
   Struktur direktori repositori dirancang terpisah antara dokumentasi, skrip eksperimen, dan metadata:
   - `README.md` — panduan singkat instalasi dan cara menjalankan ulang eksperimen dari tahap praproses hingga evaluasi.
   - `requirements.txt` — daftar pustaka beserta versi paket yang dikunci (*pinned dependencies*).
   - `scripts/` — skrip pembersihan HUD (*HUD cropping/masking*), deduplikasi base (`pHash`), *Stratified Group Split*, ekstraksi *embedding* (`ResNet50`, `DINOv2 ViT-S`, `DINOv2 ViT-B`), evaluasi metrik + uji McNemar, dan *benchmark latency*.
   - `metadata/` — berkas metadata sampel anonim serta daftar partisi terkunci **70% Latih / 15% Validasi / 15% Uji** (**C3**).
   - `Modul_Markdown/` & `Hasil_Word/` — dokumentasi modul penelitian terintegrasi.

2. **Lingkungan Eksekusi:**  
   - **Bahasa Pemrograman:** `Python 3.12`
   - **Framework & Pustaka Utama:** `PyTorch` & `torchvision` (ekstraksi *embedding* *pre-trained* `ResNet50` dan `DINOv2 ViT-S`/`ViT-B`), `scikit-learn` (*Top-1/Top-3 Accuracy*, *Macro-F1*, *Stratified Group Split*), `statsmodels` / `scipy` (uji McNemar $\alpha = 0,05$), `OpenCV` / `Pillow` (praproses citra & *HUD cropping*), serta `matplotlib` (visualisasi kurva RQ2 dan grafik *trade-off*/*boxplot* RQ3).
   - Seluruh versi pustaka beserta spesifikasi perangkat keras (CPU, GPU bila digunakan, RAM, dan sistem operasi) direkam pada `requirements.txt` dan log eksekusi (**C5**).

3. **Protokol Anonimisasi & Privasi Data (*Personally Identifiable Information* — PII):**  
   - **Anonimisasi Data API Resmi:** Data statistik serangan dari Supercell Developer API (43.940 serangan) hanya dipakai secara agregat per level Town Hall; seluruh tag pemain dan tag klan telah dianonimkan sejak tahap pengumpulan.
   - **Penghapusan PII Visual (HUD *Cropping/Masking*):** Sebelum ekstraksi *embedding* maupun penyimpanan dataset citra akhir, area antarmuka HUD yang memuat nama pemain, nama klan, chat, serta bar pasukan di bagian bawah layar dipotong atau ditutup secara seragam (**C4**). Langkah ini sekaligus melindungi identitas pemain dan mencegah *visual target leakage*.
   - **Kode Anonim Kreator:** Nama kanal/kreator YouTube tidak disimpan terbuka pada tabel metadata publik; untuk kebutuhan *group split* (**C3**), identitas kreator diganti menjadi kode anonim (`C01`, `C02`, dst.).

4. **Determinisme (*Random Seed*) & Kepatuhan Etika / Lisensi:**  
   - **Perekaman *Random Seed*:** Pengulangan *subsampling* database referensi pada RQ2 (25%, 50%, 75%, 100%) dan proses partisi data menggunakan 3 *random seed* tetap (`42`, `100`, `2026`) untuk `random`, `numpy`, dan `torch`.
   - **Kepatuhan Etika & Lisensi:** Pengumpulan data API mengikuti ketentuan Supercell Developer API serta *Supercell Fan Content Policy* untuk keperluan riset akademik non-komersial. Video serangan publik tidak didistribusikan ulang dalam bentuk rekaman video mentah; hanya metadata anonim dan tangkapan layar terkurasi (pasca-penghapusan PII) yang digunakan secara internal untuk penelitian. Bobot *pre-trained* `ResNet50` dan `DINOv2` dipakai sesuai lisensi *open-source* resminya.

---

## B. Checklist Kesiapan Etika & Reproducibility

| Komponen | Standar yang Diterapkan | Bukti / Berkas Pendukung |
|---|---|---|
| **Repositori & Dependensi** | Kode eksperimen terstruktur di GitHub dengan versi pustaka `Python 3.12` dan *framework* dikunci. | `https://github.com/zaidanarkaan/metopen-paper`, `requirements.txt`, `README.md` |
| **Determinisme Eksperimen** | Penguncian 3 *random seed* tetap (`42`, `100`, `2026`) serta pencatatan spesifikasi perangkat keras/lunak saat *benchmark latency*. | Skrip eksperimen & log konfigurasi sistem (**C5**) |
| **Anonimisasi PII & HUD** | Tag pemain/klan dianonimkan; PII visual & bar pasukan dihapus via *HUD cropping/masking*; kreator dikodekan sebagai `C01`, `C02`, dst. | Skrip *HUD masking* & tabel metadata anonim (**C3, C4**) |
| **Kepatuhan Etika & Lisensi** | Penggunaan non-komersial akademik sesuai *Supercell Fan Content Policy*, tanpa redistribusi video mentah, serta patuh lisensi *open-source* model. | Pernyataan etika & dokumentasi sumber publik (**C1**) |
| **Anti-*HARKing* & Audit Partisi** | Berkas partisi **70/15/15** dan parameter *validation set* dikunci sebelum evaluasi tunggal pada *test set* (**Modul 10**). | Berkas partisi terkunci (`assert intersection == 0`) |
