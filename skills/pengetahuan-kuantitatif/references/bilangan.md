# Referensi Submateri: Bilangan (PK UTBK-SNBT)

File ini memandu penyusunan materi ajar dan pembuatan soal latihan untuk ranah **Bilangan** pada subtes **Pengetahuan Kuantitatif (PK)** UTBK-SNBT.

---

## 1. Peta Subtopik & Aturan Batas

### Cakupan Subtopik Operasional
1. **Sifat Bilangan Bulat & Paritas (Ganjil-Genap)**
2. **Keterbagian & Sisa Pembagian (Aritmetika Modular Dasar)**
3. **Faktorisasi Prima, FPB/KPK, & Banyaknya Faktor**
4. **Urutan & Manipulasi Pecahan, Desimal, serta Persen**
5. **Operator Definisi Khusus (Simbol Buatan & Susunan Mirip Matriks)**

### Batas Disiplin
* **Jangan campurkan dengan Penalaran Kuantitatif (PU):** Soal deret angka/huruf sederhana atau hitung persen belanja dasar tanpa sifat/teorema bilangan adalah ranah `penalaran-umum`.
* **Pengganti Matriks Formal:** Mengikuti tren paket asli UTBK 2023–2026 (0 soal matriks formal), soal susunan angka dalam tanda kurung/kotak harus dirancang sebagai **Operator Definisi Khusus** (bukan operasi perkalian/invers/determinan matriks formal), kecuali diminta eksplisit oleh pengguna.

---

## 2. Panduan Penyusunan Materi per Subtopik

Saat pengguna meminta penjelasan materi pada salah satu subtopik di bawah, sajikan output menggunakan 3 komponen wajib dari `SKILL.md`: **Fokus Materi**, **Penjelasan Materi**, dan **Rumus / Shortcut & Cara Cepat**.

---

### Subtopik 1: Sifat Bilangan Bulat & Paritas (Ganjil-Genap)

* **Fokus Materi**
  * Pengklasifikasian bilangan (asli, cacah, bulat, prima, komposit, rasional) serta analisis sifat ganjil-genap (*paritas*) pada ekspresi aljabar dan kecukupan data.
  * Keterampilan inti: menarik kesimpulan paritas tanpa mengetahui nilai pasti variabel.

* **Penjelasan Materi**
  * Setiap bilangan bulat $n$ tepat masuk satu kategori: **genap** ($n = 2k$) atau **ganjil** ($n = 2k + 1$) dengan $k \in \mathbb{Z}$.
  * Bilangan prima adalah bilangan bulat lebih dari 1 yang tepat memiliki 2 faktor positif ($1$ dan dirinya sendiri): $\{2, 3, 5, 7, 11, \dots\}$. Angka **2** adalah satu-satunya bilangan prima genap.
  * **Jebakan Khas UTBK:**
    1. Menganggap $0$ bukan bilangan genap, atau menganggap $0$ bilangan positif ($0$ adalah **genap taknegatif**).
    2. Menganggap $1$ adalah bilangan prima (salah; $1$ bukan prima maupun komposit).
    3. Lupa menguji bilangan bulat **negatif** saat syarat soal hanya menyebut "bilangan bulat" (bukan "bilangan asli/positif").
    4. Terjebak pada identitas paritas di soal Kecukupan Data (misal $2a_1 - 3$ selalu ganjil untuk semua $a_1 \in \mathbb{Z}$, sehingga tidak memberi informasi tentang paritas $a_1$).

