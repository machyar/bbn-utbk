# Referensi Submateri: Pengukuran & Geometri (PM UTBK-SNBT)

File ini memandu penyusunan materi ajar dan pembuatan soal latihan untuk domain **Pengukuran dan Geometri** pada subtes **Penalaran Matematika (PM)** UTBK-SNBT.

---

## 1. Peta Subtopik & Aturan Batas

### Cakupan Subtopik Operasional
1. **Konversi Satuan & Skala Peta / Denah**
2. **Keliling, Luas Bangun Datar, & Daerah Gabungan Kontekstual**
3. **Volume, Luas Permukaan Bangun Ruang, & Kapasitas Wadah**
4. **Kesebangunan & Rasio Dimensi (Panjang, Luas, Volume)**
5. **Koordinat Petak/Kartesius, Pythagoras, & Trigonometri Dasar**

### Batas Disiplin
- **Jangan buat soal geometri abstrak ala Pengetahuan Kuantitatif (PK):** Hindari pembuktian sudut abstrak tanpa konteks fisik, sifat garis singgung lingkaran murni, transformasi matriks, tipe $P$ vs $Q$, atau Kecukupan Data (1) & (2). Seluruh bangun di PM wajib melekat pada objek nyata (denah ruangan, taman bermain, tangki/bak air, tiang lampu, bianglala, atau peta jalan).
- **Hindari Geometri & Trigonometri Peminatan Lanjut:** Jangan gunakan identitas trigonometri rumit (sudut rangkap, jumlah-selisih sinus/kosinus) atau dimensi tiga vektor/sudut antarbidang. Di PM, trigonometri terbatas pada rasio segitiga siku-siku ($\sin, \cos, \tan$), sudut istimewa, serta aturan sinus/kosinus dasar bila konteksnya menuntut.
- **Batas dengan Domain PM Lainnya:**
  - Jika fokus soal adalah laju pengisian/kebocoran tangki dalam liter/menit tanpa perhitungan rumus volume bangun ruang, rutekan ke `references/aljabar.md`.
  - Jika soal mengaitkan luas denah/dinding dengan anggaran biaya material, diskon, atau jumlah kaleng cat minimal (*ceiling*), konsep bangunnya tetap di sini sambil menarik aturan pembulatan/biaya dari `references/aljabar.md`.
  - Jika soal hanya membandingkan harga per satuan berat/volume kemasan tanpa struktur geometri, rutekan ke `references/bilangan.md`.

---

## 2. Panduan Penyusunan Materi per Subtopik

Saat pengguna meminta penjelasan materi pada salah satu subtopik di bawah, sajikan output menggunakan 3 komponen wajib dari `SKILL.md`: **Fokus Materi**, **Penjelasan Materi**, dan **Rumus / Shortcut & Cara Cepat**.

---

### Subtopik 1: Konversi Satuan & Skala Peta / Denah

- **Fokus Materi**
  - Konversi satuan pokok (panjang, waktu) dan satuan turunan (luas $\text{cm}^2 \leftrightarrow \text{m}^2$, volume $\text{cm}^3 \leftrightarrow \text{ml} \leftrightarrow \text{liter} \leftrightarrow \text{m}^3$), serta perhitungan ukuran sebenarnya dari denah/peta berskala (misal skala $1:100$).
  - Keterampilan inti: menyamakan seluruh satuan di langkah paling awal dan menyesuaikan pangkat faktor skala terhadap dimensi besaran (1D, 2D, atau 3D).

