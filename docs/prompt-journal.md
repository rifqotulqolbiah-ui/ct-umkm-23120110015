# AI Prompt Journal

**Minggu:** sepanjang proyek, dari kickoff sampai PAS · **Dinilai di:** PTS, kriteria *AI Prompt Journal* (30 poin) dan PAS, kriteria *AI Prompt Journal lanjutan* (15 poin)

> [!TIP]
> **Pilar CT yang dilatih: Evaluation**, ditambah pilar apa pun yang sedang kamu kerjakan saat bertanya ke AI. AI boleh dipakai sebebasnya. Nilaimu datang dari **menemukan dan membuktikan** kesalahannya, bukan dari seberapa sering kamu bertanya.

## 1. Yang harus ada

**Sampai PTS (rilis `v-pts`)**

- [ ] **Minimal 5 entri**, termasuk **minimal 3 kesalahan AI** yang ditemukan dan dikoreksi dengan bukti (aturannya di bawah).

**Sampai PAS (rilis `v-pas`)**

- [ ] **Minimal 3 entri baru** setelah rilis `v-pts`, termasuk **minimal 1 kesalahan AI baru** yang ditemukan dan dikoreksi dengan bukti.

**Setiap entri** memuat tujuh bagian ini, dengan urutan ini: **Tanggal · Tujuan · Prompt · Ringkasan jawaban AI · Penilaian saya · Koreksi & alasan · Pilar CT.**

**Satu entri dihitung sebagai "kesalahan AI dikoreksi"** kalau memenuhi ketiganya:

1. Penilaian saya: `salah` atau `kurang`.
2. Koreksi & alasan menulis **jawaban yang benar** dan **bukti pemeriksaan** yang bisa diulang orang lain: output kode yang kamu jalankan, kode baris data dari `01` (misalnya T05), uji tangan, atau jawaban narasumber.
3. Koreksi itu **dipakai**: sebut file atau commit tempat hasil koreksinya ada.

Penilaian `salah` atau `kurang` tanpa bukti tidak dihitung sebagai kesalahan AI. Dosen boleh menanyakan entri mana pun saat tanya jawab PAS, jadi tulis hanya yang benar-benar kamu alami dan pahami.

Anjuran (tidak dinilai sebagai minimum): sebarkan entri PTS ke minimal 3 pilar CT berbeda, supaya AI dipakai di setiap tahap blueprint, bukan hanya untuk kode.

## 2. Cara mengerjakan

1. **Tulis entri saat itu juga**, bukan di akhir minggu. Prompt dan jawabannya cepat terlupa.
2. **Salin prompt persis** seperti yang kamu kirim. Sebut nama tool AI-nya di awal. Prompt yang sangat panjang boleh dipotong dengan `[...]`, asal bagian pentingnya tetap ada.
3. **Ringkas jawaban AI** dengan kalimatmu sendiri, maksimal 5 kalimat. Kode boleh ditempel kalau pendek.
4. **Periksa sebelum menilai.** Jalankan kodenya, hitung ulang dari datamu, atau telusuri pseudocode-nya dengan satu contoh. Jangan menilai `benar` hanya karena jawabannya terdengar meyakinkan.
5. **Pilih satu pilar CT** yang paling dilatih di entri itu: Decomposition, Pattern Recognition, Abstraction, Algorithm Design, atau Evaluation.
6. Isi tabel rekap di bagian 5 setiap kali menambah entri.

Kesalahan AI yang sering ditemukan mahasiswa:

- Salah menghitung dari tabel yang ditempel ("7 dari 20", padahal 5).
- Mengarang jawaban narasumber atau data yang terdengar masuk akal.
- Flowchart dengan keputusan yang hanya punya satu cabang, atau cabang tanpa label.
- Memakai nama atribut yang tidak ada di model datamu.
- Kode yang lulus untuk contoh biasa tetapi gagal di kasus tepi: input kosong, data dihapus, hari libur.
- Menyebut sumber atau angka statistik yang tidak bisa dicek.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**. **Data fiktif untuk keperluan pembelajaran.** Contoh ini adalah satu entri fase PTS. Kesalahan AI-nya halus: kodenya berjalan tanpa error dan lulus untuk contoh biasa.

### J03 · Nomor tiket otomatis untuk FW1

**Tanggal:** `<tanggal sesi kerja>`, minggu PTS−1

**Tujuan:** Mendapatkan cara membuat nomor tiket berikutnya untuk FW1, lalu menuliskannya di pseudocode FW1.

