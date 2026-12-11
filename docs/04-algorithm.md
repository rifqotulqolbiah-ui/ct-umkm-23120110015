# 04 · Algorithm Design: Flowchart dan Pseudocode per Fitur Wajib

**Minggu:** PTS−1 · **Dinilai di:** PTS, kriteria *Algorithm (flowchart + pseudocode)* (15 poin)

> [!TIP]
> **Pilar CT yang dilatih: Algorithm Design.** Setiap Fitur Wajib ditulis sebagai langkah yang cukup kaku untuk diterjemahkan ke kode, dan cukup jelas untuk dibaca pemilik UMKM. Bagian kasus tepi melatih **Evaluation**: kamu mencari di mana algoritmamu bisa salah sebelum kodenya ada.

## 1. Yang harus ada

Untuk **setiap** Fitur Wajib (FW1, FW2, dan seterusnya, sama dengan README bagian 5), ada empat bagian:

- [ ] **Input dan output**: data apa yang masuk (nama atribut dari `03`) dan apa yang keluar, termasuk pesan galat.
- [ ] **1 flowchart Mermaid** dengan node `Mulai` dan `Selesai`, dan **minimal 1 keputusan** (belah ketupat) yang punya **tepat 2 cabang berlabel** (misalnya `Ya` dan `Tidak`).
- [ ] **Pseudocode** yang memakai **nama atribut yang sama persis** dengan model data di `03`.
- [ ] **Minimal 1 kasus tepi**, dengan hasil yang diharapkan.

Ditambah satu bagian untuk seluruh file:

- [ ] **1 uji tangan** untuk FW yang paling rumit: satu contoh input yang kamu jalankan sendiri baris demi baris sampai keluar output.

## 2. Cara mengerjakan

### 2.1 Aturan pseudocode

- Kata kunci: `JIKA ... MAKA ... SELAIN ITU`, `UNTUK SETIAP ... DALAM ...`, `SELAMA`, `KEMBALIKAN`. Nama proses ditulis `NAMA_PROSES(input)`.
- Satu langkah satu baris. Isi blok ditulis menjorok.
- Tidak ada kata yang tidak bisa diprogram: "secukupnya", "segera", "biasanya", "kalau perlu".
- Angka aturan ditulis jelas, dan asalnya ada di `03` (misalnya `estimasiHari` dari pola P2).

### 2.2 Aturan flowchart

- Oval untuk mulai dan selesai: `S(["Mulai"])`. Kotak untuk langkah: `A["Hitung total"]`. Belah ketupat untuk keputusan: `D{"Stok kurang dari 5?"}`.
- Setiap keputusan punya tepat 2 cabang berlabel: `D -- "Ya" --> ...` dan `D -- "Tidak" --> ...`. Cabang tanpa label adalah tempat bug bersembunyi.
- Perulangan digambar sebagai panah yang kembali ke keputusan sebelumnya.
- Label selalu diberi tanda kutip, dan jangan memakai `end` sebagai ID node.

### 2.3 Mencari kasus tepi

Bug paling sering muncul di batas, bukan di tengah. Tanyakan untuk setiap input:

- Bagaimana kalau kosong, nol, atau negatif?
- Bagaimana kalau tepat di batas aturan, dan satu langkah di luar batas?
- Bagaimana kalau datanya sangat banyak atau sangat besar?
- Bagaimana kalau ada dua pilihan sekaligus, atau data yang sama dimasukkan dua kali?
- Bagaimana kalau hasilnya jatuh di hari libur atau jam tutup?

Kasus tepi di sini menjadi bahan kasus uji di `05-testing.md`.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**. **Data fiktif untuk keperluan pembelajaran.** Contoh ini hanya menunjukkan **satu** fitur (FW2), dan FW2 juga dipilih untuk uji tangan karena paling rumit. File milikmu memuat empat bagian untuk **setiap** FW, ditambah satu uji tangan.

### FW2 · Janji ambil otomatis