- **Penjelasan Materi**
  - Skala $1:k$ berarti $1$ satuan panjang pada denah mewakili $k$ satuan panjang sebenarnya. Aturan ini hanya berlaku linear untuk **panjang dan keliling**.
  - Saat menghitung **luas** dari denah, kedua dimensi (panjang dan lebar) ikut membesar $k$ kali, sehingga luas sebenarnya membesar sebesar $k^2$ kali. Demikian pula untuk **volume** maket/miniatur yang membesar $k^3$ kali.
  - **Jebakan Khas UTBK:**
    1. Lupa menguadratkan skala saat mencari luas (mengalikan luas denah langsung dengan $100$ pada skala $1:100$, padahal seharusnya dikali $100^2 = 10.000$).
    2. Salah tangga konversi kuadrat/kubik (mengira $1\text{ m}^2 = 100\text{ cm}^2$ atau $1\text{ m}^3 = 100\text{ liter}$, padahal $1\text{ m}^2 = 10.000\text{ cm}^2$ dan $1\text{ m}^3 = 1.000\text{ liter}$).
    3. Langsung menjumlahkan atau membagi besaran beda satuan (misal liter dicampur mililiter, atau sentimeter dicampur meter) sebelum menyamakannya.

- **Rumus / Shortcut & Cara Cepat**
  - **Konversi Volume & Luas Wajib Hafal:**
    - $1\text{ liter} = 1\text{ dm}^3 = 1.000\text{ ml} = 1.000\text{ cm}^3\text{ (cc)}$
    - $1\text{ m}^3 = 1.000\text{ liter} = 10^6\text{ cm}^3$
    - $1\text{ m}^2 = 10.000\text{ cm}^2$, dan $1\text{ hektare (ha)} = 10.000\text{ m}^2$
  - **Shortcut Skala Denah ($1:k$):**
    - Panjang/Keliling: $P_{\text{asli}} = P_{\text{denah}} \times k$
    - Luas: $L_{\text{asli}} = L_{\text{denah}} \times k^2$
    - Volume Maket: $V_{\text{asli}} = V_{\text{maket}} \times k^3$
  - **Shortcut Anti-Salah Skala $1:100$ (Paling Sering Keluar):** Pada denah berskala $1:100$, setiap **$1\text{ cm}$ di denah langsung sama dengan $1\text{ m}$ sebenarnya**, sehingga **$1\text{ cm}^2$ di denah langsung sama dengan $1\text{ m}^2$ sebenarnya** tanpa perlu repot mengalikan $10.000$ lalu membagi $10.000$ lagi!

---

### Subtopik 2: Keliling, Luas Bangun Datar, & Daerah Gabungan Kontekstual

- **Fokus Materi**
  - Menghitung keliling (kebutuhan pagar, lampu tepi, lintasan lari) dan luas daerah (pemasangan keramik/karpet, luas taman berlubang/jalan setapak, juring/tembereng area semprot air) pada bangun datar tunggal maupun gabungan.
  - Keterampilan inti: membedah bangun tak beraturan dengan metode **penjumlahan potongan** atau **pengurangan area luar minus lubang**, serta jeli membedakan sisi tepi luar vs garis batas dalam saat menghitung keliling.

- **Penjelasan Materi**
  - **Keliling** hanya menjumlahkan panjang **sisi terluar** yang mengelilingi bangun (garis pemisah di bagian dalam gabungan dua bangun tidak ikut dihitung). Untuk soal pagar dengan pintu/gerbang terbuka, kurangkan lebar pintu dari keliling total.
  - Untuk area berbingkai atau jalan setapak selebar $w$ yang mengelilingi taman berukuran $p \times l$, ukuran persegi panjang luar bertambah **$2w$** di panjang dan **$2w$** di lebar (kanan-kiri dan atas-bawah).
  - **Jebakan Khas UTBK:**
    1. Ikut menjumlahkan garis sambungan dalam saat menghitung keliling bangun gabungan (misal persegi panjang ditempel setengah lingkaran: diameter di bagian dalam tidak boleh ikut dihitung sebagai pagar).
    2. Hanya menambah $+w$ (bukan $+2w$) pada dimensi luar taman yang dikelilingi jalan setapak selebar $w$ di keempat sisinya.
    3. Menggunakan jari-jari $r$ saat soal memberi diameter $d$, atau lupa membagi $2$ pada luas segitiga/setengah lingkaran.

