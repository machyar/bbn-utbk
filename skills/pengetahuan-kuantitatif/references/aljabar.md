# Referensi Submateri: Aljabar & Fungsi (PK UTBK-SNBT)

File ini memandu penyusunan materi ajar dan pembuatan soal latihan untuk ranah **Aljabar (dan Fungsi)** pada subtes **Pengetahuan Kuantitatif (PK)** UTBK-SNBT.

---

## 1. Peta Subtopik & Aturan Batas

### Cakupan Subtopik Operasional
1. **Sistem Persamaan Linear (SPL) & Solusi Tak Tunggal**
2. **Pertidaksamaan & Nilai Mutlak**
3. **Fungsi Kuadrat & Perpotongan Dua Kurva**
4. **Fungsi Komposisi, Invers, & Fungsi Sepotong-Sepotong (*Piecewise*)**
5. **Barisan & Deret (Aritmetika dan Geometri)**

### Batas Disiplin
* **Jangan campurkan dengan Penalaran Kuantitatif (PU):** Pola barisan angka rekursif/bertingkat yang menebak suku berikutnya secara visual adalah ranah `penalaran-umum`. Di PK, barisan selalu disertai definisi formal (aritmetika/geometri) atau dikaitkan dengan sifat aljabar/paritas dan kecukupan data.
* **Jangan buat narasi panjang ala Penalaran Matematika (PM):** Hindari soal cerita kontekstual berparagraf-paragraf. Sajikan sistem persamaan, fungsi, atau grafik secara ringkas dan langsung ke struktur matematisnya.
* **Logaritma & Eksponen Lanjutan:** Hanya dipakai dalam bentuk sifat dasar aljabar; materi logaritma mendalam hanya dibahas jika pengguna memintanya secara eksplisit sebagai pengayaan.
* **Soal Lintas Submateri:** Jika soal mengaitkan perpotongan kurva dengan gradien/persamaan garis lurus, rutekan konsep utamanya dari sini dan tarik rumus geometri koordinat dari `references/geometri-pengukuran.md`. Jika mengaitkan barisan dengan paritas ganjil-genap, tarik aturan paritas dari `references/bilangan.md`.

---

## 2. Panduan Penyusunan Materi per Subtopik

Saat pengguna meminta penjelasan materi pada salah satu subtopik di bawah, sajikan output menggunakan 3 komponen wajib dari `SKILL.md`: **Fokus Materi**, **Penjelasan Materi**, dan **Rumus / Shortcut & Cara Cepat**.

---

### Subtopik 1: Sistem Persamaan Linear (SPL) & Solusi Tak Tunggal

* **Fokus Materi**
  * Penyelesaian sistem persamaan linear 2–3 variabel (SPLDV/SPLTV), identifikasi jenis solusi (tunggal, tak hingga banyak, atau tidak ada solusi), serta penentuan nilai/batas ekspresi aljabar tanpa harus mengetahui nilai tunggal setiap variabel.
  * Keterampilan inti: manipulasi blok ekspresi secara efisien dan analisis batas ekspresi kuadrat/linear.

* **Penjelasan Materi**
  * Sebuah sistem dengan jumlah persamaan independen lebih sedikit dari jumlah variabel memiliki **tak hingga banyak solusi** (selama konsisten).
  * Meski nilai masing-masing variabel (misal $x$ dan $y$) tidak tunggal, nilai kombinasi linear tertentu atau **batas minimum/maksimum** suatu ekspresi (seperti $z^2 - (x^2 + y^2)$) tetap bisa terkunci secara pasti.
  * **Jebakan Khas UTBK:**
    1. Langsung memilih "informasi tidak cukup / hubungan tidak dapat ditentukan" pada soal $P$ vs $Q$ begitu melihat sistem persamaan tidak punya solusi tunggal untuk $x$ dan $y$.
    2. Menghitung eliminasi penuh dari awal padahal satu blok ekspresi (misal $2d + 5e = -4$) bisa langsung disubstitusikan utuh ke persamaan lain.
    3. Lupa memeriksa konsistensi sistem pada soal Kecukupan Data (dua persamaan yang saling kelipatan hanya dihitung sebagai **satu** informasi).

