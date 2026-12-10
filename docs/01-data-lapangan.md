# 01 · Data Lapangan

**Minggu:** PTS−4 · **Dinilai di:** PTS, kriteria *Pattern & data lapangan* (15 poin, bersama bagian pola di `03`)

> [!TIP]
> **Pilar CT yang dilatih: Pattern Recognition.** Pola hanya bisa ditemukan dari data yang nyata. Minggu ini kamu mengumpulkan bahan mentahnya: kejadian, angka, dan kutipan. Kamu belum menyimpulkan apa-apa; menghitung pola dilakukan di `03`.

## 1. Yang harus ada

Pilih **satu jalur**. Minimum terpenuhi kalau satu jalur lengkap. Dua jalur yang sama-sama setengah jadi (misalnya 2 narasumber dan 10 transaksi) **tidak** memenuhi minimum.

**Jalur A: minimal 3 narasumber**

- [ ] 3 orang berbeda (kode `N1`, `N2`, `N3`) yang benar-benar terlibat dengan jenis UMKM kasusmu: pemilik, karyawan, atau pelanggan tetap.
- [ ] Setiap narasumber menjawab **minimal 5 pertanyaan** tentang kejadian yang sudah terjadi (bukan pendapat atau rencana).
- [ ] Setiap narasumber punya **minimal 1 kutipan langsung**.

**Jalur B: minimal 20 data transaksi**

- [ ] **20 baris** transaksi nyata (kode `T01` sampai `T20`), dari catatan pemilik (dengan izin) atau dari pengamatanmu langsung.
- [ ] Setiap baris punya **minimal 5 kolom** terisi.

**Kedua jalur**

- [ ] Bagian "Sumber dan izin" terisi: dari mana data didapat, bagaimana caranya, dan izin yang diberikan.
- [ ] **Minimal 3 temuan awal**, masing-masing menyebut kode buktinya (misalnya `N2`, `T05`).
- [ ] Tidak ada data pribadi (lihat 2.3).

Data yang dikarang, oleh kamu sendiri atau oleh AI, tidak dihitung. Nilai plus: minimal satu narasumber (Jalur A) adalah **pemilik** UMKM nyata yang sejenis dengan kasusmu, dan izinnya tercatat. Plus ini menaikkan nilai satu tingkat, hanya kalau hitungan polamu di `03` cocok dengan data di file ini.

## 2. Cara mengerjakan

### 2.1 Wawancara singkat: tanya kejadian, bukan pendapat

Pakai tiga aturan dari Rob Fitzpatrick, *The Mom Test* (2013):

1. Bicarakan hidup dan pekerjaan mereka, bukan ide aplikasimu.
2. Tanyakan kejadian spesifik yang sudah terjadi, bukan pendapat atau rencana ke depan.
3. Lebih banyak mendengar daripada bicara.

Orang cenderung menjawab "iya, bagus" kalau ditanya pendapat, supaya sopan. Kejadian nyata lebih sulit dikarang. Bandingkan:

| Pertanyaan buruk (pendapat atau masa depan) | Pertanyaan baik (kejadian nyata) |
|---|---|
| "Bapak butuh aplikasi tiket servis?" | "Kapan terakhir ada jam pelanggan yang tertukar? Ceritakan dari awal." |
| "Janji ambil sering meleset, ya?" | "Minggu lalu, berapa pelanggan yang datang tapi jamnya belum jadi?" |
| "Berapa lama biasanya servis mesin?" | "Jam terakhir yang diservis mesinnya, masuk hari apa dan selesai hari apa?" |
| "Kalau ada aplikasinya, Bapak mau pakai?" | "Sekarang titipan jam dicatat di mana? Boleh saya lihat?" |

Tips praktis:

- 10 sampai 15 menit per narasumber cukup. Siapkan 6 sampai 8 pertanyaan, pakai minimal 5.
- Setiap jawaban yang menarik, susul dengan "Lalu apa yang Bapak/Ibu lakukan?" atau "Itu terjadi berapa kali bulan ini?"
- Catat angka, nama hari, dan kejadian. Jangan mencatat kesimpulanmu sendiri sebagai jawaban.
- Jangan menceritakan ide aplikasimu sampai wawancara selesai.

### 2.2 Mengumpulkan 20 transaksi

