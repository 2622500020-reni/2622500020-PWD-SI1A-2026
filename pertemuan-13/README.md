# Praktikum PWD — Pertemuan 13: Pemilihan Data dan Formulir Edit

## Ringkasan Perubahan
Pada Pertemuan 13 ini, formulir kontak pada `pertemuan-13/index.php` dilengkapi dukungan penyajian data awal saat mode edit (`$modeEdit`) aktif, penyesuaian atribut `<form>`, serta penggantian tombol aksi sesuai status mode formulir.

### 1. Prefill Data Formulir (`$nilaiForm` & `$minatForm`)
* Input teks, angka, tanggal, dan *textarea* (`nama`, `email`, `semester`, `tanggal`, `pesan`) menggunakan `$nilaiForm` dan disanitasi dengan `bersihkan(...)`.
* Radio button `jenis_pesan` (`pertanyaan` dan `saran`) mengecek nilai dari `$nilaiForm["jenis_pesan"]` untuk menentukan atribut `checked`.
* Checkbox `minat` (`HTML` dan `CSS`) mengecek kecocokan pilihan menggunakan `in_array(..., $minatForm, true)`.
* Dropdown `<select>` `prodi` (`SI` dan `TI`) mengecek nilai dari `$nilaiForm["prodi"]` untuk menentukan atribut `selected`.

### 2. Konfigurasi Dinamis Elemen `<form>`
* Atribut `class` pada `<form id="contactForm">` menyesuaikan status `$modeEdit` (`form-edit` saat mode edit, `form-tambah` saat mode tambah).
* Saat `$modeEdit` aktif, atribut `onsubmit="return false;"` ditambahkan agar pengiriman formulir pada mode edit belum diproses sebelum tahap penyimpanan di Pertemuan 14.

### 3. Tombol Aksi Kondisional (`Kirim` & `Batal`)
* Pada mode edit (`$modeEdit` bernilai `true`), tombol **Kirim** dan **Batal** disembunyikan dan diganti pesan informasi bahwa formulir edit masih dalam tahap penyajian data (penyimpanan perubahan diterapkan pada P14).
* Pada mode tambah (`else`), tombol `<button type="submit">Kirim</button>` dan `<button type="reset">Batal</button>` tetap ditampilkan seperti sebelumnya.

---

## Hasil Pengujian
* **Mode Tambah (`index.php` tanpa parameter `id`)**: Tombol **Kirim** dan **Batal** tampil normal serta validasi formulir tetap berjalan.
* **Mode Edit (`index.php?id=1#contact`)**: Data *record* tampil sesuai basis data, *field* terisi nilai awal, tombol **Kirim** dan **Batal** tidak muncul, pesan informasi mode edit tampil, dan pengiriman formulir tertahan.
* **Catatan hasil pengujian**:
  * Input teks / angka / tanggal / textarea: Sesuai
  * Radio jenis pesan: Sesuai
  * Checkbox minat: Sesuai
  * Select program studi: Sesuai
  * Status pengujian: Berhasil
* **Catatan kendala**: Tidak ada.
*