**Input:** `tglMasuk` (tanggal), `kodePekerjaan` (daftar kode), tabel `JENIS_PEKERJAAN` (`kode`, `estimasiHari`).
**Output:** `janjiAmbil` (tanggal), atau pesan galat. Kios tutup hari Minggu, jadi lama pengerjaan dihitung dalam hari kerja.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca tglMasuk dan kodePekerjaan"]
    I --> D1{"kodePekerjaan kosong?"}
    D1 -- "Ya" --> E1["Tampilkan galat: Pilih minimal satu pekerjaan"]
    E1 --> X(["Selesai"])
    D1 -- "Tidak" --> L0["lama ← 0"]
    L0 --> D2{"Masih ada kode yang belum dicek?"}
    D2 -- "Ya" --> D3{"Kode ada di JENIS_PEKERJAAN?"}
    D3 -- "Tidak" --> E2["Tampilkan galat: Pekerjaan tidak dikenal"]
    E2 --> X
    D3 -- "Ya" --> M["lama ← MAKS(lama, estimasiHari)"]
    M --> D2
    D2 -- "Tidak" --> J0["janjiAmbil ← tglMasuk; sisa ← lama"]
    J0 --> D4{"sisa > 0?"}
    D4 -- "Ya" --> J1["janjiAmbil ← janjiAmbil + 1 hari"]
    J1 --> D5{"janjiAmbil hari Minggu?"}
    D5 -- "Ya" --> D4
    D5 -- "Tidak" --> J2["sisa ← sisa - 1"]
    J2 --> D4
    D4 -- "Tidak" --> O["Tampilkan janjiAmbil"]
    O --> X
```

**Pseudocode**

```text
HITUNG_JANJI_AMBIL(tglMasuk, kodePekerjaan, JENIS_PEKERJAAN)
  JIKA kodePekerjaan kosong MAKA
    KEMBALIKAN galat "Pilih minimal satu pekerjaan"
  lama ← 0
  UNTUK SETIAP kode DALAM kodePekerjaan
    JIKA kode tidak ada di JENIS_PEKERJAAN MAKA
      KEMBALIKAN galat "Pekerjaan tidak dikenal: " + kode
    lama ← MAKS(lama, JENIS_PEKERJAAN[kode].estimasiHari)
  janjiAmbil ← tglMasuk
  sisa ← lama
  SELAMA sisa > 0
    janjiAmbil ← janjiAmbil + 1 hari
    JIKA janjiAmbil bukan hari Minggu MAKA
      sisa ← sisa - 1
  KEMBALIKAN janjiAmbil
```

`MAKS`, bukan jumlah: jam T11 (mesin dan kaca) selesai dalam 4 hari kerja, sama dengan lama mesin saja. Cek ke data `01`: dengan aturan ini, 20 dari 20 tiket contoh selesai paling lambat pada janji ambilnya.

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | `kodePekerjaan` kosong | Galat "Pilih minimal satu pekerjaan"; tiket tidak disimpan | FW1: setiap tiket memuat pekerjaan |
| K2 | Masuk Sabtu, pekerjaan `KCA` (1 hari) | `janjiAmbil` = Senin, Minggu dilewati | Kios tutup Minggu (`01`) |
| K3 | Pekerjaan `MSN` dan `KCA` sekaligus | `lama` = 4, bukan 5 | Pola P2 dan tiket T11 |

**Uji tangan (FW2, fitur paling rumit):** masuk Rabu, `kodePekerjaan` = `["MSN", "KCA"]`

| Langkah | `lama` | `janjiAmbil` | `sisa` |
|---|---|---|---|
| Kode `MSN`: MAKS(0, 4) | 4 | | |
| Kode `KCA`: MAKS(4, 1) | 4 | | |
| Mulai hitung hari | 4 | Rabu | 4 |
| +1 hari | 4 | Kamis | 3 |
| +1 hari | 4 | Jumat | 2 |
| +1 hari | 4 | Sabtu | 1 |
| +1 hari, Minggu dilewati | 4 | Minggu | 1 |
| +1 hari | 4 | Senin | 0 |

Output: `janjiAmbil` = **Senin**.

## 4. Cek sebelum commit

- [ ] Setiap FW di README punya bagian di file ini.
- [ ] Setiap flowchart punya Mulai, Selesai, dan keputusan dengan dua cabang berlabel, serta tampil sebagai gambar di github.com.
- [ ] Nama atribut di pseudocode sama persis dengan model data di `03`.
- [ ] Setiap FW punya minimal 1 kasus tepi, dan ada 1 uji tangan untuk FW paling rumit yang sudah kujalankan sendiri.
- [ ] Langkah dan keputusan di flowchart sama dengan pseudocode-nya (cek diri, supaya kode nanti tidak bingung mengikuti yang mana).

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

Salin blok FW di bawah ini sekali untuk setiap FW. Nomori kasus tepi berurutan di seluruh file (K1, K2, dan seterusnya). Uji tangan ditulis sekali saja, di bagian paling bawah.

### FW1 · Data kamar & penghuni

**Input:** `kodeUnit` (teks), `tipe` (teks: 1 petak / 3 petak), `hargaSewa` (angka), `panggilanPenyewa` (teks), `tglMasuk` (tanggal)
**Output:** data UNIT tersimpan, atau pesan galat "Data belum lengkap", "Kode unit sudah dipakai", "Tipe harus 1 petak atau 3 petak", atau "Harga sewa tidak sesuai tipe".

**Flowchart**

```mermaid
%%{init: {'flowchart': {'curve': 'step', 'nodeSpacing': 40, 'rankSpacing': 50}}}%%
flowchart TD
    S(["Mulai"]) --> I["Baca semua input"]
    I --> D1{"Ada data kosong?"}
    D1 -- "YA" --> E1["Galat: Data belum lengkap"]
    D1 -- "TIDAK" --> D2{"kodeUnit sudah ada?"}
    D2 -- "YA" --> E2["Galat: Kode unit sudah dipakai"]
    D2 -- "TIDAK" --> D3{"tipe = 1 petak atau 3 petak?"}
    D3 -- "TIDAK" --> E3["Galat: Tipe harus 1 petak atau 3 petak"]
    D3 -- "YA" --> D4{"hargaSewa sesuai tipe?<br/>1 petak = 500000<br/>3 petak = 1000000"}
    D4 -- "TIDAK" --> E4["Galat: Harga sewa tidak sesuai tipe"]
    D4 -- "YA" --> A["Simpan UNIT baru"]
    E1 --> X(["Selesai"])
    E2 --> X
    E3 --> X
    E4 --> X
    A --> X
    classDef galat fill:#fde2e2,stroke:#c0392b,color:#000
    class E1,E2,E3,E4 galat