* **Rumus / Shortcut & Cara Cepat**
  * **Syarat Jenis Solusi SPLDV ($a_1x + b_1y = c_1$ dan $a_2x + b_2y = c_2$):**
    * Solusi tunggal: $\frac{a_1}{a_2} \ne \frac{b_1}{b_2}$
    * Solusi tak hingga (berimpit): $\frac{a_1}{a_2} = \frac{b_1}{b_2} = \frac{c_1}{c_2}$
    * Tidak ada solusi (sejajar): $\frac{a_1}{a_2} = \frac{b_1}{b_2} \ne \frac{c_1}{c_2}$
  * **Shortcut Substitusi Blok & Batas Kuadrat:**
    * Cari pola ekspresi yang diminta dulu (misal ditanya $x + y$, cukup jumlahkan atau kurangkan persamaan langsung tanpa mencari $x$ dan $y$ terpisah).
    * Gunakan sifat **kuadrat bilangan real taknegatif**: $x^2 \ge 0$ dan $x^2 + y^2 \ge 0$, sehingga $C - (x^2 + y^2) \le C$. Sering kali batas atas $C$ ini sudah cukup mengunci perbandingan $P < Q$ di bawah 30 detik.

---

### Subtopik 2: Pertidaksamaan & Nilai Mutlak

* **Fokus Materi**
  * Penentuan himpunan penyelesaian pertidaksamaan linear, kuadrat, rasional (pecahan), dan nilai mutlak, serta pengujian nilai variabel yang memenuhi interval tertentu.
  * Keterampilan inti: menjaga arah tanda pertidaksamaan dan membaca daerah tanda pada garis bilangan tanpa salah batas.

* **Penjelasan Materi**
  * Arah tanda pertidaksamaan **berbalik** setiap kali kedua ruas dikali atau dibagi dengan bilangan negatif.
  * Nilai mutlak $|u|$ menyatakan jarak $u$ dari $0$ pada garis bilangan, sehingga selalu berlaku $|u| \ge 0$.
  * **Jebakan Khas UTBK:**
    1. Mengali silang pertidaksamaan pecahan $\frac{f(x)}{g(x)} \le k$ dengan $g(x)$ padahal tanda $g(x)$ (positif/negatif) belum diketahui.
    2. Lupa syarat domain penyebut tidak boleh nol ($g(x) \ne 0$), sehingga titik pembuat nol penyebut ikut masuk ke bulatan penuh ($\le$ atau $\ge$).
    3. Salah mengubah tanda saat melewati akar berpangkat genap di garis bilangan (misal pada $(x - 2)^2(x + 1) \le 0$, tanda di kiri dan kanan $x = 2$ **sama**).

* **Rumus / Shortcut & Cara Cepat**
  * **Identitas Nilai Mutlak (untuk $a > 0$):**
    * $|u| < a \iff -a < u < a$
    * $|u| > a \iff u < -a \text{ atau } u > a$
    * $|u| < |v| \iff (u - v)(u + v) < 0$ (tidak perlu menjabarkan kuadrat panjang)
  * **Shortcut Garis Bilangan 20 Detik:**
    1. Pindahkan semua suku ke satu ruas hingga ruas kanan $= 0$, lalu faktorkan.
    2. Tandai pembuat nol pembilang & penyebut (penyebut selalu bulatan kosong).
    3. Cek **1 titik uji** (paling cepat $x = 0$ jika bukan pembuat nol, atau lihat tanda hasil kali koefisien $x$ pangkat tertinggi untuk interval paling kanan).
    4. Bergerak selang-seling; **jangan ubah tanda** saat melewati faktor berpangkat genap.

---

### Subtopik 3: Fungsi Kuadrat & Perpotongan Dua Kurva