1. Tentukan kolom dulu (minimal 5), misalnya waktu, barang atau jasa, jumlah, harga, dan catatan masalah.
2. Ambil 20 transaksi **berturut-turut**, bukan memilih yang menarik saja. Pilihan yang disaring membuat pola palsu.
3. Tulis sumbernya: buku nota pemilik, rekap kasir, atau pengamatan langsung di jam tertentu.

### 2.3 Izin dan privasi

Repo kamu **public**. Siapa pun bisa membacanya.

- Minta izin lisan, jelaskan bahwa data dipakai untuk tugas kuliah dan akan tampil di internet tanpa nama. Tulis hasilnya: `Izin: ya (lisan)`.
- Pakai kode: narasumber `N1`, pelanggan `P-01`, transaksi `T01`.
- **Jangan** menulis nama lengkap, nomor HP, alamat rumah, plat nomor, atau foto wajah. Jangan mengunggah foto nota yang memuat nama atau nomor pelanggan.
- Nama usaha hanya ditulis kalau pemiliknya mengizinkan. Kalau tidak, tulis jenis dan wilayahnya, misalnya "laundry kiloan dekat kampus".

Dasar hukumnya: UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi.

> [!CAUTION]
> **Data pribadi nyata di repo menurunkan nilai.** Kalau nama lengkap, nomor HP, alamat rumah, plat nomor, atau foto wajah narasumber atau pelanggan ada di file mana pun di repo, kriteria *Pattern & data lapangan* di PTS langsung bernilai Kurang. Di PAS, data pribadi nyata di repo atau di video membuat kriteria *Prototipe* langsung Kurang.

### 2.4 Peran AI minggu ini

AI boleh membantu menyusun daftar pertanyaan atau memeriksa apakah pertanyaanmu menanyakan pendapat. AI **tidak boleh** mengarang jawaban atau transaksi. Catat pemakaiannya di `prompt-journal.md`.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto** (kios servis jam kecil; masalahnya: jam pelanggan tertukar dan janji ambil sering meleset). Kasus ini tidak ada di bank kasus. **Data fiktif untuk keperluan pembelajaran.** Contoh ini memakai Jalur B.

**Jalur:** B (transaksi)

**Sumber dan izin:** buku nota Pak Darto, 20 tiket berturut-turut sejak Senin pekan pertama pengamatan. Disalin di kios dengan izin lisan Pak Darto (`Izin: ya (lisan)`). Nama dan nomor HP pelanggan tidak disalin. Hari ditulis sebagai "hari ke-": hari ke-1 = Senin, hari ke-7 = Minggu (kios tutup).

<details>
<summary><b>Lihat 20 baris transaksi contoh</b></summary>

| Kode | Masuk (hari ke-) | Pekerjaan | Ciri jam | Janji ambil (hari ke-) | Selesai (hari ke-) | Biaya (Rp) | Catatan |
|---|---|---|---|---|---|---|---|
| T01 | 1 | Baterai | analog perak, rantai | 1 | 1 | 25.000 | |
| T02 | 1 | Mesin | analog hitam, kulit | 3 | 4 | 150.000 | pelanggan datang hari ke-3, belum jadi |
| T03 | 2 | Tali | digital hitam, karet | 2 | 2 | 35.000 | |
| T04 | 2 | Kaca | analog emas, rantai | 4 | 3 | 60.000 | |
| T05 | 2 | Baterai | digital biru, karet | 2 | 2 | 25.000 | |
| T06 | 3 | Mesin | analog hitam, kulit | 5 | 8 | 150.000 | tertukar dengan T02 |
| T07 | 3 | Baterai | analog putih, kulit | 3 | 3 | 25.000 | |
| T08 | 4 | Kaca | digital hitam, karet | 6 | 5 | 60.000 | |
| T09 | 4 | Baterai | analog perak, rantai | 4 | 4 | 25.000 | |
| T10 | 4 | Tali | analog cokelat, kulit | 4 | 4 | 40.000 | |
| T11 | 5 | Mesin + Kaca | analog perak, rantai | 8 | 10 | 200.000 | pelanggan tanya lewat WA 2 kali |
| T12 | 5 | Baterai | digital hitam, karet | 5 | 5 | 25.000 | |
| T13 | 6 | Kaca | analog emas, kulit | 8 | 8 | 60.000 | |
| T14 | 6 | Baterai | analog hitam, kulit | 6 | 6 | 25.000 | |
| T15 | 8 | Mesin | analog hitam, kulit | 10 | 11 | 150.000 | hampir tertukar dengan T16 |
| T16 | 8 | Kaca | analog hitam, kulit | 10 | 9 | 60.000 | hampir tertukar dengan T15 |
| T17 | 9 | Tali | digital putih, karet | 9 | 9 | 35.000 | |
| T18 | 9 | Baterai | analog emas, rantai | 9 | 9 | 25.000 | |
| T19 | 10 | Mesin | digital hitam, karet | 12 | 13 | 150.000 | |
| T20 | 11 | Baterai | analog perak, kulit | 11 | 11 | 25.000 | |

