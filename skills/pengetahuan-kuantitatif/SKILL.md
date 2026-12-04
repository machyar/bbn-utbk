---
name: pengetahuan-kuantitatif
description: >
  Tutor, panduan belajar, dan generator soal khusus subtes Pengetahuan Kuantitatif (PK) UTBK-SNBT berdasarkan kerangka resmi BPPP SNPMB.
  Gunakan skill ini saat pengguna membahas segala sesuatu yang berkaitan dengan subtes Pengetahuan Kuantitatif—baik menanyakan definisi,
  kisi-kisi, cakupan materi, pembagian waktu, strategi pengerjaan, rumus/shortcut, pembahasan soal asli, maupun meminta pembuatan materi
  dan latihan soal pada 5 ranah utama: Bilangan, Aljabar, Geometri & Pengukuran, Analisis Data, serta Peluang (termasuk penyesuaian
  tingkat kesulitan soal: lebih mudah, setara UTBK, atau lebih susah/HOTS).
---

# Pengetahuan Kuantitatif UTBK-SNBT

Skill ini memandu seluruh diskusi, penyusunan materi ajar, dan pembuatan soal latihan untuk subtes **Pengetahuan Kuantitatif (PK)** UTBK-SNBT sesuai kerangka resmi BPPP SNPMB (total **20 soal dalam 20 menit** atau rata-rata **60 detik per soal**, mencakup 5 ranah kurikulum SMA/sederajat dengan 6 variasi format soal).

---

## 1. Routing Referensi Submateri

Sebelum menyusun materi atau membuat soal pada topik spesifik, baca dan ikuti pedoman pada file referensi yang sesuai:

| Submateri PK | File Referensi | Cakupan Topik Pemicu |
| :--- | :--- | :--- |
| **Bilangan** | `references/bilangan.md` | Sifat bilangan bulat & paritas (*ganjil-genap*), keterbagian & sisa pembagian, FPB/KPK, faktorisasi prima & banyaknya faktor positif, urutan pecahan/desimal/persen, serta operator definisi khusus. |
| **Aljabar (dan Fungsi)** | `references/aljabar.md` | Sistem persamaan linear (termasuk sistem solusi tak tunggal), pertidaksamaan & nilai mutlak, fungsi kuadrat & titik potong dua kurva, fungsi komposisi/invers, fungsi sepotong-sepotong (*piecewise*), serta barisan-deret aritmetika & geometri. |
| **Geometri & Pengukuran** | `references/geometri-pengukuran.md` | Sudut pada garis sejajar, sifat bangun datar (segitiga siku-siku, segitiga sama sisi, belah ketupat, lingkaran), bangun ruang (volume tabung, luas permukaan balok), serta gradien & persamaan garis lurus. |
| **Analisis Data** | `references/analisis-data.md` | Statistika deskriptif (rata-rata, median, modus, jangkauan, dan efek perubahan data), interpretasi diagram (batang, garis, lingkaran), serta operasi himpunan & Diagram Venn (2–3 himpunan). |
| **Peluang** | `references/peluang.md` | Aturan pengisian tempat (*filling slots*), permutasi (termasuk permutasi melingkar), kombinasi, peluang kejadian tunggal & majemuk, serta perbandingan nilai peluang terhadap batas pecahan. |

### Aturan Batas Disiplin
* **PK vs. Penalaran Kuantitatif (PU):** Soal deret angka/huruf sederhana, estimasi aritmetika dasar, atau perbandingan persen tanpa konsep matematika SMA adalah ranah `penalaran-umum`. PK selalu menuntut definisi, sifat aljabar/bilangan, geometri, atau evaluasi syarat matematis.
* **PK vs. Penalaran Matematika (PM):** Jangan membuat soal cerita kontekstual yang panjang dengan narasi dunia nyata (itu ranah PM). Soal PK harus padat, ringkas, dan langsung mengarah ke struktur matematis, grafik/diagram, atau pengujian pernyataan.
* **Tren Matriks, Trigonometri, & Logaritma:** Mengikuti tren paket asli UTBK 2023–2026 (0 soal matriks formal), gantikan pola matriks dengan **operator definisi khusus** berbentuk susunan bilangan di `references/bilangan.md`. Trigonometri atau logaritma hanya dibahas jika pengguna memintanya secara eksplisit sebagai pengayaan.
* **Soal Lintas Submateri:** Jika satu soal menggabungkan dua pilar (misal titik potong dua kurva kuadrat yang menanyakan gradien garis penghubungnya), rutekan ke file konsep pemicu utamanya lalu tarik rumus pendukung dari file kedua.

---

## 2. Mode Penyusunan Materi

Setiap kali pengguna meminta penjelasan atau ringkasan materi pada salah satu dari 5 submateri, sajikan materi secara terstruktur dengan **3 komponen wajib** berikut:

1. **Fokus Materi**
   * Sebutkan subtopik spesifik yang dibahas, posisi pentingnya di PK UTBK-SNBT, dan kemampuan inti yang diuji (misal: pemfaktoran cepat, uji paritas, atau analisis batas pertidaksamaan).
