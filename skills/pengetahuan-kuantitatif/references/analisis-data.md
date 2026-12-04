# Referensi Submateri: Analisis Data (PK UTBK-SNBT)

File ini memandu penyusunan materi ajar dan pembuatan soal latihan untuk ranah **Analisis Data (Statistika & Himpunan)** pada subtes **Pengetahuan Kuantitatif (PK)** UTBK-SNBT.

---

## 1. Peta Subtopik & Aturan Batas

### Cakupan Subtopik Operasional
1. **Ukuran Pemusatan & Penyebaran Data (Mean, Median, Modus, Kuartil, & Jangkauan)**
2. **Efek Perubahan Data (Transformasi Linear & Modifikasi/Penambahan 1–2 Data)**
3. **Rata-Rata Gabungan & Data Berbobot (Tabel Frekuensi)**
4. **Interpretasi Diagram (Batang, Garis, & Lingkaran)**
5. **Operasi Himpunan & Diagram Venn (2–3 Himpunan)**

### Batas Disiplin
* **Jangan campurkan dengan Penalaran Kuantitatif (PU):** Soal membaca tabel/grafik untuk sekadar membandingkan angka terbesar/terkecil atau kenaikan persen sederhana tanpa konsep statistika formal (median, modus, rata-rata gabungan, jangkauan) adalah ranah `penalaran-umum`.
* **Jangan buat narasi panjang ala Penalaran Matematika (PM):** Hindari soal laporan survei atau analisis data bisnis berparagraf-paragraf. Sajikan himpunan data (daftar bilangan, tabel frekuensi, diagram ringkas, atau syarat himpunan) secara langsung dan padat.
* **Data Berkelompok & Simpangan Baku Rumit:** Di PK UTBK-SNBT, statistika hampir selalu memakai **data tunggal** atau **tabel frekuensi nilai tunggal**. Rumus kuartil/median kelas interval berkelompok atau hitung akar varians desimal rumit hanya dibahas jika diminta eksplisit oleh pengguna.
* **Soal Lintas Submateri:** Jika soal himpunan atau tabel frekuensi berujung pada pertanyaan probabilitas pemilihan acak, rutekan perhitungan peluangnya ke `references/peluang.md`.

---

## 2. Panduan Penyusunan Materi per Subtopik

Saat pengguna meminta penjelasan materi pada salah satu subtopik di bawah, sajikan output menggunakan 3 komponen wajib dari `SKILL.md`: **Fokus Materi**, **Penjelasan Materi**, dan **Rumus / Shortcut & Cara Cepat**.

---

### Subtopik 1: Ukuran Pemusatan & Penyebaran Data (Mean, Median, Modus, & Jangkauan)

* **Fokus Materi**
  * Penentuan rata-rata (*mean*), nilai tengah (*median*), nilai paling sering muncul (*modus*), kuartil ($Q_1, Q_2, Q_3$), serta jangkauan (*range*) pada kumpulan data tunggal yang memuat 1–2 variabel tak diketahui (misal $\{3, 5, x, 8, 10\}$).
  * Keterampilan inti: menguji posisi variabel $x$ pada data terurut tanpa melewatkan kasus batas.

* **Penjelasan Materi**
  * **Median** mewajibkan data diurutkan terlebih dahulu dari terkecil ke terbesar; letaknya tidak terpengaruh oleh nilai ekstrem (*outlier*) selama urutan posisi tengah tidak bergeser.
  * **Modus** bisa tunggal, lebih dari satu (bimodal/multimodal), atau tidak ada (jika semua frekuensi sama).
  * **Jangkauan** (*range*) hanya bergantung pada data terbesar dan terkecil ($x_{\max} - x_{\min}$).
  * **Jebakan Khas UTBK:**
    1. Langsung mengambil angka di tengah daftar soal untuk median tanpa mengurutkan data terlebih dahulu.
    2. Mengasumsikan variabel $x$ dalam kumpulan data $\{4, 6, 7, x, 9\}$ sudah pasti terletak di antara $7$ dan $9$ (padahal $x$ bisa lebih kecil dari $4$ atau lebih besar dari $9$).
    3. Lupa bahwa "modus tunggal" pada himpunan seperti $\{2, 3, 3, 5, 5, x\}$ mengunci $x$ hanya boleh $3$ atau $5$.