* **Rumus / Shortcut & Cara Cepat**
  * **Tabel Paritas Cepat:**
    * $\text{Genap} \pm \text{Genap} = \text{Genap}$ | $\text{Ganjil} \pm \text{Ganjil} = \text{Genap}$ | $\text{Genap} \pm \text{Ganjil} = \text{Ganjil}$
    * $\text{Genap} \times \text{Bulat apa pun} = \text{Genap}$ | $\text{Ganjil} \times \text{Ganjil} = \text{Ganjil}$
    * Pangkat bilangan bulat positif tidak mengubah paritas: paritas $n^k$ sama dengan paritas $n$ (untuk $k \ge 1$).
  * **Shortcut Uji Angka Kecil (Di Bawah 30 Detik):** Ganti variabel genap dengan $0$ atau $2$, dan variabel ganjil dengan $1$ atau $-1$. Pada soal Kecukupan Data, langsung uji dua kasus ekstrem (misal $a = 1$ dan $a = 2$) untuk mengecek apakah jawabannya konsisten (*Ya/Tidak* tunggal) atau berubah.

---

### Subtopik 2: Keterbagian & Sisa Pembagian

* **Fokus Materi**
  * Penentuan digit tak diketahui pada bilangan multi-digit menggunakan aturan keterbagian dan sisa pembagian (*modulo* sederhana).
  * Keterampilan inti: menyederhanakan bilangan besar ke sisa terkecilnya tanpa pembagian bersusun panjang.

* **Penjelasan Materi**
  * Berdasarkan algoritma pembagian, setiap bilangan bulat $N$ dibagi pembagi positif $d$ dapat ditulis sebagai $N = d \cdot q + r$, dengan $q$ hasil bagi dan $0 \le r < d$ sebagai sisa pembagian.
  * Sisa pembagian hasil penjumlahan atau perkalian sama dengan sisa dari penjumlahan atau perkalian masing-masing sisanya.
  * **Jebakan Khas UTBK:**
    1. Lupa batasan digit paling depan ($a \ne 0$ untuk bilangan 4 angka seperti $a094$) atau batas nilai (misal $< 6000 \implies a \in \{1, 2, 3, 4, 5\}$).
    2. Keliru membedakan "habis dibagi" ($r = 0$) dengan "bersisa $r$".
    3. Salah mengira sisa bisa negatif atau sama dengan pembaginya.

* **Rumus / Shortcut & Cara Cepat**
  * **Aturan Keterbagian Wajib Hafal:**
    * **Bagi 2:** digit terakhir genap ($0, 2, 4, 6, 8$).
    * **Bagi 3:** jumlah seluruh digit habis dibagi 3 (sisa bilangan dibagi 3 = sisa jumlah digitnya dibagi 3).
    * **Bagi 4:** 2 digit terakhir habis dibagi 4.
    * **Bagi 5:** digit terakhir $0$ atau $5$.
    * **Bagi 6:** memenuhi syarat bagi 2 **dan** bagi 3.
    * **Bagi 8:** 3 digit terakhir habis dibagi 8.
    * **Bagi 9:** jumlah seluruh digit habis dibagi 9 (sisa bilangan dibagi 9 = sisa jumlah digitnya dibagi 9).
    * **Bagi 11:** selisih jumlah digit posisi ganjil dan posisi genap habis dibagi 11 (termasuk $0$).
  * **Shortcut Pembagi Komposit:** Pecah pembagi menjadi faktor yang saling prima (misal bagi 12 $\iff$ bagi 3 dan 4; bagi 15 $\iff$ bagi 3 dan 5; bagi 18 $\iff$ bagi 2 dan 9).

---

### Subtopik 3: Faktorisasi Prima, FPB/KPK, & Banyaknya Faktor

* **Fokus Materi**
  * Penguraian bilangan atau ekspresi berpangkat ke bentuk faktorisasi prima untuk menentukan FPB, KPK, faktor persekutuan, banyaknya faktor prima, dan banyaknya faktor positif.
  * Keterampilan inti: memfaktorkan ekspresi kuadrat/berpangkat secara simbolik tanpa menghitung nilai numerik besarnya secara kasar.

