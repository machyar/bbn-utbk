# Referensi Submateri: Peluang (PK UTBK-SNBT)

File ini memandu penyusunan materi ajar dan pembuatan soal latihan untuk ranah **Peluang (Kaidah Pencacahan & Probabilitas)** pada subtes **Pengetahuan Kuantitatif (PK)** UTBK-SNBT.

---

## 1. Peta Subtopik & Aturan Batas

### Cakupan Subtopik Operasional
1. **Aturan Pengisian Tempat (*Filling Slots*), Penjumlahan, & Perkalian**
2. **Permutasi (Umum, Unsur Sama, & Permutasi Melingkar)**
3. **Kombinasi & Pemilihannya vs. Permutasi**
4. **Peluang Kejadian Tunggal, Komplemen, & Perbandingan Nilai Peluang**
5. **Peluang Kejadian Majemuk (Saling Lepas, Saling Bebas, & Bersyarat)**

### Batas Disiplin
* **Jangan buat narasi panjang ala Penalaran Matematika (PM):** Hindari soal cerita peluang berkonteks asuransi, survei pasar, atau eksperimen sains berparagraf-paragraf. Sajikan kondisi pengacakan (kotak berisi bola, dadu, koin, penyusunan kode/kursi, atau pemilihan anggota himpunan) secara padat dan langsung menuju syarat kejadiannya.
* **Distribusi Probabilitas Lanjutan:** Distribusi normal, Poisson, atau teorema Bayes formal tidak menjadi cakupan utama PK UTBK-SNBT; hanya dibahas jika diminta eksplisit sebagai pengayaan. Peluang binomial sederhana cukup diturunkan lewat kombinasi dan aturan perkalian.
* **Soal Lintas Submateri:** Jika soal peluang menggunakan data dari Diagram Venn atau tabel frekuensi, tarik aturan kardinalitas dari `references/analisis-data.md`. Jika menggunakan syarat bilangan ganjil-genap/kelipatan pada penyusunan digit, tarik aturan keterbagian dari `references/bilangan.md`.

---

## 2. Panduan Penyusunan Materi per Subtopik

Saat pengguna meminta penjelasan materi pada salah satu subtopik di bawah, sajikan output menggunakan 3 komponen wajib dari `SKILL.md`: **Fokus Materi**, **Penjelasan Materi**, dan **Rumus / Shortcut & Cara Cepat**.

---

### Subtopik 1: Aturan Pengisian Tempat (*Filling Slots*), Penjumlahan, & Perkalian

* **Fokus Materi**
  * Menghitung banyaknya cara penyusunan kode, nomor plat, atau bilangan $k$-angka dengan syarat tertentu (ganjil/genap, lebih besar dari nilai batas, digit boleh atau tidak boleh berulang).
  * Keterampilan inti: mengidentifikasi posisi paling terbatas terlebih dahulu dan memecah kasus saat dua syarat saling bertabrakan.

* **Penjelasan Materi**
  * **Aturan Perkalian** digunakan jika beberapa tahapan dilakukan secara **berurutan / sekaligus** (kata hubung *"dan"*).
  * **Aturan Penjumlahan** digunakan jika kejadian terbagi menjadi beberapa **alternatif yang saling terpisah** (kata hubung *"atau"*).
  * **Jebakan Khas UTBK:**
    1. Lupa bahwa **digit terdepan tidak boleh $0$** pada penyusunan bilangan (misal bilangan 3 angka tidak boleh dimulai dari $0$), padahal untuk **kode/PIN** angka $0$ boleh di depan.
    2. Tidak memecah kasus ketika angka **$0$** masuk ke dua syarat sekaligus—misal menyusun bilangan genap tanpa pengulangan dari $\{0, 1, 2, 3, 4\}$: kasus akhiran $0$ dan akhiran $\{2, 4\}$ **wajib dipisah** karena pilihan digit depannya berbeda.
    3. Lupa memeriksa frasa **"berbeda / tidak berulang"** vs **"boleh berulang"**.