* **Rumus / Shortcut & Cara Cepat**
  * **Rumus Inti ($n$ data terurut $x_1 \le x_2 \le \dots \le x_n$):**
    * Rata-rata: $\bar{x} = \frac{\sum x_i}{n}$ | Total data: $\sum x_i = n \cdot \bar{x}$
    * Median: $x_{\frac{n+1}{2}}$ (jika $n$ ganjil) atau $\frac{x_{\frac{n}{2}} + x_{\frac{n}{2}+1}}{2}$ (jika $n$ genap)
    * Jangkauan: $R = x_{\max} - x_{\min}$ | Jangkauan antarkuartil: $IQR = Q_3 - Q_1$
  * **Shortcut Uji 3 Zona untuk Variabel $x$:** Saat mencari median/jangkauan dari data yang mengandung $x$, bagi kemungkinan letak $x$ ke 3 zona cepat: **kiri ekstrem** ($x \le x_{\min}$), **zona tengah** (di sekitar pusat data), dan **kanan ekstrem** ($x \ge x_{\max}$). Cek apakah nilai median/jangkauan berubah antar zona.
  * **Shortcut Mean Bilangan Berurutan / Aritmetika:** Jika data membentuk barisan aritmetika (jarak antar data sama), maka **Mean $=$ Median $=$ $\frac{x_{\min} + x_{\max}}{2}$**.

---

### Subtopik 2: Efek Perubahan Data (Transformasi Linear & Modifikasi Data)

* **Fokus Materi**
  * Menganalisis dampak pada mean, median, modus, dan jangkauan ketika: (a) seluruh data dikali $a$ lalu ditambah/dikurangi $b$, atau (b) satu/beberapa data ditambah, dihapus, atau diubah nilainya.
  * Keterampilan inti: membedakan ukuran yang sensitif terhadap pergeseran (+/–) dengan ukuran yang hanya sensitif terhadap skala ($\times$/$\div$).

* **Penjelasan Materi**
  * Pada **transformasi linear** $y_i = a x_i + b$:
    * **Ukuran pemusatan** (mean, median, modus, kuartil) mengikuti **semua operasi** (perkalian/pembagian **dan** penjumlahan/pengurangan).
    * **Ukuran penyebaran** (jangkauan, $IQR$, simpangan baku) **hanya** terpengaruh oleh perkalian/pembagian $|a|$, dan **kebal** terhadap penjumlahan/pengurangan $b$. Khusus varians dikali $a^2$.
  * Pada **perubahan 1 data** (seperti di soal pernyataan `(1)–(4)` atau Tabel B/S PK): mengubah data di atas median menjadi lebih besar lagi **tidak** mengubah median, tetapi pasti menaikkan rata-rata dan berpotensi mengubah jangkauan.
  * **Jebakan Khas UTBK:**
    1. Ikut menambahkan atau mengurangi konstanta $b$ pada jangkauan/simpangan baku saat transformasi $y = ax + b$.
    2. Lupa tanda mutlak $|a|$ ketika pengali $a$ bernilai negatif (jangkauan dan simpangan baku tidak pernah negatif).
    3. Menghitung ulang seluruh daftar data satu per satu padahal cukup memakai selisih total $\Delta \sum x$.

