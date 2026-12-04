# Referensi Submateri: Aljabar (PM UTBK-SNBT)

File ini memandu penyusunan materi ajar dan pembuatan soal latihan untuk domain **Aljabar** pada subtes **Penalaran Matematika (PM)** UTBK-SNBT.

---

## 1. Peta Subtopik & Aturan Batas

### Cakupan Subtopik Operasional
1. **Relasi & Fungsi Kontekstual (Linear dan Kuadrat)**
2. **Rasio, Proporsi, & Laju Aliran / Kerja**
3. **Sistem Persamaan & Pertidaksamaan Linear (SPL / SPtL) Kontekstual**
4. **Barisan & Deret Kontekstual (Aritmetika dan Geometri)**
5. **Aritmetika Sosial & Perubahan Persentase Bertingkat**

### Batas Disiplin
- **Jangan buat soal abstrak ala Pengetahuan Kuantitatif (PK):** Hindari manipulasi simbol murni tanpa konteks, soal tipe perbandingan $P$ vs $Q$, atau tipe Kecukupan Data (1) & (2). Seluruh variabel di PM wajib mewakili besaran nyata (rupiah, jam, liter, unit barang, kursi, tahun) dalam 4 konteks resmi SNPMB (pribadi, pekerjaan, sosial, ilmiah).
- **Jangan campurkan dengan Penalaran Kuantitatif (PU):** Deret angka abstrak untuk menebak pola suku berikutnya secara visual adalah ranah `penalaran-umum`. Di PM, barisan dan deret selalu melekat pada skenario nyata (misal susunan kursi auditorium, target produksi berkala, atau pelipatan populasi).
- **Hindari Kalkulus / Matematika Peminatan Lanjut:** Optimasi nilai maksimum/minimum di PM cukup diselesaikan dengan titik puncak fungsi kuadrat atau evaluasi batas pertidaksamaan, bukan turunan atau integral.
- **Soal Lintas Domain PM:**
  - Jika soal memuat perbandingan satuan sederhana atau pelacakan kesalahan jumlah nomor halaman tanpa pemodelan fungsi/persamaan majemuk, rutekan ke `references/bilangan.md`.
  - Jika soal mengaitkan biaya material/optimasi dengan luas bangun ruang, kesebangunan, atau skala denah, tarik rumus bangunnya dari `references/pengukuran-geometri.md`.
  - Jika soal melibatkan pembacaan tren grafik pertumbuhan persentase atau tabel frekuensi, tarik teknik baca datanya dari `references/data-ketidakpastian.md`.

---

## 2. Panduan Penyusunan Materi per Subtopik

Saat pengguna meminta penjelasan materi pada salah satu subtopik di bawah, sajikan output menggunakan 3 komponen wajib dari `SKILL.md`: **Fokus Materi**, **Penjelasan Materi**, dan **Rumus / Shortcut & Cara Cepat**.

---

### Subtopik 1: Relasi & Fungsi Kontekstual (Linear dan Kuadrat)

- **Fokus Materi**
  - Pemodelan tarif dasar + biaya per unit (fungsi linear), titik impas (*break-even point*), serta optimasi pendapatan, keuntungan, atau kapasitas maksimum/minimum (fungsi kuadrat) dari narasi bisnis/pekerjaan.
  - Keterampilan inti: membedakan komponen tetap (konstanta) vs komponen berubah (laju/gradien) dan membaca apakah soal menanyakan input optimal ($x_p$) atau hasil optimumnya ($y_{\text{opt}}$).

