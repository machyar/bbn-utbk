# Referensi Submateri: Data & Ketidakpastian (PM UTBK-SNBT)

File ini memandu penyusunan materi ajar dan pembuatan soal latihan untuk domain **Data dan Ketidakpastian** pada subtes **Penalaran Matematika (PM)** UTBK-SNBT.

---

## 1. Peta Subtopik & Aturan Batas

### Cakupan Subtopik Operasional
1. **Penyajian Data, Interpretasi Grafik/Tabel, & Persentase Perubahan**
2. **Ukuran Pemusatan, Rata-Rata Gabungan, & Data Hilang/Terkoreksi**
3. **Klasifikasi Dua Kategori & Tabel Kontingensi $2 \times 2$**
4. **Kaidah Pencacahan (*Filling Slots*, Permutasi, & Kombinasi Kontekstual)**
5. **Peluang Kejadian Tunggal, Majemuk, & Frekuensi Harapan**

### Batas Disiplin
- **Jangan buat soal statistika/peluang abstrak ala Pengetahuan Kuantitatif (PK):** Hindari pertanyaan tanpa konteks tentang himpunan bilangan abstrak $\{x_1, x_2, \dots, x_n\}$ dengan manipulasi simpangan baku/variansi simbolik, tipe perbandingan $P$ vs $Q$, atau Kecukupan Data (1) & (2). Seluruh data dan kejadian di PM wajib melekat pada skenario dunia nyata (kependudukan, stok usaha, pengunjung fasilitas publik, survei, atau pemilihan pengurus).
- **Jangan campurkan dengan Penalaran Kuantitatif (PU):** Pembacaan tabel/grafik tunggal yang hanya meminta nilai terbesar/terkecil atau selisih langsung 1 langkah masuk ranah `penalaran-umum`. Di PM, interpretasi data harus menuntut penalaran multi-langkah (misal menguji 3–4 pernyataan Benar/Salah yang memadukan rata-rata, persentase kenaikan, dan evaluasi tren).
- **Hindari Statistika Inferensial / Distribusi Lanjut:** Tidak mengujikan distribusi normal ($z$-score), binomial formal berparameter besar, atau regresi linear. Ukuran penyebaran cukup terbatas pada jangkauan (*range*) dan dampak perubahan data terhadap rata-rata/median.
- **Soal Lintas Domain PM:**
  - Jika soal memuat persentase pertumbuhan bertingkat ($M_t = M_0(1 \pm r)^t$) tanpa tabel data historis, rutekan ke `references/aljabar.md`.
  - Jika soal mengaitkan peluang geometris dengan perbandingan luas daerah/target, tarik rumus luasnya dari `references/pengukuran-geometri.md`.
  - Jika soal mengaitkan pembacaan tabel berskala besar (*dalam ribuan/jutaan*) dengan notasi ilmiah atau perbandingan *unit price*, tarik aturan skalanya dari `references/bilangan.md`.

---

## 2. Panduan Penyusunan Materi per Subtopik

Saat pengguna meminta penjelasan materi pada salah satu subtopik di bawah, sajikan output menggunakan 3 komponen wajib dari `SKILL.md`: **Fokus Materi**, **Penjelasan Materi**, dan **Rumus / Shortcut & Cara Cepat**.

---

### Subtopik 1: Penyajian Data, Interpretasi Grafik/Tabel, & Persentase Perubahan

- **Fokus Materi**
  - Membaca dan membandingkan data dari tabel, grafik batang, grafik garis, dan diagram lingkaran; menghitung persentase kenaikan/penurunan antarperiode; serta membedakan grafik **nilai absolut** vs grafik **laju pertumbuhan (%)**.
  - Keterampilan inti: pemindaian struktur grafik secara sistematis dan menjaga ketepatan basis pembanding (penyebut) saat menghitung perubahan persentase.

