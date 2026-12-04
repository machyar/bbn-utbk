# Referensi Submateri: Geometri & Pengukuran (PK UTBK-SNBT)

File ini memandu penyusunan materi ajar dan pembuatan soal latihan untuk ranah **Geometri & Pengukuran** pada subtes **Pengetahuan Kuantitatif (PK)** UTBK-SNBT.

---

## 1. Peta Subtopik & Aturan Batas

### Cakupan Subtopik Operasional
1. **Sudut pada Garis Sejajar & Poligon**
2. **Segitiga (Siku-Siku, Sama Sisi, Kesebangunan, & Ketaksamaan Segitiga)**
3. **Segi Empat (Belah Ketupat, Trapesium, Persegi Panjang) & Lingkaran**
4. **Bangun Ruang (Balok, Kubus, Tabung, Prisma, & Kerucut/Limas)**
5. **Geometri Koordinat (Gradien, Persamaan Garis Lurus, & Jarak)**

### Batas Disiplin
* **Trigonometri Formal:** Hindari penggunaan identitas trigonometri rumit (aturan sinus/kosinus lanjutan atau identitas sudut rangkap) kecuali diminta eksplisit oleh pengguna. Di PK UTBK-SNBT, hubungan sudut-sisi pada segitiga cukup diselesaikan dengan **Pythagoras**, **rasio segitiga istimewa ($30^\circ$-$60^\circ$-$90^\circ$ dan $45^\circ$-$45^\circ$-$90^\circ$)**, dan **kesebangunan**.
* **Jangan buat narasi panjang ala Penalaran Matematika (PM):** Hindari soal cerita renovasi rumah, desain taman, atau pengukuran lapangan berparagraf-paragraf. Sajikan gambar/deskripsi konfigurasi geometris secara padat, bersih, dan langsung menuju hubungan sudut, panjang, luas, volume, atau kecukupan data.
* **Soal Lintas Submateri:** Jika soal mengaitkan garis/gradien dengan titik potong dua kurva fungsi kuadrat, rutekan konsep fungsi utamanya dari `references/aljabar.md` lalu tarik rumus gradien dan persamaan garis dari file ini.

---

## 2. Panduan Penyusunan Materi per Subtopik

Saat pengguna meminta penjelasan materi pada salah satu subtopik di bawah, sajikan output menggunakan 3 komponen wajib dari `SKILL.md`: **Fokus Materi**, **Penjelasan Materi**, dan **Rumus / Shortcut & Cara Cepat**.

---

### Subtopik 1: Sudut pada Garis Sejajar & Poligon

* **Fokus Materi**
  * Penentuan besar sudut yang belum diketahui dari perpotongan garis sejajar dengan garis transversal, sudut luar/dalam segitiga, serta jumlah sudut poligon (segi-$n$).
  * Keterampilan inti: menarik garis bantu sejajar secara imajiner dan memindahkan sudut tanpa persamaan panjang.

* **Penjelasan Materi**
  * Dua garis sejajar yang dipotong garis transversal membentuk pasangan sudut **sehadap** (sama besar), **dalam/luar berseberangan** (sama besar), serta **dalam/luar sepihak** (berjumlah $180^\circ$).
  * Besar sudut luar suatu segitiga sama dengan jumlah dua sudut dalam yang tidak bersebelahan dengannya.
  * **Jebakan Khas UTBK:**
    1. Mengasumsikan dua garis sejajar atau suatu sudut bernilai $90^\circ$ hanya karena *terlihat* demikian di gambar, padahal **tidak ada tanda sejajar/siku-siku** maupun keterangan tertulis ("gambar tidak digambar sesuai skala").
    2. Lupa bahwa suatu titik pada garis bisa ditempatkan di dua posisi berbeda (misal di kiri atau kanan titik lain) sehingga menghasilkan dua konfigurasi sudut pada soal Kecukupan Data.

