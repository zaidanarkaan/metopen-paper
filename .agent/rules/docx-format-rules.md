---
trigger: always_on
description: >-
  Standar format dokumen Word (.docx) tugas modul POLBAN, aturan cetak miring
  (italic) PUEBI, dan verifikasi konversi Markdown ke Word.
---

# Standar Dokumen Word (`.docx`) & Cetak Miring Tugas Modul

Aturan wajib saat menyusun, mengonversi, atau memperbarui berkas tugas modul ke format `.docx` untuk Praktikum Metodologi Penelitian (`25TI3102`):

1. **Template & Struktur Halaman:**
   - Kloning template [Modul1.docx](../../format_modul/Modul1.docx) dengan 3 *section* terpisah:
     - **Halaman 1 (Cover):** Layout, logo POLBAN, identitas (`241524017` & `241524031`), institusi, dan tahun identik template; tanpa nomor halaman; hanya judul tugas pada paragraf pertama yang diperbarui (kapital semua, Times New Roman 16 pt *bold*).
     - **Halaman 2:** Nomor halaman Romawi kecil (`i`). Selalu diawali `DAFTAR ISI`, ditambah `DAFTAR TABEL` jika modul memuat tabel dan `DAFTAR GAMBAR` jika memuat gambar (jangan tampilkan jika kosong).
     - **Halaman 3+:** Nomor halaman Arab mulai dari `1`, font isi Times New Roman 12 pt (*justified*, spasi 1,15), `Heading 1` 12 pt reguler (*justified*), tabel berborder rapi dengan *header* berulang dan baris tidak terpotong antar halaman (`cantSplit`).
   - Aktifkan `<w:updateFields w:val="true"/>` di `word/settings.xml`.

2. **Kesesuaian Isi & Penamaan Berkas:**
   - Halaman isi mengikuti pertanyaan dan struktur tabel Lembar Kerja resmi pada [panduan_praktek_metodologi_penelitian.pdf](../../Modul_Utama/panduan_praktek_metodologi_penelitian.pdf) (ditambah `Daftar Pustaka` format IEEE bila modul memuat sitasi).
   - Simpan hasil di `Hasil_Word/` dengan pola nama `241524017_241524031_CoC_Modul<N>.docx`.

3. **Aturan Cetak Miring (*Italic*) & Parser Markdown ke Word:**
   - **Standar PUEBI (*Italic*):** Hanya cetak miring istilah asing/Inggris, nama game/produk asing bila relevan, serta judul jurnal/prosiding/buku. **Dilarang mencetak miring kata, frasa, atau sub-label berbahasa Indonesia** (gunakan **cetak tebal** atau teks biasa untuk penekanan bahasa Indonesia).
   - **Parser Wajib Mendukung Format Bersarang (*Nested*):** Saat mengonversi Markdown ke `.docx`, jangan gunakan regex naif seperti `[^*]+` yang rusak ketika `*italic*` berada di dalam `**bold**`. Gunakan parser token berurutan (`re.split(r"(\*\*|\*|`)", text)`) dengan *assertion* keseimbangan penanda di akhir paragraf/sel.
   - **Verifikasi Wajib Pascagenerasi:** Setelah membuat `.docx`, periksa seluruh *italic runs* pada paragraf dan tabel untuk memastikan nol kata/kalimat bahasa Indonesia tercetak miring dan nol simbol mentah (`*`, `$`, `###`, *backtick*) tersisa.