- **Penjelasan Materi**
  - Setiap perbandingan perubahan persentase ("naik ...% dibanding tahun/hari X") wajib menggunakan **nilai awal pembanding (X)** sebagai penyebut, bukan nilai akhir atau rata-rata keduanya.
  - Grafik **persentase pertumbuhan** menunjukkan seberapa cepat nilai bertambah dari periode sebelumnya. Jika kurva persentase pertumbuhan turun dari $+150\%$ menjadi $+50\%$, angka absolutnya **tetap naik** (tidak merugi/turun), hanya laju peningkatannya yang melambat. Nilai absolut baru benar-benar turun apabila persentase pertumbuhannya bernilai **negatif ($< 0\%$)**.
  - **Jebakan Khas UTBK:**
    1. Salah penyebut persentase kenaikan: menghitung kenaikan dari 35 ke 60 sebagai $\frac{25}{60} \approx 41{,}67\%$ alih-alih $\frac{25}{35} \approx 71{,}43\%$.
    2. Terjebak **ilusi tren grafik**: menyimpulkan penjualan/populasi menurun saat melihat garis grafik *persentase pertumbuhan* melandai turun (padahal masih di atas $0\%$).
    3. Salah membaca selisih **persen** vs **poin persentase** (kenaikan dari $20\%$ ke $30\%$ adalah naik $10$ poin persentase, tetapi secara relatif naik $\frac{10}{20} = 50\%$).

- **Rumus / Shortcut & Cara Cepat**
  - **Persentase Perubahan (Kenaikan / Penurunan):**
    $$\%\Delta = \frac{\text{Nilai Akhir} - \text{Nilai Awal}}{\text{Nilai Awal}} \times 100\%$$
  - **Konversi Diagram Lingkaran:**
    $$\text{Nilai Kategori} = \frac{\theta^\circ}{360^\circ} \times \text{Total} = \frac{p\%}{100\%} \times \text{Total}$$
  - **Shortcut Pindai Grafik 4 Langkah (Anti Salah Baca):**
    - Sebelum menyentuh angka, pindai berurutan dalam 10 detik: **(1) Judul Grafik $\to$ (2) Label Sumbu X & Y $\to$ (3) Satuan/Skala (ribuan, jutaan, atau %) $\to$ (4) Arah Tren**.
  - **Shortcut Uji Cepat "Naik Lebih dari $k\%$":** Tidak perlu membagi sampai desimal! Untuk mengecek apakah $A$ ke $B$ naik lebih dari $70\%$, cukup cek apakah $B > 1{,}7 \times A$ (contoh: $1{,}7 \times 35 = 59{,}5$; karena $60 > 59{,}5$, langsung pasti **Benar** dalam 5 detik).

---

### Subtopik 2: Ukuran Pemusatan, Rata-Rata Gabungan, & Data Hilang/Terkoreksi

- **Fokus Materi**
  - Menentukan rata-rata (*mean*), median, dan modus dari data tunggal maupun tabel frekuensi; menghitung rata-rata gabungan dua kelompok; serta melacak dampak penambahan, penghapusan, atau koreksi nilai data terhadap rata-rata dan median.
  - Keterampilan inti: menggunakan keseimbangan selisih (*deviasi*) terhadap rata-rata dan menjaga urutan data sebelum mengambil median.

- **Penjelasan Materi**
  - **Rata-rata (*mean*)** sensitif terhadap nilai ekstrem (pencilan) karena melibatkan seluruh data, sedangkan **median** hanya bergantung pada urutan posisi tengah data yang sudah diurutkan dari terkecil ke terbesar.
  - Jika satu nilai $x_{\text{lama}}$ dikoreksi menjadi $x_{\text{baru}}$ dalam kumpulan $n$ data, perubahan rata-ratanya langsung sebesar $\frac{x_{\text{baru}} - x_{\text{lama}}}{n}$ tanpa perlu menghitung ulang jumlah seluruh data.
  - **Jebakan Khas UTBK:**
    1. Mengambil angka tengah langsung dari urutan hari/tabel **tanpa mengurutkan besar nilainya terlebih dahulu** saat mencari median.
    2. Merata-ratakan dua rata-rata kelompok secara langsung ($\frac{\bar{x}_1 + \bar{x}_2}{2}$) padahal jumlah anggota kedua kelompok ($n_1$ dan $n_2$) berbeda.
    3. Lupa menyesuaikan penyebut jumlah data ($n + 1$ saat data ditambah, atau $n - 1$ saat data dikeluarkan) pada soal perubahan rata-rata.