* **Rumus / Shortcut & Cara Cepat**
  * **Rumus Baku Poligon:**
    * Jumlah sudut dalam segi-$n$: $(n - 2) \times 180^\circ$
    * Jumlah sudut luar semua poligon konveks: selalu $360^\circ$
    * Sudut berpelurus $= 180^\circ$ | Sudut berpenyiku $= 90^\circ$ | Sudut bertolak belakang $=$ sama besar
  * **Shortcut Garis Patah (Aturan M / Zig-Zag):** Pada dua garis sejajar yang dihubungkan garis patah di tengahnya, **jumlah sudut yang menghadap ke kiri $=$ jumlah sudut yang menghadap ke kanan**. (Menghemat waktu tanpa perlu menggambar 2–3 garis bantu).
  * **Shortcut Sudut Luar Segitiga:** Jika muncul ekstensi sisi segitiga, langsung pakai $\theta_{\text{luar}} = \alpha + \beta$ alih-alih mencari sudut pelurusnya dulu ($180^\circ - (\alpha + \beta)$ lalu menguranginya lagi dari $180^\circ$).

---

### Subtopik 2: Segitiga (Siku-Siku, Sama Sisi, Kesebangunan, & Ketaksamaan)

* **Fokus Materi**
  * Perhitungan panjang sisi, tinggi, dan perbandingan luas pada segitiga siku-siku, sama sisi, sama kaki, serta pasangan segitiga sebangun; plus pengujian kelayakan sisi segitiga dan jenis sudutnya (lancip, siku-siku, tumpul).
  * Keterampilan inti: mengenali pola tripel Pythagoras, rasio luas antarbangun sebangun, dan posisi alternatif titik pada bangun datar.

* **Penjelasan Materi**
  * Tiga segmen panjang $a, b, c$ membentuk segitiga jika dan hanya jika jumlah dua sisi mana pun lebih besar dari sisi ketiga.
  * Jika dua segitiga sebangun dengan rasio sisi bersesuaian $k$, maka rasio kelilingnya $k$ dan rasio luasnya $k^2$.
  * Jika dua segitiga memiliki **tinggi yang sama** (berbagi titik puncak yang sama dengan alas segaris), maka rasio luasnya sama persis dengan **rasio panjang alasnya**.
  * **Jebakan Khas UTBK:**
    1. Salah memakai rasio panjang $k$ sebagai rasio luas (lupa mengkuadratkan menjadi $k^2$).
    2. Lupa bahwa diketahui dua sisi segitiga tanpa sudut apit (misal di soal Kecukupan Data) masih memungkinkan terbentuknya segitiga lancip sekaligus siku-siku/tumpul.
    3. Menghitung tinggi segitiga sama sisi lewat Pythagoras berulang kali padahal rumus langsungnya jauh lebih cepat.

* **Rumus / Shortcut & Cara Cepat**
  * **Ketaksamaan & Jenis Segitiga (dengan $c$ sisi terpanjang):**
    * Syarat terbentuk segitiga: $|a - b| < c < a + b$
    * $a^2 + b^2 > c^2 \implies$ lancip | $a^2 + b^2 = c^2 \implies$ siku-siku | $a^2 + b^2 < c^2 \implies$ tumpul
  * **Segitiga Sama Sisi (sisi $= s$):**
    * Tinggi: $t = \frac{s\sqrt{3}}{2}$ | Luas: $L = \frac{s^2\sqrt{3}}{4}$
  * **Shortcut Tripel Pythagoras Wajib Hafal (beserta kelipatannya):**
    * $(3, 4, 5)$, $(5, 12, 13)$, $(7, 24, 25)$, $(8, 15, 17)$, $(9, 40, 41)$.
  * **Shortcut Segitiga Siku-Siku Istimewa:**
    * Sudut $45^\circ : 45^\circ : 90^\circ \implies$ rasio sisi $1 : 1 : \sqrt{2}$
    * Sudut $30^\circ : 60^\circ : 90^\circ \implies$ rasio sisi $1 : \sqrt{3} : 2$
  * **Shortcut Rasio Luas Tanpa Cari Tinggi:** Jika segitiga besar dipotong garis sejajar alas dengan rasio sisi atas : total $= a : b$, maka rasio luas $\text{segitiga atas} : \text{trapesium bawah} = a^2 : (b^2 - a^2)$.