- **Rumus / Shortcut & Cara Cepat**
  - **Rumus Baku Utama:**
    - Trapesium: $L = \frac{a + b}{2} \times t$
    - Lingkaran & Juring ($\theta^\circ$): $K = 2\pi r = \pi d$, $L = \pi r^2$, $L_{\text{juring}} = \frac{\theta}{360^\circ}\pi r^2$, $\text{Busur} = \frac{\theta}{360^\circ}(2\pi r)$
  - **Shortcut Bingkai / Jalan Setapak Selebar $w$:**
    - Jika jalan selebar $w$ berada **di luar** persegi panjang $p \times l$: $L_{\text{jalan}} = (p + 2w)(l + 2w) - pl = 2w(p + l + 2w)$
    - Jika jalan selebar $w$ berbentuk cincin lingkaran (jari-jari luar $R$, dalam $r$):
      $$L_{\text{cincin}} = \pi(R^2 - r^2) = \pi(R - r)(R + r)$$
      *(Gunakan selisih kuadrat $(R-r)(R+r)$ agar tidak perlu menguadratkan angka besar!)*
  - **Shortcut Jumlah Tiang/Lampu di Tepi:**
    - Lintasan **tertutup** (sekeliling taman/lingkaran): $\text{Jumlah Tiang} = \frac{\text{Keliling}}{\text{Jarak}}$
    - Lintasan **terbuka** (sepanjang satu sisi jalan lurus): $\text{Jumlah Tiang} = \frac{\text{Panjang}}{\text{Jarak}} + 1$

---

### Subtopik 3: Volume, Luas Permukaan Bangun Ruang, & Kapasitas Wadah

- **Fokus Materi**
  - Menghitung kapasitas wadah (bak mandi, tangki silinder, tenda prisma, kemasan kerucut/limas), luas permukaan pengecatan/pembungkus, serta perpindahan tinggi air saat benda padat dicelupkan atau dipindahkan antarwadah.
  - Keterampilan inti: mengidentifikasi sisi mana saja yang **benar-benar ada/dicat** (misal ruangan tanpa lantai/plafon, akuarium tanpa tutup, tenda tanpa alas) serta prinsip kekekalan volume.

- **Penjelasan Materi**
  - Semua bangun ruang bertutup seragam (**prisma**, termasuk kubus, balok, dan tabung) memiliki pola volume seragam: $V = L_{\text{alas}} \times t$. Semua bangun ruang meruncing (**limas** dan **kerucut**) memiliki pola volume: $V = \frac{1}{3} \times L_{\text{alas}} \times t$.
  - Pada soal pengecatan dinding ruang, luas yang dicat adalah luas selimut samping ($K_{\text{alas}} \times t$) dikurangi luas pintu dan jendela — **bukan** luas permukaan balok utuh $2(pl + pt + lt)$.
  - **Jebakan Khas UTBK:**
    1. Memakai rumus luas permukaan penuh pada wadah tanpa tutup, tenda tanpa alas, atau pengecatan dinding ruangan (sehingga lantai dan atap ikut terhitung).
    2. Tertukar antara **tinggi kerucut/limas** ($t$) dan **garis pelukis / tinggi sisi tegak** ($s$) saat menghitung volume vs luas selimut.
    3. Lupa prinsip kekekalan volume saat menuang cairan dari satu wadah ke wadah lain atau saat memasukkan bola/kubus ke dalam tabung berisi air.