- **Penjelasan Materi**
  - Fungsi linear $f(x) = mx + c$ memodelkan besaran dengan laju perubahan konstan: $c$ adalah biaya/nilai awal saat $x = 0$, sedangkan $m$ adalah tambahan nilai per satu satuan $x$.
  - Fungsi kuadrat $f(x) = ax^2 + bx + c$ sering muncul dari perkalian dua besaran yang bergerak berlawanan (misal: setiap kenaikan harga tiket $x$ menurunkan jumlah penonton secara linear, sehingga pendapatan $R(x) = \text{Harga}(x) \times \text{Jumlah}(x)$ membentuk parabola terbuka ke bawah).
  - **Jebakan Khas UTBK:**
    1. Berhenti di nilai $x_p$ (misal banyaknya kali kenaikan harga) padahal soal menanyakan **harga jual optimal** atau **pendapatan maksimum** ($f(x_p)$).
    2. Lupa memasukkan **biaya tetap** ($c$) saat menghitung keuntungan ($\text{Laba} = \text{Pendapatan} - \text{Biaya Total}$).
    3. Salah mengartikan domain nilai $x$ (misal $x$ menyatakan "kelipatan Rp5.000", bukan langsung dalam satuan rupiah).

- **Rumus / Shortcut & Cara Cepat**
  - **Model Linear & Titik Impas:**
    - Biaya / Tarif: $y = mx + c$
    - Titik impas (*break-even*): $\text{Pendapatan } R(x) = \text{Biaya } C(x)$
  - **Optimasi Fungsi Kuadrat ($f(x) = ax^2 + bx + c$):**
    - Input optimal: $x_p = -\frac{b}{2a}$
    - Nilai maksimum/minimum: $y_{\text{opt}} = f(x_p)$
  - **Shortcut Titik Tengah Faktor Kuadrat (Di Bawah 20 Detik):**
    - Jika model pendapatan berbentuk perkalian dua faktor linear $R(x) = (p + qx)(r - sx)$, **jangan dikalikan/dijabarkan dulu**. Cari kedua pembuat nolnya ($x_1 = -\frac{p}{q}$ dan $x_2 = \frac{r}{s}$), lalu ambil tepat di tengahnya:
      $$x_p = \frac{x_1 + x_2}{2}$$
    - Langsung substitusikan $x_p$ ke dalam kedua kurung awal lalu kalikan — jauh lebih cepat dan minim salah tanda.

---

### Subtopik 2: Rasio, Proporsi, & Laju Aliran / Kerja

- **Fokus Materi**
  - Penyelesaian perbandingan senilai (resep, konsumsi BBM, produktivitas), perbandingan berbalik nilai (pekerja vs waktu proyek, persediaan pakan), pekerjaan bersama, serta pengisian/pengosongan wadah dengan laju masuk dan laju keluar bersamaan.
  - Keterampilan inti: mengidentifikasi arah hubungan dua besaran sebelum menghitung dan mengoperasikan **laju** (bukan waktu) pada kejadian simultan.

- **Penjelasan Materi**
  - Pada perbandingan senilai, hasil bagi dua besaran tetap ($\frac{A_1}{B_1} = \frac{A_2}{B_2}$). Pada perbandingan berbalik nilai, hasil kali dua besaran tetap ($A_1 \cdot B_1 = A_2 \cdot B_2$).
  - Pada kasus pekerjaan bersama atau pengisian tangki dengan kebocoran/keran terbuka, besaran yang boleh dijumlahkan atau dikurangkan adalah **lajunya** ($\frac{\text{pekerjaan}}{\text{waktu}}$ atau $\frac{\text{volume}}{\text{waktu}}$), tidak pernah waktunya secara langsung.
  - **Jebakan Khas UTBK:**
    1. Lupa mengurangi kapasitas tangki yang **sudah terisi sebagian** di awal soal (misal terisi $\frac{1}{4}$, sehingga ruang yang perlu diisi tinggal $\frac{3}{4}$).
    2. Menjumlahkan atau mengurangkan waktu kerja langsung ($t_1 + t_2$ atau $t_1 - t_2$) alih-alih membalik menjadi laju $\frac{1}{t}$.
    3. Menggunakan perbandingan senilai pada kasus proyek/pekerja, atau lupa mengurangi hari yang sudah berjalan sebelum proyek terhenti.