- **Rumus / Shortcut & Cara Cepat**
  - **Rumus Baku Pemusatan:**
    - Rata-rata: $\bar{x} = \frac{\sum f_i x_i}{\sum f_i}$, dan Rata-rata Gabungan: $\bar{x}_{\text{gab}} = \frac{n_1 \bar{x}_1 + n_2 \bar{x}_2}{n_1 + n_2}$
    - Posisi Median ($n$ data terurut): data ke-$\frac{n+1}{2}$ (jika $n$ ganjil), atau rata-rata data ke-$\frac{n}{2}$ dan ke-$(\frac{n}{2} + 1)$ (jika $n$ genap).
  - **Shortcut Rasio Kelompok dari Rata-Rata Gabungan (*Alligation* / Jungkat-Jungkit):**
    - Jika kelompok 1 berata-rata $\bar{x}_1$, kelompok 2 berata-rata $\bar{x}_2$, dan rata-rata gabungannya $\bar{x}_{\text{gab}}$, perbandingan banyak anggotanya berbanding terbalik dengan jaraknya ke $\bar{x}_{\text{gab}}$:
      $$\frac{n_1}{n_2} = \frac{|\bar{x}_2 - \bar{x}_{\text{gab}}|}{|\bar{x}_1 - \bar{x}_{\text{gab}}|}$$
  - **Shortcut Rata-Rata Asumsi (*Shortcut Deviasi*):** Untuk angka besar (misal 40, 55, 35, 60, 50), pilih tebakan rata-rata bulat $\bar{x}_0 = 50$, jumlahkan selisihnya $(-10 + 5 - 15 + 10 + 0 = -10)$, lalu bagi $n = 5$: $\bar{x} = 50 + \frac{-10}{5} = 48$.

---

### Subtopik 3: Klasifikasi Dua Kategori & Tabel Kontingensi $2 \times 2$

- **Fokus Materi**
  - Memetakan populasi yang diklasifikasikan ke dalam dua pasang atribut saling lepas (misal: Pedaging/Petelur dan Merah/Putih; Lulus/Tidak Lulus dan Laki-laki/Perempuan) untuk mencari jumlah irisan subkategori atau peluang bersyaratnya.
  - Keterampilan inti: menyusun informasi verbal dan peluang pecahan menjadi grid terstruktur $2 \times 2$ tanpa tersesat dalam banyak variabel aljabar.

- **Penjelasan Materi**
  - Ketika satu populasi memiliki dua dimensi klasifikasi biner (A vs bukan-A, dan B vs bukan-B), seluruh populasi terpecah tepat menjadi 4 sel saling lepas yang jumlah seluruh baris dan kolomnya selalu kembali ke total populasi ($N$).
  - Peluang kejadian tunggal $P(A)$ dalam populasi berukuran $N$ langsung diterjemahkan menjadi jumlah marginal baris/kolom sebesar $n(A) = P(A) \times N$.
  - **Jebakan Khas UTBK:**
    1. Menyusun 4–5 persamaan linear dengan variabel $x, y, z, w$ dari narasi soal sehingga memakan waktu lama dan rawan salah tanda substitusi.
    2. Tertukar membaca peluang bersyarat *"diketahui ayam berwarna merah, peluang ia pedaging"* ($\frac{n(\text{Pedaging} \cap \text{Merah})}{n(\text{Merah})}$) dengan peluang irisan *"peluang terambil ayam pedaging sekaligus merah"* ($\frac{n(\text{Pedaging} \cap \text{Merah})}{N}$).
    3. Salah mengira dua kategori selalu saling bebas (mengalikan langsung $P(A) \times P(B)$) padahal di soal sudah diberikan angka irisan spesifik.