* **Rumus / Shortcut & Cara Cepat**
  * **Aturan Transformasi Linear ($y_i = a x_i + b$):**
    * $\bar{y} = a\bar{x} + b$, $\text{Me}_y = a\cdot\text{Me}_x + b$, $\text{Mo}_y = a\cdot\text{Mo}_x + b$
    * $R_y = |a| \cdot R_x$, $s_y = |a| \cdot s_x$, $s_y^2 = a^2 \cdot s_x^2$
  * **Shortcut Perubahan Mean (Di Bawah 15 Detik):**
    * Jika 1 data berubah dari $x_{\text{lama}}$ menjadi $x_{\text{baru}}$ pada $n$ data:
      $$\Delta \bar{x} = \frac{x_{\text{baru}} - x_{\text{lama}}}{n}$$
    * Jika 1 data baru $x_{\text{masuk}}$ ditambahkan ke $n$ data ber-mean $\bar{x}$:
      * $x_{\text{masuk}} > \bar{x} \implies$ mean **naik** | $x_{\text{masuk}} = \bar{x} \implies$ mean **tetap** | $x_{\text{masuk}} < \bar{x} \implies$ mean **turun**.
      * Nilai pasti perubahan mean: $\Delta \bar{x} = \frac{x_{\text{masuk}} - \bar{x}}{n + 1}$.

---

### Subtopik 3: Rata-Rata Gabungan & Data Berbobot

* **Fokus Materi**
  * Menghitung rata-rata gabungan dua kelompok atau lebih, menentukan perbandingan banyaknya anggota ($n_1 : n_2$) dari nilai rata-rata, serta membaca rata-rata dan median dari tabel frekuensi.
  * Keterampilan inti: memakai metode selisih silang (*jungkat-jungkit*) untuk menentukan rasio kelompok tanpa persamaan pecahan panjang.

* **Penjelasan Materi**
  * Rata-rata gabungan selalu berada di antara rata-rata kelompok terkecil dan terbesar, serta condong lebih dekat ke kelompok yang jumlah anggotanya lebih banyak.
  * Jika dua kelompok memiliki jumlah anggota sama ($n_1 = n_2$), rata-rata gabungannya tepat di tengah ($\frac{\bar{x}_1 + \bar{x}_2}{2}$).
  * **Jebakan Khas UTBK:**
    1. Langsung merata-ratakan dua rata-rata ($\frac{\bar{x}_1 + \bar{x}_2}{2}$) padahal $n_1 \ne n_2$.
    2. Terbalik menuliskan rasio $n_1 : n_2$ saat memakai selisih jarak terhadap rata-rata gabungan.
    3. Salah menghitung posisi median pada tabel frekuensi karena lupa menjumlahkan frekuensi kumulatif ($F_k$).

* **Rumus / Shortcut & Cara Cepat**
  * **Rumus Baku Rata-Rata Gabungan:**
    $$\bar{x}_{\text{gab}} = \frac{n_1 \bar{x}_1 + n_2 \bar{x}_2}{n_1 + n_2}$$
  * **Shortcut Jungkat-Jungkit / Selisih Silang (10 Detik):**
    $$\frac{n_1}{n_2} = \frac{|\bar{x}_2 - \bar{x}_{\text{gab}}|}{|\bar{x}_{\text{gab}} - \bar{x}_1|}$$
    *(Ingat prinsip tuas: kelompok yang jaraknya lebih **dekat** ke $\bar{x}_{\text{gab}}$ memiliki jumlah anggota lebih **banyak**).*
  * **Shortcut Deviasi Nol (Untuk Data Berbobot Angka Besar):** Pilih satu nilai acuan bulat $A$ di tengah-tengah data, hitung selisih tiap data terhadap $A$ ($d_i = x_i - A$), lalu $\bar{x} = A + \frac{\sum f_i d_i}{\sum f_i}$.

---

### Subtopik 4: Interpretasi Diagram (Batang, Garis, & Lingkaran)

* **Fokus Materi**
  * Ekstraksi parameter statistika (mean, median, rasio, persentase, serta pengujian kebenaran pernyataan) dari sajian visual berupa diagram batang, diagram garis, atau diagram lingkaran (derajat/persen).
  * Keterampilan inti: membaca skala sumbu/proporsi sudut secara presisi dan mengevaluasi pernyataan perbandingan tanpa mengonversi semua kategori ke angka absolut.

