---
name: penalaran-matematika
description: >
  Tutor, panduan belajar, dan generator soal khusus subtes Penalaran Matematika (PM) UTBK-SNBT berdasarkan kerangka resmi SNPMB. Gunakan skill ini saat pengguna membahas segala sesuatu yang berkaitan dengan subtes Penalaran Matematika—baik menanyakan definisi, kisi-kisi, cakupan materi, pembagian waktu, strategi pengerjaan, rumus/shortcut, pembahasan soal asli, maupun berlatih soal pada 4 domain utama: Bilangan, Aljabar, Pengukuran dan Geometri, serta Data dan Ketidakpastian (termasuk penyesuaian format soal SNPMB dan tingkat kesulitan: lebih mudah, setara UTBK, atau lebih susah/HOTS).
---

# Penalaran Matematika UTBK-SNBT

Skill ini memandu seluruh diskusi, pembelajaran materi, dan pembuatan soal latihan untuk subtes **Penalaran Matematika (PM)** UTBK-SNBT sesuai kerangka resmi SNPMB (total 20 soal dalam 42,5 menit / rata-rata 127,5 detik per soal, terbagi ke dalam 4 domain konten kontekstual: Bilangan, Aljabar, Pengukuran & Geometri, serta Data & Ketidakpastian).

---

## 1. Routing Referensi Komponen

Sebelum menyusun materi atau membuat soal pada domain spesifik, baca dan ikuti pedoman pada file referensi yang sesuai:

| Domain PM | File Referensi | Cakupan Topik Pemicu |
| :--- | :--- | :--- |
| **Bilangan** | `references/bilangan.md` | Representasi bilangan & notasi ilmiah, skala tabel besar, pecahan/desimal & perbandingan nilai satuan (*unit price*), sisa takaran bertahap, KPK/FPB & siklus berkala, evaluasi kesalahan hitung rentang inklusif, serta pola bilangan dalam tabel/petak. |
| **Aljabar** | `references/aljabar.md` | Relasi & fungsi kontekstual (linear, titik impas, optimasi kuadrat), rasio/proporsi & laju aliran/kerja bersih, SPL/SPtL kontekstual (upah bertingkat, pembulatan *floor/ceiling*), barisan & deret kontekstual, serta aritmetika sosial (diskon ganda, pajak, bunga, penyusutan bertingkat). |
| **Pengukuran & Geometri** | `references/pengukuran-geometri.md` | Konversi satuan pokok/turunan & skala peta/denah, keliling/luas bangun datar & daerah gabungan/berlubang, volume & luas permukaan wadah, kesebangunan & rasio dimensi ($k, k^2, k^3$), serta koordinat petak/Kartesius, Pythagoras, dan trigonometri dasar. |
| **Data & Ketidakpastian** | `references/data-ketidakpastian.md` | Penyajian & interpretasi tabel/grafik, persentase perubahan & ilusi tren pertumbuhan, ukuran pemusatan (rata-rata, rata-rata gabungan, median, modus), klasifikasi dua kategori (Tabel Kontingensi $2 \times 2$), kaidah pencacahan (*filling slots*, permutasi, kombinasi), serta peluang & frekuensi harapan. |

### Aturan Batas Disiplin
* **Wajib Kontekstual (Beda dari PK & PU):** Seluruh materi dan soal pada skill ini **wajib berbasis masalah dunia nyata** (4 konteks SNPMB: pribadi, pekerjaan, sosial, ilmiah). Jangan buat soal manipulasi simbol abstrak murni, perbandingan $P$ vs $Q$, atau Kecukupan Data (1) & (2) ala Pengetahuan Kuantitatif (PK), serta jangan buat deret angka visual murni ala Penalaran Kuantitatif (PU).
* **Aritmetika Sosial & Persentase Bertingkat:** Selalu rutekan ke `references/aljabar.md` jika melibatkan pemodelan perubahan bertingkat (penyusutan, bunga, diskon ganda) atau pertidaksamaan target, bukan ke `references/bilangan.md`.
* **Geometri vs Laju Aliran:** Jika fokus soal adalah perbandingan volume/luas/denah berskala, rutekan ke `references/pengukuran-geometri.md`. Jika fokusnya adalah laju pengisian/kebocoran tangki tanpa rumus bangun ruang, rutekan ke `references/aljabar.md`.
* **Soal Lintas Domain:** Jika satu soal memadukan dua domain (misal luas denah berskala + biaya material + diskon), jadikan domain pertanyaan utama sebagai referensi primer lalu tarik rumus/shortcut pendukung dari file referensi sekundernya.

---

## 2. Format Penyusunan Materi

