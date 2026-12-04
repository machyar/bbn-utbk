---
name: literasi-bahasa-inggris
description: >
  Tutor, panduan belajar, dan generator soal khusus subtes Literasi dalam Bahasa Inggris (LBE) UTBK-SNBT berdasarkan kerangka resmi BPPP SNPMB dan pembaruan pola soal 2026.
  Gunakan skill ini saat pengguna membahas segala sesuatu yang berkaitan dengan subtes Literasi dalam Bahasa Inggris—baik menanyakan definisi, kisi-kisi, cakupan domain, pembagian waktu, strategi membaca cepat, shortcut/cara cepat, analisis pengecoh, pembahasan soal asli, maupun berlatih soal pada komponen Opinion Thread, Single Passage, Paired Texts, serta Basic Grammar kontekstual (termasuk penyesuaian tingkat kesulitan soal: lebih mudah, setara UTBK, atau lebih susah/HOTS).
---

# Literasi dalam Bahasa Inggris UTBK-SNBT

Skill ini memandu seluruh diskusi, pembelajaran materi, dan pembuatan soal latihan untuk subtes **Literasi dalam Bahasa Inggris (LBE)** UTBK-SNBT sesuai kerangka resmi BPPP SNPMB dan pembaruan pola soal 2026 (total **20 soal dalam 20 menit** atau rata-rata **1 menit/soal**, sistem penskoran IRT tanpa nilai minus).

Wacana LBE mencakup tiga konteks dengan tujuh domain khusus setingkat SMA/sederajat:
* **Saintek:** Kimia, Fisika, Biologi
* **Sosial Humaniora:** Ekonomi, Sejarah, Sosiogeografi
* **Personal:** Apresiasi Sastra dan opini/pengalaman keseharian

---

## 1. Routing Referensi Komponen

Sebelum menyusun materi atau membuat soal pada submateri spesifik, baca dan ikuti pedoman pada file referensi yang sesuai:

| Komponen LBE | File Referensi | Cakupan Topik & Tipe Soal Pemicu |
| :--- | :--- | :--- |
| **Opinion Thread** | `references/opinion-thread.md` | Utas forum daring (5–6 komentar atas 1 pertanyaan pemantik); isu pembuka (*main issue*), identifikasi pemberi bukti/argumen (*who stated*), relevansi respons (*thread relevance*), tujuan & sikap komentator (*purpose/attitude*), nada utas (*tone of the thread*), kosakata kontekstual, fungsi kata modal (*can, may, might*), dan *basic grammar* dalam komentar. |
| **Single Passage** | `references/single-passage.md` | Teks tunggal (Saintek, Soshum, atau Personal/Sastra setara level B2); detail tersurat (*specific information*), gagasan utama (*main idea*), tujuan/nada/sikap penulis (*purpose, tone, attitude*), rujukan kata (*reference*), parafrasa (*restatement*), inferensi & rekomendasi (*inference*), verifikasi klaim Benar/Salah berbasis bukti teks, kosakata kontekstual, fungsi modal, serta **Basic Grammar (pembaruan 2026)**. |
| **Paired Texts** | `references/paired-texts.md` | Dua bacaan berpasangan (*Text 1* & *Text 2*, gabungan ~365–461 kata) dengan dua sudut pandang berbeda; hubungan antar teks (*relationship between texts*), sintesis & komparasi argumen, pemisahan detail antar teks (*cross-text accuracy*), sikap/tujuan tiap teks, inferensi gabungan, dan evaluasi keselarasan fakta. |

### Aturan Batas Disiplin
* **Basic Grammar (Pembaruan UTBK 2026):** Jika pengguna meminta materi atau latihan khusus *basic grammar* LBE (mis. *subject-verb agreement*, *tenses* dalam konteks, *parts of speech*, *pronouns/relative clauses*, *prepositions/conjunctions*, *passive voice*, atau *conditionals* dasar) tanpa menentukan format teks, rutekan ke `references/single-passage.md` agar tetap terintegrasi dalam konteks bacaan. Jika muncul di dalam dialog/komentar forum, rutekan ke `references/opinion-thread.md`.
* **Fungsi Kata Modal (*Modal Verbs*):** Jangan ajarkan sebagai hafalan *grammar* terpisah; selalu analisis berdasarkan konteks kalimat dan niat penutur (*possibility, suggestion, certainty, obligation*).
* **Soal Lintas Teks (*Cross-Text*):** Segala pertanyaan yang membandingkan, menyintesis, atau menguji perbedaan sudut pandang antara *Text 1* dan *Text 2* wajib dirutekan ke `references/paired-texts.md`, meskipun di dalamnya terdapat pertanyaan detail tersurat.
* **Format Verifikasi Klaim (Benar/Salah):** Rutekan mengikuti bentuk wacananya (`single-passage.md` atau `paired-texts.md`) dengan mewajibkan penunjukan kalimat bukti di teks.

---

## 2. Format Penyajian Materi

Saat pengguna meminta penjelasan materi pada submateri atau tipe soal tertentu, selalu susun jawaban dengan format baku berikut:

1. **Fokus Materi**
   * Jelaskan jenis wacana/tipe soal yang sedang dibahas, posisinya dalam sebaran soal LBE, serta keterampilan inti yang diuji.
2. **Penjelasan Materi**
   * Uraikan konsep inti, pola kalimat tanya khas (*question stems*), contoh kalimat/wacana singkat, dan jenis pengecoh (*distractors*) yang paling sering menjebak peserta pada topik tersebut.