---

### Subtopik 3: Segi Empat (Belah Ketupat, Trapesium, dll.) & Lingkaran

* **Fokus Materi**
  * Sifat metrik belah ketupat, jajar genjang, trapesium, dan persegi panjang, serta keliling, luas, panjang busur, luas juring, dan hubungan sudut pusat–sudut keliling pada lingkaran.
  * Keterampilan inti: memecah segi empat menjadi segitiga siku-siku dan memanfaatkan simetri lingkaran untuk menghitung daerah arsir.

* **Penjelasan Materi**
  * **Belah ketupat** memiliki 4 sisi sama panjang, sudut berhadapan sama besar, dan kedua diagonalnya berpotongan **tegak lurus** serta saling membagi dua sama panjang (membentuk 4 segitiga siku-siku kongruen).
  * Pada **lingkaran**, sudut keliling yang menghadap busur yang sama besarnya selalu sama, dan tepat setengah dari sudut pusatnya. Sudut keliling yang menghadap diameter selalu $90^\circ$.
  * **Jebakan Khas UTBK:**
    1. Tertukar antara diameter ($d$) dan jari-jari ($r$) saat menghitung luas lingkaran atau menggabungkan keliling setengah lingkaran (lupa menambahkan panjang diameter pada batas luarnya).
    2. Menganggap semua diagonal segi empat saling tegak lurus (hanya berlaku di persegi, belah ketupat, dan layang-layang — bukan persegi panjang atau jajar genjang umum).
    3. Salah mengira sudut berhadapan pada segi empat tali busur sama besar (yang benar: **berjumlah $180^\circ$**).

* **Rumus / Shortcut & Cara Cepat**
  * **Rumus Inti Segi Empat:**
    * Belah ketupat / Layang-layang: $L = \frac{1}{2} d_1 d_2$; pada belah ketupat berlaku $s = \sqrt{\left(\frac{d_1}{2}\right)^2 + \left(\frac{d_2}{2}\right)^2}$.
    * Trapesium: $L = \frac{a + b}{2} \cdot t$ | Jajar genjang: $L = a \cdot t$
  * **Rumus Inti Lingkaran:**
    * $K = 2\pi r = \pi d$ | $L = \pi r^2$
    * Panjang busur $= \frac{\theta}{360^\circ} \cdot 2\pi r$ | Luas juring $= \frac{\theta}{360^\circ} \cdot \pi r^2$
    * Sudut pusat $= 2 \times \text{sudut keliling}$ | Segi empat tali busur: $\angle A + \angle C = 180^\circ$.
  * **Shortcut Daun & Tembereng $90^\circ$ (Sering Muncul di Daerah Arsir):**
    * Luas tembereng sudut $90^\circ$: $L_{\text{tembereng}} = r^2\left(\frac{\pi}{4} - \frac{1}{2}\right) \approx \frac{2}{7} r^2$ (dengan $\pi \approx \frac{22}{7}$).
    * Luas 1 "daun" di dalam persegi bersisi $r$: $L_{\text{daun}} = 2 \cdot L_{\text{tembereng}} = r^2\left(\frac{\pi}{2} - 1\right) \approx \frac{4}{7} r^2$.
  * **Shortcut Pindah Arsir:** Sebelum menghitung daerah arsir yang rumit, cek apakah potongan melengkung bisa dipindahkan (*cut-and-paste*) karena simetri untuk membentuk bangun datar sederhana (persegi atau segitiga).

---

### Subtopik 4: Bangun Ruang (Balok, Kubus, Tabung, Prisma, & Limas)

* **Fokus Materi**
  * Perhitungan volume, luas permukaan penuh, luas selimut/dinding (tanpa tutup atau tanpa alas-tutup), diagonal bidang/ruang, serta perbandingan volume saat ukuran jari-jari/tinggi/rusuk diubah.
  * Keterampilan inti: membaca syarat sisi yang dihitung dengan cermat dan menerapkan hukum penskalaan tanpa memasukkan angka mentah berulang kali.