* **Penjelasan Materi**
  * Pada **diagram lingkaran**, total satu putaran adalah $360^\circ$ atau $100\%$; perbandingan jumlah dua kategori sama persis dengan perbandingan sudut pusat atau persentasenya.
  * Pada **diagram batang/garis**, perhatikan apakah sumbu vertikal menyatakan **frekuensi** (jumlah kejadian) atau **nilai** (skor/harga/volume) karena cara mencari median dan rata-ratanya berbeda total.
  * **Jebakan Khas UTBK:**
    1. Keliru menganggap sumbu-$Y$ diagram batang selalu bernilai frekuensi, atau sebaliknya lupa mengalikan nilai sumbu-$X$ dengan frekuensi sumbu-$Y$.
    2. Menghitung selisih persentase ($\%$) sebagai angka absolut tanpa mengalikan dengan total populasi, atau terkecoh membandingkan dua diagram lingkaran yang total populasinya berbeda.
    3. Lupa mengecek apakah titik asal sumbu-$Y$ dimulai dari $0$ atau terpotong (*truncated axis*).

* **Rumus / Shortcut & Cara Cepat**
  * **Konversi Diagram Lingkaran:**
    $$\text{Nilai kategori } A = \frac{\theta_A}{360^\circ} \times \text{Total} = \frac{p_A\%}{100\%} \times \text{Total}$$
    * Hubungan cepat derajat $\leftrightarrow$ persen: $3{,}6^\circ = 1\%$ | $18^\circ = 5\%$ | $36^\circ = 10\%$ | $90^\circ = 25\%$ | $180^\circ = 50\%$.
  * **Shortcut Rasio Tanpa Cari Total:** Jika diketahui nilai kategori $A$ dan ditanya kategori $B$ (atau selisihnya), langsung pakai perbandingan proporsi:
    $$\text{Nilai } B = \frac{\theta_B}{\theta_A} \times \text{Nilai } A \quad \text{atau} \quad |A - B| = \frac{|\theta_A - \theta_B|}{\theta_A} \times \text{Nilai } A$$

---

### Subtopik 5: Operasi Himpunan & Diagram Venn (2–3 Himpunan)

* **Fokus Materi**
  * Penentuan kardinalitas (banyak anggota) irisan, gabungan, komplemen, dan selisih himpunan pada 2–3 himpunan, identifikasi daerah arsiran Diagram Venn ke notasi himpunan (atau sebaliknya), serta penentuan nilai minimum/maksimum irisan.
  * Keterampilan inti: menerjemahkan frasa *"hanya A"*, *"setidaknya satu"*, *"tepat dua"*, dan *"tidak keduanya"* ke persamaan kardinalitas tanpa salah hitung ganda.

* **Penjelasan Materi**
  * Prinsip inklusi-eksklusi mencegah penghitungan ganda pada bagian irisan.
  * Daerah arsiran Diagram Venn selalu dapat diuji dengan memberi **nomor wilayah** ($1, 2, 3, \dots$) pada setiap potongan ruang terpisah di dalam diagram.
  * **Jebakan Khas UTBK:**
    1. Tertukar antara **"suka A"** ($n(A)$, termasuk yang juga suka B) dengan **"hanya suka A"** ($n(A \setminus B) = n(A) - n(A \cap B)$).
    2. Lupa memasukkan komponen **"tidak keduanya / luar himpunan"** ($n((A \cup B)^c)$) ke dalam total semesta $n(S)$.
    3. Pada 3 himpunan, salah mengira *"suka A dan B"* sama dengan *"hanya suka A dan B"* (lupa bahwa irisan $A \cap B$ masih memuat irisan ketiganya $A \cap B \cap C$).