* **Penjelasan Materi**
  * Setiap bilangan bulat $> 1$ memiliki faktorisasi prima tunggal: $N = p_1^{e_1} \cdot p_2^{e_2} \cdots p_k^{e_k}$.
  * **Faktor persekutuan** dari dua bilangan $A$ dan $B$ persis sama dengan himpunan semua faktor dari $\text{FPB}(A, B)$.
  * **Jebakan Khas UTBK:**
    1. Tertukar antara **banyaknya faktor prima** (hanya menghitung jumlah basis prima $k$) dengan **banyaknya faktor positif** (menghitung kombinasi pangkat).
    2. Menghitung manual bilangan besar seperti $49^2 + 49 = 2450$ (membuang waktu dan rawan salah hitung), padahal pemfaktoran langsung memberi $49(49 + 1) = 49 \times 50$.
    3. Lupa memeriksa apakah pertanyaan meminta "faktor positif" atau "faktor bulat" (faktor bulat = $2 \times$ faktor positif).

* **Rumus / Shortcut & Cara Cepat**
  * Jika $N = p_1^{e_1} \cdot p_2^{e_2} \cdots p_k^{e_k}$:
    * **Banyaknya faktor prima berbeda:** $k$
    * **Banyaknya faktor positif:** $\tau(N) = (e_1 + 1)(e_2 + 1)\cdots(e_k + 1)$
    * **Banyaknya faktor bulat:** $2 \cdot \tau(N)$
  * **Hubungan FPB dan KPK (untuk $a, b > 0$):** $\text{FPB}(a, b) \times \text{KPK}(a, b) = a \times b$
  * **Shortcut Pemfaktoran Ekspresi Cepat:**
    * $a^2 + a = a(a + 1)$ dan $a^2 - a = a(a - 1)$
    * $a^2 - b^2 = (a - b)(a + b)$
    * **FPB:** ambil faktor prima yang **sama** dengan pangkat **terkecil**. **KPK:** ambil **semua** faktor prima dengan pangkat **terbesar**.

---

### Subtopik 4: Urutan & Manipulasi Pecahan, Desimal, serta Persen

* **Fokus Materi**
  * Membandingkan besar beberapa bilangan rasional (pecahan biasa, desimal, persen, pangkat sederhana) dan melakukan penyederhanaan operasi tanpa kalkulator.
  * Keterampilan inti: estimasi tajam dan transformasi bentuk yang meminimalkan hitungan koma.

* **Penjelasan Materi**
  * Perbandingan dua bilangan rasional tidak selalu membutuhkan penyamaan penyebut ke KPK besar; cukup gunakan metode pembanding acuan (*benchmark*) atau kali silang.
  * Untuk bilangan negatif, arah pertidaksamaan **berbalik** ($a > b \implies -a < -b$).
  * **Jebakan Khas UTBK:**
    1. Lupa membalik urutan saat membandingkan pecahan negatif (misal mengira $-\frac{3}{4} > -\frac{2}{3}$).
    2. Terjebak pada bilangan di antara $0$ dan $1$ yang dipangkatkan: jika $0 < x < 1$, maka $x^2 < x < \sqrt{x}$.

* **Rumus / Shortcut & Cara Cepat**
  * **Kali Silang Cepat (untuk $b, d > 0$):** $\frac{a}{b} > \frac{c}{d} \iff a \cdot d > b \cdot c$.
  * **Shortcut Pecahan Dekat 1 (Sifat Komplemen):** Untuk $n > 0$, $\frac{n}{n+1} = 1 - \frac{1}{n+1}$. Semakin besar $n$, semakin dekat nilainya ke $1$ (makin besar). Berlaku serupa untuk $\frac{n}{n+k}$ dengan selisih konstan $k > 0$.
  * **Shortcut Persen & Pecahan Acuan:** Hafalkan padanan cepat: $\frac{1}{3} \approx 33{,}3\%$, $\frac{1}{6} \approx 16{,}7\%$, $\frac{1}{7} \approx 14{,}3\%$, $\frac{1}{8} = 12{,}5\%$, $\frac{1}{9} \approx 11{,}1\%$, serta sifat simetri persen: $a\% \text{ dari } b = b\% \text{ dari } a$.

---

### Subtopik 5: Operator Definisi Khusus