</details>

**Temuan awal**

| Kode | Temuan | Bukti |
|---|---|---|
| TA1 | Ganti baterai dan ganti tali selalu selesai di hari yang sama dengan hari masuk. | T01, T03, T05, T07, T09, T10, T12, T14, T17, T18, T20 |
| TA2 | Janji ambil yang meleset selalu pekerjaan mesin. | T02, T06, T11, T15, T19 |
| TA3 | Jam yang tertukar atau hampir tertukar sama-sama analog hitam bertali kulit, dan semuanya menginap. | T02, T06, T15, T16 |

Perhatikan: temuan awal hanya menyebut apa yang terlihat. Menghitung dan menyimpulkan baru dilakukan di `03`.

## 4. Cek sebelum commit

- [ ] Satu jalur sudah lengkap: 3 narasumber dengan masing-masing 5 pertanyaan dan 1 kutipan, **atau** 20 baris transaksi dengan 5 kolom.
- [ ] Setiap pertanyaan menanyakan kejadian yang sudah terjadi, bukan pendapat atau rencana.
- [ ] Ada 3 temuan awal dan setiap temuan menyebut kode buktinya.
- [ ] Tidak ada nama lengkap, nomor HP, alamat, plat nomor, atau foto wajah di file ini.
- [ ] Bagian jalur yang tidak dipakai (5.3A atau 5.3B) sudah dihapus.

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

### 5.1 Jalur yang dipilih

`A (narasumber)`

### 5.2 Sumber dan izin

`Data didapat dari wawancara langsung dengan 4 narasumber pada minggu PTS−4. Namun wawancara pada N4 dilakukan menyusul. Narasumber yaitu pemilik dan pengelola kontrakan petak keluarga (N1), serta tiga penyewa di kontrakan yang sama (N2, N3, dan N4). Setiap narasumber diberi tahu bahwa jawabannya dipakai untuk tugas kuliah dan ditulis di internet tanpa nama, nomor HP, atau alamat. Keempatnya memberi izin lisan`

### 5.3A Narasumber (hapus bagian ini kalau memakai Jalur B)

#### N1

| | |
|---|---|
| Peran | `Pemilik dan pengelola kontrakan petak` |
| Hubungan dengan kasus | `Pemilik usaha sewa bulanan sejenis kos-kosan yang menagih dan mengingat pembayaran semua unit` |
| Cara dan lama | `tatap muka, 20 menit` |
| Izin | `ya (lisan)` |