* **Fokus Materi**
  * Analisis karakteristik parabola $f(x) = ax^2 + bx + c$ (titik puncak, arah buka, diskriminan, sifat akar) dan penentuan titik potong dua kurva beserta besaran turunannya (absis, ordinat, atau gradien garis penghubung).
  * Keterampilan inti: pemfaktoran cepat, pemanfaatan rumus Vieta, dan pemilihan kurva paling sederhana saat substitusi.

* **Penjelasan Materi**
  * Arah buka parabola ditentukan oleh $a$ ($a > 0$ terbuka ke atas / punya nilai minimum; $a < 0$ terbuka ke bawah / punya nilai maksimum).
  * Titik potong dua kurva $y = f(x)$ dan $y = g(x)$ diperoleh dengan menyelesaikan $f(x) - g(x) = 0$. Banyaknya titik potong ditentukan oleh diskriminan $D$ dari persamaan hasil pengurangan tersebut.
  * **Jebakan Khas UTBK:**
    1. Salah tanda minus pada $x_p = -\frac{b}{2a}$ atau jumlah akar $x_1 + x_2 = -\frac{b}{a}$.
    2. Tertukar memasangkan titik $K(a, b)$ dan $L(c, d)$ saat soal memberi syarat urutan seperti $b > d$ atau $a < c$.
    3. Mensubstitusikan $x$ ke kurva berkoefisien besar padahal di titik potong berlaku $f(x) = g(x)$, sehingga memilih kurva yang koefisiennya lebih kecil memberi hasil sama dengan risiko salah hitung lebih rendah.

* **Rumus / Shortcut & Cara Cepat**
  * **Rumus Inti Fungsi Kuadrat ($f(x) = ax^2 + bx + c$):**
    * Diskriminan: $D = b^2 - 4ac$ ($D > 0$: 2 titik potong; $D = 0$: menyinggung; $D < 0$: tidak memotong).
    * Titik puncak: $x_p = -\frac{b}{2a}$, $y_p = f(x_p) = -\frac{D}{4a}$.
    * Rumus Vieta ($ax^2 + bx + c = 0$): $x_1 + x_2 = -\frac{b}{a}$, $x_1 x_2 = \frac{c}{a}$, $|x_1 - x_2| = \frac{\sqrt{D}}{|a|}$.
  * **Shortcut Gradien Garis Penghubung Dua Titik Potong (Di Bawah 15 Detik):**
    * Jika dua titik $(x_1, y_1)$ dan $(x_2, y_2)$ terletak pada parabola $y = ax^2 + bx + c$, gradien garis yang menghubungkan keduanya adalah:
      $$m = a(x_1 + x_2) + b$$
    * *(Tidak perlu mencari nilai $x_1, x_2$ maupun $y_1, y_2$ satu per satu — cukup ambil $x_1 + x_2$ lewat Vieta dari $f(x) = g(x)$, lalu masukkan ke $a(x_1 + x_2) + b$ milik salah satu parabola!)*

---

### Subtopik 4: Fungsi Komposisi, Invers, & Fungsi Sepotong-Sepotong (*Piecewise*)

* **Fokus Materi**
  * Evaluasi fungsi komposisi $(f \circ g)(x)$, penentuan nilai invers fungsi $f^{-1}(k)$, serta eksekusi fungsi sepotong-sepotong (*piecewise*) yang bercabang berdasarkan domain (ganjil, genap taknegatif, genap negatif, atau interval bilangan real).
  * Keterampilan inti: ketelitian membaca syarat domain dan menghindari pencarian rumus eksplisit jika yang diminta hanya nilai numerik.