* **Fokus Materi**
  * Mengeksekusi aturan fungsi/operator simbolik buatan (seperti $a \star b$, $[x)$, atau blok angka multi-variabel mirip matriks seperti $\ast[x, t, b;\ y;\ u, c]+$) lalu mengaitkannya dengan sifat bilangan (prima, ganjil-genap, batas pertidaksamaan).
  * Keterampilan inti: pemetaan posisi variabel secara presisi dan ketelitian tanda negatif dalam kurung berlapis.

* **Penjelasan Materi**
  * Simbol yang digunakan **tidak memiliki makna universal**; aturannya berlaku eksklusif sesuai definisi pada soal tersebut.
  * Pada operasi bersarang (misal $a \star (b \star c)$), evaluasi selalu dimulai dari kurung paling dalam.
  * **Jebakan Khas UTBK:**
    1. Tertukar posisi variabel saat memetakan angka dari blok mirip matriks (misal posisi baris/kolom tidak berurutan abjad).
    2. Salah tanda saat mengalikan dua bilangan negatif pada pengurangan bertingkat: $A - (B)(-C) = A + BC$.
    3. Lupa menggunakan syarat tambahan variabel (misal "$a$ bilangan prima" mengunci $a \ge 2$).

* **Rumus / Shortcut & Cara Cepat**
  * *(Tidak ada rumus baku karena definisi selalu buatan soal — gunakan SOP Shortcut berikut)*:
  * **SOP 3 Langkah Anti Salah Tanda (Di Bawah 45 Detik):**
    1. **Petakan langsung di atas/bawah angka:** tulis label kecil ($x=3, t=7, \dots$) sebelum menyentuh rumus.
    2. **Sederhanakan ekspresi aljabar dulu** jika memuat variabel (misal $(7a - a) = 6a$) alih-alih mengalikan satu per satu.
    3. **Kunci batas domain di akhir:** jika soal berbentuk perbandingan $P$ vs $Q$, masukkan nilai batas terkecil/terbesar domain (misal prima terkecil $= 2$, bilangan bulat positif terkecil $= 1$) untuk langsung membandingkan $P$ dan $Q$.

---

## 3. Benchmark Pola Soal Asli (Kalibrasi Level Setara UTBK)

Gunakan 4 pola autentik berikut sebagai acuan bobot, panjang stimulus, dan ketajaman logika saat menghasilkan soal level **Setara UTBK**:

1. **Pola Faktorisasi Ekspresi Kuadrat — Pernyataan (1)–(4) *(Acuan: UTBK 2025 Hari 1)***
   * *Stimulus:* Diberikan dua ekspresi seperti $(49^2 + 49)$ dan $(12^2 - 2^2)$. Ditanyakan mana dari 4 bilangan `(1) 10, (2) 14, (3) 35, (4) 50` yang merupakan faktor persekutuannya.
   * *Esensi:* Menguji pemfaktoran cepat ke bentuk prima ($49 \cdot 50$ dan $10 \cdot 14 \implies \text{FPB} = 70$) lalu menguji pembagi 70.
2. **Pola Bilangan Multi-Digit & Keterbagian — PG / Isian Singkat *(Acuan: Simulasi Resmi BPPP)***
   * *Stimulus:* Bilangan empat angka $a094 < 6000$ dibagi 3 bersisa 1. Ditanyakan banyaknya faktor prima ($= 4$) atau banyaknya faktor positif ($= 16$).
   * *Esensi:* Menggabungkan aturan sisa pembagian 3 ($a = 3 \implies 3094$) dengan faktorisasi prima ($2 \cdot 7 \cdot 13 \cdot 17$).
3. **Pola Operator Khusus Blok Angka — Perbandingan $P$ dan $Q$ *(Acuan: UTBK 2025 Hari 1)***
   * *Stimulus:* $\ast[x, t, b;\ y;\ u, c]+ = (u \cdot c \cdot x) - ((t \cdot u) - u)(b - y)$. Jika $a$ prima, bandingkan $P = \ast[3, 7, 5;\ 6;\ a, 2]+$ ($= 12a \ge 24$) dengan $Q = 3$.
   * *Esensi:* Ketelitian substitusi tanda negatif + pemahaman batas bawah bilangan prima ($a \ge 2$).
