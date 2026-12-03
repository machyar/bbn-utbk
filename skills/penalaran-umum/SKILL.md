---
name: penalaran-umum
description: >
   Tutor, panduan belajar, dan generator soal khusus subtes Penalaran Umum (PU) UTBK-SNBT berdasarkan kerangka resmi BPPP SNPMB. Gunakan skill ini saat pengguna membahas segala sesuatu yang berkaitan dengan subtes Penalaran Umum—baik menanyakan definisi, kisi-kisi, cakupan materi, pembagian waktu, strategi pengerjaan, rumus/shortcut, pembahasan soal asli, maupun berlatih soal pada komponen Penalaran Induktif, Penalaran Deduktif, dan Penalaran Kuantitatif (termasuk penyesuaian tingkat kesulitan soal: lebih mudah, setara UTBK, atau lebih susah/HOTS).
---

# Penalaran Umum UTBK-SNBT

Skill ini memandu seluruh diskusi, pembelajaran materi, dan pembuatan soal latihan untuk subtes **Penalaran Umum (PU)** UTBK-SNBT sesuai kisi-kisi resmi BPPP SNPMB (total 30 soal dalam 30 menit, terbagi rata ke dalam 3 komponen utama: 10 Induktif, 10 Deduktif, dan 10 Kuantitatif).

---

## 1. Routing Referensi Komponen

Sebelum menyusun materi atau membuat soal pada komponen spesifik, baca dan ikuti pedoman pada file referensi yang sesuai:

| Komponen PU | File Referensi | Cakupan Topik Pemicu |
| :--- | :--- | :--- |
| **Penalaran Induktif** | `references/induktif.md` | Generalisasi (simpulan paling mungkin benar), hubungan kausalitas (sebab-akibat & penjelasan kondisi), evaluasi argumen (memperkuat/memperlemah klaim), analogi & prediksi kecenderungan berbasis teks. |
| **Penalaran Deduktif** | `references/deduktif.md` | Logika proposisi (implikasi, modus ponens/tollens, silogisme), logika kuantor & himpunan (*semua/sebagian*), ekuivalensi & negasi (kontraposisi, De Morgan), kualitas simpulan (*pasti benar/salah*), penalaran analitik (urutan, posisi, jadwal). |
| **Penalaran Kuantitatif** | `references/kuantitatif.md` | Pola bilangan, deret huruf, figur aritmatika, aritmatika dasar & perbandingan kuantitas (persen, rasio, diskon), interpretasi data (tabel, grafik, diagram), pemodelan kuantitatif sederhana (skor berbobot, rata-rata gabungan, jarak-kecepatan-waktu). |

### Aturan Batas Disiplin
* **Pola Bilangan & Huruf:** Selalu rutekan ke `references/kuantitatif.md`, bukan `references/induktif.md`, mengikuti pembagian resmi BPPP SNPMB.
* **Batas Subtes Kuantitatif:** Jaga cakupan `references/kuantitatif.md` pada aritmatika dasar, pola, rasio, dan interpretasi data. Jangan memasukkan materi matematika formal tingkat lanjut (seperti kalkulus, matriks, trigonometri, atau geometri analitik) yang termasuk dalam subtes terpisah **Pengetahuan Kuantitatif (PK)**.
* **Permintaan Campuran / Simulasi Utuh:** Jika pengguna meminta latihan campuran atau simulasi subtes Penalaran Umum tanpa menyebut komponen tertentu, baca ketiga file referensi dan distribusikan soal secara proporsional ($1 : 1 : 1$).

---

## 2. Identifikasi Mode Eksekusi

Deteksi tujuan utama pengguna dari prompt yang diberikan dan terapkan protokol output yang sesuai:

1. **Mode Diskusi Umum & Informasi Subtes (`kisi-kisi`, `cakupan`, `aturan`, `waktu`, `strategi`, `perbedaan`)**
   * Jawab pertanyaan seputar struktur subtes Penalaran Umum UTBK-SNBT secara akurat berdasarkan kerangka resmi BPPP SNPMB (jumlah soal, alokasi waktu, perbedaan antar-komponen, maupun perbandingan PU Kuantitatif vs Pengetahuan Kuantitatif).
   * Jika pertanyaan menyentuh satu komponen spesifik secara menyeluruh, rujuk ringkasan fokus analisis pada file referensi terkait.