* **Rumus / Shortcut & Cara Cepat**
  * *(Tidak ada rumus tunggal baku — gunakan SOP Shortcut berikut)*:
  * **SOP 3 Langkah *Filling Slots* Anti Salah Kasus:**
    1. **Isi kotak paling rewel (paling ketat syaratnya) lebih dulu:** misal syarat ganjil/genap isi kotak **satuan** dulu; syarat "$> 400$" isi kotak **ratusan** dulu.
    2. **Cek bentrok angka $0$:** jika syarat kiri (tidak boleh $0$) dan syarat kanan (misal genap: boleh $0, 2, 4$) sama-sama melibatkan $0$ dengan syarat digit **berbeda**, langsung pecah jadi 2 blok: **[akhiran $0$] + [akhiran genap bukan $0$]**.
    3. **Kurangi 1 tiap melangkah** hanya jika ada syarat digit berbeda; kalikan semua isi kotak per kasus, lalu jumlahkan antar kasus.

---

### Subtopik 2: Permutasi (Umum, Unsur Sama, & Permutasi Melingkar)

* **Fokus Materi**
  * Penghitungan susunan objek yang **memperhatikan urutan**, mencakup permutasi $r$ dari $n$ objek, permutasi kata/susunan berunsur sama, susunan dengan syarat objek tertentu harus berdampingan (atau tidak boleh berdampingan), serta permutasi melingkar (*siklis*).
  * Keterampilan inti: menggunakan teknik "ikat blok" untuk objek berdampingan dan teknik "komplemen / sisip" untuk objek terpisah.

* **Penjelasan Materi**
  * Permutasi dipakai jika menukar posisi dua objek menghasilkan susunan yang **dianggap berbeda** (misal posisi Ketua–Sekretaris–Bendahara, urutan duduk, atau susunan huruf).
  * Pada **permutasi melingkar**, tidak ada ujung kiri/kanan sehingga rotasi dianggap sama; satu objek dijadikan patokan tetap sehingga tersisa $(n - 1)$ objek yang bebas disusun.
  * **Jebakan Khas UTBK:**
    1. Lupa mengalikan dengan permutasi internal ($m!$) setelah mengikat $m$ objek yang harus duduk berdampingan.
    2. Salah memakai rumus $(n - 1)!$ saat kursi melingkar sudah **diberi nomor** (jika kursi bernomor/dibedakan posisinya, kembali ke permutasi garis biasa $n!$).
    3. Mengurangkan cara berdampingan untuk mencari cara "tidak ada dua pun yang berdampingan" saat ada **3 objek atau lebih** (salah; untuk $\ge 3$ objek terpisah, harus pakai metode sisip/celah).

* **Rumus / Shortcut & Cara Cepat**
  * **Rumus Baku Permutasi:**
    * Permutasi umum: $P(n, r) = \frac{n!}{(n - r)!}$
    * Permutasi unsur sama: $P = \frac{n!}{k_1! \, k_2! \cdots k_m!}$
    * Permutasi melingkar ($n$ objek): $P_{\text{siklis}} = (n - 1)!$
  * **Shortcut Teknik Ikat Blok (Berdekatan / Berdampingan):**
    * **Garis lurus** ($n$ objek, $m$ wajib berdampingan): $(n - m + 1)! \times m!$
    * **Melingkar** ($n$ objek, $m$ wajib berdampingan): $(n - m)! \times m!$
  * **Shortcut Tidak Berdampingan:**
    * Jika hanya **2 objek** tak boleh berdampingan: $\text{Total} - \text{Berdampingan}$.
    * Jika **$m \ge 3$ objek** tidak boleh ada yang saling berdampingan: susun objek netral dulu, lalu **sisipkan** $m$ objek ke celah di antaranya (metode *gap*).

---

### Subtopik 3: Kombinasi & Pemilihannya vs. Permutasi

* **Fokus Materi**
  * Penghitungan banyaknya cara memilih kelompok, tim, pasangan jabat tangan, segmen garis/segitiga dari titik-titik, serta pengambilan beberapa benda sekaligus di mana **urutan tidak berpengaruh**.
  * Keterampilan inti: membedakan cepat antara permutasi dan kombinasi serta menghitung $\binom{n}{r}$ dengan pencoretan kilat.