**Prompt:**

> (tool AI: `<nama tool>`) Saya membuat aplikasi tiket servis jam untuk kios kecil. Data tiket disimpan di localStorage sebagai array objek dengan atribut noTiket, panggilan, ciriJam. Buatkan fungsi JavaScript buatNoTiket(daftarTiket) yang menghasilkan nomor tiket berikutnya dengan format D-001, D-002, dan seterusnya. Nomor tiket tidak boleh dipakai ulang.

**Ringkasan jawaban AI:** AI memberi fungsi yang mengambil panjang daftar tiket, menambah 1, lalu menambahkan nol di depan. Menurut AI, nomornya "selalu bertambah sehingga tidak akan dipakai ulang".

```js
function buatNoTiket(daftarTiket) {
  const urut = daftarTiket.length + 1;
  return "D-" + String(urut).padStart(3, "0");
}
```

**Penilaian saya:** salah

**Koreksi & alasan:**

Nomor hanya bertambah selama tidak ada tiket yang dihapus. Saya menyalin fungsi dari AI ke file `uji-tiket.js`, menambahkan tiga baris di bawah ini (satu tiket dihapus), lalu menjalankan `node uji-tiket.js`:

```js
let daftar = [{ noTiket: "D-001" }, { noTiket: "D-002" }, { noTiket: "D-003" }];
daftar = daftar.filter((t) => t.noTiket !== "D-002"); // D-002 dihapus (salah input)
console.log(buatNoTiket(daftar)); // nomor baru
```

Output: `D-003`. Nomor itu sudah dipakai jam lain. Di kios, label kertas D-003 masih terikat di jam lama, jadi dua jam berlabel sama: persis masalah jam tertukar di pola P3.

Ada dua cara memperbaiki, dan masing-masing sendirian masih bolong:

- "Nomor terbesar di data + 1": kalau tiket terakhir (D-003) yang dihapus, nomor D-003 keluar lagi.
- Penghitung `nomorTerakhir` yang hanya naik: kalau cadangan JSON diimpor di HP lain, penghitung di HP itu masih 0, jadi nomor D-001 keluar lagi padahal sudah ada di data.

Koreksinya memakai keduanya: nomor baru = yang terbesar di antara `nomorTerakhir` dan nomor di data, ditambah 1. `nomorTerakhir` disimpan di koleksi data yang sama (misalnya koleksi `pengaturan`), supaya ikut terekspor. Saya menjalankan `node koreksi-tiket.js`:

```js
const assert = require("node:assert");

// Versi koreksi: lanjut dari yang terbesar di antara penghitung dan nomor yang ada di data
function nomorDari(noTiket) {
  return Number(noTiket.slice(2)); // "D-017" menjadi 17
}

function buatNoTiket(daftarTiket, nomorTerakhir) {
  let terbesar = nomorTerakhir;
  for (const t of daftarTiket) {
    terbesar = Math.max(terbesar, nomorDari(t.noTiket));
  }
  const urut = terbesar + 1;
  return { noTiket: "D-" + String(urut).padStart(3, "0"), nomorTerakhir: urut };
}

const tiga = [{ noTiket: "D-001" }, { noTiket: "D-002" }, { noTiket: "D-003" }];

// 1. D-002 dihapus
let daftar = tiga.filter((t) => t.noTiket !== "D-002");
assert.strictEqual(buatNoTiket(daftar, 3).noTiket, "D-004");

// 2. Tiket terakhir (D-003) dihapus: nomor D-003 tidak boleh keluar lagi
daftar = tiga.filter((t) => t.noTiket !== "D-003");
assert.strictEqual(buatNoTiket(daftar, 3).noTiket, "D-004");

// 3. Cadangan diimpor di HP lain: penghitung di HP itu masih 0
assert.strictEqual(buatNoTiket(tiga, 0).noTiket, "D-004");

// 4. Lewat 999
assert.strictEqual(buatNoTiket([{ noTiket: "D-999" }], 999).noTiket, "D-1000");
assert.strictEqual(buatNoTiket([{ noTiket: "D-1000" }], 0).noTiket, "D-1001");

console.log("semua uji lulus");
```

Output: `semua uji lulus`. Keempat uji mewakili hapus di tengah, hapus tiket terakhir, impor di HP lain, dan nomor di atas 999. Koreksi ini dipakai di pseudocode FW1 (`04-algorithm.md`) dan menjadi kasus uji U01 di `05-testing.md`.

