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
- [B. Fakta Kondisi Aktual, Rumusan Masalah, & Kerugian](#b-fakta-kondisi-aktual-rumusan-masalah--kerugian)
- [C. Pemisahan Fakta Empiris vs Asumsi Penulis](#c-pemisahan-fakta-empiris-vs-asumsi-penulis)
- [D. Bukti Empiris Pendukung (Data/Statistik/Sitasi Laporan)](#d-bukti-empiris-pendukung-datastatistiksitasi-laporan)

---

## A. Deskripsi Kondisi Ideal

Pemain dapat menentukan komposisi pasukan yang tepat sesuai layout base lawan sebelum menyerang, sehingga peluang meraih 3 bintang meningkat dan pengambilan keputusan tidak bergantung pada proses coba-coba. Tersedia sistem bantu objektif berbasis citra visual yang mampu merekomendasikan komposisi pasukan berdasarkan kecocokan layout base yang pernah ditaklukkan.

## B. Fakta Kondisi Aktual, Rumusan Masalah, & Kerugian

Pada pemain *Clash of Clans* yang menyerang lawan dengan level Town Hall (TH) setara, terjadi kesulitan meraih hasil sempurna (3 bintang) yang berdampak pada rendahnya tingkat kemenangan penuh dalam perang klan maupun mode kompetitif. Berdasarkan data Supercell Developer API yang dikumpulkan pada 1 Agustus–30 September 2026 (total 43.940 serangan), sebanyak 6.545 serangan (14,9%) merupakan serangan antar-TH setara, dan hanya 39,0% di antaranya yang berhasil meraih 3 bintang (CI 95%: 37,8–40,2), jauh lebih rendah dibandingkan 57,6% pada serangan yang tidak setara. Peluang 3 bintang tersebut berbeda nyata antar level TH ($\chi^2 = 230,7$; $df = 10$; $p < 0,001$; *Cramér's V* $= 0,19$), berkisar dari 28,0% pada TH11 hingga 61,1% pada TH18. Khusus pada kelompok TH10–TH14, tingkat keberhasilan 3 bintang hanya mencapai 30,5% (CI 95%: 28,8–32,2; $n = 2.882$), dengan TH13 berada pada angka 30,4% (CI 95%: 27,2–33,9; $n = 726$). Rata-rata persentase kehancuran pada serangan setara mencapai 71,5–89,8% per TH, menandakan banyak serangan sebenarnya hampir tuntas namun gagal mencapai 3 bintang.

Solusi bantu yang tersedia bagi pemain saat ini—seperti aplikasi pendamping komunitas maupun API resmi—belum memadai karena hanya menyajikan daftar layout base dan komposisi pasukan *meta* secara umum per level TH tanpa mencocokkannya dengan layout base spesifik lawan, sementara API resmi hanya merekam bintang dan persentase kehancuran tanpa data komposisi pasukan. Di sisi lain, penelusuran literatur menunjukkan penelitian prediksi strategi dan sistem rekomendasi di game masih bertumpu pada data riwayat pertandingan (*draft* tabular) atau *replay log* terstruktur [1], [2], belum memanfaatkan tangkapan layar base statis melalui *visual retrieval*. Selain itu, dataset publik *Clash of Clans* yang ada hanya berfokus pada deteksi objek bangunan dalam jumlah terbatas (125 gambar, 16 kelas) dan tidak memuat pasangan layout base serta komposisi pasukan 3 bintang.

Kondisi tersebut menimbulkan kerugian berupa tingginya kegagalan serangan optimal (hampir 70% serangan setara pada TH10–TH14 gagal meraih 3 bintang) serta ketiadaan tolok ukur objektif mengenai seberapa jauh kemiripan visual layout base dapat digunakan untuk merekomendasikan komposisi pasukan dibandingkan tebakan kelas mayoritas. Oleh karena itu, diperlukan penelitian yang membangun dataset pasangan screenshot base TH13 dan komposisi pasukan 3 bintang secara terkurasi, serta mengevaluasi sistem rekomendasi berbasis *visual retrieval* (*pre-trained embedding* CNN dan DINOv2) secara terkontrol.

## C. Pemisahan Fakta Empiris vs Asumsi Penulis

| Aspek | Fakta Empiris (Terverifikasi Data/Literatur) | Asumsi / Hipotesis Kerja Penulis |
|---|---|---|
| **Kesulitan Serangan TH Setara** | Tingkat 3 bintang pada TH10–TH14 hanya 30,5% ($n = 2.882$), dan TH13 sebesar 30,4% ($n = 726$) dari total 43.940 rekaman API Supercell. | Kegagalan tersebut sebagian dipengaruhi oleh pemilihan komposisi pasukan yang kurang selaras dengan karakteristik layout base lawan. |
| **Keterbatasan Alat Bantu & Dataset** | API resmi hanya mencatat bintang dan persentase kehancuran; dataset Roboflow Universe (125 gambar) hanya melabeli objek bangunan tanpa label pasukan. | Video serangan publik (YouTube) menyediakan sampel screenshot base TH13 dan komposisi pasukan 3 bintang dalam jumlah yang memadai untuk dibangun menjadi dataset. |
| **Kelayakan Pendekatan Visual** | Studi terdahulu pada game strategi/MOBA menunjukkan rekomendasi berbasis data pertandingan mampu mengungguli baseline sederhana, namun masih memakai input non-visual [1], [2]; kelayakan *visual embedding* dan *retrieval* ditelaah pada korpus literatur Modul 4. | Kemiripan fitur visual global (*embedding*) antar screenshot base berkorelasi dengan kesesuaian komposisi pasukan 3 bintang pada base serupa. |

## D. Bukti Empiris Pendukung (Data/Statistik/Sitasi Laporan)

| Bentuk Bukti | Sumber & Tahun | Temuan / Data Kuantitatif |
|---|---|---|
| **Data Statistik API Resmi** | Supercell Developer API (1 Agustus–30 September 2026); 43.940 serangan, 6.545 serangan TH setara | 3-star rate TH setara 39,0%; TH10–TH14 30,5% ($n = 2.882$); TH13 30,4% (CI 95%: 27,2–33,9; $n = 726$); rata-rata kehancuran 71,5–89,8% per TH. |
| **Studi Terdahulu 1 (Rekomendasi Strategi Game)** | H. Lee et al., *"DraftRec: Personalized Draft Recommendation for Winning in Multi-Player Online Battle Arena Games,"* WWW '22, 2022, doi: 10.1145/3485447.3512278 [1] | Pada 279.893 pertandingan LoL, DraftRec mencapai HR@1 0,5042 dan HR@10 0,8836 (mengungguli SASRec 0,4497 dan 0,8547), sedangkan prediksi hasil hanya 55,35%. Inputnya data tabular *pick*, bukan citra. |
| **Studi Terdahulu 2 (CNN Prediksi Strategi RTS)** | I. Baek dan S. B. Kim, *"3-Dimensional convolutional neural networks for predicting StarCraft II results and extracting key game situations,"* PLoS ONE, 2022, doi: 10.1371/journal.pone.0264550 [2] | 3D-ResNet pada 1.725 replay StarCraft II mencapai akurasi 0,880 pada replay penuh (vs 2D-ResNet 0,617), namun pada seperempat awal game hanya 0,56–0,59. Inputnya hasil parsing replay (SC2LE), bukan screenshot statis. |
| **Benchmark Dataset Publik** | Roboflow Universe, *"Clash of Clans Dataset"* | Hanya berisi 125 gambar (16 kelas) untuk deteksi objek; tidak memuat pasangan layout base dan komposisi pasukan yang berhasil 3 bintang. |

---

**Referensi Modul 2:**
- [1] H. Lee, D. Hwang, H. Kim, B. Lee, and J. Choo, "DraftRec: Personalized Draft Recommendation for Winning in Multi-Player Online Battle Arena Games," in *Proc. ACM Web Conf. (WWW '22)*, 2022, doi: 10.1145/3485447.3512278.
- [2] I. Baek and S. B. Kim, "3-Dimensional convolutional neural networks for predicting StarCraft II results and extracting key game situations," *PLoS ONE*, vol. 17, no. 3, e0264550, 2022, doi: 10.1371/journal.pone.0264550.