* **Penjelasan Materi**
  * Kombinasi dipakai jika menukar urutan objek yang terpilih menghasilkan kelompok yang **sama persis** (misal memilih 3 perwakilan dari 8 orang, mengambil 2 bola sekaligus, atau memilih 3 titik untuk membentuk segitiga).
  * Syarat tambahan seperti *"minimal 2 perempuan"* atau *"paling banyak 1 bola merah"* dipecah menjadi jumlah dari beberapa kasus kombinasi yang saling lepas.
  * **Jebakan Khas UTBK:**
    1. Tertukar memakai permutasi padahal jabatan/perannya setara (atau sebaliknya memakai kombinasi padahal jabatannya berbeda).
    2. Melakukan *double counting* saat memilih tim dengan syarat "minimal 1 orang dari grup A" (salah jika menghitung $\binom{n_A}{1} \times \binom{\text{sisa}}{r-1}$ karena orang kedua dari grup A terhitung dua kali).
    3. Lupa mengurangkan pasangan titik segaris (*kolinear*) saat menghitung banyak segitiga dari sekumpulan titik.

* **Rumus / Shortcut & Cara Cepat**
  * **Rumus Baku Kombinasi:**
    $$C(n, r) = \binom{n}{r} = \frac{n!}{r!(n - r)!}$$
  * **Shortcut Hitung Kilat (Tanpa Tulis Faktorial Panjang):**
    * Sifat simetri: $\binom{n}{r} = \binom{n}{n - r}$ (selalu pilih indeks bawah yang lebih kecil, misal $\binom{10}{8} = \binom{10}{2} = \frac{10 \times 9}{2} = 45$).
    * Kasus paling sering keluar: $\binom{n}{1} = n$, $\binom{n}{2} = \frac{n(n - 1)}{2}$, dan $\binom{n}{3} = \frac{n(n - 1)(n - 2)}{6}$.
  * **Shortcut Anti *Double Counting* ("Minimal 1 ..."):**
    * Langsung gunakan **Komplemen**: $\text{Minimal 1 } A = \text{Total Semua Cara} - \text{Tanpa } A$ (jauh lebih cepat dan bebas hitung ganda).
  * **Tes 3 Detik Permutasi vs. Kombinasi:** Bayangkan terpilih $\{A, B\}$. Tanya: *"Apakah $(A, B)$ berbeda makna dengan $(B, A)$?"* Jika **Ya** $\to$ Permutasi; jika **Sama** $\to$ Kombinasi.

---

### Subtopik 4: Peluang Kejadian Tunggal, Komplemen, & Perbandingan Nilai Peluang

* **Fokus Materi**
  * Penentuan peluang kejadian sederhana pada dadu, koin, kartu, pemilihan angka dari himpunan, serta pengambilan bola/objek sekaligus — terutama dalam format **Perbandingan $P$ dan $Q$** atau **Tabel Benar/Salah** terhadap batas pecahan tertentu (misal membandingkan peluang dengan $\frac{1}{2}$ atau $\frac{1}{3}$).
  * Keterampilan inti: menyederhanakan rasio $\frac{n(A)}{n(S)}$ secara langsung dan memanfaatkan komplemen $1 - P(A^c)$.

* **Penjelasan Materi**
  * Nilai peluang selalu berada pada rentang $0 \le P(A) \le 1$ ($0$ mustahil, $1$ pasti terjadi).
  * Setiap titik sampel dalam ruang sampel $S$ harus memiliki kesempatan muncul yang sama (*equally likely*). Pada pelemparan 2 dadu, $n(S) = 36$ dengan $(1, 2)$ dan $(2, 1)$ dihitung sebagai dua hasil berbeda.
  * **Jebakan Khas UTBK:**
    1. Menganggap jumlah mata 2 dadu $\{2, 3, \dots, 12\}$ masing-masing berpeluang sama $\frac{1}{11}$ (salah; frekuensi tiap jumlah membentuk pola piramida $1, 2, 3, 4, 5, 6, 5, 4, 3, 2, 1$ dari 36).
    2. Menyamakan "diambil 2 bola sekaligus" dengan "diambil satu per satu dengan pengembalian".
    3. Menghitung seluruh kasus panjang pada frasa *"paling sedikit satu"* padahal komplemennya hanya terdiri dari 1 kasus tunggal.