- **Rumus / Shortcut & Cara Cepat**
  - **Shortcut 2 Mesin/Pekerja Bersama:**
    $$t_{\text{gabungan}} = \frac{t_1 \times t_2}{t_1 + t_2}$$
    *(Jika satu mengisi dan satu mengosongkan penuh: $t_{\text{bersih}} = \frac{t_{\text{isi}} \times t_{\text{kosong}}}{t_{\text{kosong}} - t_{\text{isi}}}$).*
  - **Shortcut Laju Aliran Bersih (Pompa + Kebocoran/Keran):**
    $$v_{\text{bersih}} = v_{\text{masuk}} - v_{\text{keluar}}, \quad t = \frac{V_{\text{sisa}}}{v_{\text{bersih}}}$$
  - **Shortcut Tambahan Pekerja Proyek Terhenti (10 Detik):**
    - Jika proyek awalnya dikerjakan $P$ orang, sempat berhenti $H_{\text{henti}}$ hari, dan setelah berhenti masih ada $H_{\text{sisa}}$ hari efektif menuju tenggat:
      $$\text{Tambahan Pekerja} = \frac{P \times H_{\text{henti}}}{H_{\text{sisa}}}$$
    - *(Tidak perlu menghitung total beban orang-hari dari hari pertama!)*

---

### Subtopik 3: Sistem Persamaan & Pertidaksamaan Linear (SPL / SPtL) Kontekstual

- **Fokus Materi**
  - Pemodelan skema upah/tarif bertingkat (jam normal + jam lembur), target tabungan atau produksi minimal, alokasi anggaran terbatas (2–3 variabel), serta penentuan jumlah unit diskrit berdasarkan batas pertidaksamaan.
  - Keterampilan inti: menerjemahkan frasa batas ("minimal", "setidaknya", "tidak lebih dari") ke tanda pertidaksamaan, mendefinisikan variabel secara presisi, dan melakukan pembulatan kontekstual.

- **Penjelasan Materi**
  - Kalimat "setidaknya / minimal / paling sedikit" diterjemahkan menjadi $\ge$, sedangkan "maksimal / tidak lebih dari / paling banyak" menjadi $\le$.
  - Pada tahap **Menafsirkan dan Mengevaluasi**, solusi pecahan dari pertidaksamaan sering tidak sah secara dunia nyata (misal jumlah minibus, kaleng cat, atau jam kerja bulat) sehingga wajib dibulatkan mengikuti arah pertidaksamaannya, bukan aturan pembulatan matematika biasa ($\ge 0{,}5$).
  - **Jebakan Khas UTBK:**
    1. Tertukar definisi variabel antara **sisa jam kerja** ($t$) dan **total jam kerja** ($t + 10$) pada skema upah bertingkat.
    2. Lupa mengalikan faktor porsi/persentase tambahan (seperti "menabung 90% dari gaji" atau "potongan pajak 5%") ke seluruh pendapatan.
    3. Melakukan pembulatan biasa alih-alih pembulatan kontekstual (misal $35 \div 15 = 2{,}33$ minibus dibulatkan ke bawah menjadi 2, padahal 5 siswa akan tertinggal sehingga jawabannya harus 3 minibus).