* **Penjelasan Materi**
  * Komposisi fungsi bekerja dari dalam ke luar: $(f \circ g)(x) = f(g(x))$. Umumnya tidak komutatif: $(f \circ g)(x) \ne (g \circ f)(x)$.
  * Invers fungsi membalik input dan output: $f^{-1}(y) = x \iff f(x) = y$.
  * Pada fungsi *piecewise*, nilai output pada setiap lapisan harus dicek ulang kategorinya sebelum masuk ke lapisan berikutnya.
  * **Jebakan Khas UTBK:**
    1. Gagal membedakan **"taknegatif"** ($x \ge 0$, termasuk $0$) dengan **"positif"** ($x > 0$), atau salah memasukkan bilangan genap negatif (seperti $-2$) ke cabang genap taknegatif.
    2. Membuang waktu mencari rumus utuh $f^{-1}(x)$ padahal soal hanya menanyakan nilai tunggal seperti $f^{-1}(5)$.
    3. Salah urutan saat membalik komposisi: $(f \circ g)^{-1} = g^{-1} \circ f^{-1}$ (urutan dibalik, bukan $f^{-1} \circ g^{-1}$).

* **Rumus / Shortcut & Cara Cepat**
  * **Shortcut Nilai Invers Tanpa Cari Rumus:** Ditanya $f^{-1}(k) = p$? Langsung selesaikan persamaan $f(p) = k$.
  * **Shortcut Invers Pecahan Linear:**
    $$f(x) = \frac{ax + b}{cx + d} \implies f^{-1}(x) = \frac{-dx + b}{cx - a}$$
    *(Cukup tukar posisi $a$ dan $d$, lalu balik tandanya).*
  * **Shortcut Komposisi dari Kanan (Mencari $f$ atau $g$):**
    * Jika diketahui $f(ax + b) = \dots$ dan ditanya $f(k)$, jangan cari $f(x)$ dulu — langsung samakan $ax + b = k$ untuk mencari $x$, lalu substitusikan $x$ ke ruas kanan.
  * **SOP *Piecewise* Bersarang:** Kerjakan dari kurung paling dalam $\to$ tulis label kategori hasilnya (misal: *$-2$ = genap negatif*) $\to$ baru pilih cabang rumus lapisan luar.

---

### Subtopik 5: Barisan & Deret (Aritmetika dan Geometri)

* **Fokus Materi**
  * Penentuan suku ke-$n$, beda/rasio, jumlah $n$ suku pertama, jumlah deret geometri tak hingga, serta analisis sifat suku barisan (seperti paritas atau jumlah suku simetris) pada soal Kecukupan Data dan $P$ vs $Q$.
  * Keterampilan inti: mengekspresikan hubungan antarsuku secara langsung tanpa harus selalu menghitung $a$ terlebih dahulu.

* **Penjelasan Materi**
  * **Barisan Aritmetika:** selisih dua suku berurutan konstan ($b = U_n - U_{n-1}$).
  * **Barisan Geometri:** rasio dua suku berurutan konstan ($r = \frac{U_n}{U_{n-1}}$).
  * Deret geometri tak hingga hanya memiliki jumlah berhingga (konvergen) jika $-1 < r < 1$.
  * **Jebakan Khas UTBK:**
    1. Lupa bahwa $n - 1$ pada $U_n = a + (n - 1)b$ bersifat **genap** saat $n$ ganjil (misal pada $U_{2025}$, koefisien $b$ adalah $2024$ yang genap, sehingga paritas $U_{2025}$ sama dengan paritas $a$ berapa pun bedanya).
    2. Memakai rumus $S_\infty = \frac{a}{1 - r}$ padahal $|r| \ge 1$ (divergen).
    3. Lupa bahwa jika rasio geometri bisa positif atau negatif (misal $r^2 = 4 \implies r = \pm 2$), suku berindeks genap bisa bernilai ganda pada soal Kecukupan Data.