* **Rumus / Shortcut & Cara Cepat**
  * **Rumus Inti:**
    * Peluang kejadian $A$: $P(A) = \frac{n(A)}{n(S)}$
    * Peluang komplemen: $P(A^c) = 1 - P(A)$
    * Frekuensi harapan ($N$ percobaan): $F_h(A) = N \cdot P(A)$
  * **Shortcut Piramida Jumlah 2 Dadu (10 Detik):**
    * Jumlah $= 7$ punya frekuensi puncak $= 6$. Setiap bergeser $k$ langkah dari $7$ (ke kiri atau kanan), frekuensinya berkurang $k$: $\text{Frekuensi}(s) = 6 - |s - 7|$ (untuk $2 \le s \le 12$).
  * **Shortcut Coret Faktorial Saat Pengambilan 2 Objek:**
    * Peluang terambil 2 bola warna sama dari $m$ merah dan $b$ biru ($T = m + b$):
      $$P(\text{2 merah}) = \frac{\binom{m}{2}}{\binom{T}{2}} = \frac{m(m - 1)}{T(T - 1)}$$
      *(Angka $/2$ pada pembilang dan penyebut langsung tercoret otomatis!).*
  * **Shortcut Bandingkan Peluang dengan Pecahan Batas ($P$ vs $Q$):** Untuk menguji apakah $\frac{n(A)}{n(S)} > \frac{p}{q}$, cukup kali silang $q \cdot n(A) > p \cdot n(S)$ tanpa perlu mengubah ke desimal.

---

### Subtopik 5: Peluang Kejadian Majemuk (Saling Lepas, Saling Bebas, & Bersyarat)

* **Fokus Materi**
  * Peluang gabungan dua kejadian ("$A$ atau $B$"), irisan dua kejadian independen ("$A$ dan $B$"), serta pengambilan berurutan **tanpa pengembalian** (peluang bersyarat).
  * Keterampilan inti: membedakan hubungan *saling lepas* vs *saling bebas* dan menghitung peluang berurutan dengan cara pecahan berantai tanpa membangun tabel kombinasi rumit.

* **Penjelasan Materi**
  * **Saling lepas (*mutually exclusive*):** dua kejadian tidak bisa terjadi bersamaan ($A \cap B = \emptyset$), sehingga $P(A \cap B) = 0$.
  * **Saling bebas (*independent*):** terjadinya $A$ tidak mengubah peluang terjadinya $B$ (misal lempar koin lalu lempar dadu, atau pengambilan **dengan pengembalian**), sehingga $P(A \cap B) = P(A) \cdot P(B)$.
  * **Bersyarat (*dependent*):** terjadinya $A$ mengubah ruang sampel untuk $B$ (misal pengambilan **tanpa pengembalian**).
  * **Jebakan Khas UTBK:**
    1. Mencampuradukkan **saling lepas** ($P(A \cap B) = 0$) dengan **saling bebas** ($P(A \cap B) = P(A) \cdot P(B)$). Dua kejadian berpeluang tak nol tidak mungkin sekaligus saling lepas dan saling bebas.
    2. Lupa mengurangi $1$ pada penyebut (dan pembilang bila warna sama) saat pengambilan dilakukan **tanpa pengembalian**.
    3. Lupa mengalikan dengan faktor urutan (misal $\times 2$) saat mengambil 1 merah dan 1 biru satu per satu tanpa menentukan mana yang keluar lebih dulu (urutan MB dan BM keduanya valid).