- **Rumus / Shortcut & Cara Cepat**
  - **Shortcut Wajib: Tabel Kontingensi $2 \times 2$ (Di Bawah 30 Detik):**
    1. Gambar tabel dengan 2 baris kategori pertama, 2 kolom kategori kedua, plus 1 baris & 1 kolom **Total**.
    2. Isi angka Total Populasi ($N$) di pojok kanan bawah.
    3. Konversi semua peluang/persentase marginal ke jumlah riil untuk mengisi tepi Total Baris dan Total Kolom.
    4. Masukkan 1 angka irisan yang diketahui di dalam sel, lalu lengkapi 3 sel lainnya cukup dengan pengurangan baris dan kolom!
  - **Rumus Cepat Peluang Bersyarat dari Tabel:** Begitu tabel terisi, untuk pertanyaan *"jika diketahui kondisi $B$, peluang $A$"*, cukup persempit semesta ke **Total Baris/Kolom $B$ saja** sebagai penyebut:
    $$P(A \mid B) = \frac{n(A \cap B)}{n(B)}$$

---

### Subtopik 4: Kaidah Pencacahan (*Filling Slots*, Permutasi, & Kombinasi Kontekstual)

- **Fokus Materi**
  - Menghitung banyaknya cara menyusun kode/PIN/plat, memilih pengurus inti organisasi (ketua-sekretaris-bendahara), membentuk tim/delegasi lomba, serta pengaturan tempat duduk dengan syarat posisi tertentu.
  - Keterampilan inti: membedakan secara cepat apakah **urutan diperhatikan** atau **tidak diperhatikan**, serta menerapkan syarat batas (*constraint*) sebelum mengisi posisi bebas.

- **Penjelasan Materi**
  - Gunakan **Aturan Perkalian** jika tahap-tahap kejadian berlangsung berurutan/bersamaan (*"dan"*), dan **Aturan Penjumlahan** jika kasus-kasus saling lepas sebagai alternatif pilihan (*"atau"*).
  - **Permutasi** digunakan saat menukar posisi dua objek menghasilkan susunan yang berbeda makna (misal A ketua & B wakil $\ne$ B ketua & A wakil). **Kombinasi** digunakan saat yang dilihat hanya keanggotaan kelompoknya tanpa membedakan jabatan/urutan (misal memilih 3 perwakilan dari 8 siswa).
  - **Jebakan Khas UTBK:**
    1. Tertukar memakai Permutasi saat soal sebenarnya meminta Kombinasi (atau sebaliknya).
    2. Lupa mengisi **kotak bersyarat khusus terlebih dahulu** (misal syarat "angka terakhir harus genap" atau "ketua harus perempuan") sebelum mengisi kotak bebas, sehingga hitungan di kotak terakhir tidak valid.
    3. Menghitung ganda (*double counting*) atau lupa mengurangi jumlah kandidat yang sudah terpakai pada syarat *"tidak boleh berulang"*.

- **Rumus / Shortcut & Cara Cepat**
  - **Pembeda Instan Pencacahan:**
    - Urutan/jabatan **berpengaruh** (PIN, juara 1-2-3, ketua-sekretaris, antrean) $\implies$ **Permutasi / *Filling Slots***: $P(n, r) = \frac{n!}{(n-r)!}$
    - Urutan **tidak berpengaruh** (tim, panitia umum, paket soal, jabat tangan) $\implies$ **Kombinasi**: $C(n, r) = \frac{n!}{r!(n-r)!}$
  - **Shortcut *Filling Slots* Anti-Salah (Syarat Dulu!):**
    - Selalu gambar kotak sebanyak posisi, lalu isi **kotak yang paling banyak syaratnya paling pertama** (misal digit satuan untuk syarat ganjil/genap, atau digit pertama tidak boleh $0$), baru isi kotak sisanya.
  - **Shortcut Pengelompokan Selalu Berdampingan (Duduk Berjejer):**
    - Jika $k$ orang dari $n$ orang harus selalu duduk berdampingan, **ikat $k$ orang itu menjadi 1 blok tunggal**:
      $$\text{Banyak Cara} = (n - k + 1)! \times k!$$
  - **Shortcut Komplemen ("Minimal Satu"):** Jika diminta susunan dengan syarat *"minimal 1 perempuan"*, jauh lebih cepat menghitung: $\text{Total Semua Cara} - \text{Cara Tanpa Perempuan}$.