```

**Pseudocode**

```text
SIMPAN_UNIT(kodeUnit, tipe, hargaSewa, panggilanPenyewa, tglMasuk)
  JIKA ada input kosong MAKA
    KEMBALIKAN galat "Data belum lengkap"
  JIKA kodeUnit sudah ada di daftar UNIT MAKA
    KEMBALIKAN galat "Kode unit sudah dipakai"
  JIKA tipe bukan "1 petak" dan bukan "3 petak" MAKA
    KEMBALIKAN galat "Tipe harus 1 petak atau 3 petak"
  JIKA hargaSewa tidak sesuai tipe MAKA
    KEMBALIKAN galat "Harga sewa tidak sesuai tipe"
  tambahkan UNIT baru (kodeUnit, tipe, hargaSewa, panggilanPenyewa, tglMasuk)
  KEMBALIKAN "Data unit tersimpan"
```

Harga mengikuti tipe: `1 petak` = 500000, `3 petak` = 1000000. Nilai `0` otomatis ditolak karena tidak sama dengan harga tipe mana pun.

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | `kodeUnit` `U-04` sudah ada, lalu dipakai lagi | Galat "Kode unit sudah dipakai"; tidak disimpan | `kodeUnit` adalah PK di 5.2 |
| K2 | `hargaSewa` = `0` | Galat "Harga sewa tidak sesuai tipe" | N1 no. 1: sewa Rp500.000 atau Rp1.000.000 |
| K3 | `tipe` = `3 petak`, `hargaSewa` = `500000` | Galat "Harga sewa tidak sesuai tipe" | 5.2: harga mengikuti tipe |

### FW2 · Tagihan bulanan

**Input:** `kodeUnit` (teks), `bulan` (teks, misalnya `2026-12`), data UNIT (`hargaSewa`, `tglMasuk`)
**Output:** TAGIHAN baru (`kodeTagihan`, `jatuhTempo`, `jumlah`, `status` = `belum`, `jumlahDibayar` = 0), atau pesan galat "Unit tidak ditemukan" atau "Tagihan bulan ini sudah dibuat".

**Flowchart**

```mermaid
%%{init: {'flowchart': {'curve': 'step', 'nodeSpacing': 40, 'rankSpacing': 50}}}%%
flowchart TD
    S(["Mulai"]) --> I["Baca kodeUnit dan bulan"]
    I --> D1{"kodeUnit ada di UNIT?"}
    D1 -- "TIDAK" --> E1["Galat: Unit tidak ditemukan"]
    D1 -- "YA" --> K["kodeTagihan ← kodeUnit + bulan"]
    K --> D2{"kodeTagihan sudah ada?"}
    D2 -- "YA" --> E2["Galat: Tagihan bulan ini sudah dibuat"]
    D2 -- "TIDAK" --> H["hari ← tanggal dari tglMasuk<br/>batas ← jumlah hari dalam bulan"]
    H --> D3{"hari lebih dari batas?"}
    D3 -- "YA" --> H2["hari ← batas"]
    D3 -- "TIDAK" --> J["jatuhTempo ← tanggal hari di bulan"]
    H2 --> J
    J --> T["jumlah ← hargaSewa<br/>status ← belum<br/>jumlahDibayar ← 0<br/>dendaPerHari ← 0"]
    T --> O["Simpan TAGIHAN"]
    E1 --> X(["Selesai"])
    E2 --> X
    O --> X
    classDef galat fill:#fde2e2,stroke:#c0392b,color:#000
    class E1,E2 galat