* **Rumus / Shortcut & Cara Cepat**
  * **Rumus Inti Peluang Majemuk:**
    * Gabungan umum: $P(A \cup B) = P(A) + P(B) - P(A \cap B)$
    * Saling lepas: $P(A \cup B) = P(A) + P(B)$
    * Saling bebas: $P(A \cap B) = P(A) \cdot P(B)$
    * Peluang bersyarat: $P(B \mid A) = \frac{P(A \cap B)}{P(A)} \implies P(A \cap B) = P(A) \cdot P(B \mid A)$
  * **Shortcut Urutan Bebas pada Pengambilan Tanpa Pengembalian:**
    * Mengambil 2 bola *sekaligus* memberi peluang yang **sama persis** dengan mengambil satu per satu *tanpa pengembalian*.
    * Contoh: peluang 1 merah & 1 biru dari $m$ merah, $b$ biru ($T = m + b$):
      $$P(\text{1M, 1B}) = \underbrace{\frac{m}{T} \cdot \frac{b}{T - 1}}_{\text{MB}} + \underbrace{\frac{b}{T} \cdot \frac{m}{T - 1}}_{\text{BM}} = \frac{2mb}{T(T - 1)}$$
  * **Shortcut Uji 1 Kali Cukup untuk "Tepat Satu Berhasil":** Jika peluang sukses $A = p$ dan $B = q$ saling bebas, maka peluang tepat satu sukses $= p(1 - q) + q(1 - p)$, dan peluang minimal satu sukses $= 1 - (1 - p)(1 - q)$.

---

## 3. Benchmark Pola Soal Asli (Kalibrasi Level Setara UTBK)

Gunakan 4 pola autentik berikut sebagai acuan bobot, panjang stimulus, dan ketajaman logika saat menghasilkan soal level **Setara UTBK**:

1. **Pola Kombinasi & Perbandingan Batas Pecahan — Perbandingan $P$ dan $Q$ / Tabel B/S *(Acuan: Simulasi Resmi BPPP & Kompilasi SNBT)***
   * *Stimulus:* Dari himpunan bilangan (misal $\{1, 2, 3, 4, 5, 6\}$) atau kotak berisi beberapa bola dua warna, diambil 2 atau 3 objek sekaligus. Bandingkan kuantitas $P$ (peluang jumlah bilangan genap / terambil warna berbeda) terhadap kuantitas $Q$ (batas pecahan seperti $\frac{1}{2}$ atau $\frac{2}{5}$), atau uji 3–4 pernyataan Benar/Salah.
   * *Esensi:* Menguji kecepatan perhitungan $\frac{n(A)}{n(S)}$ dengan shortcut coret faktorial dan perbandingan kali silang tanpa desimal.
2. **Pola Penyusunan Bilangan / Kode Bersyarat — Pilihan Ganda / Isian Singkat *(Acuan: Kompilasi PK SNBT)***
   * *Stimulus:* Dari himpunan angka yang memuat $0$ (misal $\{0, 1, 2, 3, 4, 5\}$), dibentuk bilangan 3 atau 4 angka berbeda yang bersifat genap/ganjil dan lebih besar (atau kurang) dari batas tertentu (misal $> 300$). Ditanyakan banyaknya bilangan yang terbentuk.
   * *Esensi:* Menguji kecermatan memecah kasus saat angka $0$ atau angka batas masuk ke dua posisi syarat sekaligus.
3. **Pola Permutasi Melingkar dengan Syarat Berdampingan — Pilihan Ganda / Pernyataan (1)–(4) *(Acuan: Bank Soal PK SNBT)***
   * *Stimulus:* $n$ orang duduk mengelilingi meja bundar dengan syarat 2 orang tertentu selalu berdampingan (atau tidak boleh berdampingan). Ditanyakan banyaknya susunan atau peluang mereka duduk berdampingan.
   * *Esensi:* Menguji penerapan $(n - m)! \cdot m!$ dan shortcut peluang berdampingan di meja bundar ($\frac{2}{n - 1}$ untuk 2 orang tertentu dari $n$ orang).
4. **Pola Peluang dengan Variabel Tak Diketahui — Kecukupan Data *(Acuan: Paket PK SNBT)***
   * *Stimulus:* Sebuah kotak berisi $a$ bola merah dan $b$ bola biru (atau total diketahui $10$ bola). Ditanyakan peluang terambil 2 bola merah (atau apakah peluangnya $> \frac{1}{3}$), dengan pernyataan (1) mengenai selisih/rasio bola dan pernyataan (2) mengenai peluang pengambilan 1 bola.
   * *Esensi:* Menguji apakah peserta mengecek keunikan $(a, b)$ dan apakah syarat menghasilkan solusi bilangan bulat positif yang tunggal.