---

### Subtopik 5: Peluang Kejadian Tunggal, Majemuk, & Frekuensi Harapan

- **Fokus Materi**
  - Menghitung peluang empiris dan teoretis dari pengambilan sampel acak (dengan dan tanpa pengembalian), peluang kejadian komplemen (*"setidaknya satu"*), peluang gabungan dua kejadian, serta frekuensi harapan dalam sejumlah percobaan.
  - Keterampilan inti: menjaga penyebut semesta $n(S)$ pada pengambilan tanpa pengembalian dan memanfaatkan komplemen $1 - P(A^c)$ untuk menghindari penjumlahan banyak kasus.

- **Penjelasan Materi**
  - Peluang setiap kejadian selalu berada di rentang $0 \le P(A) \le 1$. Pada pengambilan **tanpa pengembalian** (atau pengambilan serentak *"diambil 2 bola sekaligus"*), ketersediaan objek dan total semesta berkurang $1$ di setiap pengambilan, atau dapat langsung dihitung serentak memakai **Kombinasi**.
  - **Frekuensi harapan** memproyeksikan berapa kali suatu kejadian diperkirakan muncul jika percobaan diulang sebanyak $N$ kali secara identik.
  - **Jebakan Khas UTBK:**
    1. Tidak mengurangi penyebut semesta (dan pembilang objek sejenis) saat pengambilan dilakukan **tanpa pengembalian**.
    2. Lupa mengalikan dengan faktor urutan (misal terambil *1 merah dan 1 putih* secara berurutan tanpa pengembalian bisa terjadi lewat jalur **M lalu P** *atau* **P lalu M**, sehingga ada 2 jalur).
    3. Lupa mengurangi irisan $P(A \cap B)$ pada dua kejadian yang **tidak saling lepas** (misal kartu bernomor genap **atau** kartu berwarna merah).

- **Rumus / Shortcut & Cara Cepat**
  - **Rumus Inti Peluang & Frekuensi Harapan:**
    - Peluang Dasar: $P(A) = \frac{n(A)}{n(S)}$, dan Komplemen: $P(A^c) = 1 - P(A)$
    - Gabungan ($A$ atau $B$): $P(A \cup B) = P(A) + P(B) - P(A \cap B)$
    - Kejadian Saling Bebas ($A$ dan $B$): $P(A \cap B) = P(A) \times P(B)$
    - Frekuensi Harapan: $F_h(A) = P(A) \times N_{\text{percobaan}}$
  - **Shortcut "Diambil Sekaligus" (Anti Lupa Faktor Urutan):**
    - Jika soal menyebut *"diambil $r$ objek sekaligus"* (atau berurutan tanpa pengembalian tanpa menanyakan urutan warna), langsung pakai **rasio Kombinasi**:
      $$P(\text{terambil } a \text{ dari } A \text{ dan } b \text{ dari } B) = \frac{C(n_A, a) \times C(n_B, b)}{C(N, a+b)}$$
  - **Shortcut Peluang "Setidaknya Satu":**
    $$P(\text{minimal 1 berhasil}) = 1 - P(\text{semuanya gagal})$$

---

## 3. Benchmark Pola Soal Asli (Kalibrasi Level Setara UTBK)

