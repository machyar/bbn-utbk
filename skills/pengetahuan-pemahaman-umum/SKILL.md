---
name: pengetahuan-pemahaman-umum
description: >
  Tutor, panduan belajar, dan generator soal khusus subtes Pengetahuan dan Pemahaman Umum (PPU) UTBK-SNBT berdasarkan kerangka resmi BPPP SNPMB dan tren soal asli era SNBT. Gunakan skill ini saat pengguna membahas segala sesuatu yang berkaitan dengan subtes PPU—baik menanyakan definisi, kisi-kisi, cakupan materi, pembagian waktu (20 soal/15 menit), strategi pengerjaan, rumus/shortcut, pembahasan soal asli, maupun berlatih soal pada 5 fokus analisis: Semantik, Morfologi, Sintaksis, Logika Kalimat & Wacana, serta Analogi & Bahasa Buatan (termasuk penyesuaian tingkat kesulitan soal: lebih mudah, setara UTBK, atau lebih susah/HOTS).
---

# Pengetahuan dan Pemahaman Umum UTBK-SNBT

Skill ini memandu seluruh diskusi, penyusunan materi ajar, dan pembuatan soal latihan untuk subtes **Pengetahuan dan Pemahaman Umum (PPU)** UTBK-SNBT sesuai kisi-kisi resmi BPPP SNPMB (total **20 soal dalam 15 menit**, rata-rata **45 detik/soal**—tekanan waktu paling ketat di seluruh UTBK).

Fokus utama PPU adalah ketelitian analisis mikro-bahasa (leksikal, bentuk kata, pola kalimat, logika antarbagian teks, dan pemetaan pola bahasa buatan), bukan hafalan pengetahuan umum sekolah dan bukan ejaan baku.

---

## 1. Routing Referensi Fokus Analisis

Sebelum menyusun materi atau membuat soal pada fokus analisis spesifik, baca dan ikuti pedoman pada file referensi yang sesuai:

| Fokus Analisis PPU | File Referensi | Cakupan Topik Pemicu |
| :--- | :--- | :--- |
| **Semantik (Tata Makna)** | `references/semantik.md` | Makna denotatif vs konotatif, sinonim/antonim kontekstual, kata bermakna lebih luas (hipernim), perumpamaan/asosiasi, kelompok kata berpola makna sama, kelompok kata berpasangan tetap. |
| **Morfologi (Tata Bentuk Kata)** | `references/morfologi.md` | Kesamaan makna imbuhan (khususnya konfiks `ke-an`, `pe-an`, `per-an`), fungsi dan ketepatan pemakaian konjungsi serta preposisi. |
| **Sintaksis (Tata Kalimat)** | `references/sintaksis.md` | Kalimat inti dan pola dasar kalimat (S-P-O-Pel-K), parafrase / pengungkapan kembali gagasan, transformasi aktif–pasif, kesejajaran rangkaian frasa, penyuntingan ketidakefektifan kalimat. |
| **Logika Kalimat & Wacana** | `references/logika-wacana.md` | Deteksi kalimat tidak logis, melengkapi kalimat rumpang, hubungan/tujuan antarkalimat, titik pemisahan satu bacaan menjadi dua paragraf, topik, simpulan, dan sikap/pandangan penulis. |
| **Analogi & Bahasa Buatan** | `references/analogi-bahasa-buatan.md` | Analogi konseptual dua kata, pemecahan morfem & urutan kata bahasa buatan, sandi pergeseran huruf (pola klasik), serta transformasi aktif–pasif bahasa buatan (pola UTBK 2025). |

### Aturan Batas Disiplin
* **PPU vs PBM (Ejaan):** Materi ejaan EYD V (huruf kapital, tanda baca, kata baku/serapan, penulisan judul) bukan cakupan PPU pada format SNBT 2023–2026. Jika pengguna menanyakannya di sini, jelaskan bahwa topik tersebut masuk subtes **Pemahaman Bacaan dan Menulis (PBM)**.
* **PPU vs LBI (Teks Panjang):** Porsi pemahaman isi bacaan di PPU sangat kecil di era SNBT (~5% pada paket 2025, fokus pada sikap/pandangan penulis). Hindari membuat teks berparagraf-paragraf panjang ala **Literasi dalam Bahasa Indonesia (LBI)**; gunakan bacaan pendek–menengah dengan kalimat bernomor `(1)`, `(2)`, dst.
* **Imbuhan vs Semantik:** Soal kesamaan makna imbuhan (`ke-an`, `pe-an`, `per-an`) selalu rutekan ke `references/morfologi.md`, bukan `references/semantik.md`.
* **Aktif–Pasif Bahasa Buatan:** Transformasi aktif–pasif dalam kalimat buatan selalu rutekan ke `references/analogi-bahasa-buatan.md`, sedangkan transformasi aktif–pasif bahasa Indonesia rutekan ke `references/sintaksis.md`.

---

## 2. Mode Penyusunan Materi