* **Penjelasan Materi**
  * **Volume prisma/tabung** secara umum adalah $L_{\text{alas}} \times t$, sedangkan **volume limas/kerucut** adalah $\frac{1}{3} \times L_{\text{alas}} \times t$.
  * Pada soal "luas dinding balok" atau "tabung tanpa tutup", tidak semua sisi ikut dijumlahkan.
  * **Jebakan Khas UTBK:**
    1. Memasukkan tutup/alas padahal soal spesifik menanyakan **luas dinding** (selimut) atau wadah **tanpa tutup**.
    2. Mengira jika jari-jari tabung diperbesar $2\times$, volumenya ikut membesar $2\times$ (padahal $r$ berpangkat dua, sehingga volume membesar $4\times$).
    3. Salah mengonversi satuan panjang ke satuan volume (misal $1\text{ m}^3 = 1.000\text{ dm}^3 = 1.000\text{ liter}$, bukan $100$).

* **Rumus / Shortcut & Cara Cepat**
  * **Balok ($p, l, t$):** $V = plt$ | $LP = 2(pl + pt + lt)$ | Luas dinding $= 2t(p + l)$ | Diagonal ruang $= \sqrt{p^2 + l^2 + t^2}$.
  * **Kubus ($s$):** $V = s^3$ | $LP = 6s^2$ | Diagonal bidang $= s\sqrt{2}$ | Diagonal ruang $= s\sqrt{3}$.
  * **Tabung ($r, t$):** $V = \pi r^2 t$ | Luas selimut $= 2\pi r t$ | $LP = 2\pi r(r + t)$.
  * **Kerucut ($r, t, s = \sqrt{r^2+t^2}$):** $V = \frac{1}{3}\pi r^2 t$ | Luas selimut $= \pi r s$.
  * **Shortcut Penskalaan Dimensi (Di Bawah 15 Detik):**
    * Jika bangun ruang sebangun dan seluruh dimensinya dikali $k$: **Luas dikali $k^2$**, **Volume dikali $k^3$**.
    * Khusus tabung/kerucut jika $r$ dikali $a$ dan $t$ dikali $b$: $V_{\text{baru}} = (a^2 b) \cdot V_{\text{lama}}$. (Tidak perlu menghitung nilai $\pi$ maupun volume awal).

---

### Subtopik 5: Geometri Koordinat (Gradien, Persamaan Garis Lurus, & Jarak)

* **Fokus Materi**
  * Penentuan gradien garis dari dua titik atau bentuk implisit, hubungan dua garis (sejajar, tegak lurus, berpotongan), penyusunan persamaan garis lurus, jarak dua titik/titik ke garis, serta refleksi/translasi titik sederhana.
  * Keterampilan inti: menentukan posisi garis terhadap kuadran dan mengecek apakah suatu titik berada di atas, di bawah, atau tepat pada garis.

* **Penjelasan Materi**
  * Gradien $m$ mengukur kemiringan garis: $m > 0$ naik ke kanan, $m < 0$ turun ke kanan, $m = 0$ mendatar (sejajar sumbu-$X$), dan $m$ tak terdefinisi untuk garis tegak (sejajar sumbu-$Y$).
  * Dua garis sejajar memiliki gradien sama ($m_1 = m_2$), sedangkan dua garis saling tegak lurus (yang tidak vertikal/horizontal) memenuhi $m_1 \cdot m_2 = -1$.
  * **Jebakan Khas UTBK:**
    1. Terbalik rumus gradien menjadi $\frac{\Delta x}{\Delta y}$ alih-alih $\frac{\Delta y}{\Delta x}$, atau tidak konsisten urutan indeks ($\frac{y_2 - y_1}{x_1 - x_2}$).
    2. Salah tanda saat membaca gradien dari $ax + by + c = 0$ (lupa tanda minus pada $m = -\frac{a}{b}$, atau lupa memindahkan suku $y$ dan $x$ ke ruas yang sama terlebih dahulu).
    3. Pada soal Kecukupan Data tentang "apakah garis melewati Kuadran II", lupa menguji kemungkinan garis melalui titik asal $(0, 0)$.