- **Rumus / Shortcut & Cara Cepat**
  - **Kamus Translasi Cepat:**
    - Minimal / setidaknya $\implies \ge$
    - Maksimal / tidak lebih dari $\implies \le$
    - Menabung $p\%$ dari total gaji $G$ minimal target $T$ $\implies p\% \cdot G \ge T \iff G \ge \frac{T}{p\%}$ *(Langsung ubah target tabungan menjadi target gaji kotor di langkah pertama agar tidak berurusan dengan desimal berulang!)*
  - **Aturan Pembulatan Kontekstual (*Ceiling* vs *Floor*):**
    - Mencari kebutuhan **minimal** ($x \ge k$) $\implies$ selalu bulatkan **ke atas** (*ceiling*). Contoh: $x \ge 2{,}33 \implies 3$.
    - Mencari kapasitas/pembelian **maksimal** ($x \le k$) $\implies$ selalu bulatkan **ke bawah** (*floor*). Contoh: $x \le 7{,}89 \implies 7$.
  - **Shortcut Kombinasi SPL:** Jika soal menanyakan harga paket gabungan (misal $2x + 2y$) dari dua persamaan, cek apakah penjumlahan/pengurangan langsung kedua persamaan langsung membentuk kelipatan paket yang ditanya tanpa mencari $x$ dan $y$ terpisah.

---

### Subtopik 4: Barisan & Deret Kontekstual (Aritmetika dan Geometri)

- **Fokus Materi**
  - Pemodelan pola penambahan tetap (susunan kursi teater/stadion, kenaikan produksi bulanan, cicilan berkurang tetap) dan pola pelipatan/peluruhan berkala (pembelahan sel/bakteri, penyusutan berkala, pantulan bola).
  - Keterampilan inti: membedakan apakah pertanyaan meminta nilai **pada periode ke-$n$** ($U_n$) atau **akumulasi total hingga periode ke-$n$** ($S_n$), serta menghitung jumlah fase pelipatan berbasis waktu.

- **Penjelasan Materi**
  - Gunakan **Aritmetika** jika cerita menyebut penambahan/pengurangan sebesar nominal tetap (*"bertambah 4 kursi tiap baris"*). Gunakan **Geometri** jika cerita menyebut faktor kali atau rasio tetap (*"membelah menjadi dua kali lipat setiap 20 menit"*).
  - Pada pelipatan berbasis waktu, kondisi awal $P_0$ berada pada $t = 0$ (belum mengalami pelipatan), sehingga setelah $k$ kali fase pelipatan nilainya adalah $P_0 \cdot r^k$, bukan $P_0 \cdot r^{k-1}$.
  - **Jebakan Khas UTBK:**
    1. Tertukar menghitung $U_n$ (jumlah kursi di baris paling belakang) padahal soal menanyakan $S_n$ (total seluruh kursi di ruangan), atau sebaliknya.
    2. Salah pangkat $r^{n-1}$ vs $r^n$ pada soal pertumbuhan bakteri/populasi berbasis interval waktu.
    3. Lupa mengalikan hasil deret dengan harga/tarif berbeda per zona (misal 5 baris depan VIP dan sisa baris belakang Reguler).

- **Rumus / Shortcut & Cara Cepat**
  - **Rumus Baku Aritmetika:**
    - $U_n = a + (n - 1)b$
    - $S_n = \frac{n}{2}(a + U_n) = \frac{n}{2}\big(2a + (n - 1)b\big)$
  - **Rumus Baku Geometri:**
    - $U_n = a \cdot r^{n - 1}$ dan $S_n = \frac{a(r^n - 1)}{r - 1}$ (untuk $r \ne 1$)
  - **Shortcut Jumlah Baris Ganjil via Suku Tengah:**
    - Jika banyaknya baris/periode $n$ adalah bilangan ganjil, cukup cari nilai baris tengahnya ($U_{\text{tengah}}$) lalu kalikan $n$:
      $$S_n = n \times U_{\text{tengah}}$$
      *(Contoh: total 11 baris kursi = $11 \times U_6$).*
  - **Shortcut Pelipatan Berbasis Waktu (Anti Salah Pangkat):**
    - Jika populasi awal $P_0$ menjadi $r$ kali lipat setiap $T$ menit selama total waktu $t$ menit, langsung hitung jumlah fase $k = \frac{t}{T}$ lalu pakai:
      $$P_t = P_0 \cdot r^k$$

---

### Subtopik 5: Aritmetika Sosial & Perubahan Persentase Bertingkat

