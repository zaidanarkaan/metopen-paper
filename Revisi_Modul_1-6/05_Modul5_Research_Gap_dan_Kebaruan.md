# TUGAS PERTEMUAN 5 – ANALISIS RESEARCH GAP & FORMULASI KEBARUAN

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

- [A. Kelemahan Utama dari Metode Mutakhir](#a-kelemahan-utama-dari-metode-mutakhir)
- [B. Jenis Research Gap](#b-jenis-research-gap)
- [C. Pernyataan Kebaruan (Novelty)](#c-pernyataan-kebaruan-novelty)

---

## A. Kelemahan Utama dari Metode Mutakhir

Berdasarkan matriks literatur yang ditelaah (**11 paper, 8 di antaranya atau 72,7% terbit 2022–2026**), kelemahan metode mutakhir mengarah pada tiga hal utama:

1. **Input penelitian strategi game masih non-visual:** Penelitian prediksi dan rekomendasi pada game strategi memakai *replay state*, *game log*, representasi graf, data tabular, atau *state* simbolik, bukan screenshot base statis (Han & Kim, 2023; Baek & Kim, 2022; Xenopoulos & Silva, 2022; Alobaidi et al., 2021; Lee et al., 2022; Ontañón et al., 2007).
2. **Belum tersedia dataset pasangan base dan komposisi pasukan berhasil:** Belum ada dataset publik yang memasangkan screenshot base Clash of Clans dengan komposisi pasukan yang berhasil 3 bintang.
3. **Metode *visual embedding* dan *retrieval* belum diuji untuk strategi game:** Fitur visual serbaguna dan *image retrieval* yang kuat baru diuji pada objek umum, landmark, atau antarmuka aplikasi, dan hasilnya belum dikaitkan dengan rekomendasi strategi/tindakan yang berhasil (Oquab et al., 2024; Song et al., 2023; Huang et al., 2019). Pemanfaatan video online (Baker et al., 2022) pun memakai label aksi per langkah pada Minecraft, bukan screenshot base statis.

### Penjelasan Ringkas Kelemahan Utama

Metode visual yang ada membuktikan bahwa screenshot dapat dimanfaatkan untuk klasifikasi judul game (Breve, 2023), tetapi tugas tersebut jauh dari rekomendasi strategi serangan pada satu base tertentu. Metode prediksi taktis yang paling dekat masih bergantung pada *replay state* (Han & Kim, 2023; Baek & Kim, 2022), *game log* (Xenopoulos & Silva, 2022), graf (Alobaidi et al., 2021), atau riwayat *pick* tabular (Lee et al., 2022). Pendekatan *case-based planning* klasik pada game strategi (Ontañón et al., 2007) memakai *state* simbolik pada Wargus dan belum memanfaatkan representasi *visual embedding* modern pada citra screenshot.

Di sisi lain, representasi visual serbaguna seperti DINOv2 (Oquab et al., 2024) dan metode *retrieval* berbasis Vision Transformer (Song et al., 2023) menunjukkan kinerja tinggi pada benchmark umum, sementara *retrieval* kemiripan layout telah berhasil diterapkan pada UI aplikasi mobile (Huang et al., 2019). Namun, seluruhnya belum diuji pada layout base game strategi mobile dan belum dihubungkan dengan keberhasilan strategi (komposisi pasukan 3 bintang).

---

## B. Jenis Research Gap

- **Data Gap** *(Utama)*
- **Contextual / Domain Gap** *(Pendukung)*

| Jenis Gap | Peran | Alasan |
|---|---|---|
| **Data Gap** | Utama | Berdasarkan literatur yang ditelaah, tidak ada dataset publik yang memasangkan screenshot base dengan komposisi pasukan yang berhasil pada game strategi mobile. Data Supercell Developer API hanya mencatat bintang dan persentase kehancuran, bukan hubungan layout base dengan komposisi pasukan. Dataset Clash of Clans di Roboflow Universe hanya berisi 125 gambar dengan 16 kelas untuk deteksi objek, tanpa pasangan komposisi pasukan. Dataset esports terdekat berbasis log Counter-Strike (Xenopoulos & Silva, 2022). |
| **Contextual / Domain Gap** | Pendukung | Metode berbasis citra, *visual embedding*, dan *retrieval* berhasil pada screenshot game umum, objek umum, landmark, dan UI aplikasi (Breve, 2023; Oquab et al., 2024; Song et al., 2023; Huang et al., 2019), sedangkan prediksi taktis RTS berhasil pada *replay* (Han & Kim, 2023; Baek & Kim, 2022). Belum ada yang diuji pada karakteristik base game strategi mobile (Clash of Clans) pada level TH13 untuk merekomendasikan komposisi pasukan. Layanan komersial sejenis tidak menyediakan dataset terbuka maupun evaluasi terkontrol. |

> **Catatan tentang Empirical Gap:** Angka performa pada paper terdekat (seperti top-1 56,9% pada Han & Kim, 2023 atau akurasi prediksi hasil 55,35% pada Lee et al., 2022) dipakai di Modul 2 hanya sebagai indikasi bahwa tugas prediksi taktis yang berdekatan memang menantang. Karena berasal dari tugas dan jenis input yang berbeda, angka pembanding setara belum tersedia sehingga *Empirical Gap* tidak dipilih.

---

## C. Pernyataan Kebaruan (Novelty)

Sepengetahuan penulis, berdasarkan penelusuran literatur dan layanan komersial yang ada, belum ada penelitian ilmiah yang memanfaatkan screenshot base statis pada game strategi mobile sebagai satu-satunya input untuk merekomendasikan komposisi pasukan yang berhasil 3 bintang melalui *visual retrieval*. *Retrieval* berbasis kemiripan visual telah terbukti efektif pada objek umum (Song et al., 2023) dan antarmuka aplikasi mobile (Huang et al., 2019), tetapi belum dikaitkan dengan hasil tindakan strategis pada game strategi.

Penelitian ini memberikan **dua kontribusi** pada level **TH13**:

1. **Kontribusi Dataset:** Dataset baru yang memasangkan screenshot base Clash of Clans TH13 dengan komposisi pasukan 3 bintang, dibangun dengan protokol pengumpulan, pelabelan, dan pencegahan kebocoran data (*group split* per base dan kreator) yang terdokumentasi.
2. **Kontribusi Evaluasi Empiris:** Evaluasi terkontrol atas sistem rekomendasi berbasis *visual retrieval* (*pre-trained embedding* CNN dan Vision Transformer/DINOv2) langsung dari screenshot base statis—mencakup perbandingan terhadap baseline kelas mayoritas, analisis sensitivitas ukuran database referensi, serta *trade-off* akurasi dan *latency* inferensi.