```

**Pseudocode**

```text
BUAT_TAGIHAN(kodeUnit, bulan)
  JIKA kodeUnit tidak ada di daftar UNIT MAKA
    KEMBALIKAN galat "Unit tidak ditemukan"
  unit ← UNIT dengan kodeUnit itu
  kodeTagihan ← kodeUnit + "-" + bulan
  JIKA kodeTagihan sudah ada di daftar TAGIHAN MAKA
    KEMBALIKAN galat "Tagihan bulan ini sudah dibuat"
  hari ← tanggal dari unit.tglMasuk
  batas ← JUMLAH_HARI(bulan)
  JIKA hari > batas MAKA
    hari ← batas
  jatuhTempo ← TANGGAL(bulan, hari)
  simpan TAGIHAN (kodeTagihan, kodeUnit, bulan, jatuhTempo,
                  jumlah ← unit.hargaSewa, status ← "belum",
                  jumlahDibayar ← 0, tglBayar ← kosong,
                  diterimaOleh ← kosong, dendaPerHari ← 0)
  KEMBALIKAN TAGIHAN
```

Jatuh tempo mengikuti tanggal masuk, dan dipotong ke hari terakhir bulan itu bila tanggal masuk lebih besar dari jumlah hari bulan tersebut.

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K4 | Masuk tanggal 31, tagihan Februari 2027 | `jatuhTempo` = 28 Februari 2027 | N1 no. 2, N4 no. 1: jatuh tempo mengikuti tanggal masuk |
| K5 | Tagihan `U-04-2026-12` dibuat dua kali | Galat "Tagihan bulan ini sudah dibuat"; tidak ada tagihan dobel | N1 no. 6, N2 no. 4 |
| K6 | `hargaSewa` naik setelah tagihan dibuat | `jumlah` bulan ini tetap; harga baru mulai bulan depan | N3 no. 5 |

### FW3 · Status belum / sebagian / lunas

**Input:** `kodeTagihan` (teks), `jumlahBayar` (angka, nominal kali ini), `tglBayar` (tanggal), `diterimaOleh` (teks: pemilik / anak pemilik)
**Output:** `jumlahDibayar` bertambah dan `status` TAGIHAN menjadi `sebagian` atau `lunas`, atau pesan galat "Tagihan tidak ditemukan", "Tagihan sudah lunas", "Isi siapa yang menerima uang", atau "Jumlah bayar harus 1 sampai sisa tagihan".

**Flowchart**

```mermaid
%%{init: {'flowchart': {'curve': 'step', 'nodeSpacing': 40, 'rankSpacing': 50}}}%%
flowchart TD
    S(["Mulai"]) --> I["Baca kodeTagihan, jumlahBayar,<br/>tglBayar, diterimaOleh"]
    I --> D1{"kodeTagihan ada?"}
    D1 -- "TIDAK" --> E1["Galat: Tagihan tidak ditemukan"]
    D1 -- "YA" --> D2{"status sudah lunas?"}
    D2 -- "YA" --> E2["Galat: Tagihan sudah lunas"]
    D2 -- "TIDAK" --> D3{"diterimaOleh kosong?"}
    D3 -- "YA" --> E3["Galat: Isi siapa yang menerima uang"]
    D3 -- "TIDAK" --> R["sisa ← jumlah - jumlahDibayar"]
    R --> D4{"jumlahBayar antara<br/>1 dan sisa?"}
    D4 -- "TIDAK" --> E4["Galat: Jumlah bayar harus 1 sampai sisa tagihan"]
    D4 -- "YA" --> A["jumlahDibayar ← jumlahDibayar + jumlahBayar<br/>simpan tglBayar dan diterimaOleh"]
    A --> D5{"jumlahDibayar = jumlah?"}
    D5 -- "YA" --> L["status ← lunas"]
    D5 -- "TIDAK" --> P["status ← sebagian"]
    L --> O["Simpan TAGIHAN"]
    P --> O
    E1 --> X(["Selesai"])
    E2 --> X
    E3 --> X
    E4 --> X
    O --> X
    classDef galat fill:#fde2e2,stroke:#c0392b,color:#000
    class E1,E2,E3,E4 galat