---

## 4. Panduan Generator Soal & Kalibrasi Kesulitan

### A. Matriks Konstruksi Soal per Level

| Level Kesulitan | Aturan Pembuatan Soal Peluang | Format Rekomendasi |
| :--- | :--- | :--- |
| **Lebih Mudah** (*Dasar / Pemanasan*) | 1 konsep tunggal (aturan perkalian tanpa angka $0$, kombinasi/permutasi langsung, peluang 1–2 dadu sederhana, atau peluang 1 kali pengambilan bola), angka kecil, tanpa pemecahan kasus. | Pilihan Ganda (A–E) atau Isian Singkat 1 tahap. |
| **Setara UTBK** (*Default*) | Meniru 4 pola benchmark di atas: *filling slots* dengan bentrok angka $0$ atau batas nilai, permutasi melingkar dengan ikat blok, kombinasi pengambilan sekaligus yang dibandingkan dengan pecahan batas, atau peluang bersyarat 2 tahap tanpa pengembalian. Target selesai $\le 60$ detik dengan shortcut. | Semua 6 format PK: $P$ vs $Q$, Tabel B/S, Pernyataan (1)–(4), Kecukupan Data, PG A–E, Isian Singkat. |
| **Lebih Susah** (*HOTS / Tantangan*) | Menggabungkan 2+ subtopik atau kasus batas halus: peluang dengan variabel tak diketahui pada Kecukupan Data yang mengarah ke persamaan kuadrat ($m(m-1) = k$), penyusunan bilangan 4 angka dengan syarat ganda (kelipatan 4/5 + batas nilai + tanpa pengulangan), atau peluang komplemen dari 3 kejadian tak saling lepas / 3 objek tak berdampingan. | Kecukupan Data (1) & (2), Perbandingan $P$ vs $Q$ berbasis batas peluang, Tabel B/S 3–4 baris, atau Isian Singkat multi-tahap. |

### B. Daftar Pengecoh Realistis (Wajib Dipakai pada PG & Tabel B/S)
* Lupa mengalikan dengan permutasi internal ($m!$) pada soal objek berdampingan (baik garis lurus maupun melingkar).
* Lupa mengalikan $\times 2$ (urutan MB dan BM) pada pengambilan 2 bola berbeda warna secara berurutan tanpa pengembalian.
* Memakai rumus dengan pengembalian ($\frac{m}{T} \cdot \frac{m}{T}$) padahal soal menyatakan diambil sekaligus / tanpa pengembalian.
* Mengikutsertakan $0$ sebagai digit terdepan pada penyusunan bilangan $k$-angka, atau gagal memisah kasus akhiran $0$ dan bukan $0$.

### C. Checklist Validasi Sebelum Mengirim Soal ke Pengguna
1. **Batas Peluang Valid:** Pastikan setiap nilai peluang yang dihasilkan memenuhi $0 \le P(A) \le 1$ dan jumlah peluang seluruh kejadian saling lepas yang melengkapi ruang sampel tepat sama dengan $1$.
2. **Kejelasan Redaksi Syarat:** Nyatakan secara eksplisit frasa krusial seperti *"berbeda / boleh berulang"*, *"sekaligus / satu per satu tanpa pengembalian / dengan pengembalian"*, serta *"meja bundar tanpa nomor kursi"* agar soal bebas ambiguitas.
3. **Verifikasi 2 Arah:** Hitung ulang kunci jawaban lewat dua metode berbeda (misal kombinasi $\frac{\binom{m}{1}\binom{b}{1}}{\binom{T}{2}}$ **dan** peluang berantai $\frac{2mb}{T(T-1)}$; atau hitung langsung **dan** metode komplemen) untuk memastikan nol kesalahan hitung ganda.
4. **Kepatuhan Mode Output:** Ikuti aturan `SKILL.md` Bagian 3C (tahan kunci jawaban saat pengguna ingin latihan dulu; sertakan Identifikasi, Langkah, Shortcut/Jebakan, dan Jawaban Akhir saat membahas).