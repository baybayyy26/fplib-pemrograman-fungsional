# Panduan Demo fplib — baca, klik, langsung paham

> **Cara pakai di VS Code**
> - Buka berkas ini dalam mode pratinjau: **Ctrl+K lalu V** (pratinjau muncul di kanan).
> - Klik tautan seperti [kasir_kantin.py baris 75](../kasir_kantin.py#L75), maka berkasnya terbuka di kiri tepat di baris itu.
> - Jalankan perintah di terminal bawah (**Ctrl+`**).
> - Ikuti urutannya dari bagian 1 sampai 8. Satu bagian ±10 menit.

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

### 3.1 `pipe` — ban berjalan

- **Definisi:** merangkai beberapa fungsi; hasil fungsi pertama langsung jadi masukan fungsi berikutnya.
- **Analogi:** ban berjalan pabrik roti: adonan → dicetak → dipanggang → dibungkus.
- **Kode fplib:** [fplib.py baris 67](../fplib.py#L67) `return lambda data: reduce(lambda hasil, f: f(hasil), langkah, data)`
- **Contoh:** [kasir_kantin.py baris 64–68](../kasir_kantin.py#L64)

  ```python
  buat_keranjang = pipe(
      saring(lambda p: not cek_pesanan(p)),   # 1. buang pesanan yang salah
      ambil(ke_item_keranjang),               # 2. ubah jadi item keranjang
      urutkan("subtotal", menurun=True),      # 3. subtotal terbesar di atas
  )
  ```

- **Bukti:** bagian `KERANJANG (subtotal terbesar dulu)`: Nasi Goreng Rp24.000 paling atas.

### 3.2 `ambil` — cap stempel

- **Definisi:** menerapkan satu fungsi ke **setiap** elemen, hasilnya list baru dengan jumlah yang sama.
- **Analogi:** mengecap stempel "LUNAS" di setiap kuitansi; jumlah kuitansi tetap.
- **Contoh:** [kasir_kantin.py baris 87–89](../kasir_kantin.py#L87): setiap menu diubah jadi satu baris teks.
- **Bukti:** 7 menu → 7 baris di `DAFTAR MENU`.

### 3.3 `saring` — saringan teh

- **Definisi:** menyimpan hanya elemen yang lolos syarat; sisanya dibuang.
- **Analogi:** saringan teh: air lolos, ampas tertahan.
- **Contoh:** [kasir_kantin.py baris 70](../kasir_kantin.py#L70) `saring(lambda p: bool(cek_pesanan(p)))`: ambil pesanan yang punya pesan kesalahan.
- **Bukti:** `PESANAN DITOLAK` hanya berisi M02 x0 dan X99 x1.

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