* **Rumus / Shortcut & Cara Cepat**
  * **Gradien & Persamaan Garis:**
    * Melalui $(x_1, y_1)$ dan $(x_2, y_2)$: $m = \frac{y_2 - y_1}{x_2 - x_1}$ dan $y - y_1 = m(x - x_1)$.
    * Dari bentuk $ax + by + c = 0$: $m = -\frac{a}{b}$.
    * Jarak dua titik: $d = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}$ | Titik tengah: $\left(\frac{x_1 + x_2}{2}, \frac{y_1 + y_2}{2}\right)$.
    * Jarak titik $(x_0, y_0)$ ke garis $ax + by + c = 0$: $d = \frac{|ax_0 + by_0 + c|}{\sqrt{a^2 + b^2}}$.
  * **Shortcut Garis Potong Sumbu:** Jika garis memotong sumbu-$X$ di $(a, 0)$ dan sumbu-$Y$ di $(0, b)$ (dengan $a, b \ne 0$), langsung tulis:
    $$bx + ay = ab$$
  * **Shortcut Garis Sejajar & Tegak Lurus (10 Detik):**
    * Sejajar $ax + by = c$ melalui $(x_1, y_1)$: langsung tulis $ax + by = ax_1 + by_1$.
    * Tegak lurus $ax + by = c$ melalui $(x_1, y_1)$: tukar koefisien dan ubah satu tanda menjadi $bx - ay = bx_1 - ay_1$.

---

## 3. Benchmark Pola Soal Asli (Kalibrasi Level Setara UTBK)

Gunakan 4 pola autentik berikut sebagai acuan bobot, visualisasi, dan ketajaman logika saat menghasilkan soal level **Setara UTBK**:

1. **Pola Konfigurasi Geometri Ganda — Kecukupan Data *(Acuan: Soal Akurasi Terendah PK UTBK 2025 & Simulasi BPPP)***
   * *Stimulus:* Diberikan segitiga atau segiempat dengan informasi sebagian panjang sisi/sudut, lalu ditanyakan apakah suatu sudut $< 80^\circ$ atau apakah luas bangun dapat ditentukan secara tunggal.
   * *Esensi:* Menguji kesadaran peserta bahwa tanpa pengunci sudut apit atau orientasi titik, bangun dapat membentuk dua konfigurasi berbeda (misal sudut lancip $< 80^\circ$ sekaligus sudut siku-siku $90^\circ$).
2. **Pola Segitiga Sama Sisi & Rasio Luas — PG / Isian Singkat *(Acuan: Paket PK UTBK 2025 — Kategori Sulit)***
   * *Stimulus:* Segitiga sama sisi (atau belah ketupat yang tersusun dari dua segitiga sama sisi) dengan titik pembagi pada sisi-sisinya, menanyakan luas daerah arsir, perbandingan luas dua bangun, atau panjang ruas garis di dalamnya.
   * *Esensi:* Menguji kombinasi rumus $L = \frac{s^2\sqrt{3}}{4}$, sifat kesebangunan ($k^2$), dan rasio luas segitiga sama tinggi tanpa perlu menghitung koordinat rumit.
3. **Pola Bangun Ruang & Penskalaan — Perbandingan $P$ dan $Q$ / Pernyataan (1)–(4) *(Acuan: Kompilasi PK SNBT)***
   * *Stimulus:* Balok atau tabung yang sebagian ukurannya diketahui atau diubah skalanya (misal tinggi tetap, jari-jari berubah; atau luas dinding balok diketahui lalu dibandingkan dengan kuantitas $Q$).
   * *Esensi:* Menguji ketelitian membedakan luas permukaan penuh vs. luas dinding/selimut serta efisiensi perbandingan skala $a^2 b$.