Gunakan 4 pola acuan berikut sebagai patokan kepadatan cerita, ketajaman logika, dan ragam format saat menghasilkan soal level **Setara UTBK**:

1. **Pola Peluang & Klasifikasi Dua Kategori — Pilihan Ganda / Isian Singkat *(Acuan: Bank Soal UTBK-SNBT 2025 DetikEdu)***
   - *Stimulus:* Pak Tani memiliki 500 ayam (pedaging/petelur; merah/putih). Ayam petelur berwarna merah = 100 ekor. Peluang terambil ayam pedaging sama dengan peluang terambil ayam putih, yakni $\frac{3}{5}$. Ditanyakan banyaknya ayam pedaging berwarna merah ($= 100$ ekor).
   - *Esensi:* Menguji konversi peluang ke jumlah marginal dan efisiensi penyusunan Tabel Kontingensi $2 \times 2$ tanpa aljabar berbelit.
2. **Pola Evaluasi Data Harian & Persentase Kenaikan — Pilihan Ganda Majemuk Kompleks (Benar/Salah) *(Acuan: Ilustrasi Standar Kerangka SNPMB Drillo)***
   - *Stimulus:* Pengunjung perpustakaan selama 5 hari: Senin 40, Selasa 55, Rabu 35, Kamis 60, Jumat 50. Evaluasi Benar/Salah: (a) rata-rata 48 (**Benar**); (b) Kamis naik $> 70\%$ dibanding Rabu (**Benar**, $\frac{25}{35} \approx 71{,}43\%$); (c) pengunjung tersedikit hari Senin (**Salah**, Rabu 35).
   - *Esensi:* Menguji verifikasi independen tiap pernyataan, ketepatan penyebut persentase kenaikan, dan pembacaan data ekstrem.
3. **Pola Interpretasi Tabel / Grafik Pertumbuhan — Pilihan Ganda / Benar-Salah *(Acuan: Modul Literasi Data FMIPA UNESA & Kompilasi Soal PM Defantri)***
   - *Stimulus:* Tabel kependudukan/stok mingguan atau data laju pertumbuhan persentase penjualan selama 4–5 tahun (misal pertumbuhan turun dari $+150\%$ ke $+50\%$), diikuti pernyataan perbandingan volume absolut, rata-rata gabungan, atau tren penurunan.
   - *Esensi:* Menguji kewaspadaan terhadap ilusi tren persentase pertumbuhan serta ketelitian membaca satuan skala tabel.
4. **Pola Kaidah Pencacahan & Peluang Pemilihan Pengurus/Sampel — Pilihan Ganda *(Acuan: Bank Soal UTBK-SNBT 2025 DetikEdu & Kompilasi PM Defantri)***
   - *Stimulus:* Pemilihan pengurus organisasi (dengan syarat jabatan atau komposisi gender minimal 1 perempuan) atau pengambilan 2–3 sampel acak sekaligus dari stok barang baik dan rusak. Ditanyakan banyak susunan cara atau peluang kejadiannya.
   - *Esensi:* Menguji pembedaan Permutasi vs Kombinasi, teknik komplemen ("minimal 1"), dan rasio kombinasi pada pengambilan tanpa pengembalian.

---

## 4. Panduan Generator Soal & Kalibrasi Kesulitan

### A. Matriks Konstruksi Soal per Level