- **Rumus / Shortcut & Cara Cepat**
  - **Rumus Pola Cepat Bangun Ruang:**
    - Prisma / Tabung: $V = L_{\text{alas}} \cdot t$, $L_{\text{selimut}} = K_{\text{alas}} \cdot t$
    - Limas / Kerucut: $V = \frac{1}{3} L_{\text{alas}} \cdot t$; Khusus Kerucut: $L_{\text{selimut}} = \pi r s$ dengan $s = \sqrt{r^2 + t^2}$
    - Bola: $V = \frac{4}{3}\pi r^3$, $L_{\text{permukaan}} = 4\pi r^2$
  - **Shortcut Kenaikan Tinggi Air Saat Benda Dicelupkan Penuh:**
    $$\Delta h = \frac{V_{\text{benda}}}{L_{\text{alas wadah}}}$$
    *(Tidak perlu menghitung volume air awal maupun volume air akhir!)*
  - **Shortcut Pemindahan Cairan Antar Tabung:** Karena $\pi$ saling coret di kedua ruas:
    $$r_1^2 h_1 = r_2^2 h_2 \implies h_2 = h_1 \left(\frac{r_1}{r_2}\right)^2$$

---

### Subtopik 4: Kesebangunan & Rasio Dimensi (Panjang, Luas, Volume)

- **Fokus Materi**
  - Perbandingan tinggi, panjang bayangan benda oleh sinar matahari atau lampu/bianglala, ukuran foto berbingkai sebangun, serta perbandingan tinggi dan volume cairan dalam wadah berbentuk kerucut atau limas terbalik.
  - Keterampilan inti: memanfaatkan rasio dimensi ($k$, $k^2$, $k^3$) secara langsung tanpa mencari jari-jari, sudut, atau nilai $\pi$.

- **Penjelasan Materi**
  - Dua bangun yang sebangun memiliki bentuk identik (sudut bersesuaian sama besar dan sisi bersesuaian sebanding dengan rasio $k$).
  - Pada wadah berbentuk **kerucut atau limas terbalik**, bentuk cairan di dalamnya selalu sebangun dengan keseluruhan wadah (atau dengan kondisi cairan sebelum/sesudah ditambah). Oleh karena itu, perbandingan volumenya sama dengan **pangkat tiga** dari perbandingan ketinggiannya, bukan berbanding lurus.
  - **Jebakan Khas UTBK:**
    1. Mengira tinggi air di kerucut/limas berbanding lurus dengan volumenya (misal volume $1.000\text{ ml}$ vs $1.331\text{ ml}$ lalu keliru menjawab rasio tinggi $1.000 : 1.331$, padahal harus diakarpangkat-tigakan menjadi $10 : 11$).
    2. Salah menyusun perbandingan pada segitiga bersarang (soal bayangan lampu): membandingkan $\frac{h_{\text{tiang}}}{h_{\text{lampu}}} = \frac{b}{d}$ alih-alih $\frac{b}{b + d}$ (lupa menjumlahkan alas segitiga besar).
    3. Mencari nilai $r_1, r_2$, dan mengalikan $\pi$ secara manual pada soal rasio kerucut sehingga membuang waktu lebih dari 2 menit.

- **Rumus / Shortcut & Cara Cepat**
  - **Shortcut Rasio Dimensi Kesebangunan (Sangat Sering Keluar di UTBK):**
    - Jika dua bangun sebangun memiliki rasio dimensi panjang/tinggi $\frac{h_1}{h_2} = k$, maka:
      - Rasio Panjang / Keliling $= k$
      - Rasio Luas $= k^2$
      - Rasio Volume $= k^3 \iff \frac{h_1}{h_2} = \sqrt[3]{\frac{V_1}{V_2}}$
    - **Hafalan Pangkat Tiga Cepat:** $2^3=8$, $3^3=27$, $4^3=64$, $5^3=125$, $6^3=216$, $7^3=343$, $8^3=512$, $9^3=729$, $10^3=1.000$, $11^3=1.331$, $12^3=1.728$.
  - **Shortcut Panjang Bayangan oleh Sumber Cahaya Tinggi (Lampu Jalan / Bianglala):**
    - Jika lampu di ketinggian $H$, tiang/orang setinggi $h$ ($H > h$), dan jarak mendatar tiang ke titik tepat di bawah lampu adalah $d$, maka panjang bayangan $b$ memenuhi:
      $$\frac{h}{H} = \frac{b}{b + d} \iff b = \frac{h \cdot d}{H - h}$$
  - **Shortcut Bayangan Sinar Matahari (Sinar Sejajar):** Langsung pakai perbandingan senilai $\frac{h_1}{b_1} = \frac{h_2}{b_2}$.