| No | Pertanyaan | Jawaban ringkas |
|---|---|---|
| 1 | `Saat ini ada berapa unit yang disewakan, tipe apa saja, dan berapa sewa per bulan tiap tipe?` | `Ada 6 unit. Tipe 1 petak Rp500.000 per bulan, tipe 3 petak Rp1.000.000 per bulan.` |
| 2 | `Sekarang unit-unit itu jatuh temponya tanggal berapa saja?` | `Tanggal bayar tiap penyewa berbeda, mengikuti tanggal masuk: ada di awal bulan (tanggal 3), di tengah bulan, dan di akhir bulan (tanggal 28).` |
| 3 | `Kalau ada penyewa yang membayar, biasanya dicatat atau diingat dengan cara apa?` | `Hanya diingat. Tidak ada catatan atau kuitansi. Kadang terlihat dari chat WA, tetapi hanya untuk penyewa yang punya WA.` |
| 4 | `Bulan lalu, berapa yang bayar tepat di tanggalnya dan berapa yang lewat?` | `Kebanyakan tepat waktu walaupun tetap ada penyewa yang suka telat, sehingga harus ditanya dulu dan telatnya paling cepat 2 sampai 3 hari.` |
| 5 | `Yang paling lama lewat dari jatuh tempo bulan lalu berapa hari, dan apa yang dilakukan?` | `Bulan lalu ada yang sudah lewat seminggu belum bayar. Hanya ditagih lewat WA.` |
| 6 | `Kapan terakhir ragu apakah satu unit sudah bayar atau belum?` | `Penyewa membayar ke anak pemilik, lalu anak pemilik lupa memberi tahu. Penyewa ditagih lagi, padahal sudah bayar; pemilik harus menanyakan ke anaknya dulu.` |
| 7 | `Apakah ada biaya lain yang ditagih tiap bulan, misalnya listrik, air, atau sampah?` | `Tidak ada. Listrik, air, dan sampah dulu masih bersama, sekarang sudah dibayar masing-masing penyewa.` |
| 8 | `Pernah ada penyewa yang membayar sebagian dulu, lalu sisanya menyusul? Bagaimana dicatat?` | `Pernah. Tidak dicatat, hanya diingat; kalau sudah telat sekali baru ditanyakan lagi.` |
| 9 | `Bulan lalu dari 6 unit, berapa yang bayarnya lewat dari tanggal? Terus jatuh tempo 6 unit itu tanggal berapa aja?` | `Bulan lalu cuma 1 unit yang telat bayar, 5 unit lainnya bayar tepat waktu. Tanggal jatuh tempo tiap unit tidak disebutkan satu per satu.` |

Kutipan langsung: "`Yang nyewa cuma diinget aja udah bayar apa belomnya. Belom ada catetan apa kuitansi.`"

#### N2

| | |
|---|---|
| Peran | `Penyewa unit tipe 3 petak` |
| Hubungan dengan kasus | `Penyewa yang membayar sewa bulanan ke N1` |
| Cara dan lama | `Tatap muka, 15 menit` |
| Izin | `ya (lisan)` |

| No | Pertanyaan | Jawaban ringkas |
|---|---|---|
| 1 | `Sudah berapa lama tinggal di sini, dan tiap bulan bayar tanggal berapa?` | `Sekitar 2 tahun. Biasanya bayar tanggal 4.` |
| 2 | `Biasanya bayar dengan cara apa, tunai atau transfer?` | `Uang tunai, diberikan langsung ke anak pemilik.` |
| 3 | `Setelah bayar, biasanya mendapat bukti apa? Misalnya kuitansi, chat, atau tidak ada?` | `Tidak ada kuitansi atau lainnya. Paling-paling chat bahwa uang sudah diterima.` |
| 4 | `Pernah ditanya atau ditagih lagi padahal sudah bayar? Kalau pernah, bagaimana kejadiannya?` | `Pernah. Sudah bayar ke anak pemilik, tetapi anak pemilik belum memberi tahu, jadi masih ditagih. Setelah dijelaskan, tidak ditagih lagi.` |
| 5 | `Bagaimana Anda tahu berapa yang harus dibayar bulan ini? Apakah jumlahnya selalu sama?` | `Jumlahnya sama sejak awal tinggal.` |
| 6 | `Pernah membayar lewat dari tanggalnya? Kalau pernah, waktu itu ada aturan tambahan atau denda dari pemilik?` | `Pernah lewat, tetapi membayar dengan jumlah biasa, tanpa denda.` |

Kutipan langsung: "`Saya udah bayar tapi masih ditagih, ternyata anaknya belom bilang kalo saya udah bayar.`"

#### N3

| | |
|---|---|
| Peran | `Penyewa unit tipe 1 petak` |
| Hubungan dengan kasus | `Penyewa yang membayar sewa bulanan ke N1` |
| Cara dan lama | `Tatap muka, 15 menit` |
| Izin | `ya (lisan)` |