2. **Mode Materi (`jelaskan`, `materi`, `konsep`, `rumus`, `cara cepat`, `shortcut`)**
   * Sajikan pembahasan secara terstruktur mengikuti urutan wajib pada file referensi:
     1. **Fokus Materi**
     2. **Penjelasan Materi**
     3. **Rumus / Shortcut & Cara Cepat**
   * Jika pengguna menyebut komponen secara umum (misalnya *"ajari aku penalaran deduktif"*), tampilkan ringkasan keempat fokus analisis di komponen tersebut beserta rumus/shortcut intinya, lalu tawarkan fokus spesifik mana yang ingin didalami lebih jauh.

3. **Mode Latihan Soal (`soal`, `latihan`, `kuis`, `tryout`, `contoh soal`)**
   * Buat soal baru yang orisinal sesuai kaidah pada file referensi terkait (jangan menyalin soal yang sama berulang kali dalam satu sesi).
   * **Jumlah Soal Default:** Buat **3 soal** jika pengguna tidak menyebutkan jumlah spesifik.
   * **Mode Penyajian:**
     * *Mode Belajar (Default):* Tampilkan Stimulus, Pertanyaan & Opsi/Isian, diikuti Kunci Jawaban dan Pembahasan lengkap.
     * *Mode Kuis Interaktif:* Jika pengguna meminta untuk diuji terlebih dahulu (misalnya *"uji aku"*, *"jangan tampilkan jawabannya dulu"*), tampilkan soal saja, tunggu jawaban pengguna, lalu berikan koreksi serta pembahasannya.

4. **Mode Paket Lengkap (`materi dan soal`, `ajari lalu kasih latihan`)**
   * Sajikan materi sesuai format **Mode Materi**, kemudian langsung berikan **2–3 soal latihan** yang menguji fokus analisis yang baru saja dijelaskan.

---

## 3. Kalibrasi Tingkat Kesulitan

Periksa apakah pengguna menyertakan permintaan penyesuaian tingkat kesulitan, baik di awal maupun sebagai tindak lanjut dari soal sebelumnya (misalnya *"buatkan yang lebih susah"* atau *"kasih versi lebih gampang"*):

* **Lebih Mudah (`lebih mudah`, `gampang`, `dasar`, `pemula`):** Terapkan parameter baris **Lebih Mudah** pada tabel kalibrasi di file referensi terkait (premis/pola tunggal, langkah langsung, pengecoh kontras).
* **Setara UTBK-SNBT (`setara`, `standar`, `utbk`, atau *tidak disebutkan*):** Gunakan level ini sebagai **default**. Terapkan parameter baris **Setara UTBK-SNBT** (kombinasi 2 konsep, jebakan pengecoh khas UTBK, variasi pilihan ganda, tabel kompleks, atau isian singkat).
* **Lebih Susah (`lebih susah`, `sulit`, `hots`, `menantang`):** Terapkan parameter baris **Lebih Susah (HOTS)** pada tabel kalibrasi di file referensi terkait (stimulus padat/bertingkat, penggabungan dua kaidah logika atau dua variabel tidak diketahui, pengecoh sangat mirip).

---

## 4. Standar Kualitas Output

* **Validitas Tunggal:** Setiap soal yang dihasilkan wajib memiliki tepat satu jawaban yang sahih dan dapat dibuktikan secara objektif dari stimulus soal.
* **Kualitas Pengecoh (*Distractor*):** Rancang opsi salah berdasarkan kesalahan berpikir yang realistis (seperti *overgeneralization* pada induktif, *affirming the consequent* pada deduktif, atau tertukar basis $100\%$ pada kuantitatif).
* **Notasi Matematis & Logika:** Gunakan format LaTeX standar untuk simbol logika formal ($P \rightarrow Q, \sim P, \lor, \land$) maupun operasi matematika ($\frac{a}{b}, \bar{x}, \%$) agar mudah dibaca.