---

### Subtopik 5: Koordinat Petak/Kartesius, Pythagoras, & Trigonometri Dasar

- **Fokus Materi**
  - Menentukan jarak tempuh terpendek (garis lurus vs lintasan petak/blok jalan) pada peta koordinat, panjang tangga/kawat penopang, posisi titik pada roda/bianglala, serta estimasi tinggi bangunan atau jarak pandang lewat sudut elevasi/depresi.
  - Keterampilan inti: membedakan jarak lurus (Euclidean/Pythagoras) vs jarak jalur petak (Manhattan), mengenali Triple Pythagoras secara instan, dan menggambar sketsa segitiga siku-siku dari narasi sudut elevasi.

- **Penjelasan Materi**
  - **Sudut elevasi** diukur ke atas dari garis mendatar sejajar mata pengamat (jangan lupa menambahkan **tinggi pengamat** jika mata tidak berada di permukaan tanah!). **Sudut depresi** diukur ke bawah dari garis mendatar di ketinggian puncak.
  - Pada peta petak/kota, perhatikan aturan pergerakan: jika kendaraan hanya boleh mengikuti jalan vertikal-horizontal, jaraknya adalah jumlah selisih absis dan ordinat; jika menarik garis lurus (kabel, drone, jarak udara), gunakan Pythagoras.
  - **Jebakan Khas UTBK:**
    1. Lupa menambahkan **tinggi mata pengamat** ($t_{\text{pengamat}}$) pada hasil perhitungan tinggi gedung dengan sudut elevasi.
    2. Keliru meletakkan sudut depresi (menaruhnya di antara dinding vertikal dan garis pandang, padahal sudut depresi selalu terhadap **garis horizontal**).
    3. Menghitung kuadrat angka besar untuk mencari sisi miring padahal angkanya adalah kelipatan sederhana dari Triple Pythagoras dasar (misal $15, 36 \to$ kelipatan $3$ dari $5, 12, 13 \implies 39$).

- **Rumus / Shortcut & Cara Cepat**
  - **Jarak pada Peta Koordinat dari $(x_1, y_1)$ ke $(x_2, y_2)$:**
    - Jarak Lurus (Udara / Kabel): $d_{\text{lurus}} = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}$
    - Jarak Petak (Blok Jalan Vertikal-Horizontal): $d_{\text{petak}} = |x_2 - x_1| + |y_2 - y_1|$
  - **Triple Pythagoras Wajib Hafal (Beserta Kelipatannya):**
    - $(3, 4, 5)$, $(5, 12, 13)$, $(7, 24, 25)$, $(8, 15, 17)$, $(9, 40, 41)$
  - **Shortcut Rasio Segitiga Sudut Istimewa (Tanpa Hafal Tabel $\sin/\cos/\tan$):**
    - Segitiga $45^\circ - 45^\circ - 90^\circ$: sisi $= 1 : 1 : \sqrt{2}$ (tinggi $=$ jarak mendatar)
    - Segitiga $30^\circ - 60^\circ - 90^\circ$: sisi di depan $(30^\circ, 60^\circ, 90^\circ) = 1 : \sqrt{3} : 2$
  - **Shortcut Ketinggian Kabin Bianglala:** Jika pusat roda di ketinggian $y_0$ dengan jari-jari $R$ dan sudut putar $\theta$ dari garis mendatar (kanan), maka ketinggian kabin adalah $h = y_0 + R\sin\theta$ (puncak tertinggi $y_0 + R$, terendah $y_0 - R$).

---

## 3. Benchmark Pola Soal Asli (Kalibrasi Level Setara UTBK)

Gunakan 4 pola acuan berikut sebagai patokan kepadatan cerita, ketajaman logika, dan ragam format saat menghasilkan soal level **Setara UTBK**:

