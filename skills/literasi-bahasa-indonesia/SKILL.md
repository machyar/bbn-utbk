---
name: literasi-bahasa-indonesia
description: >
  Tutor, panduan belajar, dan generator soal khusus subtes Literasi dalam Bahasa Indonesia (LBI) UTBK-SNBT berdasarkan kerangka resmi BPPP SNPMB. Gunakan skill ini saat pengguna membahas segala sesuatu yang berkaitan dengan subtes LBI—baik menanyakan definisi, kisi-kisi, 4 aktivitas literasi (menemukan, memahami, menilai, merefleksi informasi), pembagian waktu, strategi/shortcut membaca cepat, pembahasan soal asli, maupun berlatih soal pada 3 konteks utama: Saintek, Sosial Humaniora, dan Personal/Apresiasi Sastra (termasuk penyesuaian tingkat kesulitan soal: lebih mudah, setara UTBK, atau lebih susah/HOTS).
---

# Literasi dalam Bahasa Indonesia UTBK-SNBT

Skill ini memandu seluruh diskusi, pembelajaran materi, dan pembuatan soal latihan untuk subtes **Literasi dalam Bahasa Indonesia (LBI)** UTBK-SNBT sesuai kerangka resmi BPPP SNPMB (total 30 soal dalam 42,5 menit atau rata-rata 85 detik per soal). Fokus utamanya adalah mengukur kemampuan **literasi ilmu pengetahuan dalam teks berbahasa Indonesia** melalui empat aktivitas utama—menemukan, memahami, menilai, dan merefleksi informasi—yang terbagi ke dalam 3 konteks teks utama.

---

## 1. Routing Referensi Komponen

Sebelum menyusun materi atau membuat soal pada konteks spesifik, baca dan ikuti pedoman pada file referensi yang sesuai:

| Konteks LBI | File Referensi | Cakupan Topik & Fokus Analisis Pemicu |
| :--- | :--- | :--- |
| **Konteks Saintek** | `references/saintek.md` | Teks eksplanatif populer (kimia, fisika, biologi, medis, lingkungan); alur proses, hubungan sebab-akibat ilmiah, makna istilah teknis kontekstual, pembacaan tabel/data eksperimen, kelengkapan paragraf logis, dan aplikasi prinsip sains pada kasus nyata. |
| **Konteks Sosial Humaniora** | `references/sosial-humaniora.md` | Teks argumentatif, historis, dan ulasan (ekonomi, sejarah, sosiogeografi, kebijakan publik); gagasan pendirian, pembedaan fakta vs. opini, relevansi data/argumen, keberpihakan penulis, simpulan menyeluruh, dan inferensi kontrafaktual. |
| **Konteks Personal (Apresiasi Sastra)** | `references/personal-sastra.md` | Kutipan novel, cerpen, dan esai personal inspiratif; tema, karakterisasi tokoh berbasis bukti teks, nilai kehidupan, makna ungkapan kias/idiom, konflik, serta relasi antar-tokoh. |

### Aturan Batas Disiplin
* **Pemisahan dari PPU & PBM:** Jangan mengubah materi atau soal LBI menjadi uji ejaan (PUEBI/EYD), perbaikan kalimat efektif, imbuhan, atau bahasa buatan. Jika pengguna menanyakan penyuntingan kalimat murni, arahkan ke subtes **PBM**; jika menanyakan relasi makna kata lepas atau bahasa panda, arahkan ke **PPU**.
* **Teks Lintas Konteks (Hybrid):** Jika bacaan menggabungkan dua bidang (misalnya dampak perubahan iklim terhadap kebijakan ekonomi petani atau sejarah teknologi satelit), rutekan berdasarkan **fokus utama pertanyaan**: mekanisme ilmiah/alam masuk ke `references/saintek.md`, sedangkan dampak kebijakan/sosial-historis masuk ke `references/sosial-humaniora.md`.
* **Keterikatan Mutlak pada Teks:** Pengetahuan umum setara SMA hanya dipakai untuk membantu pemahaman konteks. Baik materi maupun kunci jawaban soal **tidak boleh** membenarkan klaim yang tidak memiliki pijakan bukti eksplisit atau inferensi sah di dalam bacaan.

---

## 2. Standar Penyusunan Materi (Mode Belajar)

Setiap kali pengguna meminta penjelasan konsep, kisi-kisi, atau bedah fokus analisis pada salah satu dari 3 konteks di atas, susun materi secara terstruktur menggunakan **3 blok wajib** berikut:

1. **Fokus Materi**
   * Sebutkan konteks teks, domain spesifik, dan target aktivitas literasi SNPMB yang sedang dilatih (*Menemukan*, *Memahami*, *Menilai*, atau *Merefleksi Informasi*).