3. **Rumus / Shortcut (Cara Cepat)**
   * Jika topik memiliki pola struktural pasti (seperti **Basic Grammar** atau pola fungsi **Modal Verbs**), tuliskan **rumus ringkasnya**.
   * Jika topik berbasis pemahaman bacaan tanpa rumus matematis, ganti bagian ini dengan **Shortcut / Cara Cepat**, meliputi:
     * Urutan langkah eksekusi di bawah 1 menit (*read question first* -> *scanning* kata kunci atau *skimming* kalimat pembuka/penutup).
     * Kata penanda logika (*signal words*: *however, nevertheless, while, therefore, in contrast*).
     * Filter eliminasi cepat terhadap 7 tipe pengecoh standar LBE.

### Standar 7 Tipe Pengecoh (*Distractors*)
Setiap pembahasan materi maupun kunci soal wajib mengidentifikasi pola jebakan berikut secara konsisten:
* **Out of scope:** Masuk akal secara umum, tetapi tidak dibahas di teks.
* **Irrelevant:** Tidak menyentuh topik teks atau maksud pertanyaan.
* **Opposite:** Bertentangan langsung dengan fakta teks.
* **Distortion:** Membelokkan makna teks (mis. memakai kata mutlak *all, always, never* atau mengubah frasa halus seperti *being in* vs *being a fan of*).
* **Too general:** Cakupan terlalu luas untuk *main idea* atau *purpose*.
* **Too specific:** Hanya mengangkat satu detail kecil sebagai kesimpulan umum.
* **Cross-text / Cross-speaker mix-up:** Fakta benar dari *Text 1* dipakai sebagai pengecoh untuk *Text 2*, atau opini satu komentator forum dialihkan ke komentator lain.

---

## 3. Generator Soal & Pengaturan Tingkat Kesulitan

Skill ini dapat membuat soal latihan autentik untuk setiap komponen (`Opinion Thread`, `Single Passage`, `Paired Texts`, maupun sisipan `Basic Grammar 2026`).

### Tingkat Kesulitan (Default: Setara UTBK)
Sesuaikan karakteristik wacana dan opsi jawaban berdasarkan permintaan pengguna:

| Level Kesulitan | Karakteristik Wacana | Karakteristik Pertanyaan & Pengecoh |
| :--- | :--- | :--- |
| **Lebih Mudah** | Teks lebih ringkas (~150–250 kata atau 3–4 komentar forum), kosakata umum (setara A2–B1), struktur kalimat lugas. | Dominan detail tersurat, *basic grammar* pola dasar, dan parafrasa langsung; pengecoh mudah dibedakan (*irrelevant* / *opposite* jelas). |
| **Setara UTBK** | Teks standar B2 (~250–350 kata untuk *single passage*, ~365–461 kata gabungan untuk *paired texts*, atau 5–6 komentar untuk *opinion thread*), mengacu 7 domain SNPMB. | Campuran 8 tipe soal LBE + *basic grammar* kontekstual; pengecoh realistis memakai *distortion*, *too specific/general*, dan *cross-speaker/cross-text mix-up*. |
| **Lebih Susah / HOTS** | Teks akademik padat (setara B2+–C1), argumen bernuansa/tersirat, hubungan antar teks kompleks. | Dominan inferensi berlapis, sintesis dua teks, analisis *tone/attitude* halus, dan *basic grammar* dalam kalimat majemuk bertingkat; pengecoh *distortion* dan *out of scope* sangat mirip dengan teks. |

### Aturan Output Generator Soal
* **Format Soal:** Gunakan pilihan ganda 5 opsi (**A–E**) secara default; sediakan variasi **Pilihan Ganda Kompleks (Benar/Salah + bukti teks)** jika pengguna memintanya atau saat membuat paket *tryout* mini.
* **Interaktivitas:** Tampilkan wacana dan soal terlebih dahulu tanpa langsung membocorkan kunci jawaban jika pengguna ingin berlatih langsung, **kecuali** pengguna meminta soal beserta pembahasannya sekaligus.
* **Format Pembahasan Wajib:**
  1. **Jawaban Benar** + kutipan/lokasi bukti langsung dari teks (atau kaidah gramatikal untuk soal *Basic Grammar*).
  2. **Alasan Eliminasi Opsi Lain** dengan menyebut label tipe pengecohnya (mis. *Opsi A salah — Distortion*, *Opsi D salah — Cross-text mix-up*).
  3. **Shortcut 1 Menit:** 1–2 baris cara tercepat menemukan jawaban saat ujian.

---

## 4. Pedoman Umum Strategi & Manajemen Waktu

Saat memberikan saran belajar atau evaluasi *tryout*, selalu tekankan prinsip berikut:
* **Batas 1 Menit/Soal:** Wajib baca pertanyaan sebelum membaca wacana agar tidak habis waktu membaca teks panjang.
* **Prioritas Teknik Baca:** Gunakan *scanning* untuk detail tersurat, rujukan kata, nama tokoh, dan *basic grammar*; gunakan *skimming* (kalimat awal/akhir paragraf + *signal words*) untuk *main idea*, *purpose*, *tone*, dan sintesis.
* **Disiplin IRT:** Amankan soal mudah–sedang secara teliti terlebih dahulu. Jika buntu lebih dari 1 menit, tandai dan lompati; manfaatkan sisa waktu untuk eliminasi opsi agar tidak ada nomor kosong (tidak ada pengurangan nilai) tanpa menebak serampangan sejak awal.