| No | Pertanyaan | Jawaban ringkas |
|---|---|---|
| 1 | `Sudah berapa lama tinggal di sini, dan tiap bulan bayar tanggal berapa?` | `Sudah lebih dari 10 tahun. Bayar di awal bulan, tanggal 3.` |
| 2 | `Biasanya bayar dengan cara apa, tunai atau transfer?` | `Tunai, karena rumahnya dekat. Pemilik sudah kenal dan tahu tanggalnya.` |
| 3 | `Setelah bayar, biasanya mendapat bukti apa? Misalnya kuitansi, chat, atau tidak ada?` | `Tidak ada, hanya lisan. Tidak punya WA pemilik dan kalau ada keperluan langsung bicara dengan pemilik.` |
| 4 | `Pernah ditanya atau ditagih lagi padahal sudah bayar? Kalau pernah, bagaimana kejadiannya?` | `Tidak pernah.` |
| 5 | `Bagaimana Anda tahu berapa yang harus dibayar bulan ini? Apakah jumlahnya selalu sama?` | `Jumlahnya sama. Kalau harga naik, diberi tahu dulu dan baru berlaku bulan berikutnya. Dalam 10 tahun lebih hanya naik sedikit.` |
| 6 | `Pernah membayar lewat dari tanggalnya? Kalau pernah, waktu itu ada aturan tambahan atau denda dari pemilik?` | `Tidak pernah telat dan tidak pernah diberi tahu soal denda.` |

Kutipan langsung: "`Engga ada, cuma lewat lisan doang.`"

#### N4

| | |
|---|---|
| Peran | `Penyewa unit tipe 3 petak` |
| Hubungan dengan kasus | `Penyewa yang membayar sewa bulanan ke N1` |
| Cara dan lama | `Tatap muka, 10 menit` |
| Izin | `ya (lisan)` |

| No | Pertanyaan | Jawaban ringkas |
|---|---|---|
| 1 | `Sudah berapa lama tinggal di sini, dan tiap bulan bayar tanggal berapa?` | `Sekitar 1 tahun. Masuk tanggal 15, jadi setiap bulan bayar di tanggal yang sama.` |
| 2 | `Biasanya bayar dengan cara apa, tunai atau transfer?` | `Bayar langsung ke pemilik.` |
| 3 | `Setelah bayar, biasanya mendapat bukti apa? Misalnya kuitansi, chat, atau tidak ada?` | `Tidak pernah diberi bukti. Tidak lewat WA juga karena tidak punya WA pemilik.` |
| 4 | `Pernah ditanya atau ditagih lagi padahal sudah bayar? Kalau pernah, bagaimana kejadiannya?` | `Belum pernah, pemilik selalu ingat.` |
| 5 | `Bagaimana Anda tahu berapa yang harus dibayar bulan ini? Apakah jumlahnya selalu sama?` | `Sejak awal harganya Rp1.000.000.` |
| 6 | `Pernah membayar lewat dari tanggalnya? Kalau pernah, waktu itu ada aturan tambahan atau denda dari pemilik?` | `Belum pernah telat dan tidak pernah mendengar ada denda.` |

Kutipan langsung: "`Kalo bayar seinget aku ga pernah dikasih bukti. Ga pernah lewat wa juga soalnya aku juga ga punya nomornya`"

### 5.4 Temuan awal

| Kode | Temuan | Bukti |
|---|---|---|
| TA1 | `Pembayaran sewa tidak punya bukti tertulis: tidak ada buku catatan atau kuitansi; status bayar hanya diingat, kadang dilihat dari chat WA, dan ada penyewa yang tidak punya WA.` | `N1 (no. 3, 8), N2 (no. 3), N3 (no. 3), N4 (no. 3)` |
| TA2 | `Tanggal jatuh tempo berbeda-beda per unit, mengikuti tanggal penyewa masuk (tanggal 3, 4, tengah bulan, 28), dan besar sewa mengikuti tipe unit (1 petak Rp500.000, 3 petak Rp1.000.000).` | `N1 (no. 1, 2), N2 (no. 1), N3 (no. 1), N4 (no. 1)` |
| TA3 | `Uang sewa bisa diterima oleh orang selain pemilik (anak pemilik); kalau tidak diteruskan informasinya, penyewa yang sudah bayar ditagih lagi.` | `N1 (no. 6), N2 (no. 2, 4)` |
| TA4 | `Keterlambatan bayar terjadi (2 sampai 3 hari, pernah sampai seminggu) dan pembayaran sebagian pernah terjadi, tetapi belum ada aturan denda; penagihan hanya lewat WA atau ditanya langsung.` | `N1 (no. 4, 5, 8), N2 (no. 6), N3 (no. 6), N4 (no. 6)` |
