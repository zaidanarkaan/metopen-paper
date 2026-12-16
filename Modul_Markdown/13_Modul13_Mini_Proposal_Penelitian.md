# DRAF MINI PROPOSAL PENELITIAN

**Judul:**  
**Sistem Rekomendasi Komposisi Pasukan *Clash of Clans* Town Hall 13 Berbasis *Visual Retrieval* Satu Tahap Menggunakan *Pre-Trained Embedding***

**Diajukan untuk memenuhi tugas mata kuliah Metodologi Penelitian Praktikum (`25TI3102`)**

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

## Abstrak

Pada permainan strategi *Clash of Clans*, pemilihan komposisi pasukan yang tepat terhadap tata letak (*layout*) base lawan menentukan keberhasilan serangan sempurna (3 bintang), namun pemain umumnya masih mengandalkan saran *meta* umum atau coba-coba tanpa alat bantu berbasis citra layout base spesifik. Proposal penelitian ini merancang dataset baru pasangan tangkapan layar (*screenshot*) base Town Hall 13 (TH13) dan komposisi pasukan 3 bintang yang dikumpulkan dari video serangan publik, sekaligus mengevaluasi sistem rekomendasi berbasis *visual retrieval* satu tahap menggunakan *embedding pre-trained* (*ResNet50*, *DINOv2 ViT-S*, dan *DINOv2 ViT-B*) dengan pencarian *cosine similarity* serta *k*-NN *voting*. Rancangan penelitian menerapkan desain **Benchmark Komparatif** pada partisi terkunci **70% Latih / 15% Validasi / 15% Uji** memakai *Stratified Group Split* per kelompok layout base dan kreator video, serta *HUD cropping/masking* seragam untuk mencegah kebocoran target visual. Evaluasi difokuskan pada peningkatan *Top-1 Accuracy*, *Top-3 Accuracy*, dan *Macro-F1* terhadap *baseline* kelas mayoritas melalui uji McNemar ($\alpha = 0,05$), analisis sensitivitas ukuran database referensi (25%–100% dengan 3 *random seed*), serta *trade-off* performa dan median *latency* inferensi per gambar.

---

## Daftar Isi