* **Rumus / Shortcut & Cara Cepat**
  * **Rumus Baku Aritmetika:**
    * $U_n = a + (n - 1)b$ dan $b = \frac{U_p - U_q}{p - q}$
    * $S_n = \frac{n}{2}(a + U_n) = \frac{n}{2}(2a + (n - 1)b)$
  * **Rumus Baku Geometri:**
    * $U_n = a \cdot r^{n - 1}$ dan $r^{p - q} = \frac{U_p}{U_q}$
    * $S_n = \frac{a(r^n - 1)}{r - 1}$ (untuk $r \ne 1$)
    * $S_\infty = \frac{a}{1 - r}$ (syarat: $-1 < r < 1$)
  * **Shortcut Suku Tengah & Simetri Indeks (Sangat Sering di PK):**
    * **Aritmetika:** jika $p + q = r + s$, maka $U_p + U_q = U_r + U_s$. Khusus untuk 3 suku berurutan: $2U_2 = U_1 + U_3$. Untuk jumlah $n$ suku ganjil: $S_n = n \cdot U_{\text{tengah}}$ (misal $S_9 = 9 \cdot U_5$).
    * **Geometri:** jika $p + q = r + s$, maka $U_p \cdot U_q = U_r \cdot U_s$. Khusus untuk 3 suku berurutan: $U_2^2 = U_1 \cdot U_3$.
  * **Hubungan Umum Deret:** $U_n = S_n - S_{n-1}$ (untuk $n \ge 2$) dan $U_1 = S_1$.

---

## 3. Benchmark Pola Soal Asli (Kalibrasi Level Setara UTBK)

Gunakan 4 pola autentik berikut sebagai acuan bobot, panjang stimulus, dan ketajaman logika saat menghasilkan soal level **Setara UTBK**:

1. **Pola Fungsi *Piecewise* Bersarang — Pilihan Ganda *(Acuan: UTBK 2025 Hari 1)***
   * *Stimulus:* Definisi $[x)$ dengan 3 cabang domain: ganjil, genap taknegatif, dan genap negatif. Ditanyakan nilai $[1 - [2))$ ($= [-2) = 9$).
   * *Esensi:* Menguji eksekusi kurung dalam-ke-luar dan ketelitian membedakan syarat "genap taknegatif" vs "genap negatif".
2. **Pola SPL Tak Tunggal & Batas Kuadrat — Perbandingan $P$ dan $Q$ *(Acuan: UTBK 2025 Hari 1)***
   * *Stimulus:* $4d + 10e - f = -12$, $2d + 5e = -4$, $2d + 5e + 2f = 4$ dengan solusi $(x, y, z)$. Bandingkan $P = z^2 - (x^2 + y^2)$ dengan $Q = 17$.
   * *Esensi:* Menguji substitusi blok cepat ($z = 4 \implies z^2 = 16$) dan pemahaman batas $x^2 + y^2 \ge 0 \implies P \le 16 < Q$, bukan terjebak memilih "tidak dapat ditentukan".
3. **Pola Titik Potong Dua Kurva Kuadrat — Pilihan Ganda 2 Varian *(Acuan: UTBK 2025 Hari 1 & Kompilasi SNBT 2025)***
   * *Stimulus:* $f(x) = 2x^2 - x - 1$ dan $g(x) = x^2 - 3x + 7$ berpotongan di $K(a, b)$ dan $L(c, d)$ dengan garis $m$ melaluinya. Varian A: gradien garis $m$ ($= -5$); Varian B: jika $b > d$, nilai $a$ ($= -4$).
   * *Esensi:* Menguji penyelesaian $f(x) = g(x)$, penentuan pasangan koordinat bersyarat, dan pemanfaatan shortcut gradien $m = a(x_1 + x_2) + b$.
4. **Pola Barisan Aritmetika & Paritas — Kecukupan Data *(Acuan: UTBK 2025 Hari 1)***
   * *Stimulus:* Barisan aritmetika $a_1, a_2, \dots$ beranggota bulat dengan beda $-3$. Apakah $a_{2025}$ genap? (1) $a_1 + a_2$ ganjil; (2) $a_2 + a_3$ ganjil. (Jawaban: **E**).
   * *Esensi:* Menguji reduksi $a_{2025} = a_1 - 6072$ (paritas sama dengan $a_1$) serta kesadaran bahwa kedua pernyataan adalah identitas yang selalu ganjil untuk semua $a_1 \in \mathbb{Z}$.

---

## 4. Panduan Generator Soal & Kalibrasi Kesulitan