* **Rumus / Shortcut & Cara Cepat**
  * **Prinsip Inklusi-Eksklusi:**
    * 2 Himpunan: $n(S) = n(A) + n(B) - n(A \cap B) + n((A \cup B)^c)$
    * 3 Himpunan: $n(A \cup B \cup C) = n(A) + n(B) + n(C) - n(A \cap B) - n(A \cap C) - n(B \cap C) + n(A \cap B \cap C)$
  * **Hukum De Morgan (Wajib Hafal untuk Soal Arsiran):**
    * $(A \cup B)^c = A^c \cap B^c$ | $(A \cap B)^c = A^c \cup B^c$
    * Selisih himpunan: $A - B = A \cap B^c$
  * **Shortcut "S + I = L" (2 Himpunan, Di Bawah 15 Detik):**
    $$\text{Semesta } (S) + \text{Irisan } (I) = \text{Lainnya } (L = n(A) + n(B) + \text{luar})$$
  * **Shortcut Batas Min/Maks Irisan 2 Himpunan:**
    * Irisan maksimum: $\min(n(A), n(B))$ (saat satu himpunan termuat penuh di dalam himpunan lain).
    * Irisan minimum: $\max(0,\ n(A) + n(B) - n(S))$ (saat anggota luar $= 0$).
  * **Shortcut Uji Nomor Wilayah (Untuk Soal Arsiran 3 Himpunan):** Beri nomor $1$ s.d. $8$ di setiap sel Diagram Venn, daftarkan nomor milik tiap himpunan, lalu evaluasi notasi opsi satu per satu — nol peluang terkecoh visual.

---

## 3. Benchmark Pola Soal Asli (Kalibrasi Level Setara UTBK)

Gunakan 4 pola autentik berikut sebagai acuan bobot, panjang stimulus, dan ketajaman logika saat menghasilkan soal level **Setara UTBK**:

1. **Pola Modifikasi Satu Data — Tabel Benar/Salah & Pernyataan (1)–(4) *(Acuan: Simulasi Resmi BPPP & Kompilasi SNBT)***
   * *Stimulus:* Diberikan kumpulan 5–7 data tunggal (misal nilai ulangan atau bilangan bulat terurut dengan 1 variabel $x$). Jika satu data diubah (atau $x$ diganti angka tertentu), uji 3–4 pernyataan tentang apakah rata-rata, median, modus, dan jangkauan berubah/sama.
   * *Esensi:* Menguji pemahaman konseptual sensitivitas ukuran pemusatan vs. penyebaran tanpa harus mengulang hitung kasar.
2. **Pola Data dengan Variabel Tak Diketahui — Kecukupan Data *(Acuan: Paket PK SNBT)***
   * *Stimulus:* Kumpulan data bilangan bulat $\{a, 4, 6, 8, 10\}$ memiliki jangkauan/rata-rata/median tertentu. Ditanyakan nilai $a$ atau apakah median $= 6$, dengan pernyataan (1) mengenai rata-rata dan pernyataan (2) mengenai jangkauan/modus.
   * *Esensi:* Menguji apakah peserta sadar bahwa syarat jangkauan ($R = 8$) bisa menghasilkan dua nilai $a$ (sisi kiri $a = 2$ atau sisi kanan $a = 12$) sehingga belum cukup mengunci nilai tunggal.
3. **Pola Rata-Rata Gabungan — Perbandingan $P$ dan $Q$ / Isian Singkat *(Acuan: Kompilasi PK UTBK 2024–2025)***
   * *Stimulus:* Dua kelas/kelompok memiliki rata-rata berbeda dan satu siswa berpindah atau rasio anggotanya diketahui. Bandingkan kuantitas $P$ (misal rata-rata baru atau jumlah anggota kelompok A) dengan kuantitas $Q$.
   * *Esensi:* Menguji kecepatan shortcut jungkat-jungkit dan ketelitian terhadap bobot jumlah anggota.
4. **Pola Diagram Venn & Arsiran / Kardinalitas — Pilihan Ganda *(Acuan: Bank Soal PK SNBT)***
   * *Stimulus:* (a) Diberikan Diagram Venn 3 himpunan $A, B, C$ dengan wilayah terarsir tertentu, lalu diminta menentukan notasi himpunannya (melibatkan komplemen dan selisih), atau (b) diketahui total semesta dan jumlah anggota masing-masing himpunan, diminta mencari batas minimum/maksimum irisan atau banyak anggota "hanya A".
   * *Esensi:* Menguji penerapan De Morgan, uji nomor wilayah, dan rumus cepat $S + I = L$.