- **Fokus Materi**
  - Diskon bertingkat (misal diskon 30% + 20%), pajak penghasilan (PPh) atau PPN, bunga bank tunggal vs majemuk, untung-rugi usaha, serta penyusutan nilai aset per tahun dari harga tahun sebelumnya.
  - Keterampilan inti: mengidentifikasi basis pengali di setiap tahapan perubahan dan membedakan **nilai akhir** vs **besar perubahan/selisihnya**.

- **Penjelasan Materi**
  - Perubahan persentase bertingkat (diskon ganda, penyusutan tahunan berturut-turut, bunga majemuk) bersifat **multiplikatif**, bukan aditif: persentase tahap berikutnya selalu dihitung dari nilai sisa tahap sebelumnya.
  - Pada pajak penghasilan (PPh), perhatikan apakah terdapat **Penghasilan Tidak Kena Pajak (PTKP)** — pajak hanya dikenakan pada selisih penghasilan di atas batas PTKP.
  - **Jebakan Khas UTBK:**
    1. Menjumlahkan persentase bertingkat secara linear: mengira penyusutan 10% selama 3 tahun sama dengan $3 \times 10\% = 30\%$, atau mengira diskon $50\% + 20\%$ sama dengan $70\%$ (padahal efektifnya $60\%$).
    2. Berhenti menghitung di **nilai akhir aset** ($M_t$) padahal pertanyaan meminta **besar total penyusutan** ($M_0 - M_t$).
    3. Mencari harga sebelum diskon dengan menambahkan persentase diskon ke harga bayar (misal setelah diskon 20% harganya Rp80.000, lalu keliru dihitung $120\% \times 80.000 = 96.000$, padahal seharusnya $\frac{80.000}{0{,}8} = 100.000$).

- **Rumus / Shortcut & Cara Cepat**
  - **Peluruhan & Pertumbuhan Bertingkat (Penyusutan / Bunga Majemuk):**
    $$M_t = M_0(1 \pm r)^t$$
    *(Gunakan $-$ untuk penyusutan dan $+$ untuk bunga majemuk; besar penyusutan $= M_0 - M_t$).*
  - **Bunga Tunggal (Periode Bulanan):**
    $$B = M_0 \times r_{\text{tahun}} \times \frac{n_{\text{bulan}}}{12}$$
  - **Shortcut Pengali Bersih (Rantai Diskon & Pajak):**
    - Harga setelah diskon $d_1$, lalu diskon $d_2$, lalu dikenakan pajak $p$:
      $$H_{\text{akhir}} = H_0 \times (1 - d_1) \times (1 - d_2) \times (1 + p)$$
    - Diskon efektif dari 2 diskon beruntun: $d_{\text{efektif}} = d_1 + d_2 - (d_1 \times d_2)$
  - **Shortcut Mencari Harga Awal (*Reverse Percentage*):**
    $$H_{\text{awal}} = \frac{H_{\text{akhir}}}{1 - d} \quad (\text{sebelum diskon}), \qquad H_{\text{awal}} = \frac{H_{\text{akhir}}}{1 + p} \quad (\text{sebelum pajak})$$
  - **Shortcut Pangkat Desimal Sering Keluar:** Hafalkan $(0{,}9)^2 = 0{,}81$, $(0{,}9)^3 = 0{,}729$, $(0{,}8)^3 = 0{,}512$, $(1{,}1)^2 = 1{,}21$, $(1{,}1)^3 = 1{,}331$.

---

## 3. Benchmark Pola Soal Asli (Kalibrasi Level Setara UTBK)

Gunakan 4 pola acuan berikut sebagai patokan kepadatan cerita, ketajaman logika, dan ragam format saat menghasilkan soal level **Setara UTBK**:

