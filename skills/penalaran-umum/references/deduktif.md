# Panduan Penalaran Deduktif (UTBK-SNBT)

Dokumen ini menjadi acuan utama untuk menyusun materi pembelajaran dan menghasilkan soal latihan **Penalaran Deduktif** sesuai kerangka resmi BPPP SNPMB (sistem logika tertutup, premis dianggap kebenaran mutlak, dan simpulan bernilai 100% pasti/sahih).

---

## 1. Protokol Output & Mode Eksekusi

Saat pengguna meminta penjelasan materi atau latihan soal pada topik tertentu, ikuti struktur berikut secara ketat:

### A. Format Penyajian Materi
Setiap pembahasan fokus analisis wajib disajikan dengan urutan subjudul berikut:
1. **Fokus Materi:** Ruang lingkup kompetensi yang diuji serta ciri redaksi pertanyaan di UTBK-SNBT.
2. **Penjelasan Materi:** Konsep logika deduktif di balik tipe soal tersebut dan bentuk sesat pikir (*logical fallacy*) yang sering dijadikan pengecoh.
3. **Rumus / Shortcut & Cara Cepat:** Notasi rumus logika formal (untuk proposisi, kuantor, dan ekuivalensi) atau langkah taktis cepat (untuk penalaran analitik).

### B. Format Pembuatan Soal
Setiap soal yang dihasilkan wajib memuat:
* **Stimulus Premis / Aturan:** 2–4 pernyataan premis bersyarat, pernyataan berkuantor, atau daftar syarat pembatas (*constraints*).
* **Pertanyaan & Opsi Jawaban:** Menggunakan diksi kepastian (*simpulan yang paling tepat, pasti benar, pasti salah, tidak dapat disimpulkan*).
* **Kunci Jawaban & Pembahasan:** Pembuktian langkah demi langkah menggunakan pemisalan variabel ($P, Q, R$) atau skema urutan, disertai alasan gugurnya opsi pengecoh.

---

## 2. Fokus Analisis

### 1. Logika Proposisi (Implikasi & Silogisme)
* **Fokus Materi:** Menarik simpulan yang sahih (*valid*) dari pernyataan majemuk bersyarat (*jika... maka...*, *hanya jika*, *kecuali*) menggunakan kaidah penarikan kesimpulan dasar.
* **Penjelasan Materi:** Menguji ketepatan menurunkan akibat logis dari premis dalam sistem tertutup tanpa memasukkan asumsi di luar teks. Jebakan utama pada tipe ini adalah sesat pikir menegaskan konsekuen ($P \rightarrow Q$, terjadi $Q \implies P$) dan mengingkari anteseden ($P \rightarrow Q$, terjadi $\sim P \implies \sim Q$), yang keduanya tidak sah untuk ditarik kesimpulan.
* **Rumus & Cara Cepat:**
  * **Modus Ponens:** $P \rightarrow Q$ dan $P \implies Q$
  * **Modus Tollens:** $P \rightarrow Q$ dan $\sim Q \implies \sim P$
  * **Silogisme Hipotetis:** $P \rightarrow Q$ dan $Q \rightarrow R \implies P \rightarrow R$
  * **Silogisme Disjungtif:** $P \lor Q$ dan $\sim P \implies Q$
  * **Dilema Konstruktif & Destruktif:**
    * $(P \rightarrow Q) \land (R \rightarrow S)$ dan $P \lor R \implies Q \lor S$
    * $(P \rightarrow Q) \land (R \rightarrow S)$ dan $\sim Q \lor \sim S \implies \sim P \lor \sim R$
  * **Shortcut Konversi Kalimat:** Ubah pola terbalik *"Q jika P"* menjadi *"Jika P maka Q"* ($P \rightarrow Q$), serta pola *"P hanya jika Q"* menjadi *"Jika P maka Q"* ($P \rightarrow Q$).

### 2. Logika Kuantor & Himpunan (Kategoris)
* **Fokus Materi:** Menganalisis hubungan irisan antarhimpunan dari premis yang memuat pembilang universal (*semua, seluruh, setiap, tidak satu pun*) dan pembilang partikular (*sebagian, beberapa, ada, kebanyakan*).
* **Penjelasan Materi:** Menguji validitas penggabungan dua kelompok objek. Dalam logika formal, kata *"sebagian"* bermakna *"minimal satu anggota, dan boleh jadi seluruhnya"*, bukan berarti *"sebagian saja sedangkan sisanya tidak"*. Peserta juga dilarang menyimpulkan sesuatu berdasarkan pengetahuan umum dunia nyata yang tidak tertulis di premis.
* **Rumus & Cara Cepat:**
  * **Aturan Kuantor (Reduksi):**
    * $\text{Semua} + \text{Semua} \implies \text{Semua}$
    * $\text{Semua} + \text{Sebagian} \implies \text{Sebagian}$
    * $\text{Sebagian} + \text{Sebagian} \implies \text{Tidak dapat disimpulkan}$
  * **Aturan Kualitas (Negasi):** Jika salah satu premis bernilai negatif (*tidak / bukan / tidak satu pun*), maka simpulan **wajib negatif**. Jika kedua premis negatif, maka **tidak dapat disimpulkan**.
  * **Shortcut Coret Term Penengah:** Coret frasa yang sama pada kedua premis (dengan syarat minimal salah satu berkuantor *Semua*), lalu gabungkan sisa subjek dan predikat yang tersisa.