---

## 4. Panduan Generator Soal & Kalibrasi Kesulitan

### A. Matriks Konstruksi Soal per Level

| Level Kesulitan | Aturan Pembuatan Soal Analisis Data | Format Rekomendasi |
| :--- | :--- | :--- |
| **Lebih Mudah** (*Dasar / Pemanasan*) | 1 konsep tunggal (hitung mean/median/modus data tunggal tanpa variabel, transformasi linear sederhana, diagram lingkaran 1 langkah, atau Diagram Venn 2 himpunan langsung), angka bulat rapi. | Pilihan Ganda (A–E) atau Isian Singkat 1 tahap. |
| **Setara UTBK** (*Default*) | Meniru 4 pola benchmark di atas: data dengan 1 variabel $x$ yang posisinya tidak pasti, efek perubahan 1 data pada 4 ukuran statistika, rata-rata gabungan bersyarat, atau arsiran/kardinalitas Diagram Venn 2–3 himpunan. Target selesai $\le 60$ detik dengan shortcut. | Semua 6 format PK: Tabel B/S, Pernyataan (1)–(4), Kecukupan Data, $P$ vs $Q$, PG A–E, Isian Singkat. |
| **Lebih Susah** (*HOTS / Tantangan*) | Memuat 2 variabel tak diketahui dalam daftar data dengan syarat simultan (misal mean $=$ median $=$ modus tunggal), transformasi linear bernilai negatif ($y = -ax + b$) pada jangkauan/varians, batas min-maks irisan pada 3 himpunan, atau Kecukupan Data di mana syarat jangkauan membuka 2 posisi ekstrem ($x < x_{\min}$ vs $x > x_{\max}$). | Kecukupan Data (1) & (2), Perbandingan $P$ vs $Q$ berbasis batas min/maks, Tabel B/S 3–4 baris, atau Isian Singkat multi-tahap. |

### B. Daftar Pengecoh Realistis (Wajib Dipakai pada PG & Tabel B/S)
* Nilai median yang diambil dari data **belum terurut**.
* Hasil transformasi jangkauan/simpangan baku yang ikut ditambah/dikurangi konstanta $b$, atau bertanda negatif saat dikali $-a$.
* Rata-rata gabungan yang dihitung dengan $\frac{\bar{x}_1 + \bar{x}_2}{2}$ meski $n_1 \ne n_2$.
* Nilai kardinalitas *"hanya A"* yang keliru memakai $n(A)$ (lupa mengurangkan irisan), atau lupa memasukkan anggota di luar lingkaran ($n((A \cup B)^c)$).

### C. Checklist Validasi Sebelum Mengirim Soal ke Pengguna
1. **Konsistensi Data Statistika:** Pastikan seluruh syarat simultan (mean, median, modus, jangkauan) benar-benar memiliki solusi data real/bulat yang valid (tidak saling kontradiksi).
2. **Kejelasan Syarat Domain Data:** Nyatakan secara eksplisit jika data harus berupa *bilangan bulat positif*, *bilangan cacah*, atau *bilangan real sembarang*, karena sangat memengaruhi kasus batas pada Kecukupan Data dan $P$ vs $Q$.
3. **Kejelasan Deskripsi Visual (Teks-Only):** Untuk soal diagram atau Diagram Venn yang disajikan dalam teks, tuliskan data tabel/proporsi sudut/wilayah secara lengkap dan tidak ambigu (atau sertakan tabel Markdown ringkas sebagai pengganti grafik).
4. **Kepatuhan Mode Output:** Ikuti aturan `SKILL.md` Bagian 3C (tahan kunci jawaban saat pengguna ingin latihan dulu; sertakan Identifikasi, Langkah, Shortcut/Jebakan, dan Jawaban Akhir saat membahas).