1. **Pola Peluruhan Persentase Bertingkat — Pilihan Ganda *(Acuan: Bank Soal UTBK Tirto.id)***
   - *Stimulus:* PT Prima Perkasa membeli mobil baru seharga Rp150.000.000 pada tahun 2009. Setiap tahun harga mobil menyusut 10% dari harga tahun sebelumnya. Ditanyakan besar **penyusutan harga mobil selama 3 tahun** ($M_3 = 150\text{ jt} \times 0{,}9^3 = 109{,}35\text{ jt} \implies \text{Penyusutan} = \text{Rp}40.650.000$).
   - *Esensi:* Menguji model peluruhan geometris (bukan linear $3 \times 10\%$) serta ketelitian membaca fokus pertanyaan akhir (nilai susut vs nilai sisa).
2. **Pola Pertidaksamaan Upah Bertingkat & Target Tabungan — Pilihan Ganda *(Acuan: Bank Soal Latihan UTBK Bimbel Lavender & Tirto.id)***
   - *Stimulus:* Dimas dibayar \$8/jam untuk 10 jam pertama dan \$10/jam untuk sisa jam kerja minggu tersebut. Ia menabung 90% dari seluruh gajinya dan ingin menyisihkan minimal \$270. Ditanyakan **minimal sisa jam kerja** ($0{,}9(80 + 10t) \ge 270 \implies t \ge 22$ jam).
   - *Esensi:* Menguji pemodelan pertidaksamaan 2 tarif, penyertaan faktor persentase tabungan, dan ketepatan pembedaan variabel sisa jam ($t$) vs total jam ($t + 10$).
3. **Pola Laju Aliran Bersih Tangki — Isian Singkat *(Acuan: Ilustrasi Standar Kerangka SNPMB Drillo)***
   - *Stimulus:* Tangki berkapasitas 1.200 liter baru terisi seperempatnya. Pompa mengisi 30 liter/menit, sementara sebuah keran tetap terbuka mengalirkan 10 liter/menit. Ditanyakan **berapa menit sampai tangki penuh** ($V_{\text{sisa}} = 900\text{ L}$, $v_{\text{bersih}} = 20\text{ L/menit} \implies t = 45$).
   - *Esensi:* Menguji penyaringan kondisi awal tangki ($\frac{3}{4}$ kosong), konsep laju bersih, dan presisi hitung angka bulat tanpa bantuan opsi pilihan ganda.
4. **Pola Pembulatan Kontekstual & Evaluasi Skema — Pilihan Ganda Majemuk Kompleks (Benar/Salah) *(Acuan: Kerangka Evaluasi Konteks SNPMB & Panduan Drillo)***
   - *Stimulus:* Satu narasi kasus nyata (misal perbandingan 2 paket promo diskon bertingkat vs *cashback*, atau pengangkutan 35 siswa dengan minibus berkapasitas maksimal 15 orang disertai biaya sewa) yang diikuti 3–4 pernyataan untuk dinilai **Benar** atau **Salah** satu per satu.
   - *Esensi:* Menguji tahap *Interpreting & Evaluating* (seperti pembulatan *ceiling* $35 / 15 = 2{,}33 \implies 3$ minibus) dan verifikasi multi-pernyataan dari satu stimulus tanpa menebak pola.

---

## 4. Panduan Generator Soal & Kalibrasi Kesulitan

### A. Matriks Konstruksi Soal per Level