| Level Kesulitan | Aturan Pembuatan Soal Data & Ketidakpastian (PM) | Format Rekomendasi |
| :--- | :--- | :--- |
| **Lebih Mudah** (*Dasar / Pemanasan*) | 1 tahap langsung: rata-rata/median dari 5–7 data tunggal, membaca selisih tabel sederhana, peluang 1 kali pengambilan, atau kombinasi/permutasi dasar tanpa syarat tambahan. | Pilihan Ganda (A–E) atau Isian Singkat 1 tahap. |
| **Setara UTBK** (*Default*) | Meniru 4 pola benchmark di atas: narasi/tabel realistis, 2–3 langkah penalaran, memuat tepat 1 jebakan klasik (penyebut persentase kenaikan, Tabel Kontingensi $2 \times 2$ dari data peluang, median belum terurut, komplemen "minimal 1", atau pengambilan tanpa pengembalian). Target selesai $\le 120$ detik. | Semua 3 format resmi PM SNPMB: Pilihan Ganda (A–E), Pilihan Ganda Majemuk Kompleks (Benar/Salah 3–4 baris), dan Isian Singkat. |
| **Lebih Susah** (*HOTS / Tantangan*) | Integrasi 2+ subtopik: Tabel Kontingensi $2 \times 2$ yang menanyakan peluang bersyarat $P(A \mid B)$ atau pengambilan 2 objek sekaligus dari subkategori; rata-rata gabungan dengan data hilang/terkoreksi yang mengubah median; atau evaluasi 4 pernyataan Benar/Salah pada data grafik persentase pertumbuhan tahunan. | Tabel Benar/Salah (4 pernyataan saling menguji aspek berbeda), Pilihan Ganda (A–E) multi-tahap, atau Isian Singkat eksak. |

### B. Daftar Pengecoh Realistis (Wajib Dipakai pada PG & Tabel B/S)
- **Pengecoh Basis Persentase:** Menggunakan nilai akhir sebagai penyebut kenaikan ($\frac{25}{60}$ alih-alih $\frac{25}{35}$) atau mencampuradukkan poin persentase dengan kenaikan relatif.
- **Pengecoh Ilusi Grafik:** Menyatakan "penjualan/populasi menurun pada tahun X" hanya karena persentase pertumbuhannya lebih rendah daripada tahun sebelumnya (padahal masih positif).
- **Pengecoh Median / Rata-Rata Gabungan:** Mengambil angka urutan tengah tabel yang belum diurutkan nilainya, atau menghitung $\frac{\bar{x}_1 + \bar{x}_2}{2}$ tanpa memperhitungkan bobot $n_1$ dan $n_2$.
- **Pengecoh Pencacahan & Peluang:** Tertukar Permutasi vs Kombinasi, lupa mengurangi penyebut saat pengambilan tanpa pengembalian, lupa faktor urutan 2 jalur (*M-P* dan *P-M*), atau salah penyebut pada peluang bersyarat ($N$ alih-alih $n(B)$).

### C. Checklist Validasi Sebelum Mengirim Soal ke Pengguna
1. **Verifikasi Konsistensi Tabel & Probabilitas:** Pastikan seluruh baris dan kolom Tabel Kontingensi $2 \times 2$ menghasilkan angka **bilangan bulat taknegatif** ($\ge 0$) dan jumlahnya tepat sama dengan total populasi $N$. Pastikan seluruh nilai peluang berada di rentang $[0, 1]$.
2. **Kejelasan Syarat Pengambilan & Basis Perbandingan:** Tuliskan secara eksplisit apakah pengambilan dilakukan **dengan pengembalian**, **tanpa pengembalian**, atau **sekaligus**, serta sebutkan jelas tahun/hari acuan pada perbandingan persentase (*"dibandingkan hari Rabu"*).
3. **Verifikasi 2 Arah:** Hitung ulang kunci dengan cara manual **dan** shortcut (misal cek rata-rata gabungan via rumus penuh dan *alligation*, cek peluang via pohon kejadian dan rasio kombinasi) untuk memastikan nol kesalahan hitung. Khusus format **Benar/Salah**, verifikasi setiap pernyataan satu per satu secara independen.
4. **Kepatuhan Mode Output:** Ikuti aturan `SKILL.md` (tahan kunci jawaban terlebih dahulu saat pengguna meminta latihan soal; saat membahas, wajib uraikan dalam 3 tahap kognitif resmi SNPMB: **Merumuskan (*Formulating*) $\to$ Menggunakan (*Employing*) $\to$ Menafsirkan & Mengevaluasi (*Interpreting & Evaluating*)** beserta tabel kontingensi/shortcut/jebakan).