**Pilar CT:** Evaluation

## 4. Cek sebelum commit

- [ ] Setiap entri punya ketujuh bagian, dengan prompt yang disalin persis.
- [ ] Setiap penilaian `salah` atau `kurang` punya bukti pemeriksaan yang bisa diulang dan menyebut file atau commit tempat koreksinya dipakai.
- [ ] Tabel rekap sesuai dengan isi entri.
- [ ] Menjelang PTS: minimal 5 entri, termasuk 3 kesalahan AI dikoreksi. Menjelang PAS: minimal 3 entri baru, termasuk 1 kesalahan AI baru.

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

### Rekap

| Fase | Jumlah entri | Kesalahan AI dikoreksi (kode entri) | Pilar CT yang tercakup |
|---|---|---|---|
| PTS | `5` | `J02, J03, J04, J05` | `Pattern Recognition, Decomposition, Abstraction, Evaluation, Algorithm Design` |
| PAS | `<isi>` | `<isi>` | `<isi>` |

### Fase PTS

Salin blok di bawah ini untuk setiap entri. Nomori berurutan (J01, J02, dan seterusnya) dan lanjutkan nomornya di fase PAS.

#### J01 · `Menyusun pertanyaan wawancara untuk N1, N2, dan N3`

**Tanggal:** `10 Desember 2026`, minggu `PTS−4`

**Tujuan:** `Mendapatkan daftar pertanyaan wawancara yang sopan, tidak melanggar privasi, dan menanyakan kejadian nyata, untuk mengisi docs/01-data-lapangan.md.`

**Prompt:**

> (tool AI: `Claude`) `tolong susunkan pertanyaan yang cocok dan tidak menyinggung serta tidak melanggar privasi tapi tetap on point, baik untuk n1 n2 dan n3`

**Ringkasan jawaban AI:** `AI memberi kalimat pembuka untuk meminta izin, 8 pertanyaan untuk pemilik (N1), dan 6 pertanyaan yang sama untuk dua penyewa (N2 dan N3). Pertanyaannya menanyakan kejadian yang sudah terjadi, misalnya pernah ditagih padahal sudah bayar. AI juga menyarankan tidak menanyakan alasan telat bayar dan tidak menyebut nama penghuni. Pertanyaan N1 no. 7 menanyakan apakah ada tagihan lain tiap bulan, seperti listrik, air, atau sampah.`

**Penilaian saya:** `benar`

**Koreksi & alasan:** `Sebagian besar pertanyaan bisa dipakai, tetapi pertanyaan N1 no. 7 menganggap tagihan bulanan bisa berisi listrik, air, atau sampah. Kenyataannya tagihan bulanan hanya uang sewa. Bukti: jawaban N1 no. 7 ("Listrik, air, dan sampah dulu masih bersama, sekarang sudah dibayar masing-masing penyewa"). Selain itu, jawaban N1 no. 4 belum memberi angka pasti, jadi saya menambah pertanyaan N1 no. 9 dan mendapat jawaban 1 dari 6 unit telat bayar bulan lalu. Koreksi dipakai di docs/03-pattern-abstraction.md: listrik, air, dan sampah masuk daftar 5.3 (yang sengaja diabaikan), dan tagihan di model data hanya berisi uang sewa.`

**Pilar CT:** `Pattern Recognition`

#### J02 · `Menyusun pohon masalah untuk docs/02`

**Tanggal:** `10 Desember 2026`, minggu `PTS−3`

**Tujuan:** `Mendapatkan pohon masalah Mermaid dan tabel bukti untuk docs/02-decomposition.md.`

**Prompt:**

> (tool AI: `Claude`) `selanjutkan mari susun pohon masalah yang sebelumnya sudah dijelaskan`

**Ringkasan jawaban AI:** `AI menjelaskan konsep decomposition dan memberi pohon Mermaid dengan 3 cabang: data unit dan penyewa, tagihan bulanan, serta penerimaan dan status pembayaran. FW1, FW2, dan FW3 masing-masing ditandai di satu kotak, dan denda ditandai sebagai Bonus. AI juga memberi tabel bukti dengan kode N dari docs/01.`

**Penilaian saya:** `kurang`

**Koreksi & alasan:** `Kalimat akar di pohon buatan tidak sama dengan kalimat masalah utama di README bagian 2, karena ada bagian yang hilang. Padahal aturannya, kalimat akar harus sama dengan README. Bukti: bandingkan kotak akar di pohon dengan README bagian 2. Saya sudah mengganti kalimat akar dengan kalimat dari README di docs/02-decomposition.md bagian 5.2.`