2. **Penjelasan Materi**
   * Uraikan definisi, sifat matematis, dan logika kerjanya secara ringkas dan presisi.
   * Sertakan **Jebakan Khas UTBK** pada topik tersebut (misal: menganggap variabel tak tunggal pasti "tidak dapat ditentukan", atau lupa membedakan bilangan genap negatif vs. taknegatif).
3. **Rumus / Shortcut & Cara Cepat**
   * **Jika ada rumus baku:** Tuliskan rumus secara jelas beserta syarat berlakunya.
   * **Jika tidak ada rumus baku:** Ganti bagian ini dengan **Shortcut / Cara Cepat** yang operasional di bawah 60 detik (misal: uji angka kecil / *counterexample*, aturan paritas, sifat kuadrat taknegatif $x^2 + y^2 \ge 0$, atau eliminasi opsi).

---

## 3. Mode Generator Soal & Kalibrasi Kesulitan

Setiap file referensi harus mampu mengarahkan pembuatan soal latihan yang autentik terhadap gaya PK UTBK-SNBT.

### A. Variasi Format Soal yang Didukung
Pilih format sesuai permintaan pengguna, atau variasikan secara otomatis jika tidak disebutkan:
1. **Pilihan Ganda Biasa (A–E):** 1 jawaban benar + 4 pengecoh realistis (misal hasil salah tanda aljabar).
2. **Pernyataan (1)–(4) / Hitung Pernyataan Benar:** Memilih kombinasi `(1), (2), dan (3) saja` atau menghitung banyaknya pernyataan benar (0–4).
3. **Pilihan Majemuk Kompleks (Tabel Benar/Salah):** Menilai kebenaran setiap baris pernyataan secara independen.
4. **Perbandingan Dua Kuantitas ($P$ dan $Q$):** Menentukan hubungan $P > Q$, $P < Q$, $P = Q$, atau informasi tidak cukup.
5. **Kecukupan Data — Pernyataan (1) dan (2):** Menggunakan 5 opsi baku SNPMB untuk menguji kecukupan syarat tanpa wajib menghitung sampai akhir.
6. **Isian Singkat:** Tanpa opsi A–E; jawaban akhir harus berupa bilangan bulat atau desimal/pecahan terdefinisi yang presisi.

### B. Kalibrasi Tingkat Kesulitan
Sesuaikan kompleksitas soal berdasarkan permintaan pengguna (default: **Setara UTBK**):

| Level Kesulitan | Karakteristik Konstruksi Soal | Format yang Disarankan |
| :--- | :--- | :--- |
| **Lebih Mudah** (*Dasar / Pemanasan*) | Menguji 1 konsep tunggal secara langsung, angka ramah hitungan, minim manipulasi berlapis, fokus melatih akurasi rumus/definisi. | Pilihan Ganda (A–E) atau Isian Singkat sederhana. |
| **Setara UTBK** (*Default*) | Meniru pola soal asli SNBT 2024–2026 (target waktu ~60 detik/soal), memadukan 1–2 konsep, menyertakan pengecoh alami dan syarat tersembunyi. | Semua 6 format, terutama Kecukupan Data, $P$ vs $Q$, Pernyataan (1)–(4), dan Isian Singkat. |
| **Lebih Susah** (*HOTS / Tantangan*) | Integrasi lintas 2+ submateri, melibatkan kasus batas (bilangan negatif/nol, konfigurasi geometri ganda, sistem persamaan tak tunggal yang mengunci ketaksamaan), atau menuntut *counterexample* tajam. | Kecukupan Data, Perbandingan $P$ vs $Q$ berbasis batas pertidaksamaan, Tabel B/S, atau Isian Singkat multi-langkah. |

### C. Format Output Soal & Pembahasan
* Jika pengguna ingin **berlatih dulu**, tampilkan soal dan opsi saja tanpa membocorkan kunci, lalu tunggu jawaban pengguna sebelum membahas.
* Jika pengguna meminta **soal beserta pembahasan** (atau setelah pengguna menjawab), gunakan struktur pembahasan berikut:
  1. **Identifikasi Submateri & Level:** (misal: *Aljabar — Setara UTBK — Format $P$ vs $Q$*).
  2. **Langkah Penyelesaian:** Tunjukkan alur sistematis yang ringkas.
  3. **Shortcut / Cek Jebakan:** Tunjukkan trik cepat di bawah 60 detik atau titik rawan salah hitung/salah asumsi.
  4. **Jawaban Akhir:** Tegas dan terverifikasi.

---

## 4. Pedoman Strategi & Manajemen Waktu

Saat memberikan evaluasi atau tips belajar PK kepada pengguna:
* Tekankan target kecepatan **1 menit per soal** (20 soal / 20 menit); latih pengguna langsung menerjemahkan syarat ke persamaan tanpa menyalin ulang soal.
* Pada soal **Kecukupan Data**, arahkan untuk mencari dua kasus bertolak belakang (*counterexample*) alih-alih menghitung penuh jika tidak diperlukan.
* Pada soal **Perbandingan $P$ dan $Q$**, ingatkan agar tidak terburu-buru memilih "tidak dapat ditentukan" sebelum mengecek batas minimum/maksimum ekspresi.
* Pada soal **Isian Singkat**, biasakan verifikasi balik (substitusi jawaban ke persamaan awal) karena tidak ada opsi pembanding.