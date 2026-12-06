# TUGAS PERTEMUAN 2 – PERUMUSAN MASALAH DAN BUKTI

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

- [A. Deskripsi Kondisi Ideal](#a-deskripsi-kondisi-ideal)
- [B. Fakta Kondisi Aktual & Kerugian yang Timbul](#b-fakta-kondisi-aktual--kerugian-yang-timbul)
- [C. Bukti Empiris Pendukung (Data/Statistik/Sitasi Laporan)](#c-bukti-empiris-pendukung-datastatistiksitasi-laporan)

---

## A. Deskripsi Kondisi Ideal

Pemain dapat memilih komposisi pasukan yang sesuai dengan layout base lawan, sehingga peluang meraih 3 bintang tinggi dan keputusan tidak bergantung pada coba-coba. Tersedia alat bantu objektif berbasis data visual untuk merekomendasikan komposisi pasukan.

## B. Fakta Kondisi Aktual & Kerugian yang Timbul

Data Supercell Developer API yang dikumpulkan pada 1 Agustus–30 September 2026 memuat 43.940 serangan. Sebanyak 6.545 serangan (14,9%) berlangsung antara Town Hall yang setara, dan hanya 39,0% di antaranya berhasil 3 bintang (CI 95%: 37,8–40,2), lebih rendah daripada 57,6% pada serangan yang tidak setara. Peluang ini berbeda nyata antar level TH (χ² = 230,7; df = 10; p < 0,001; Cramér's V = 0,19), berkisar dari 28,0% pada TH11 hingga 61,1% pada TH18. Pada TH10–TH14 angkanya hanya 30,5% (CI 95%: 28,8–32,2; n = 2.882), misalnya TH13: 30,4% (CI 95%: 27,2–33,9; n = 726). Rata-rata kehancuran pada serangan setara mencapai 71,5–89,8% per TH, jauh di atas persentase serangan yang mencapai 3 bintang, sehingga banyak serangan berhenti sebelum kehancuran penuh. Data ini hanya mencatat hasil serangan; keterlibatan komposisi pasukan dalam variasi tersebut belum diketahui, dan skill penyerang tidak terukur.

Bantuan yang tersedia bagi pemain saat ini berupa aplikasi pendamping yang hanya menyediakan daftar layout base dan komposisi pasukan meta umum per Town Hall tanpa menyesuaikan dengan layout base spesifik lawan, serta data hasil serangan dari API resmi yang hanya mencatat bintang dan persentase kehancuran—bukan hubungan antara layout base dengan komposisi pasukan yang berhasil. Dalam penelusuran literatur awal, belum ditemukan studi ilmiah maupun dataset publik yang memasangkan gambar base Clash of Clans dengan komposisi pasukan yang berhasil. Penelitian terdekat berada pada prediksi strategi dan *case-based planning* di game strategi *real-time* seperti StarCraft, bukan pada analisis tangkapan layar base. Akibatnya, pemilihan komposisi pasukan pada base tertentu masih bertumpu pada saran umum dan pengalaman pemain, dan belum ada ukuran objektif seberapa baik sistem *visual retrieval* berbasis *embedding* dapat membantu dibandingkan baseline sederhana. Karena itu diperlukan penelitian yang membangun dataset terlabel dan mengevaluasinya pada satu level Town Hall terpilih.

## C. Bukti Empiris Pendukung (Data/Statistik/Sitasi Laporan)

| Bentuk Bukti | Sumber & Tahun | Temuan / Data Kuantitatif |
|---|---|---|
| Dokumentasi Teknis API Resmi | Supercell Developer API, 1 Agustus–30 September 2026; 43.940 serangan, dianalisis 6.545 serangan TH setara; metode: pencarian clan acak, satu serangan dihitung sekali dari sisi penyerang, tag dianonimkan | 3-star rate TH setara 39,0%; TH10–TH14 sekitar 28–32% (mis. TH13: 30,4%, CI 95% 27,2–33,9; n=726) |
| Studi terdahulu 1 (sistem rekomendasi) | H. Lee, D. Hwang, H. Kim, B. Lee, dan J. Choo, "DraftRec: Personalized draft recommendation for winning in multi-player online battle arena games," *Proc. ACM Web Conf. (WWW '22)*, 2022, doi: 10.1145/3485447.3512278 | Merekomendasikan pilihan karakter pada game strategi tim. Datanya 279.893 pertandingan League of Legends pemain peringkat 0,1% teratas dari API Riot, dibagi berdasarkan waktu (85% latih, 5% validasi, 10% uji). HR@1 mencapai 0,5042 dan HR@10 0,8836 pada LoL, melampaui baseline terbaik (SASRec: 0,4497 dan 0,8547). Akurasi prediksi hasil pertandingan hanya 55,35%, sedikit di atas baseline kelas mayoritas (50,40%). Inputnya data tabular riwayat pertandingan, bukan citra. |
| Studi terdahulu 2 (prediksi hasil berbasis CNN) | I. Baek dan S. B. Kim, "3-Dimensional convolutional neural networks for predicting StarCraft II results and extracting key game situations," *PLoS ONE*, vol. 17, no. 3, e0264550, 2022, doi: 10.1371/journal.pone.0264550 | 3D-ResNet pada 1.725 replay StarCraft II (1.227 latih, 498 uji) mencapai akurasi 0,880 pada replay penuh, dibanding 0,617 untuk 2D-ResNet. Akurasi pada seperempat pertama dan kedua permainan hanya sekitar 0,56–0,59. Paper ini juga merujuk studi terdahulu yang akurasinya tidak melampaui 75% (regresi logistik) dan 70% (random forest dan gradient boosting). Inputnya peta fitur hasil parsing replay (SC2LE), bukan tangkapan layar. |
| Benchmark dataset | Roboflow Universe, "Clash of Clans Dataset" | 125 gambar, 16 kelas, hanya untuk deteksi objek; tidak memuat pasangan base dan komposisi pasukan yang berhasil. |