```

**Pseudocode**

```text
CATAT_PEMBAYARAN(kodeTagihan, jumlahBayar, tglBayar, diterimaOleh)
  JIKA kodeTagihan tidak ada di daftar TAGIHAN MAKA
    KEMBALIKAN galat "Tagihan tidak ditemukan"
  tagihan ← TAGIHAN dengan kodeTagihan itu
  JIKA tagihan.status = "lunas" MAKA
    KEMBALIKAN galat "Tagihan sudah lunas"
  JIKA diterimaOleh kosong MAKA
    KEMBALIKAN galat "Isi siapa yang menerima uang"
  sisa ← tagihan.jumlah - tagihan.jumlahDibayar
  JIKA jumlahBayar <= 0 ATAU jumlahBayar > sisa MAKA
    KEMBALIKAN galat "Jumlah bayar harus 1 sampai sisa tagihan"
  tagihan.jumlahDibayar ← tagihan.jumlahDibayar + jumlahBayar
  tagihan.tglBayar ← tglBayar
  tagihan.diterimaOleh ← diterimaOleh
  JIKA tagihan.jumlahDibayar = tagihan.jumlah MAKA
    tagihan.status ← "lunas"
  SELAIN ITU
    tagihan.status ← "sebagian"
  simpan tagihan
  KEMBALIKAN tagihan.status + ", dibayar " + tagihan.jumlahDibayar + " dari " + tagihan.jumlah
```

`tglBayar` dan `diterimaOleh` hanya menyimpan pembayaran terakhir. Riwayat tiap cicilan sengaja tidak disimpan (lihat 5.3).

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K7 | Bayar `U-04-2026-12` yang sudah `lunas` | Galat "Tagihan sudah lunas"; data tidak berubah | P1, N2 no. 4 |
| K8 | Uang diterima anak pemilik, `diterimaOleh` kosong | Galat "Isi siapa yang menerima uang" | P4, N1 no. 6 |
| K9 | Tagihan 1000000, penyewa bayar 500000 | `jumlahDibayar` = 500000, `status` = `sebagian` | N1 no. 8: cicilan |
| K10 | Lanjutan K9, bayar lagi 500000 | `jumlahDibayar` = 1000000, `status` = `lunas` | N1 no. 8; 5.3: riwayat cicilan tidak disimpan |
| K11 | `jumlahBayar` = `0`, negatif, atau melebihi sisa | Galat "Jumlah bayar harus 1 sampai sisa tagihan"; data tidak berubah | Mencegah `jumlahDibayar` melebihi `jumlah` |

**Uji tangan (FW3, fitur paling rumit):** TAGIHAN `U-04-2026-12` (data fiktif) dengan `jumlah` = 1000000, `jumlahDibayar` = 0, `status` = `belum`. Pembayaran 1: 500000 pada 17 Desember 2026, diterima anak pemilik. Pembayaran 2: 500000 pada 24 Desember 2026, diterima pemilik.

| Langkah | `sisa` | `jumlahDibayar` | `status` |
|---|---|---|---|
| Kondisi awal | | 0 | belum |
| Pembayaran 1: kode ada, belum lunas, penerima terisi | | 0 | belum |
| Hitung `sisa` = 1000000 - 0 | 1000000 | 0 | belum |
| `jumlahBayar` 500000 antara 1 dan `sisa`: ya, tambahkan | 1000000 | 500000 | belum |
| `jumlahDibayar` ≠ `jumlah`, jadi `sebagian` | 1000000 | 500000 | sebagian |
| Pembayaran 2: kode ada, belum lunas, penerima terisi | 1000000 | 500000 | sebagian |
| Hitung `sisa` = 1000000 - 500000 | 500000 | 500000 | sebagian |
| `jumlahBayar` 500000 antara 1 dan `sisa`: ya, tambahkan | 500000 | 1000000 | sebagian |
| `jumlahDibayar` = `jumlah`, jadi `lunas` | 500000 | 1000000 | lunas |

Output: `status` = **lunas**, `jumlahDibayar` = 1000000, `tglBayar` = 24 Desember 2026, `diterimaOleh` = pemilik.