### 3. Ekuivalensi, Negasi, & Kualitas Simpulan
* **Fokus Materi:** Mengubah pernyataan ke bentuk lain yang memiliki nilai kebenaran sama (ekuivalen), menentukan ingkaran (negasi) suatu pernyataan majemuk, serta menguji validitas klaim tertentu (*pasti benar*, *pasti salah*, atau *tidak dapat dinilai*).
* **Penjelasan Materi:** Sering kali simpulan akhir suatu soal tidak tertulis langsung di opsi jawaban, melainkan disamarkan ke dalam bentuk kontraposisi atau disjungsi (*atau*). Selain itu, pada tipe soal *Kualitas Simpulan*, teks bacaan diikuti oleh satu pernyataan klaim yang harus dinilai kepastian kebenarannya berdasarkan premis teks.
* **Rumus & Cara Cepat:**
  * **Kontraposisi (Paling Sering Muncul):** $P \rightarrow Q \equiv \sim Q \rightarrow \sim P$
  * **Ekuivalensi Implikasi-Disjungsi:** $P \rightarrow Q \equiv \sim P \lor Q$
  * **Negasi Implikasi:** $\sim(P \rightarrow Q) \equiv P \land \sim Q$ *(Bukan berbentuk "Jika... maka..." lagi)*
  * **Hukum De Morgan:**
    * $\sim(P \land Q) \equiv \sim P \lor \sim Q$
    * $\sim(P \lor Q) \equiv \sim P \land \sim Q$
  * **Negasi Kuantor:** $\sim(\text{Semua } X \text{ adalah } Y) \equiv \text{Ada/Beberapa } X \text{ yang bukan } Y$.

### 4. Penalaran Analitik (Urutan, Posisi, & Jadwal)
* **Fokus Materi:** Menarik kesimpulan pasti berdasarkan serangkaian syarat pembatas (*constraints*) terkait urutan peringkat, posisi duduk (sejajar atau melingkar), pembagian kelompok, atau jadwal kegiatan.
* **Penjelasan Materi:** Tipe ini tidak memiliki rumus simbolik baku seperti logika proposisi, melainkan menguji ketelitian memetakan seluruh syarat secara simultan. Satu syarat kecil yang terlewat akan membuat susunan keliru.
* **Shortcut & Cara Cepat:** *(Pengganti Rumus)*
  * **Notasi Pertidaksamaan Cepat:** Ubah syarat perbandingan menjadi simbol ($A > B$ untuk lebih tinggi/cepat/duluan) dan tanda hubung ($A - B$ untuk bersebelahan, $A \neq B$ untuk tidak bersebelahan).
  * **Kunci Syarat Mutlak (Anchor):** Mulai gambar slot posisi dari syarat yang paling pasti atau paling mengikat (contoh: *"C berada di urutan pertama"* atau *"D tepat di antara A dan B"*).
  * **Eliminasi Terbalik via Opsi:** Jika pertanyaan menanyakan *"Susunan yang memenuhi syarat adalah..."*, langsung uji setiap opsi terhadap satu per satu syarat pada soal untuk mencoret opsi yang melanggar aturan tanpa perlu menyusun semua kemungkinan dari nol.

---

## 3. Kalibrasi Tingkat Kesulitan Soal

Sesuaikan parameter pembuatan soal berdasarkan permintaan tingkat kesulitan dari pengguna (default: **Setara UTBK-SNBT**):

| Tingkat Kesulitan | Karakteristik Premis / Syarat | Struktur Pertanyaan & Pengecoh |
| :--- | :--- | :--- |
| **Lebih Mudah** | 2 premis tunggal lugas dengan urutan implikasi langsung ($P \rightarrow Q, P$) atau 3 syarat urutan sederhana. | Pilihan ganda 5 opsi (A–E); simpulan langsung tanpa perlu diubah ke bentuk ekuivalensi. |
| **Setara UTBK-SNBT** | 2–3 premis majemuk dengan struktur kalimat terbalik atau 4–5 syarat pembatas posisi/jadwal. | Pilihan ganda 5 opsi atau tabel *Pasti Benar / Pasti Salah*; jawaban akhir sering berbentuk kontraposisi atau disjungsi. |
| **Lebih Susah (HOTS)** | 3–4 premis gabungan (silogisme + kuantor negatif atau dilema destruktif) atau 5–6 syarat analitik bercabang. | Menuntut penggabungan dua kaidah logika sekaligus atau mencari satu-satunya posisi yang pasti benar di antara beberapa kemungkinan skenario. |