4. **Pola Geometri Koordinat — Gradien & Posisi Kuadran *(Acuan: UTBK 2025 Hari 1 & Kompilasi SNBT)***
   * *Stimulus:* Garis $m$ melalui dua titik (atau tegak lurus terhadap garis lain), lalu diuji dengan 4 pernyataan `(1)–(4)` terkait gradien, titik potong sumbu, titik yang dilalui, dan kuadran yang dilewati.
   * *Esensi:* Menguji kecepatan menyusun persamaan garis dengan shortcut $bx - ay = bx_1 - ay_1$ dan melakukan uji substitusi titik secara kilat.

---

## 4. Panduan Generator Soal & Kalibrasi Kesulitan

### A. Matriks Konstruksi Soal per Level

| Level Kesulitan | Aturan Pembuatan Soal Geometri & Pengukuran | Format Rekomendasi |
| :--- | :--- | :--- |
| **Lebih Mudah** (*Dasar / Pemanasan*) | 1 konsep murni (misal hitung sudut garis sejajar, Pythagoras 1 tahap dengan tripel bulat, luas belah ketupat/tabung langsung, atau gradien dari 2 titik), konfigurasi tunggal tanpa ambiguitas. | Pilihan Ganda (A–E) atau Isian Singkat 1 tahap. |
| **Setara UTBK** (*Default*) | Meniru 4 pola benchmark di atas: menggabungkan 2 sifat geometri (misal kesebangunan + luas segitiga sama sisi, sudut garis sejajar + sudut luar segitiga, atau gradien tegak lurus + evaluasi 4 pernyataan). Target selesai $\le 60$ detik dengan shortcut. | Semua 6 format PK: Kecukupan Data, Pernyataan (1)–(4), $P$ vs $Q$, Tabel B/S, PG A–E, Isian Singkat. |
| **Lebih Susah** (*HOTS / Tantangan*) | Memuat konfigurasi geometris tak tunggal (titik bisa di dalam/luar segmen, segitiga lancip vs. tumpul), rasio luas bertingkat antar 3 bangun, atau integrasi geometri koordinat dengan fungsi kuadrat/pertidaksamaan jarak. | Kecukupan Data (1) & (2), Perbandingan $P$ vs $Q$ berbasis batas ketaksamaan segitiga, Tabel B/S 3–4 baris, atau Isian Singkat multi-tahap. |

### B. Daftar Pengecoh Realistis (Wajib Dipakai pada PG & Tabel B/S)
* Memakai rasio panjang $k$ sebagai rasio luas (lupa dikuadratkan menjadi $k^2$).
* Memasukkan alas dan tutup pada perhitungan luas dinding/selimut, atau lupa menambahkan panjang diameter pada keliling setengah lingkaran.
* Salah tanda gradien tegak lurus ($m_2 = \frac{1}{m_1}$ tanpa tanda minus, atau $m_2 = -m_1$ tanpa dibalik).
* Menganggap data pada soal Kecukupan Data "cukup" padahal konfigurasi geometri masih memungkinkan dua posisi titik/sudut berbeda.

### C. Checklist Validasi Sebelum Mengirim Soal ke Pengguna
1. **Validitas Geometris:** Pastikan setiap panjang sisi segitiga yang dibuat benar-benar memenuhi ketaksamaan segitiga ($|a - b| < c < a + b$) dan setiap sudut dalam bangun datar konsisten (total sudut segitiga $= 180^\circ$, segi empat $= 360^\circ$).
2. **Kejelasan Deskripsi Visual (Teks-Only):** Karena soal disajikan dalam teks, tuliskan relasi geometris secara eksplisit (misal titik $D$ terletak *pada segmen* $AB$, garis $k \parallel l$, $AC \perp BD$, dan nyatakan apakah gambar/konfigurasi bersifat tunggal atau umum).
3. **Verifikasi 2 Arah:** Hitung ulang kunci jawaban dengan cara manual **dan** shortcut (misal rasio luas via koordinat/angka konkret vs. hukum skala $k^2$).
4. **Kepatuhan Mode Output:** Ikuti aturan `SKILL.md` Bagian 3C (tahan kunci jawaban saat pengguna ingin latihan dulu; sertakan Identifikasi, Langkah, Shortcut/Jebakan, dan Jawaban Akhir saat membahas).