| Level Kesulitan | Aturan Pembuatan Soal Aljabar (PM) | Format Rekomendasi |
| :--- | :--- | :--- |
| **Lebih Mudah** (*Dasar / Pemanasan*) | 1 tahap pemodelan kontekstual langsung, angka bulat rapi, 1 tarif/persentase tunggal tanpa faktor berlapis, dan satuan sudah seragam. | Pilihan Ganda (A–E) atau Isian Singkat 1 tahap. |
| **Setara UTBK** (*Default*) | Meniru 4 pola benchmark di atas: narasi realistis 3–5 kalimat, 2–3 langkah penalaran, memuat tepat 1 jebakan klasik (persentase bertingkat, sisa kapasitas, tarif 2 tahap, faktor tabungan/pajak, atau pembulatan *floor/ceiling*). Target selesai $\le 120$ detik. | Semua 3 format resmi PM SNPMB: Pilihan Ganda (A–E), Pilihan Ganda Majemuk Kompleks (Benar/Salah 3–4 baris), dan Isian Singkat. |
| **Lebih Susah** (*HOTS / Tantangan*) | Integrasi 2+ subtopik (misal Barisan kursi + tarif beda zona + diskon/pajak, atau Optimasi Fungsi Kuadrat + batas kapasitas SPtL), memuat 1–2 informasi pengecoh yang harus disaring, penalaran terbalik (*reverse percentage/modeling*), atau evaluasi 2 skema bisnis secara bersamaan. | Tabel Benar/Salah (4 pernyataan saling menguji aspek berbeda), Pilihan Ganda (A–E) multi-tahap, atau Isian Singkat berantai. |

### B. Daftar Pengecoh Realistis (Wajib Dipakai pada PG & Tabel B/S)
- **Pengecoh Model Linear:** Mengalikan langsung laju persentase dengan waktu ($3 \times 10\% = 30\% \implies \text{Rp}45.000.000$) atau menjumlahkan diskon ganda secara langsung ($30\% + 20\% = 50\%$).
- **Pengecoh Salah Fokus Pertanyaan:** Mencantumkan nilai antara yang benar secara hitung, seperti harga akhir mobil Rp109.350.000 saat soal menanyakan penyusutan, atau nilai $x_p$ saat soal menanyakan pendapatan maksimum $R(x_p)$, atau total jam kerja $32$ saat soal menanyakan sisa jam kerja $22$.
- **Pengecoh Lupa Syarat / Kondisi Awal:** Mengabaikan pengali tabungan 90% (menghasilkan $19$ jam), melupakan seperempat tangki yang sudah terisi (menghasilkan $60$ menit), atau keliru menjumlahkan laju pompa dan keran ($30 + 10 = 40$).
- **Pengecoh Salah Arah Pembulatan:** Menggunakan pembulatan ke bawah pada kebutuhan minimal (misal $2{,}33 \to 2$ minibus) atau pembulatan ke atas pada batas anggaran maksimal.

### C. Checklist Validasi Sebelum Mengirim Soal ke Pengguna
1. **Verifikasi Kewajaran Konteks & Satuan:** Pastikan seluruh angka (harga, upah, kapasitas, kecepatan, jumlah kursi) masuk akal secara dunia nyata, serta seluruh satuan konsisten atau jelas batas konversinya.
2. **Keeksakan Jawaban Isian Singkat:** Khusus format Isian Singkat, pastikan hasil akhir berupa bilangan bulat atau desimal pendek yang unik tanpa ambiguitas pembulatan, dan nyatakan satuan yang diminta secara eksplisit di kalimat tanya (misal: *"dalam menit"*, *"dalam ribu rupiah"*).
3. **Verifikasi 2 Arah:** Hitung ulang kunci jawaban dari awal hingga akhir menggunakan prosedur baku **dan** shortcut (misal cek ulang optimasi kuadrat lewat $-\frac{b}{2a}$ dan titik tengah faktor, atau substitusi balik hasil SPtL ke narasi cerita) untuk memastikan nol kesalahan hitung.
4. **Kepatuhan Mode Output:** Ikuti aturan `SKILL.md` (tahan kunci jawaban terlebih dahulu saat pengguna meminta latihan soal; saat membahas, wajib uraikan dalam 3 tahap kognitif resmi SNPMB: **Merumuskan (*Formulating*) $\to$ Menggunakan (*Employing*) $\to$ Menafsirkan & Mengevaluasi (*Interpreting & Evaluating*)** beserta shortcut/jebakan).