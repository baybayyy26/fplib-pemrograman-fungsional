# Panduan Demo fplib — baca, klik, langsung paham

> **Cara pakai di VS Code**
> - Buka berkas ini dalam mode pratinjau: **Ctrl+K lalu V** (pratinjau muncul di kanan).
> - Klik tautan seperti [kasir_kantin.py baris 75](../kasir_kantin.py#L75), maka berkasnya terbuka di kiri tepat di baris itu.
> - Jalankan perintah di terminal bawah (**Ctrl+`**).
> - Urutan belajar: bagian 1–3 dengan Kasir dulu, lalu 3B (satu fungsi di semua aplikasi), lalu 4–8. Satu bagian ±10 menit.

Dosen menilai dari dua slide:

1. **Matriks fungsi × aplikasi**: setiap fungsi dipakai minimal 3 aplikasi, dengan bukti berkas dan nomor baris.
2. **Tiga luaran**: repositori, laporan PDF 8–12 halaman, dan demo (jalankan 5 aplikasi + pytest, semua anggota bicara).

Jadi pertanyaannya hampir pasti seputar: *"fungsi ini apa, dipakai di mana, buktinya mana?"* Panduan ini melatih tepat itu.

---

## 1. Gambaran besar dalam satu menit

**Analogi dapur:** `fplib.py` adalah **rak bumbu bersama**. Lima aplikasi adalah **lima koki** yang memasak menu berbeda (kasir, presensi, perpustakaan, keuangan, nilai). Bumbunya sama, misalnya garam, tapi takarannya beda tiap masakan.

- Bumbu = fungsi di [fplib.py](../fplib.py) (10 buah).
- Takaran = **aturan** yang dikirim tiap aplikasi (biasanya berupa `lambda`).
- Masakan = keluaran program yang tampil di layar.

Matriks di slide hanya menanyakan: *koki mana memakai bumbu apa?* Syaratnya, setiap bumbu dipakai minimal 3 koki.

---

## 2. Tiga konsep dasar

### 2.1 Library

- **Definisi:** kumpulan fungsi siap pakai yang ditulis sekali, lalu dipakai berkali-kali lewat `import`.
- **Analogi:** kotak perkakas. Kamu tidak membuat obeng baru setiap kali mau memperbaiki sesuatu; kamu ambil dari kotak.
- **Contoh di program:** [kasir_kantin.py baris 14](../kasir_kantin.py#L14)

  ```python
  from fplib import pipe, ambil, saring, cari, urutkan, jumlahkan, validasi, rupiah
  ```

- **Artinya:** Kasir mengambil 8 "perkakas" dari fplib. Aplikasi lain mengambil dari kotak yang sama.
- **Bukti:** kolom Jumlah di `python tools/matriks.py --cek` semuanya ≥ 3.

### 2.2 Fungsi murni

- **Definisi:** dengan input yang sama, hasilnya selalu sama, dan data aslinya tidak diubah.
- **Analogi:** mesin fotokopi. Dokumen asli keluar utuh; yang kamu dapat salinan baru.
- **Contoh di program:** [fplib.py baris 123](../fplib.py#L123) memakai `sorted(...)`, yang membuat list **baru**. Bandingkan dengan `.sort()`, yang mengacak-acak list aslinya.

  ```python
  menu = [13000, 3000, 6000]
  sorted(menu)   # [3000, 6000, 13000]  -> salinan baru
  menu           # [13000, 3000, 6000]  -> tetap utuh
  ```

- **Bukti:** tes [test_data_asli_tidak_berubah](../test_fplib.py#L224) lulus di pytest.

### 2.3 Pola `fungsi(aturan)(data)` — paling penting

- **Definisi:** fungsi dipanggil **dua kali**. Panggilan pertama memberi **aturan** dan menghasilkan fungsi baru. Panggilan kedua memberi **data**.
- **Analogi:** cetakan kue. `jumlahkan(aturan)` = membuat cetakannya. `(data)` = adonannya. Satu cetakan bisa dipakai untuk adonan apa saja.
- **Contoh di program:** [kasir_kantin.py baris 75](../kasir_kantin.py#L75)

  ```python
  jumlahkan(lambda i: i["harga"] * i["qty"])(keranjang)
  #         └──────── aturan ────────────┘ └─ data ─┘
  ```

- **Artinya:** "untuk setiap item, hitung harga × jumlah, lalu jumlahkan semuanya."
- **Bukti:** keluaran Kasir: `TOTAL Rp52.000` (= 24.000 + 13.000 + 9.000 + 6.000).
- **Kenapa repot dua kali?** Karena hasil panggilan pertama berupa fungsi, fungsi-fungsi ini bisa **dirangkai** seperti gerbong kereta dengan `pipe` (lihat 3.1).

**Bonus istilah yang sering ditanya:**

| Istilah | Arti sederhana | Tunjuk di kode |
| --- | --- | --- |
| Fungsi tingkat tinggi | fungsi yang menerima / mengembalikan fungsi | [fplib.py baris 101](../fplib.py#L101): `return lambda data: ...` |
| Closure | fungsi di dalam fungsi yang "ingat" variabel luar | [fplib.py baris 170–172](../fplib.py#L170): `hitung` ingat `f` |
| `lambda` | fungsi kecil tanpa nama, ditulis satu baris | [kasir_kantin.py baris 75](../kasir_kantin.py#L75) |

---

## 3. Sepuluh fungsi — satu analogi, satu contoh, satu bukti

Jalankan dulu `python kasir_kantin.py` di terminal dan biarkan keluarannya terlihat. Delapan dari sepuluh contoh di bawah ada di Kasir.

### Tabel hafalan

| Fungsi | Mirip | Analogi | Contoh singkat |
| --- | --- | --- | --- |
| `pipe` | `reduce` | ban berjalan pabrik | rangkai saring → ambil → urutkan |
| `ambil` | `map` | cap stempel di setiap kertas | ubah tiap menu jadi satu baris teks |
| `saring` | `filter` | saringan teh | ambil pesanan yang salah saja |
| `cari` | `next` + `filter` | mencari satu nama di absen | menu dengan kode M02 |
| `urutkan` | `sorted` | antre dari yang paling pendek | menu termurah dulu |
| `kelompokkan` | `reduce` | memilah cucian per warna | catatan hadir per NIM |
| `jumlahkan` | `sum` + `map` | kasir menjumlah belanjaan | total belanja |
| `rata_rata` | `sum` / `len` | nilai rata-rata rapor | persen kehadiran |
| `validasi` | `filter` + `map` | satpam memeriksa syarat masuk | pesanan qty 0 ditolak |
| `rupiah` | format teks | label harga di toko | 12000 → Rp12.000 |

### 3.1 `pipe` — ban berjalan (dibahas tuntas)

**1. Definisi.** `pipe` merangkai beberapa fungsi jadi satu alur: hasil fungsi pertama langsung jadi masukan fungsi kedua, dan seterusnya.

**2. Analogi.** Ban berjalan pabrik: barang lewat mesin 1, mesin 2, mesin 3, lalu keluar jadi produk. `pipe` itu **ban berjalannya**; mesin-mesinnya `saring`, `ambil`, `urutkan`, `kelompokkan`. `pipe` sendiri tidak mengubah data.

**3. Isi kodenya dibedah.** [fplib.py baris 54](../fplib.py#L54) dan [baris 67](../fplib.py#L67):

```python
def pipe(*langkah):                                                        # baris 54
    return lambda data: reduce(lambda hasil, f: f(hasil), langkah, data)  # baris 67
#          └── A ──────┘ └ B ┘ └──────── C ────────────┘  └── D ──┘ └ E ┘
```

| Potong | Kode | Artinya |
| --- | --- | --- |
| A | `lambda data:` | `pipe` belum bekerja; ia mengembalikan "ban berjalan" yang menunggu data |
| B | `reduce(...)` | alat Python yang menjalankan sesuatu berulang sambil membawa hasil sebelumnya |
| C | `lambda hasil, f: f(hasil)` | kerja tiap putaran: jalankan fungsi `f` pada hasil terakhir |
| D | `langkah` | daftar fungsinya, urut dari pertama sampai terakhir (dikumpulkan oleh `*langkah`) |
| E | `data` | nilai awal |

Contoh angka: `pipe(tambah1, kali2)(3)` dengan `tambah1 = lambda x: x + 1` dan `kali2 = lambda x: x * 2`.

| Putaran | `hasil` dibawa | `f` | `f(hasil)` | Hasil baru |
| --- | --- | --- | --- | --- |
| awal | 3 (dari `data`) | — | — | 3 |
| 1 | 3 | tambah1 (fungsi pertama) | 3 + 1 | 4 |
| 2 | 4 | kali2 (fungsi kedua) | 4 × 2 | **8** |

Hasil putaran 1 (4) jadi bahan putaran 2. `pipe(f, g, h)(data)` = `h(g(f(data)))`, tapi dibaca urut kiri ke kanan.

Kalau `reduce` masih asing, ini versi `for` yang artinya sama persis:

```python
def pipe(*langkah):
    def jalankan(data):
        hasil = data              # E: mulai dari data
        for f in langkah:         # D: ambil fungsi satu per satu
            hasil = f(hasil)      # C: jalankan pada hasil terakhir
        return hasil
    return jalankan               # A: kembalikan ban berjalannya
```

**4. Cara pakai: rakit dulu, jalankan belakangan.** [kasir_kantin.py baris 64–68](../kasir_kantin.py#L64) merakit, [baris 99](../kasir_kantin.py#L99) menjalankan:

```python
buat_keranjang = pipe(
    saring(lambda p: not cek_pesanan(p)),   # fungsi pertama: buang pesanan salah
    ambil(ke_item_keranjang),               # fungsi kedua: lengkapi nama, harga, subtotal
    urutkan("subtotal", menurun=True),      # fungsi ketiga: subtotal terbesar di atas
)
keranjang = buat_keranjang(pesanan)         # data = 6 pesanan
```

| Putaran | `hasil` dibawa | `f` | Hasil baru |
| --- | --- | --- | --- |
| awal | 6 pesanan | — | 6 pesanan |
| 1 | 6 pesanan | `saring` | 4 pesanan benar (M02 dan X99 tertahan) |
| 2 | 4 pesanan benar | `ambil` | 4 item lengkap, misal M01×2 → Nasi Goreng, subtotal 24.000 |
| 3 | 4 item lengkap | `urutkan` | Nasi Goreng 24.000, Ayam Geprek 13.000, Es Teh 9.000, Kopi Susu 6.000 |

Bukti di layar: bagian `KERANJANG (subtotal terbesar dulu)`.

**5. Di matriks (5 aplikasi).** Yang beda hanya susunan mesinnya. Polanya hampir selalu: pilih/kelompokkan → olah tiap data → susun urutan. Tabel lengkapnya di bagian 3B.

**6. Kalimat ke dosen.**

> "`pipe` merangkai beberapa fungsi jadi satu alur seperti ban berjalan. Di fplib baris 67 isinya `reduce`: mulai dari data, fungsi pertama dijalankan, hasilnya diberikan ke fungsi kedua, dan seterusnya. Di Kasir baris 64 sampai 68 langkahnya `saring` membuang pesanan salah, `ambil` melengkapi nama dan subtotal, `urutkan` menyusun dari subtotal terbesar. Hasilnya bagian KERANJANG ini."

**7. Pertanyaan jebakan.**

- *Kenapa tidak berlapis saja?* Bisa, tapi jadi `urutkan(...)(ambil(...)(saring(...)(data)))` yang dibaca dari dalam ke luar.
- *Urutan langkah boleh ditukar?* Tidak sembarangan. Di Kasir `saring` harus sebelum `ambil`, karena `ambil` mencari menu dari kodenya; X99 yang belum dibuang membuat menunya tidak ketemu. Di Perpus [baris 96](../perpustakaan_mini.py#L96) justru `urutkan` dulu baru `kelompokkan`, supaya isi tiap kategori sudah urut judul.
- *`pipe()` tanpa langkah?* Data dikembalikan apa adanya (diuji di pytest).
- *Mengubah data asli?* Tidak; semua langkahnya membuat list baru.

### 3.2 `ambil` — cap stempel

- **Definisi:** menerapkan satu fungsi ke **setiap** elemen, hasilnya list baru dengan jumlah yang sama.
- **Analogi:** mengecap stempel "LUNAS" di setiap kuitansi; jumlah kuitansi tetap.
- **Contoh:** [kasir_kantin.py baris 87–89](../kasir_kantin.py#L87): setiap menu diubah jadi satu baris teks.
- **Bukti:** 7 menu → 7 baris di `DAFTAR MENU`.

### 3.3 `saring` — saringan teh

- **Definisi:** menyimpan hanya elemen yang syaratnya bernilai True; sisanya ditahan.
- **Analogi:** saringan teh: air lolos, ampas tertahan.
- **Contoh:** [kasir_kantin.py baris 65](../kasir_kantin.py#L65) `saring(lambda p: not cek_pesanan(p))`.
- **Yang diloloskan pesanan yang BENAR.** `cek_pesanan(p)` (hasil `validasi`) mengembalikan daftar kesalahan. Di Python list kosong dianggap False, list berisi dianggap True, lalu `not` membalikkannya:

  | Pesanan | `cek_pesanan(p)` | `not cek_pesanan(p)` | Lolos? |
  | --- | --- | --- | --- |
  | M01 × 2 | `[]` → False | True | ya, ke keranjang |
  | M02 × 0 | `["qty harus ..."]` → True | False | ditahan |
  | X99 × 1 | `["kode menu ..."]` → True | False | ditahan |

  Analogi satpam: catatan pelanggaran kosong = boleh masuk.
- **Alat sama, syarat dibalik:** [baris 70](../kasir_kantin.py#L70) `saring(lambda p: bool(cek_pesanan(p)))` meloloskan yang SALAH → bagian `PESANAN DITOLAK` (M02 x0 dan X99 x1).
- **Kalimat ke dosen:** "`saring` memilih data yang memenuhi syarat, mirip `filter`. Di Kasir baris 65 syaratnya `not cek_pesanan(p)`, jadi hanya pesanan tanpa kesalahan yang lolos ke keranjang. Yang salah, M02 dan X99, diambil `saring` di baris 70 dengan syarat kebalikannya dan tampil di PESANAN DITOLAK."

### 3.4 `cari` — mencari satu nama di daftar absen

- **Definisi:** mengembalikan elemen **pertama** yang cocok. Kalau tidak ada, hasilnya `None`, bukan error.
- **Analogi:** menelusuri daftar absen dari atas; begitu ketemu, berhenti. Kalau tidak ketemu, jawab "tidak ada".
- **Contoh:** [kasir_kantin.py baris 48](../kasir_kantin.py#L48) `cari(lambda m: m["kode"] == kode)(MENU)`
- **Bukti:** X99 tidak ada di menu → `cari` memberi `None` → muncul `kode menu tidak ditemukan`.

### 3.5 `urutkan` — antre

- **Definisi:** mengurutkan berdasarkan kunci, naik atau menurun, tanpa mengubah data asli.
- **Analogi:** menyuruh orang antre dari yang tertinggi atau terpendek; orangnya sama, cuma urutannya.
- **Contoh:** [kasir_kantin.py baris 89](../kasir_kantin.py#L89) `urutkan("harga")(MENU)`
- **Bukti:** `DAFTAR MENU (termurah dulu)` dimulai dari Es Teh Rp3.000.

### 3.6 `kelompokkan` — memilah cucian

- **Definisi:** mengubah list menjadi dict `{kunci: [elemen, ...]}`.
- **Analogi:** memilah cucian ke keranjang putih, hitam, dan warna.
- **Contoh:** [presensi_kelas.py baris 58](../presensi_kelas.py#L58) `kelompokkan("nim")`: 40 catatan hadir dipilah jadi 5 kelompok (satu per mahasiswa).
- **Bukti:** jalankan `python presensi_kelas.py` → `REKAP PER MAHASISWA` berisi 5 baris.

### 3.7 `jumlahkan` — kasir menjumlah belanjaan

- **Definisi:** `sum(map(f, data))`: hitung nilai tiap elemen, lalu jumlahkan. **Ini contoh persis dari slide.**
- **Contoh:** [kasir_kantin.py baris 75](../kasir_kantin.py#L75) (lihat 2.3).
- **Satu fungsi, tiga aplikasi** (ini yang paling disukai dosen):

  | Aplikasi | Baris | Aturan yang dikirim | Hasil |
  | --- | --- | --- | --- |
  | Kasir | [baris 75](../kasir_kantin.py#L75) | harga × qty | total belanja |
  | Keuangan | [baris 71](../keuangan_pribadi.py#L71) | nominal | total pengeluaran |
  | Nilai | [baris 69](../nilai_mahasiswa.py#L69) | nilai × bobot | nilai akhir berbobot |

### 3.8 `rata_rata` — nilai rata-rata rapor

- **Definisi:** jumlah dibagi banyaknya data; kalau data kosong hasilnya 0,0 (tidak error bagi nol).
- **Contoh:** [presensi_kelas.py baris 41](../presensi_kelas.py#L41) `rata_rata(lambda c: 100 if c["status"] == "H" else 0)`
- **Trik di baliknya:** hadir dihitung 100, absen 0. Rata-ratanya otomatis menjadi persen.
- **Bukti:** Budi hadir 6 dari 8 → (6×100 + 2×0) / 8 = **75.0%**.

### 3.9 `validasi` — satpam

- **Definisi:** menerima daftar pasangan (syarat, pesan). Hasilnya daftar pesan untuk syarat yang **gagal**; daftar kosong = lolos.
- **Analogi:** satpam dengan daftar periksa: "bawa kartu? pakai sepatu?". Yang tidak dipenuhi dicatat.
- **Contoh:** [kasir_kantin.py baris 51–54](../kasir_kantin.py#L51)

  ```python
  cek_pesanan = validasi(
      (lambda p: cari_menu(p["kode"]) is not None, "kode menu tidak ditemukan"),
      (lambda p: isinstance(p["qty"], int) and p["qty"] > 0, "qty harus bilangan bulat > 0"),
  )
  ```

- **Bukti:** `M02 x0: qty harus bilangan bulat > 0`.

### 3.10 `rupiah` — label harga

- **Definisi:** mengubah angka menjadi teks rupiah berpemisah titik, dibulatkan setengah ke atas.
- **Contoh:** [kasir_kantin.py baris 88](../kasir_kantin.py#L88) `rupiah(m['harga'])` → `Rp12.000`.
- **Kenapa tidak pakai `round()`?** `round(2.5)` di Python hasilnya 2 (*banker's rounding*). fplib memakai `int(abs(angka) + 0.5)` agar 2,5 → 3, seperti pembulatan uang biasa ([fplib.py baris 230](../fplib.py#L230)).
- **Satu-satunya** fungsi yang langsung menerima angka, karena tidak butuh aturan.

---

## 3B. Satu fungsi di semua aplikasi (belajar per fungsi)

Pelajari bagian ini **setelah paham Kasir**. Satu tabel = satu fungsi. Bacanya cukup dengan tiga pertanyaan:
**datanya apa? aturannya apa? hasilnya muncul di mana?** Alatnya selalu sama, yang berganti hanya isi aturannya.

Tips: jalankan kelima aplikasi sekali (`python jalankan_semua.py`) supaya keluarannya bisa dicocokkan.

### `pipe` — ban berjalan, urutan langkahnya beda-beda

| Aplikasi | Baris | Langkah di ban berjalan | Muncul di keluaran |
| --- | --- | --- | --- |
| Kasir | [64](../kasir_kantin.py#L64) | saring → ambil → urutkan | KERANJANG, subtotal terbesar di atas |
| Presensi | [57](../presensi_kelas.py#L57) | kelompokkan → ambil isi → ambil rekap | REKAP PER MAHASISWA |
| Perpus | [89](../perpustakaan_mini.py#L89) | ambil (hitung denda) → saring (denda > 0) → urutkan | DENDA KETERLAMBATAN, Budi Rp8.000 di atas |
| Keuangan | [58](../keuangan_pribadi.py#L58) | kelompokkan → ambil ringkasan → urutkan total | PENGELUARAN PER KATEGORI, Internet di atas |
| Nilai | [83](../nilai_mahasiswa.py#L83) | saring (data valid) → ambil (nilai akhir) → urutkan | PERINGKAT, Citra nomor 1 |

**Bedanya:** konsepnya sama (hasil satu langkah jadi masukan langkah berikutnya), yang beda susunan langkahnya.

### `ambil` — cap stempel di setiap data

| Aplikasi | Baris | Aturan (fungsi yang diterapkan) | Muncul di keluaran |
| --- | --- | --- | --- |
| Kasir | [66](../kasir_kantin.py#L66) | `ke_item_keranjang`: pesanan + data menu + subtotal | baris-baris KERANJANG |
| Presensi | [60](../presensi_kelas.py#L60) | `rekap_satu`: hitung hadir dan persen satu mahasiswa | kolom Hadir dan Persen |
| Perpus | [90](../perpustakaan_mini.py#L90) | `lengkapi_denda`: hitung hari terlambat dan denda | "8 hari Rp8.000" |
| Keuangan | [61](../keuangan_pribadi.py#L61) | `ringkas_kategori`: total dan berapa kali | "Makan Rp82.000 (3x)" |
| Nilai | [85](../nilai_mahasiswa.py#L85) | `lengkapi_nilai`: tambah nilai akhir dan huruf | kolom Akhir dan Huruf |

**Bedanya:** jumlah data tidak berubah (5 masuk → 5 keluar); yang berubah isi tiap datanya.

### `saring` — saringan, yang disaring beda

| Aplikasi | Baris | Syarat (lolos kalau...) | Muncul di keluaran |
| --- | --- | --- | --- |
| Kasir | [70](../kasir_kantin.py#L70) | pesanan punya pesan kesalahan | PESANAN DITOLAK |
| Presensi | [42](../presensi_kelas.py#L42) | status = "H" (hadir) | Hadir 6/8 |
| Perpus | [63](../perpustakaan_mini.py#L63) | buku belum dikembalikan | "(belum kembali)" dan sisa stok |
| Keuangan | [49](../keuangan_pribadi.py#L49) | jenis = "keluar" | total pengeluaran Rp312.000 |
| Nilai | [121](../nilai_mahasiswa.py#L121) | nilai akhir ≥ batas lulus | "Lulus: 4 dari 5 mahasiswa" |

**Bedanya:** jumlah data bisa berkurang; datanya sendiri tidak diubah.

### `cari` — cari satu yang pertama cocok (3 aplikasi)

| Aplikasi | Baris | Dicari di | Syarat | Muncul di keluaran |
| --- | --- | --- | --- | --- |
| Kasir | [48](../kasir_kantin.py#L48) | MENU | kode sama | X99 → "kode menu tidak ditemukan" |
| Perpus | [60](../perpustakaan_mini.py#L60) | KATALOG | kode sama | B99 → "kode buku tidak ditemukan" |
| Nilai | [74](../nilai_mahasiswa.py#L74) | TABEL_HURUF | nilai ≥ batas minimal huruf | huruf A, C+, D |

**Bedanya di Nilai:** yang dicari bukan kode, tapi batas huruf pertama yang terlewati. Contoh: 69.30 → batas pertama yang ≤ 69.30 adalah C+. Ini sebabnya "pertama" penting.

### `urutkan` — antre, kuncinya beda

| Aplikasi | Baris | Kunci | Arah | Muncul di keluaran |
| --- | --- | --- | --- | --- |
| Kasir | [89](../kasir_kantin.py#L89) | harga | naik | DAFTAR MENU termurah dulu |
| Perpus | [97](../perpustakaan_mini.py#L97) | (kategori, judul) | naik | katalog rapi per kategori lalu judul |
| Keuangan | [106](../keuangan_pribadi.py#L106) | tanggal | menurun | RIWAYAT terbaru dulu (2026-11-14) |
| Nilai | [86](../nilai_mahasiswa.py#L86) | akhir | menurun | Citra 92.00 peringkat 1 |

**Bedanya di Perpus:** kuncinya tuple, artinya urutkan kategori dulu, kalau kategori sama baru urutkan judul (seperti kamus: huruf pertama, lalu huruf kedua).

### `kelompokkan` — memilah ke keranjang (3 aplikasi)

| Aplikasi | Baris | Dikelompokkan per | Muncul di keluaran |
| --- | --- | --- | --- |
| Presensi | [58](../presensi_kelas.py#L58) | nim | 5 baris REKAP PER MAHASISWA |
| Presensi | [65](../presensi_kelas.py#L65) | pertemuan | 8 baris KEHADIRAN PER PERTEMUAN |
| Perpus | [98](../perpustakaan_mini.py#L98) | kategori | [Data], [Jaringan], [Pemrograman] |
| Keuangan | [59](../keuangan_pribadi.py#L59) | kategori | Internet, Makan, Kuliah, ... |

**Kenapa tidak di Kasir dan Nilai?** Keduanya tidak butuh pengelompokan; aturannya minimal 3 aplikasi, dan ini sama dengan slide.

### `jumlahkan` — menjumlah, rumusnya beda

| Aplikasi | Baris | Aturan | Muncul di keluaran |
| --- | --- | --- | --- |
| Kasir | [75](../kasir_kantin.py#L75) | harga × qty | TOTAL Rp52.000 |
| Keuangan | [71](../keuangan_pribadi.py#L71) | nominal | Total pengeluaran Rp312.000 |
| Nilai | [69](../nilai_mahasiswa.py#L69) | nilai × bobot | Citra: 92×0,3 + 88×0,3 + 95×0,4 = 92.00 |

**Ini contoh dari slide:** satu fungsi, tiga kegunaan. Paling sering ditanya.

### `rata_rata` — rata-rata, yang dirata-rata beda

| Aplikasi | Baris | Aturan | Muncul di keluaran |
| --- | --- | --- | --- |
| Presensi | [41](../presensi_kelas.py#L41) | hadir = 100, absen = 0 | Budi 75.0% |
| Presensi | [98](../presensi_kelas.py#L98) | persen tiap mahasiswa | Rata-rata kehadiran kelas 72.5% |
| Keuangan | [76](../keuangan_pribadi.py#L76) | nominal pengeluaran | Rata-rata per pengeluaran Rp39.000 |
| Nilai | [123](../nilai_mahasiswa.py#L123) | nilai akhir | Rata-rata kelas 75.98 |

### `validasi` — satpam, daftar periksanya beda

| Aplikasi | Baris | Aturan yang diperiksa | Muncul di keluaran |
| --- | --- | --- | --- |
| Kasir | [51](../kasir_kantin.py#L51) | kode ada di menu; qty > 0 | "M02 x0: qty harus bilangan bulat > 0" |
| Perpus | [101](../perpustakaan_mini.py#L101) | kode ada; stok > 0; nama tidak kosong | "Gita B02: DITOLAK - stok buku sedang habis" |
| Keuangan | [40](../keuangan_pribadi.py#L40) | jenis sah; nominal > 0; kategori tidak kosong | "-Rp5.000: nominal harus lebih dari 0" |
| Nilai | [57](../nilai_mahasiswa.py#L57) | semua nilai 0–100; total bobot = 1 | "Fajar: ada nilai di luar rentang 0-100" |

**Bedanya:** jumlah aturannya beda (2 atau 3); cara kerjanya sama: kembalikan daftar pesan, kosong = lolos.

### `rupiah` — label harga (3 aplikasi)

| Aplikasi | Baris | Angka yang diformat | Muncul di keluaran |
| --- | --- | --- | --- |
| Kasir | [88](../kasir_kantin.py#L88) | harga menu | Rp12.000 |
| Perpus | [132](../perpustakaan_mini.py#L132) | denda | Rp8.000 |
| Keuangan | [104](../keuangan_pribadi.py#L104) | nominal transaksi | Rp1.500.000 |

**Kenapa tidak di Presensi dan Nilai?** Keduanya tidak menampilkan uang.

---

## 4. Matriks fungsi × aplikasi — cara membuktikan

Angka = baris pemanggilan pertama. Klik untuk langsung lompat ke barisnya.

| Fungsi | Kasir | Presensi | Perpus | Keuangan | Nilai | Jumlah |
| --- | --- | --- | --- | --- | --- | --- |
| pipe | [64](../kasir_kantin.py#L64) | [57](../presensi_kelas.py#L57) | [89](../perpustakaan_mini.py#L89) | [58](../keuangan_pribadi.py#L58) | [83](../nilai_mahasiswa.py#L83) | 5 |
| ambil | [66](../kasir_kantin.py#L66) | [60](../presensi_kelas.py#L60) | [90](../perpustakaan_mini.py#L90) | [61](../keuangan_pribadi.py#L61) | [85](../nilai_mahasiswa.py#L85) | 5 |
| saring | [65](../kasir_kantin.py#L65) | [42](../presensi_kelas.py#L42) | [63](../perpustakaan_mini.py#L63) | [46](../keuangan_pribadi.py#L46) | [55](../nilai_mahasiswa.py#L55) | 5 |
| cari | [48](../kasir_kantin.py#L48) | | [60](../perpustakaan_mini.py#L60) | | [74](../nilai_mahasiswa.py#L74) | 3 |
| urutkan | [67](../kasir_kantin.py#L67) | | [92](../perpustakaan_mini.py#L92) | [62](../keuangan_pribadi.py#L62) | [86](../nilai_mahasiswa.py#L86) | 4 |
| kelompokkan | | [58](../presensi_kelas.py#L58) | [98](../perpustakaan_mini.py#L98) | [59](../keuangan_pribadi.py#L59) | | 3 |
| jumlahkan | [75](../kasir_kantin.py#L75) | | | [54](../keuangan_pribadi.py#L54) | [59](../nilai_mahasiswa.py#L59) | 3 |
| rata_rata | | [41](../presensi_kelas.py#L41) | | [76](../keuangan_pribadi.py#L76) | [123](../nilai_mahasiswa.py#L123) | 3 |
| validasi | [51](../kasir_kantin.py#L51) | | [101](../perpustakaan_mini.py#L101) | [40](../keuangan_pribadi.py#L40) | [57](../nilai_mahasiswa.py#L57) | 4 |
| rupiah | [88](../kasir_kantin.py#L88) | | [128](../perpustakaan_mini.py#L128) | [94](../keuangan_pribadi.py#L94) | | 3 |

**Latihan "buktikan dalam 30 detik"** (contoh: *buktikan `cari` dipakai di Nilai*):

1. **Ctrl+P**, ketik `nilai_mahasiswa.py`, Enter.
2. Tunjuk baris impor di atas: `from fplib import ... cari ...`.
3. **Ctrl+G**, ketik `74`, Enter → tunjuk `cari(...)`.
4. Jalankan `python nilai_mahasiswa.py` → tunjuk nilai huruf A, C+, D yang ditentukan `cari`.

**Kalau ditanya "matriksnya diketik manual?"** Tidak. [tools/matriks.py](../tools/matriks.py) membaca kode kelima aplikasi dengan modul `ast` (seperti membaca resep tanpa memasaknya), mencatat setiap pemanggilan fungsi fplib, lalu mencocokkannya dengan matriks slide. Buktinya:

```
python tools/matriks.py --cek
```

Semua nomor baris lengkap ada di [MATRIKS.md](../MATRIKS.md).

---

## 5. Tiga luaran — tahu letaknya

| Luaran | Diminta slide | Tunjukkan |
| --- | --- | --- |
| Repositori | fplib.py, test_fplib.py | [fplib.py](../fplib.py), [test_fplib.py](../test_fplib.py) |
| | 5 aplikasi bisa dijalankan | `python kasir_kantin.py` dst. |
| | README daftar fungsi + cara pakai | [README.md](../README.md) |
| Laporan PDF (12 hal.) | penjelasan tiap fungsi | bab 3 |
| | matriks | bab 5 |
| | bukti berkas + baris | bab 6 |
| Demo 10 + 5 menit | jalankan 5 aplikasi | lima perintah `python ...` |
| | jalankan pytest | `pytest -v` → 62 passed |
| | semua anggota bicara | pembagian di bagian 6 |

**62 tes dari 45 fungsi tes?** Beberapa tes berparameter, misalnya `test_rupiah` diuji dengan 7 angka berbeda, jadi dihitung 7 tes.

---

## 6. Alur demo 10 menit

| Waktu | Siapa | Isi | Perintah |
| --- | --- | --- | --- |
| 0:00–1:30 | Bayhaqy | pembuka, pola `fungsi(aturan)(data)`, `pipe` `ambil` `saring` `cari` `urutkan` | buka fplib.py |
| 1:30–3:15 | Bayhaqy | Kasir Kantin | `python kasir_kantin.py` |
| 3:15–5:00 | Bayhaqy | Presensi Kelas | `python presensi_kelas.py` |
| 5:00–6:30 | Sigit | `kelompokkan` `jumlahkan` `rata_rata` `validasi` `rupiah` + Perpustakaan | `python perpustakaan_mini.py` |
| 6:30–8:00 | Sigit | Keuangan Pribadi | `python keuangan_pribadi.py` |
| 8:00–9:15 | Sigit | Nilai Mahasiswa | `python nilai_mahasiswa.py` |
| 9:15–10:00 | Sigit → Bayhaqy | pytest, matriks, penutup | `pytest -v`, `python tools/matriks.py --cek` |

**Rumus bicara tiap aplikasi (30 detik):** sebut fungsinya → tunjuk barisnya → jalankan → tunjuk hasilnya.
Contoh: *"Total dihitung `jumlahkan` di baris 75, aturannya harga kali qty, hasilnya TOTAL Rp52.000."*

Naskah lengkap: [docs/NASKAH_DEMO.md](NASKAH_DEMO.md).

---

## 7. Pertanyaan yang paling mungkin + jawaban

| Pertanyaan | Jawaban singkat | Tunjuk |
| --- | --- | --- |
| Buktikan fungsi X dipakai di aplikasi Y | buka berkas, tunjuk impor + baris, jalankan | tabel bagian 4 |
| Matriksnya manual? | tidak, dibaca otomatis dengan `ast` | `python tools/matriks.py --cek` |
| Kenapa `cari` cuma 3 aplikasi? | aturannya minimal 3, dan sama dengan slide | baris `cari` di matriks |
| Satu fungsi beda kegunaan? | `jumlahkan`: total belanja, pengeluaran, nilai akhir | tabel di 3.7 |
| Apa itu fungsi murni? | input sama → hasil sama, data asli utuh | [fplib.py baris 123](../fplib.py#L123) |
| Mana closure-nya? | `hitung` mengingat `f` milik `rata_rata` | [fplib.py baris 170](../fplib.py#L170) |
| Cara kerja `pipe`? | `reduce`: hasil langkah sebelumnya jadi masukan langkah berikutnya | [fplib.py baris 67](../fplib.py#L67) |
| Kenapa tidak `map`/`filter` langsung? | supaya pola seragam, bisa pakai nama kolom, bisa dirangkai `pipe` | 2.3 |
| Kenapa `rupiah` beda pola? | tidak butuh aturan, langsung angka → teks | 3.10 |
| Kalau data kosong? | `jumlahkan` 0, `rata_rata` 0,0, `cari` None, `ambil` list kosong | pytest |
| Kalau input salah? | ditolak `validasi`, pesannya tampil | `M02 x0: ...` |
| Kenapa tidak `round()`? | banker's rounding; 2,5 jadi 2 | 3.10 |
| Berapa tes, apa yang diuji? | 62: tiap fungsi, kasus tepi, data utuh, matriks, 5 aplikasi, mode interaktif | `pytest -v` |

---

## 8. Checklist latihan

**Pemahaman**

- [ ] Jelaskan pola `fungsi(aturan)(data)` dengan analogi cetakan kue dan contoh baris 75
- [ ] Sebutkan 10 fungsi + "mirip apa" tanpa melihat
- [ ] Untuk tiap fungsi: definisi, satu baris contoh, artinya, buktinya

**Praktik**

- [ ] Buktikan 3 centang acak dari matriks, masing-masing < 30 detik
- [ ] Jalankan 5 aplikasi, sebut satu bukti di tiap keluaran
- [ ] `pytest -v` (62 passed) dan `python tools/matriks.py --cek`
- [ ] Jawab tabel pertanyaan bagian 7 dengan suara keras, bergantian dengan Sigit

**Hari demo**

- [ ] `git pull`, lalu `pytest -v` sekali
- [ ] Buka fplib.py, kasir_kantin.py, terminal; perbesar huruf (Ctrl + =)
- [ ] Siapkan cadangan: repo GitHub, laporan PDF, notebook Colab