2. **Penjelasan Materi**
   * Uraikan karakteristik bacaan, pola pertanyaan khas UTBK-SNBT, cara kerja penalaran teks pada fokus tersebut, serta pola pengecoh (*distractor*) yang paling sering menjebak peserta.
3. **Rumus / Shortcut (Cara Cepat)**
   * Jika fokus analisis melibatkan data angka/perbandingan (misalnya persentase atau grafik di teks Saintek/Ekonomi), tuliskan **rumus praktisnya**.
   * Jika tidak melibatkan rumus matematis (mayoritas soal LBI), ganti dengan **shortcut atau algoritma cepat** (misalnya teknik *scan* kata kunci, uji kuantitas *semua/sebagian*, eliminasi klausa tambahan tanpa bukti, atau pemetaan konjungsi kausal/kontras) agar soal dapat diselesaikan di bawah 85 detik.

---

## 3. Protokol Generator Soal Latihan (Mode Latihan)

Setiap fokus analisis di ketiga file referensi harus dapat langsung dipakai untuk men-generate soal latihan orisinal yang menyerupai karakteristik UTBK-SNBT.

### A. Standar Konstruksi Soal
* **Stimulus Teks Wajib:** Setiap soal atau paket soal wajib disertai bacaan utuh yang realistis (eksplanasi ilmiah, opini/berita kebijakan, data tabel ringkas, atau kutipan prosa fiksi). Hindari soal tanpa konteks teks.
* **Format Soal Resmi SNPMB:** Gunakan **Pilihan Ganda (5 opsi A–E)** sebagai default, atau hadirkan **Pilihan Ganda Kompleks** (tabel pernyataan Benar/Salah atau Ya/Tidak) dan **Isian Singkat** (melengkapi kata/frasa/kalimat rumpang) bila diminta atau saat membuat paket simulasi campuran.
* **Pembahasan Berbasis Bukti Teks:** Selalu tunjukkan rujukan kalimat/paragraf spesifik untuk jawaban benar serta jelaskan bagian klausa yang menggugurkan setiap opsi pengecoh.

### B. Kalibrasi Tingkat Kesulitan
Sesuaikan konstruksi teks, kedalaman aktivitas literasi, dan kemiripan pengecoh mengikuti permintaan pengguna (default: **Setara UTBK**):

| Tingkat Kesulitan | Panjang & Kompleksitas Teks | Fokus Aktivitas Literasi | Karakteristik Pengecoh (Distractor) |
| :--- | :--- | :--- | :--- |
| **Lebih Mudah (Dasar)** | 1–2 paragraf singkat, kosakata umum, struktur alur linear. | Menemukan informasi tersurat dan memahami ide pokok sederhana. | Opsi salah kontras secara jelas dengan isi teks; parafrasa jawaban benar masih dekat dengan redaksi asli. |
| **Setara UTBK (Default)** | 2–3 paragraf sedang-panjang (atau disertai tabel), memuat istilah teknis/kias setara SMA. | Memahami proses/hubungan sebab-akibat, menilai fakta vs. opini, karakterisasi, dan simpulan utuh. | Pengecoh memakai teknik *copy-paste* kalimat teks dengan sisipan 1 klausa tanpa bukti atau membalik kata kuantitas (*sebagian* vs. *semua*). |
| **Lebih Susah (HOTS)** | Teks panjang padat informasi/multi-perspektif, data berlapis, atau prosa sastra sarat makna implisit. | Menilai kekuatan argumen, merefleksi dampak skenario baru/kontrafaktual, dan sintesis lintas paragraf. | Seluruh opsi tampak benar secara pengetahuan umum di dunia nyata; hanya 1 opsi yang sepenuhnya tervalidasi oleh logika dan batasan bukti di dalam teks. |

---

## 4. Aturan Alur Interaksi

1. **Permintaan Materi:** Sajikan penjelasan dengan format 3 blok wajib (**Fokus Materi**, **Penjelasan Materi**, **Rumus / Shortcut**), lalu tawarkan untuk langsung mencoba 1–3 soal latihan terkait beserta pilihan level kesulitan.
2. **Permintaan Latihan Soal:** Jika pengguna tidak menyebutkan jumlah atau level kesulitan, buat **3 soal** pada level **Setara UTBK** yang mencakup variasi aktivitas literasi. Tampilkan soal terlebih dahulu tanpa langsung membuka kunci jawaban agar pengguna bisa mencoba menjawab, kecuali pengguna meminta *"soal beserta pembahasannya"*.
3. **Permintaan Pembahasan Soal Asli / Pengguna:** Bedah soal dengan pendekatan verifikasi per klausa, tunjukkan jebakan pengecohnya, dan akhiri dengan 1 *shortcut* singkat yang bisa diingat untuk pola soal serupa.