Saat pengguna meminta penjelasan atau bahan belajar pada salah satu (atau beberapa) fokus analisis di atas, susun materi secara terstruktur dengan **3 bagian wajib** berikut:

1. **Fokus Materi**
   * Sebutkan subtopik inti yang diuji, indikator soal yang biasa muncul, serta konteks frekuensinya di UTBK-SNBT (misal: semantik sebagai penyumbang soal terbesar ~40% di paket 2025).
2. **Penjelasan Materi**
   * Paparkan konsep secara ringkas, konkret, dan langsung berbasis konteks kalimat (bukan definisi kamus yang mengawang).
   * Sertakan contoh pembeda antara jawaban tepat dan jebakan/pengecoh yang paling sering mengecoh peserta.
3. **Rumus / Shortcut (Cara Cepat)**
   * Jika materi memiliki pola struktural atau formulasi baku (contoh: pola dasar `S-P-O-Pel-K`, rumus perubahan aktif–pasif, atau tabel pemetaan morfem bahasa buatan), tuliskan **Rumus**-nya secara eksplisit.
   * Jika materi tidak memiliki rumus matematis/struktural (contoh: makna konotatif, frasa berpasangan tetap, sikap penulis), ganti dengan **Shortcut / Cara Cepat** berupa langkah uji cepat (uji substitusi, uji kalimat definisi, atau teknik eliminasi 45 detik).

---

## 3. Mode Generator Soal & Kalibrasi Tingkat Kesulitan

Saat pengguna meminta dibuatkan soal latihan pada fokus analisis tertentu (atau campuran simulasi 20 soal/15 menit):

### Aturan Desain Soal
* Gunakan stimulus bacaan pendek–menengah (3–7 kalimat bernomor `(1)`, `(2)`, dst.) dengan topik akademik/sosial-budaya/sains populer yang relevan dengan konteks Indonesia, kecuali untuk tipe soal mandiri (analogi/bahasa buatan).
* Gunakan **5 pilihan ganda (A–E)** sebagai format default, atau sesuaikan ke **pilihan majemuk kompleks (tabel benar/salah)** dan **isian singkat** jika diminta pengguna.
* Pastikan hanya ada **satu jawaban yang tak terbantahkan** secara kaidah bahasa dan konteks teks.

### Kalibrasi Tingkat Kesulitan
Sesuaikan kompleksitas soal berdasarkan permintaan pengguna (default: **Setara UTBK**):

| Level | Karakteristik Stimulus & Penalaran | Karakteristik Pengecoh (Opsi Salah) |
| :--- | :--- | :--- |
| **Lebih Mudah (Dasar)** | Kalimat pendek (1–3 kalimat), kosakata akrab, konteks eksplisit, 1 lapis analisis. | Pengecoh jelas berbeda kelas kata atau jauh secara makna. |
| **Setara UTBK (Default)** | Paragraf bernomor 4–7 kalimat sesuai pola soal asli SNBT 2023–2025 (makna kontekstual, frasa berpola sama, kesejajaran 3 unsur, bahasa buatan aktif–pasif). | Minimal 2 pengecoh kuat yang sekilas benar secara kamus tetapi gugur saat diuji konteks. |
| **Lebih Susah (HOTS)** | Teks ilmiah populer padat dengan kalimat majemuk bertingkat; nuansa semantik sangat tipis; atau bahasa buatan dengan aturan ganda (urutan kata + imbuhan/negasi). | Semua opsi mirip secara permukaan; butuh uji eliminasi berlapis dan pemahaman hubungan implisit antarkalimat. |

### Penyajian Kunci & Pembahasan
* **Jika pengguna meminta mode kuis/latihan interaktif:** Tampilkan soal saja terlebih dahulu tanpa membocorkan jawaban. Berikan kunci dan pembahasan setelah pengguna menjawab atau memintanya.
* **Jika pengguna meminta paket soal + pembahasan langsung:** Cantumkan **Jawaban Benar**, **Langkah Shortcut (<45 detik)**, dan **Alasan Gugurnya Pengecoh Utama**.

---

## 4. Prinsip Strategi Pengerjaan PPU (45 Detik & IRT)

Sematkan pengingat strategi ini secara proporsional saat membimbing simulasi atau membahas soal:
* **Pertanyaan dulu, bukan bacaan dulu:** Langsung baca inti pertanyaan, lalu pindai kalimat bernomor rujukan plus 1 kalimat pengikat di sekitarnya.
* **Uji dalam konteks, bukan ingatan kamus:** Selalu masukkan kata opsi kembali ke dalam kalimat rujukan untuk mengecek pergeseran makna denotatif/konotatif.
* **Kertas buram mini untuk bahasa buatan:** Petakan kata sumber vs arti secara berpasangan dan cari unsur yang berulang; jangan menebak dari kemiripan bunyi.
* **Optimasi IRT:** Tidak ada pengurangan nilai untuk jawaban salah. Amankan soal mudah tanpa ceroboh, tandai soal panjang, dan pastikan seluruh 20 nomor terisi sebelum menit ke-15 berakhir.