**Pilar CT:** `Decomposition`

#### J03 · `Menyusun pola dan model data untuk docs/03`

**Tanggal:** `10 Desember 2026`, minggu `PTS−2`

**Tujuan:** `Mengubah temuan wawancara menjadi pola dengan hitungan "x dari y", lalu menyusun model data (entitas, atribut, dan kunci) untuk docs/03-pattern-abstraction.md bagian 5.1 dan 5.2.`

**Prompt:**

> (tool AI: `Claude`) `nih pola yang berulang itu kalo dari yang hasil wawancara yang aku tangkep, ya pernah ada bukti tertulis yang sah dari pemilik kontrakan kalo yang sewa udah pada bayar. terus pemilik juga semua muanya cuma dari ingatan aja jadi gak ada catatan siapa yang udah bayar siapa yang belum, kalo telat juga gak ada sanksi apa apa dari pemilik, tanggal masuk walaupun yang sewa masih dikit tetep harus diisi biar ga ada kesalahan nagih. ini cukup untuk dijadikan`
>
> (tool AI: `Claude`) `ini aku udah isi bagian polanya, kan di contoh itu ada bagian yang d005 nah  terus juga ditulis tidak pernah dipakai ulang, kalau di kasus apa itu tetap masih perlu atau engga ya?`

**Ringkasan jawaban AI:** `AI mengubah tangkapan saya menjadi pola dengan hitungan dan kode bukti dari docs/01. Untuk pola denda, AI menulis "3 dari 3 narasumber" tidak menyebut adanya denda. Lalu AI menyusun model data dengan 2 entitas, yaitu UNIT dan TAGIHAN, beserta atribut, tipe, contoh nilai, dan kunci. Pada atribut hargaSewa, AI hanya menulis contoh nilai 1000000.`

**Penilaian saya:** `kurang`

**Koreksi & alasan:** `Ada dua kekeliruan. Pertama, hitungan pola denda "3 dari 3 narasumber" salah: N1 no. 5 hanya menjawab "ditagih lewat WA" dan N1 tidak ditanya soal denda. Yang menyatakan tidak ada denda hanya penyewa (N2 no. 6, N3 no. 6, N4 no. 6), jadi hitungan yang benar adalah "3 dari 3 penyewa". Kedua, contoh nilai hargaSewa hanya 1000000, padahal N1 no. 1 menyebut dua harga: 1 petak Rp500.000 dan 3 petak Rp1.000.000. Saya menemukan ini saat membandingkan model data dengan jawaban N1 no. 1 dan unit 1 petak saya. Koreksi dipakai di docs/03-pattern-abstraction.md: pola P2 di bagian 5.1, serta atribut hargaSewa dan jumlah di bagian 5.2 yang kini berisi 500000 atau 1000000.`

**Pilar CT:** `Abstraction`

#### J04 · `Menyelaraskan pseudocode FW1-FW3 dengan model data 5.2`

**Tanggal:** `12 Desember 2026`, minggu `PTS−1`

**Tujuan:** `Memeriksa apakah flowchart dan pseudocode FW1 sampai FW3 untuk docs/04-algorithm.md sudah cocok dengan model data UNIT dan TAGIHAN di docs/03 bagian 5.2.`

**Prompt:**

> (tool AI: `Claude`) `bagian yang 5.2 ini dengan bagian yang algorithm pseudocode itu sudah sesuai atau belum?`
>
> (tool AI: `Claude`) `tolong kamu buat bagian yang mencantumkan jumlah bayar yang sudah ada pada dokumen 5.2, karena bagian itu cukup penting dalam kasus ini, tolong kamu tuliskan kode yang sebelumnya sudah aku berikan dan cocokkan dengan data 5.2`

**Ringkasan jawaban AI:** `AI menemukan bahwa 5.2 punya status "sebagian" dan atribut jumlahDibayar, tetapi FW3 versi awal hanya mengenal "belum" dan "lunas" dan tidak punya input nominal bayar. FW2 juga tidak mengisi jumlahDibayar, dan FW1 hanya mengecek hargaSewa lebih dari 0 tanpa memvalidasi tipe. AI lalu menulis ulang FW1 sampai FW3: FW3 diberi input jumlahBayar, perhitungan sisa, dan status sebagian atau lunas, FW2 mengisi jumlahDibayar = 0, dan FW1 memvalidasi tipe serta kecocokan harga dengan tipe. AI juga mencatat kolom "Dipakai oleh" di 5.2 tidak cocok dengan pseudocode, misalnya panggilanPenyewa ditulis dipakai FW3 padahal tidak dibaca.`