- [BAB I PENDAHULUAN](#bab-i-pendahuluan)
- [BAB II TINJAUAN PUSTAKA DAN KERANGKA TEORI](#bab-ii-tinjauan-pustaka-dan-kerangka-teori)
- [BAB III METODOLOGI PENELITIAN](#bab-iii-metodologi-penelitian)
- [DAFTAR PUSTAKA](#daftar-pustaka)

---

## BAB I PENDAHULUAN

### 1.1 Latar Belakang dan Bukti Masalah

Pada permainan strategi *real-time* multipemain *Clash of Clans*, keberhasilan serangan diukur dari persentase kehancuran dan perolehan bintang (maksimal 3 bintang). Idealnya, pemain dapat menentukan komposisi pasukan yang selaras dengan tata letak (*layout*) base lawan sebelum serangan dimulai sehingga peluang meraih 3 bintang meningkat tanpa bergantung pada coba-coba. Namun, data empiris yang dikumpulkan dari Supercell Developer API pada 1 Agustus–30 September 2026 (total **43.940 serangan**) menunjukkan bahwa pada 6.545 serangan (14,9%) antar-Town Hall (TH) setara, tingkat keberhasilan 3 bintang hanya mencapai **39,0%** (CI 95%: 37,8–40,2), jauh lebih rendah dibandingkan 57,6% pada serangan tidak setara ($\chi^2 = 230,7$; $df = 10$; $p < 0,001$; *Cramér's V* $= 0,19$). Khusus pada kelompok TH10–TH14, tingkat 3 bintang hanya **30,5%** (CI 95%: 28,8–32,2; $n = 2.882$), dengan **TH13** berada pada angka **30,4%** (CI 95%: 27,2–33,9; $n = 726$) meskipun rata-rata kehancuran serangan setara mencapai 71,5–89,8% per TH.

Di sisi alat bantu yang tersedia saat ini, aplikasi pendamping komunitas hanya menampilkan daftar *meta* pasukan umum per level TH tanpa mencocokkannya dengan *layout* base spesifik lawan, sementara API resmi hanya mencatat bintang dan persentase kehancuran tanpa komposisi pasukan. Penelusuran literatur juga memperlihatkan bahwa studi prediksi dan rekomendasi strategi game terdahulu bertumpu pada data riwayat pertandingan tabular (*draft*) atau *replay log* terstruktur [4], [5], bukan tangkapan layar base statis sebelum serangan. Selain itu, dataset publik *Clash of Clans* yang tersedia (Roboflow Universe, 125 gambar, 16 kelas) hanya berfokus pada deteksi objek bangunan dan tidak memiliki pasangan *layout* base dengan komposisi pasukan yang berhasil 3 bintang.

### 1.2 Rumusan Masalah

Pada pemain *Clash of Clans* yang menyerang base dengan level Town Hall setara, khususnya kelompok TH10–TH14 seperti TH13, terjadi tingkat kegagalan serangan sempurna yang tinggi (hampir 70% gagal meraih 3 bintang) akibat ketiadaan sistem bantu objektif yang mencocokkan *layout* base spesifik dengan komposisi pasukan yang terbukti berhasil. Solusi dan riset terdahulu belum memadai karena masih bergantung pada saran *meta* umum, *replay log* non-visual, atau dataset deteksi objek tanpa label komposisi pasukan, sehingga belum diketahui sejauh mana pendekatan *visual retrieval* satu tahap dari screenshot base statis dapat mengungguli *baseline* sederhana secara terkontrol.

### 1.3 Pertanyaan Penelitian (*Research Questions*)

1. **RQ1 (Komparasi Utama):** Sejauh mana sistem *visual retrieval* menggunakan *embedding* CNN (`ResNet50`) dan Vision Transformer (`DINOv2 ViT-S`, `ViT-B`) meningkatkan *Top-1 Accuracy*, *Top-3 Accuracy*, dan *Macro-F1* rekomendasi komposisi pasukan pada TH13 dibandingkan *baseline* kelas mayoritas?
2. **RQ2 (Sensitivitas Ukuran Database):** Bagaimana pengaruh ukuran database referensi (25%, 50%, 75%, dan 100% dari data latih) pada metode terbaik hasil validasi RQ1 terhadap performa rekomendasi komposisi pasukan pada skema pembagian data anti-*leakage* (*group split* per base dan per kreator)?
3. **RQ3 (*Trade-off* Efisiensi):** Bagaimana *trade-off* antara kompleksitas *backbone* ekstraksi fitur (`ResNet50`, `DINOv2 ViT-S`, dan `DINOv2 ViT-B`) terhadap performa rekomendasi dan *latency* inferensi per gambar?

### 1.4 Tujuan Penelitian

Penelitian ini bertujuan membangun dataset terkurasi pasangan screenshot base *Clash of Clans* TH13 dan komposisi pasukan 3 bintang, serta membangun dan mengevaluasi secara terkontrol sistem rekomendasi berbasis *visual retrieval* satu tahap (*pre-trained embedding* CNN dan DINOv2) terhadap *baseline* kelas mayoritas pada aspek akurasi (*Top-1*, *Top-3*, *Macro-F1*), ketahanan terhadap pengurangan ukuran database referensi, dan *latency* inferensi.

### 1.5 Batasan Masalah

1. Ruang lingkup dibatasi pada serangan setara **Town Hall 13 (TH13)** karena memiliki jumlah sampel terbesar pada kelompok peluang 3 bintang terendah ($n = 726$); bila sampel video tahap *pilot* tidak mencukupi, penelitian dialihkan ke **TH12** (30,8%; $n = 601$) dengan rancangan sama. Serangan berhasil didefinisikan sebagai perolehan **3 bintang**.
2. Sistem memproses satu *frame* screenshot *layout* base pra-serangan (*HUD cropped/masked*) tanpa pelatihan ulang bobot (*fine-tuning*) maupun tahap *object detection* bangunan secara terpisah.
3. Faktor non-visual seperti level *hero*, *equipment*, isi *Clan Castle*, dan keterampilan eksekusi pemain tidak terlihat pada screenshot statis sehingga dicatat sebagai batasan penelitian.

### 1.6 Manfaat Penelitian

Secara akademis, penelitian ini menyumbangkan dataset terkurasi beserta tolok ukur empiris *visual retrieval* pada domain tangkapan layar game strategi mobile yang bebas dari *visual target leakage*. Secara praktis, rancangan ini menjadi purwarupa awal alat bantu pemilihan komposisi pasukan berbasis kemiripan visual *layout* base sebelum serangan dimulai.

---

## BAB II TINJAUAN PUSTAKA DAN KERANGKA TEORI

### 2.1 Sintesis Literatur Terkait

Korpus tinjauan pustaka terdiri atas **11 artikel primer terverifikasi**, dengan **8 artikel (72,7%) terbit pada rentang 2022–2026**, yang dikelompokkan menjadi tiga tema utama:

1. **Prediksi dan Rekomendasi Strategi Game Berbasis Data Non-Visual:**  
   Penelitian strategi pada game RTS maupun MOBA umumnya memanfaatkan data terstruktur hasil *parsing* log pertandingan. Lee et al. [4] mengusulkan *Hierarchical Transformer* (*DraftRec*) pada 279.893 laga MOBA dan mencapai HR@1 0,5042 serta HR@10 0,8836 dari riwayat *pick* tabular. Pada domain RTS, Han dan Kim [2] menggabungkan CNN dan ViT dari 12.057 *replay* untuk memprediksi gerak *main force* (*top-3* 88,5%; *top-1* 56,9%), Baek dan Kim [5] memakai 3D-ResNet pada 1.725 *replay* StarCraft II (akurasi 0,880 penuh vs 0,56–0,59 di awal laga), Alobaidi et al. [6] menerapkan *subgraph mining* berbasis graf aksi, dan Ontañón et al. [11] merancang *case-based planning* berbasis *state* simbolik. Xenopoulos dan Silva [3] juga menyediakan dataset granular berbasis *game log* FPS. Seluruh pendekatan ini belum memproses tangkapan layar base statis.
2. **Representasi Visual *Pre-Trained* dan *Image Retrieval*:**  
   Di bidang *Computer Vision*, Oquab et al. [7] menunjukkan bahwa fitur *self-supervised* **DINOv2** mampu bekerja kuat tanpa *fine-tuning* pada beragam tugas tingkat gambar, sedangkan Song et al. [8] membuktikan representasi ViT efektif pada *instance-level image retrieval*. Pada tangkapan layar antarmuka dan game, Breve [1] mengklasifikasikan 8.796 judul game dari satu screenshot (akurasi rata-rata 77,44% dengan EfficientNetV2S), sementara Huang et al. [10] (*Swire*) memvalidasi bahwa *embedding* citra mampu melakukan *retrieval* berdasarkan kemiripan tata letak (*layout*) layar aplikasi mobile.
3. **Pemanfaatan Video Publik sebagai Sumber Data:**  
   Baker et al. [9] (*Video PreTraining*) membuktikan video daring publik dapat dimanfaatkan sebagai sumber data pelatihan berskala besar, meski pada domain Minecraft membutuhkan urutan label aksi per *frame* bukan screenshot statis sebelum aksi.

| Tema Studi | Referensi | Input Utama | Keterbatasan Menuju Masalah TH13 |
|---|---|---|---|
| **Rekomendasi / Prediksi Strategi Game** | [2], [3], [4], [5], [6], [11] | *Replay parser*, *game log*, graf, tabel *draft*, *state* simbolik | Tidak memakai citra screenshot base statis sebelum serangan. |
| **Visual Embedding & Layout Retrieval** | [1], [7], [8], [10] | Citra umum, landmark, *UI layout*, screenshot judul game | Belum dihubungkan dengan rekomendasi strategi kemenangan game. |
| **Pemanfaatan Video Publik** | [9] | Rekaman video panjang + aksi berurutan per *frame* | Domain *open-world* Minecraft, bukan pencocokan base statis. |

### 2.2 Kerangka Teori dan Model Komputasi

Sistem bekerja dalam alur *visual retrieval* satu tahap: (1) setiap screenshot base pra-serangan (pasca-*HUD cropping/masking*) diubah menjadi vektor fitur berdimensi tetap $v \in \mathbb{R}^d$ memakai model *pre-trained* (`ResNet50`, `DINOv2 ViT-S`, atau `DINOv2 ViT-B`) yang dibekukan (*frozen*) dan dinormalisasi L2 ($\hat{v} = v / \|v\|_2$); (2) kemiripan antara citra uji $q$ dan setiap entri referensi $r$ di database dihitung lewat *cosine similarity* ($\text{sim}(q, r) = \hat{v}_q^\top \hat{v}_r$); dan (3) *k* tetangga paling mirip melakukan *voting* kelas komposisi pasukan untuk menghasilkan peringkat **Top-1** dan **Top-3**.

### 2.3 *Research Gap* dan Kebaruan (*Novelty*)

Berdasarkan sintesis literatur tersebut, terdapat dua celah utama: (1) ***Data Gap* (Utama)** karena belum tersedianya dataset publik pasangan screenshot base *Clash of Clans* dan komposisi pasukan 3 bintang; serta (2) ***Contextual / Domain Gap* (Pendukung)** karena metode *visual embedding* dan *retrieval* [7], [8], [10] belum pernah dievaluasi secara terkontrol pada domain tata letak base game strategi mobile (*Clash of Clans* TH13).

Kebaruan penelitian ini terletak pada dua kontribusi terintegrasi pada TH13:
1. **Kontribusi Dataset:** Pembangunan dataset baru pasangan screenshot base TH13 dan komposisi pasukan 3 bintang dari video publik dengan protokol pelabelan, pembersihan HUD (*cropping/masking* bar pasukan dan identitas pemain), serta pembagian data anti-*leakage* (*group split* per base dan per kreator).
2. **Kontribusi Evaluasi Empiris:** Evaluasi terkontrol sistem rekomendasi *visual retrieval* satu tahap menggunakan *embedding pre-trained* (`ResNet50`, `DINOv2 ViT-S`, `DINOv2 ViT-B`), mencakup komparasi terhadap *baseline* mayoritas (uji McNemar), sensitivitas ukuran database referensi, serta *trade-off* akurasi dan *latency*.

---

## BAB III METODOLOGI PENELITIAN

### 3.1 Desain Penelitian dan Alur Eksperimen

Penelitian menerapkan desain **Benchmark Komparatif** (*computational comparative experimental design*) yang membandingkan **Skenario Baseline** (*Majority-Class Baseline* dari distribusi *training set*) melawan **Skenario Usulan** (*1-Stage Pre-Trained Visual Retrieval*) pada *test set* terkunci yang sama melalui tiga blok selaras RQ1–RQ3:
- **Blok 1 (RQ1):** *Baseline* mayoritas vs `ResNet50`, `DINOv2 ViT-S`, dan `DINOv2 ViT-B` pada 100% database referensi.
- **Blok 2 (RQ2):** Subsampling database referensi (25%, 50%, 75%, 100% dari *training set*, 3 *random seed* tetap) pada 1 metode terbaik hasil validasi RQ1.
- **Blok 3 (RQ3):** Perbandingan performa (`Y1, Y2`) vs median *latency* inferensi per gambar (`Y3`) di antara ketiga *backbone*.

```mermaid
flowchart TD
    S1["1. Kurasi Video Publik TH13\n(3 Bintang; Cadangan TH12 | C1)"]
    S2["2. Ekstraksi Frame & Pelabelan\n(>= 5 Kelas Meta; Kappa >= 0,75 | C2)"]
    S3["3. HUD Cropping/Masking & Deduplikasi\n(Bebas Bar Pasukan & PII; pHash | C4)"]
    S4["4. Stratified Group Split (C3)\n70% Latih | 15% Validasi | 15% Uji Terkunci"]
    S5["5. Kalibrasi Validation Set (C4)\nKunci k, Voting, & 1 Model Utama RQ1"]
    B["6. Eksekusi Blok 1 (RQ1), Blok 2 (RQ2),\n& Blok 3 (RQ3) pada Test Set Terkunci"]
    OUT["7. Evaluasi McNemar, Kurva 3 Seed,\nTrade-off Latency, & Paket Reproducibility"]
    S1 --> S2 --> S3 --> S4 --> S5 --> B --> OUT
```

### 3.2 Populasi, Protokol Sampling, dan Partisi Dataset

Populasi penelitian adalah rekaman video serangan publik *Clash of Clans* TH13 setara yang meraih 3 bintang di YouTube, dikumpulkan secara *purposive sampling* lintas kreator. Target pengumpulan pasca-deduplikasi ditetapkan minimal **150–300 pasangan screenshot unik–komposisi pasukan** pada minimal 5 kelas komposisi pasukan *meta* ($\ge 30$ sampel per kelas, diverifikasi pada tahap *pilot* dengan jalur cadangan TH12). Kriteria inklusi mensyaratkan bukti akhir 3 bintang TH13 setara, *frame* utuh sebelum pasukan pertama turun, bar pasukan terbaca jelas, dan resolusi video $\ge 720p$; sampel kabur, tertutup *overlay*, atau duplikat persis dieksklusi.

Dataset dipartisi dengan rasio **70% Latih (Database Referensi) / 15% Validasi / 15% Uji (Terkunci)** memakai ***Stratified Group Split*** berdasarkan kelompok tata letak base (`base_group_id`) dan kreator video (`creator_id`). Bila ukuran sampel pasca-*pilot* mendekati batas bawah, *5-Fold Stratified Group Cross-Validation* dapat dijalankan eksklusif di dalam 85% pool non-uji untuk memantapkan pemilihan `k` dan *voting*, sedangkan 15% *test set* tetap tidak disentuh. Penanganan *data imbalance* dilakukan lewat kuota kurasi seimbang, metrik *Macro-F1*, dan opsi *distance-weighted voting* (tanpa *oversampling* sintetis seperti SMOTE karena model tidak dilatih ulang).

### 3.3 Operasionalisasi Variabel

| Jenis & ID | Variabel | Indikator / Level Pengukuran | Skala / Alat Ukur |
|---|---|---|---|
| **X1** *(Bebas)* | Metode / *Backbone* Fitur | 4 level: (1) *Baseline* mayoritas; (2) `ResNet50`; (3) `DINOv2 ViT-S`; (4) `DINOv2 ViT-B` | Nominal; skrip eksperimen |
| **X2** *(Bebas)* | Ukuran Database Referensi | 4 proporsi: 25%, 50%, 75%, 100% data latih pada model terbaik validasi RQ1 (3 *seed*) | Rasio (%); skrip *subsampling* |
| **Y1** *(Terikat)* | Akurasi Komposisi Pasukan | *Top-1 Accuracy* dan *Top-3 Accuracy* pada *test set* | Rasio (0–1); `scikit-learn` |
| **Y2** *(Terikat)* | *Macro-F1* Komposisi Pasukan | Rata-rata *F1-score* setara seluruh kelas pada *test set* | Rasio (0–1); `f1_score(macro)` |
| **Y3** *(Terikat)* | *Latency* Inferensi | Median waktu proses per gambar (*batch size* = 1, pasca *warm-up*) | Rasio (ms/gambar); `time.perf_counter()` |
| **C1–C5** *(Kontrol)* | Ruang Lingkup, Label, Partisi, HUD, Lingkungan | TH13 3-bintang (`C1`), $\ge 5$ kelas & kesepakatan $\ge 80\%$ (`C2`), *group split* 70/15/15 (`C3`), *HUD masking* & *k/voting* di *val* (`C4`), 3 *seed* & perangkat seragam (`C5`) | Terkontrol (Konstan) |

### 3.4 Penjaminan Kualitas Data, Validitas, dan Mitigasi *Leakage*

Keempat mekanisme kendali mutu diterapkan secara ketat:
1. **Pencegahan *Visual & Split Leakage*:** Area HUD (bar pasukan bawah dan panel identitas pemain) ditutup/dipotong secara seragam (**C4**), duplikasi *layout* base disatukan melalui *perceptual hash* (`pHash`) dan cek kemiripan visual ke dalam `base_group_id`, serta irisan `base_group_id` dan `creator_id` antar partisi 70/15/15 diverifikasi sama dengan nol (**C3**).
2. **Penanganan *Missing Values* & Cacat Visual:** Sampel yang kabur, terpotong, atau tidak terverifikasi labelnya langsung dieksklusi dan dicatat pada log pembersihan tanpa imputasi piksel sintetis.
3. **Uji Reliabilitas Instrumen:** Reliabilitas pelabelan diuji pada ~20% sampel uji coba oleh dua pelabel dengan target kesepakatan **$\ge 80\%$** dan **Cohen's Kappa ($\kappa \ge 0,75$)**, sedangkan instrumen waktu *latency* dikalibrasi memakai `time.perf_counter()` dengan *warm-up* dan *batch size* = 1.

### 3.5 Formulasi Hipotesis dan Rencana Analisis Data

Untuk mencegah *HARKing* dan *p-hacking*, seluruh kontrak analisis dikunci sebelum *test set* dievaluasi:
- **Hipotesis Statistik RQ1:** $H_0$ menyatakan tidak ada perbedaan *Top-1 Accuracy* signifikan antara 1 metode *visual retrieval* terbaik (terpilih di *validation set*) dan *baseline* kelas mayoritas ($\alpha = 0,05$; $p_{01} = p_{10}$); $H_1$ menyatakan metode usulan terbaik unggul signifikan pada **uji McNemar ($\alpha = 0,05$; $p_{01} > p_{10}$)** dan mencapai target praktis **$\Delta \ge 10$ poin persentase** disertai peningkatan *Top-3 Accuracy* serta *Macro-F1*. Perbandingan antar-*backbone* lainnya dilaporkan secara deskriptif, dan hasil nihil ($p \ge 0,05$) dilaporkan transparan apa adanya.
- **Rencana Analisis RQ2 & RQ3:** RQ2 mengevaluasi kurva sensitivitas 25%–100% sebagai **rata-rata $\pm$ simpangan baku dari 3 *random seed* tetap**; RQ3 memetakan grafik *scatter trade-off* performa (*Top-1* & *Macro-F1*) terhadap **median *latency* (ms/gambar)** dilengkapi *boxplot* sebaran *latency*.

### 3.6 Etika Penelitian, Anonimisasi, dan *Reproducibility*

Seluruh kode, daftar partisi terkunci, skrip *HUD masking*, serta daftar dependensi (`Python 3.12`, `requirements.txt`) dikelola terbuka di repositori GitHub `https://github.com/zaidanarkaan/metopen-paper` dengan 3 *random seed* tetap (`42`, `100`, `2026`). Data API Supercell diolah secara agregat tanpa tag pemain/klan, `creator_id` dikodekan secara anonim (`C01`, `C02`, dst.), PII visual dihapus sebelum pemrosesan fitur, dan penggunaan video publik mematuhi *Supercell Fan Content Policy* untuk riset akademik non-komersial tanpa redistribusi video mentah.

---

## DAFTAR PUSTAKA

1. F. Breve, "From Pixels to Titles: Video Game Identification by Screenshots using Convolutional Neural Networks," *arXiv preprint arXiv:2311.15963*, 2023, doi: 10.48550/arXiv.2311.15963.
2. I. Han and K.-J. Kim, "Deep ensemble learning of tactics to control the main force in a real-time strategy game," *Multimedia Tools and Applications*, 2023, doi: 10.1007/s11042-023-15742-x.
3. P. Xenopoulos and C. T. Silva, "ESTA: An Esports Trajectory and Action Dataset," *arXiv preprint arXiv:2209.09861*, 2022, doi: 10.48550/arXiv.2209.09861.
4. H. Lee, D. Hwang, H. Kim, B. Lee, and J. Choo, "DraftRec: Personalized Draft Recommendation for Winning in Multi-Player Online Battle Arena Games," in *Proc. ACM Web Conf. (WWW '22)*, 2022, doi: 10.1145/3485447.3512278.
5. I. Baek and S. B. Kim, "3-Dimensional convolutional neural networks for predicting StarCraft II results and extracting key game situations," *PLoS ONE*, vol. 17, no. 3, e0264550, 2022, doi: 10.1371/journal.pone.0264550.
6. I. A. Alobaidi, J. L. Leopold, A. A. Allami, N. W. Eloe, and D. Tanksley, "Predictive analysis of real-time strategy games: A graph mining approach," *WIREs Data Mining and Knowledge Discovery*, 2021, doi: 10.1002/widm.1398.
7. M. Oquab et al., "DINOv2: Learning Robust Visual Features without Supervision," *Transactions on Machine Learning Research (TMLR)*, 2024, arXiv:2304.07193, doi: 10.48550/arXiv.2304.07193.
8. C. H. Song, J. Yoon, S. Choi, and Y. Avrithis, "Boosting Vision Transformers for Image Retrieval," in *Proc. IEEE/CVF Winter Conf. Applications of Computer Vision (WACV)*, 2023, doi: 10.1109/WACV56688.2023.00019.
9. B. Baker et al., "Video PreTraining (VPT): Learning to Act by Watching Unlabeled Online Videos," in *Advances in Neural Information Processing Systems (NeurIPS)*, 2022, arXiv:2206.11795, doi: 10.48550/arXiv.2206.11795.
10. F. Huang, J. F. Canny, and J. Nichols, "Swire: Sketch-Based User Interface Retrieval," in *Proc. CHI Conf. Human Factors in Computing Systems (CHI '19)*, 2019, doi: 10.1145/3290605.3300334.
11. S. Ontañón, K. Mishra, N. Sugandh, and A. Ram, "Case-Based Planning and Execution for Real-Time Strategy Games," in *Proc. 7th Int. Conf. Case-Based Reasoning (ICCBR 2007)*, LNCS vol. 4626, Springer, pp. 164–178, 2007, doi: 10.1007/978-3-540-74585-3_13.