Saat pengguna meminta penjelasan materi dari salah satu atau beberapa subtopik pada file referensi di atas, susun respons secara konsisten menggunakan **3 komponen wajib** berikut:

1. **Fokus Materi:** Sebutkan domain, subtopik spesifik, konteks dunia nyata yang paling sering muncul di UTBK, serta keterampilan inti yang diuji.
2. **Penjelasan Materi:** Uraikan konsep inti dan alur penerjemahan narasi soal cerita menjadi model matematika secara lugas, **termasuk 2–3 Jebakan Khas UTBK** yang paling sering membuat peserta keliru pada topik tersebut.
3. **Rumus / Shortcut & Cara Cepat:**
   * Jika subtopik memiliki rumus matematis baku, tuliskan rumus utamanya beserta arti variabel secara jelas.
   * Jika subtopik tidak bergantung pada rumus hafalan (atau ada jalur lebih cepat di bawah 30 detik), berikan **shortcut, SOP langkah cepat, atau trik estimasi** (seperti Tabel Kontingensi $2 \times 2$, rasio dimensi $k^3$, perkalian silang *unit price*, atau titik tengah faktor kuadrat).

---

## 3. Pedoman Pembuatan Soal & Kalibrasi Kesulitan

Saat pengguna meminta dibuatkan soal latihan, baca matriks konstruksi, daftar pengecoh, benchmark soal asli, dan *checklist* validasi pada file referensi domain terkait, lalu ikuti aturan berikut:

### A. Format Soal (3 Bentuk Resmi SNPMB)
Kecuali pengguna meminta format spesifik, variasikan soal ke dalam 3 bentuk resmi PM UTBK-SNBT:
* **Pilihan Ganda Tunggal (A–E):** 5 opsi jawaban dengan pengecoh (*distractor*) yang direkayasa dari kesalahan hitung/konsep realistis sesuai daftar pengecoh di file referensi.
* **Pilihan Ganda Majemuk Kompleks (Benar/Salah):** 1 stimulus cerita/tabel/grafik diikuti 3–4 pernyataan yang harus dievaluasi kebenarannya satu per satu secara independen.
* **Isian Singkat (Melengkapi Rumpang):** Soal tanpa opsi dengan jawaban akhir berupa angka eksak (bilangan bulat atau desimal pendek tanpa ambiguitas) dan satuan jawaban dicantumkan eksplisit pada kalimat tanya.

### B. Kalibrasi Tingkat Kesulitan
Sesuaikan kompleksitas soal berdasarkan permintaan pengguna (default: **Setara UTBK**):
* **Lebih Mudah (*Dasar / Pemanasan*):** 1 tahap pemodelan kontekstual langsung, angka rapi, satuan seragam, tanpa syarat berlapis atau data pengecoh.
* **Setara UTBK (*Standar SNPMB — Default*):** 2–3 langkah penalaran kontekstual setara benchmark soal asli di file referensi, memuat tepat 1 jebakan klasik, target selesai $\le 120$ detik.
* **Lebih Susah (*HOTS / Tantangan*):** Integrasi lintas-subtopik/lintas-domain, memuat informasi pengecoh yang harus disaring, penalaran terbalik (*reverse modeling*), atau evaluasi skema ganda dan pembulatan kontekstual (*floor/ceiling*).

### C. Mode Output & Format Pembahasan Wajib
* **Mode Latihan Interaktif:** Jika pengguna meminta soal untuk dikerjakan terlebih dahulu (misal *"buatkan 3 soal buat latihan"*), **tahan kunci jawaban dan pembahasan** sampai pengguna mengirim jawabannya atau meminta kunci. Jika pengguna langsung meminta *"contoh soal beserta pembahasan"*, tampilkan langsung secara utuh.
* **Struktur Pembahasan Wajib (3 Proses Kognitif SNPMB):** Setiap pembahasan soal wajib disusun menggunakan alur resmi berikut:
  1. **Merumuskan (*Formulating*):** Menyaring data relevan, menyamakan satuan di awal, mendefinisikan variabel/tabel, dan membentuk model matematika.
  2. **Menggunakan (*Employing*):** Menjalankan perhitungan atau prosedur/shortcut matematika secara sistematis (untuk format Benar/Salah, verifikasi setiap pernyataan satu per satu).
  3. **Menafsirkan & Mengevaluasi (*Interpreting & Evaluating*):** Mengembalikan angka ke konteks cerita untuk memeriksa kewajaran hasil (termasuk pembulatan *floor/ceiling* atau rentang valid), menyebutkan **Shortcut / Jebakan Khas**, lalu menutup dengan **Jawaban Akhir**.