**Penilaian saya:** `kurang`

**Koreksi & alasan:** `Versi pertama FW1 sampai FW3 salah karena tidak konsisten dengan model data. N1 no. 8 menyebut cicilan pernah terjadi, dan 5.3 menyatakan FW3 membaca total jumlahDibayar, sehingga FW3 yang hanya "belum" lalu "lunas" tidak bisa mencatat pembayaran sebagian. Saya mencocokkan atribut 5.2 satu per satu dengan variabel di pseudocode, lalu memakai versi revisi. Saya juga menambah kasus tepi cicilan (K9, K10), kasus nominal tidak valid (K11), dan kasus harga tidak sesuai tipe (K3). Aturan harga mengikuti tipe (1 petak Rp500.000, 3 petak Rp1.000.000) saya cek ke N1 no. 1, karena aturan itu dari data lapangan dan bukan keputusan AI. Kolom "Dipakai oleh" di 5.2 saya perbarui agar cocok dengan pseudocode. Koreksi dipakai di docs/04-algorithm.md bagian FW1 sampai FW3 dan di docs/03 tabel 5.2.`

**Pilar CT:** `Evaluation`

#### J05 · `Menyesuaikan format algoritma dengan template dan gaya flowchart`

**Tanggal:** `12 Desember 2026`, minggu `PTS−1`

**Tujuan:** `Membuat flowchart FW1 sampai FW3 yang jelas dan ringkas dengan garis lurus bersiku, lalu merapikan seluruh isian agar formatnya sama dengan contoh pengisian di docs/04-algorithm.md.`

**Prompt:**

> (tool AI: `Claude`) `apa kamu bisa buatkan flowcharnya seperti ini, jadi grinya itu lurus bukan menyerupai garis lengkung`
>
> (tool AI: `Claude`) `tolong bagian yang isianmu cara penulisannya disamakan dengan bagian yang contoh pengisian, karena dari yang aku lihat ini yang bagian flowchart dan pseudocode itu tidak ditandai mi, begitu juga di kasus tepi dll, aku mau ada penandanya kyk judul begitu`

**Ringkasan jawaban AI:** `AI menambahkan pengaturan curve: step agar garis flowchart siku, mengubah label cabang menjadi YA dan TIDAK, memberi warna merah pada node galat, lalu meringkas flowchart dengan menggabung validasi yang mirip. Namun, pada versi ringkas AI menghapus penanda Flowchart, Pseudocode, dan Kasus tepi di setiap FW, menambah judul "## Algoritma" dan kalimat pembuka padahal bagian 5 melarang judul baru, menulis dua uji tangan padahal aturannya hanya satu untuk FW paling rumit, memakai pseudocode satu baris yang tidak bersarang seperti contoh, dan memakai "=" di flowchart sedangkan pseudocode memakai "←". AI juga menawarkan opsi 'rounded' tanpa memastikan Mermaid di GitHub mendukungnya.`

**Penilaian saya:** `kurang`

**Koreksi & alasan:** `Hasil AI benar untuk gaya garis dan label cabang, tetapi formatnya melanggar aturan di bagian 4 dan 5 docs/04. Saya mengembalikan penanda Input, Output, Flowchart, Pseudocode, dan Kasus tepi di setiap FW, menghapus judul tambahan, menyisakan satu uji tangan untuk FW3 karena cabangnya paling banyak dan memuat cicilan, menulis pseudocode bersarang seperti contoh dan menambah baris tagihan ← TAGIHAN dengan kodeTagihan itu yang sebelumnya hilang padahal variabel tagihan dipakai, serta menyeragamkan "=" menjadi "←" di flowchart agar langkahnya sama dengan pseudocode. Saya hanya memakai curve: step karena 'rounded' belum pasti jalan di GitHub, dan memeriksa tampilannya di preview GitHub. Setiap keputusan tetap punya dua cabang berlabel YA dan TIDAK. Koreksi dipakai di docs/04-algorithm.md bagian 5 (FW1 sampai FW3 dan uji tangan FW3).`

**Pilar CT:** `Algorithm Design`

### Fase PAS

Entri setelah rilis `v-pts` ditulis di sini, dengan format yang sama.