1. **Pola Konversi Satuan & Kesebangunan Volume — Pilihan Ganda / Isian Singkat *(Acuan: Bank Soal UTBK-SNBT 2025 DetikEdu)***
   - *Stimulus:* Bak penampungan air berbentuk kerucut terbalik berisi 1 liter air, lalu ditambahkan 331 ml air. Ditanyakan perbandingan ketinggian air mula-mula dan setelah ditambah ($V_1 = 1.000\text{ ml}$, $V_2 = 1.331\text{ ml} \implies \frac{h_1}{h_2} = \sqrt[3]{\frac{1.000}{1.331}} = \frac{10}{11}$).
   - *Esensi:* Menguji penyamaan satuan liter $\to$ ml di langkah awal dan pemahaman rasio dimensi volume $k^3$ vs tinggi $k$.
2. **Pola Denah Berskala & Estimasi Biaya Material — Pilihan Ganda / Benar-Salah *(Acuan: Bank Soal PM Ruangguru)***
   - *Stimulus:* Denah ruangan atau rumah berskala $1:100$ dengan beberapa kamar berbentuk persegi panjang/trapesium; sebagian ruangan akan dipasang karpet atau keramik dengan harga per $\text{m}^2$ tertentu. Ditanyakan total biaya pemasangan atau evaluasi Benar/Salah beberapa pernyataan luas dan biaya.
   - *Esensi:* Menguji pengubahan dimensi denah ke ukuran asli (termasuk kuadrat skala $k^2$), penyaringan ruangan mana saja yang dipasang material, dan pembulatan kebutuhan kemasan (*ceiling*).
3. **Pola Bangun Gabungan & Keliling/Luas Area — Pilihan Ganda / Isian Singkat *(Acuan: Bank Soal UTBK-SNBT 2025 DetikEdu)***
   - *Stimulus:* Area taman bermain atau dinding bangunan berbentuk gabungan bangun datar (atau persegi panjang yang sebagian area/pintunya tidak dicat/dipagar). Ditanyakan luas pengecatan, jumlah kaleng cat minimal, atau keliling pagar terluar.
   - *Esensi:* Menguji ketelitian mengurangkan area berlubang (pintu/jendela/kolam) serta tidak menghitung garis batas dalam pada keliling gabungan.
4. **Pola Kesebangunan Bayangan / Trigonometri Bianglala — Pilihan Ganda *(Acuan: Simulasi & Kompilasi Soal PM Defantri)***
   - *Stimulus:* Lampu pada wahana bianglala (atau lampu jalan) pada ketinggian tertentu menyinari sebuah tiang vertikal di jarak mendatar tertentu, atau pengamat melihat puncak menara dengan sudut elevasi $30^\circ$/$45^\circ$/$60^\circ$. Ditanyakan panjang bayangan tiang atau tinggi bangunan sebenarnya.
   - *Esensi:* Menguji translasi narasi visual ke sketsa segitiga siku-siku sebangun, pemakaian $b = \frac{hd}{H-h}$, atau rasio sudut istimewa plus tinggi pengamat.

---

## 4. Panduan Generator Soal & Kalibrasi Kesulitan

### A. Matriks Konstruksi Soal per Level