### A. Matriks Konstruksi Soal per Level

| Level Kesulitan | Aturan Pembuatan Soal Aljabar & Fungsi | Format Rekomendasi |
| :--- | :--- | :--- |
| **Lebih Mudah** (*Dasar / Pemanasan*) | 1 konsep tunggal (misal SPLDV solusi tunggal, evaluasi fungsi komposisi 2 tahap, mencari $U_n$ atau $S_n$ langsung, atau akar kuadrat sederhana), angka bulat kecil, tanpa jebakan domain ganda. | Pilihan Ganda (A–E) atau Isian Singkat 1 tahap. |
| **Setara UTBK** (*Default*) | Meniru 4 pola benchmark di atas: fungsi *piecewise* bersarang 2 lapis, SPL tak tunggal dengan batas kuadrat, titik potong dua parabola + gradien/syarat urutan, atau barisan dalam format Kecukupan Data / Pernyataan (1)–(4). Target selesai $\le 60$ detik dengan shortcut. | Semua 6 format PK: $P$ vs $Q$, Kecukupan Data, Pernyataan (1)–(4), Tabel B/S, PG A–E, Isian Singkat. |
| **Lebih Susah** (*HOTS / Tantangan*) | Integrasi 2+ subtopik atau kasus batas halus: pertidaksamaan pecahan/mutlak berpangkat genap di penyebut, SPL berparameter dengan syarat solusi tak tunggal/tak ada solusi, barisan geometri dengan rasio negatif ($\pm r$) pada Kecukupan Data, atau fungsi komposisi-invers dengan domain terbatas. | Kecukupan Data (1) & (2), Perbandingan $P$ vs $Q$ berbasis nilai ekstrem/kuadrat sempurna, Tabel B/S 3–4 baris, atau Isian Singkat multi-langkah. |

### B. Daftar Pengecoh Realistis (Wajib Dipakai pada PG & Tabel B/S)
* Hasil memilih cabang *piecewise* yang salah (misal memasukkan $-2$ ke cabang "genap taknegatif" sehingga dapat $\frac{(-2)^2+2}{2} = 3$ alih-alih $9$).
* Opsi "hubungan tidak dapat ditentukan" pada soal $P$ vs $Q$ yang sebenarnya batas kuadrat/nilai mutlaknya mengunci $P < Q$ atau $P > Q$.
* Kesalahan tanda pada Vieta ($x_1 + x_2 = \frac{b}{a}$ alih-alih $-\frac{b}{a}$) atau salah urutan $(a, b)$ vs $(c, d)$ saat mengabaikan syarat $b > d$.
* Nilai rasio positif saja ($r = +2$) sambil mengabaikan kemungkinan $r = -2$ saat diketahui $r^2 = 4$ pada barisan geometri.

### C. Checklist Validasi Sebelum Mengirim Soal ke Pengguna
1. **Verifikasi Konsistensi Sistem:** Pada soal SPL tak tunggal, pastikan semua persamaan benar-benar konsisten (tidak saling kontradiksi) agar solusi $(x, y, z)$ benar-benar ada di himpunan bilangan real.
2. **Cek Batas Domain *Piecewise* & Pertidaksamaan:** Pastikan setiap titik batas (termasuk $x = 0$, penyebut $= 0$, dan bilangan negatif) terdefinisi jelas tanpa tumpang tindih antar cabang.
3. **Verifikasi 2 Arah:** Hitung ulang kunci jawaban dengan cara manual **dan** cara shortcut (misal gradien titik potong dengan rumus biasa $\frac{y_2-y_1}{x_2-x_1}$ dan shortcut $a(x_1+x_2)+b$) untuk memastikan nol kesalahan hitung.
4. **Kepatuhan Mode Output:** Ikuti aturan `SKILL.md` Bagian 3C (tahan kunci jawaban saat pengguna ingin latihan dulu; sertakan Identifikasi, Langkah, Shortcut/Jebakan, dan Jawaban Akhir saat membahas).