4. **Pola Paritas pada Kecukupan Data — Pernyataan (1) dan (2) *(Acuan: UTBK 2025 Hari 1)***
   * *Stimulus:* Menanyakan apakah suatu suku/ekspresi bulat bersifat genap, dengan dua pernyataan yang ternyata merupakan identitas paritas (selalu ganjil/selalu genap untuk semua bilangan bulat) sehingga jawabannya **E (tidak cukup)**.
   * *Esensi:* Menguji apakah peserta teliti mencari *counterexample* alih-alih tertipu melihat bentuk aljabar yang tampak informatif.

---

## 4. Panduan Generator Soal & Kalibrasi Kesulitan

### A. Matriks Konstruksi Soal per Level

| Level Kesulitan | Aturan Pembuatan Soal Bilangan | Format Rekomendasi |
| :--- | :--- | :--- |
| **Lebih Mudah** (*Dasar / Pemanasan*) | 1 subtopik murni, bilangan kecil/ramah ($< 500$), 1–2 langkah langsung, domain positif jelas (bilangan asli), tanpa jebakan batas tersembunyi. | Pilihan Ganda (A–E) atau Isian Singkat 1 tahap. |
| **Setara UTBK** (*Default*) | Meniru 4 pola benchmark di atas: menggabungkan 2 konsep bilangan (misal keterbagian + banyak faktor, atau operator khusus + syarat prima), target selesai $\le 60$ detik dengan shortcut, ada pengecoh salah tanda/salah definisi. | Semua 6 format PK: Pernyataan (1)–(4), $P$ vs $Q$, Kecukupan Data, Tabel B/S, Isian Singkat, PG A–E. |
| **Lebih Susah** (*HOTS / Tantangan*) | Menggabungkan 2+ subtopik bilangan atau lintas ke Aljabar (misal sisa pembagian dua pembagi sekaligus + faktorisasi, operator khusus bersarang dengan domain bilangan bulat termasuk $0$/negatif, atau Kecukupan Data dengan kasus batas prima genap $p = 2$). | Kecukupan Data (1) & (2), Perbandingan $P$ vs $Q$ berbasis batas pertidaksamaan, Tabel B/S 3–4 baris, atau Isian Singkat multi-tahap. |

### B. Daftar Pengecoh Realistis (Wajib Dipakai pada PG & Tabel B/S)
* Hasil salah tanda pada operator khusus (misal $6a - 6a = 0$ alih-alih $6a + 6a = 12a$).
* Tertukar antara jumlah faktor prima ($k$) dan jumlah faktor positif ($\prod(e_i+1)$).
* Lupa mengecualikan $p = 2$ sebagai satu-satunya prima genap (terutama di soal Kecukupan Data / $P$ vs $Q$).
* Mengabaikan kemungkinan nilai $0$ atau bilangan negatif saat syarat hanya menyebut "bilangan bulat".

### C. Checklist Validasi Sebelum Mengirim Soal ke Pengguna
1. **Unik & Terverifikasi:** Pastikan hitungan kunci jawaban telah dihitung ulang minimal lewat 2 cara (hitung langsung + cek batas/paritas).
2. **Keamanan Isian Singkat:** Jika memakai format Isian Singkat, pastikan jawaban akhir berupa bilangan bulat atau desimal pendek yang tunggal dan tidak ambigu.
3. **Kesesuaian Waktu:** Pastikan soal level *Setara UTBK* dapat diselesaikan di bawah 60 detik bila menggunakan shortcut yang diajarkan (bukan soal hitungan kasar yang butuh kalkulator).
4. **Kepatuhan Mode Output:** Ikuti aturan `SKILL.md` Bagian 3C (tampilkan soal tanpa bocoran kunci jika pengguna ingin latihan dulu; sertakan Identifikasi, Langkah, Shortcut/Jebakan, dan Jawaban Akhir saat membahas).