| Level Kesulitan | Aturan Pembuatan Soal Pengukuran & Geometri (PM) | Format Rekomendasi |
| :--- | :--- | :--- |
| **Lebih Mudah** (*Dasar / Pemanasan*) | 1 bangun datar/ruang tunggal (balok, tabung, persegi panjang, lingkaran), satuan sudah seragam, tanpa lubang atau konversi berlapis, atau Triple Pythagoras dasar langsung. | Pilihan Ganda (A–E) atau Isian Singkat 1 tahap. |
| **Setara UTBK** (*Default*) | Meniru 4 pola benchmark di atas: narasi visual jelas (3–5 kalimat, dapat disertai deskripsi denah/sketsa terstruktur), 2–3 langkah penalaran, memuat tepat 1 jebakan klasik (konversi liter-ml / cm-m, kuadrat skala $k^2$, pangkat tiga kesebangunan $k^3$, garis dalam keliling, atau tinggi pengamat). Target selesai $\le 120$ detik. | Semua 3 format resmi PM SNPMB: Pilihan Ganda (A–E), Pilihan Ganda Majemuk Kompleks (Benar/Salah 3–4 baris), dan Isian Singkat. |
| **Lebih Susah** (*HOTS / Tantangan*) | Integrasi 2+ subtopik (misal denah berskala + area berlubang + pembulatan *ceiling* kaleng cat/dus keramik + diskon material; atau bianglala berputar dengan sudut istimewa + panjang bayangan tiang; atau pemindahan air kerucut terbalik ke tabung yang juga dicelupi bola). | Tabel Benar/Salah (4 pernyataan saling menguji aspek berbeda), Pilihan Ganda (A–E) multi-tahap, atau Isian Singkat eksak. |

### B. Daftar Pengecoh Realistis (Wajib Dipakai pada PG & Tabel B/S)
- **Pengecoh Rasio Linear pada Volume/Luas:** Menggunakan rasio langsung $\frac{V_1}{V_2}$ (seperti $1.000 : 1.331$) atau $\sqrt{\frac{V_1}{V_2}}$ alih-alih akar pangkat tiga, serta mengalikan luas denah dengan $k$ alih-alih $k^2$.
- **Pengecoh Satuan Tidak Seragam:** Menjumlahkan $1 + 331 = 332$ tanpa mengubah liter ke mililiter, atau mencampur cm dan m pada rumus luas/volume.
- **Pengecoh Sisi Dalam / Area Berlubang:** Ikut menghitung garis sambungan dalam pada keliling gabungan, atau lupa mengurangi luas pintu/jendela pada pengecatan dinding, atau hanya menambah $+w$ bukan $+2w$ pada jalan setapak.
- **Pengecoh Sketsa Bayangan / Elevasi:** Memakai $\frac{h}{H} = \frac{b}{d}$ alih-alih $\frac{b}{b+d}$, lupa menambahkan tinggi pengamat pada sudut elevasi, atau menukar nilai $\tan 30^\circ$ dengan $\tan 60^\circ$.

### C. Checklist Validasi Sebelum Mengirim Soal ke Pengguna
1. **Verifikasi Kelayakan Geometri & Fisik:** Pastikan setiap bangun benar-benar eksis secara matematis (memenuhi ketaksamaan segitiga, jari-jari $<$ setengah lebar wadah, tinggi lampu $H >$ tinggi tiang $h$, volume benda celup tidak melebihi kapasitas kosong wadah kecuali soal memang menanyakan air tumpah).
2. **Kejelasan Deskripsi Visual (Tanpa Gambar):** Karena soal berbasis teks, tuliskan letak, orientasi, dan dimensi objek secara eksplisit dan tidak ambigu (misal sebutkan dengan jelas apakah jalan setapak berada di **dalam** atau di **luar** taman, apakah kerucut menghadap ke atas atau **terbalik**).
3. **Verifikasi Satuan & Angka Eksak:** Tetapkan nilai $\pi$ secara eksplisit jika diperlukan ($\pi = \frac{22}{7}$, $\pi = 3{,}14$, atau biarkan dalam simbol $\pi$). Khusus format **Isian Singkat**, pastikan hasil akhir berupa angka eksak rapi dan cantumkan satuan yang diminta di kalimat tanya.
4. **Verifikasi 2 Arah & Kepatuhan Mode Output:** Hitung ulang kunci dengan rumus penuh dan shortcut dimensi/rasio. Ikuti aturan `SKILL.md` (tahan kunci saat latihan; saat membahas, wajib mulai tahap **Merumuskan** dengan langkah penyamaan satuan, lanjut ke **Menggunakan** dan **Menafsirkan & Mengevaluasi** beserta shortcut/jebakan).