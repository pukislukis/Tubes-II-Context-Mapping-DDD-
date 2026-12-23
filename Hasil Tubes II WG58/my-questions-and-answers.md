# 1. "Mengapa diawal hanya bisa QRIS?"
####  Di tahap akhir tubes ini saya putuskan untuk menambahkan payment cash/tunai juga.
Berikut beberapa revisi untuk penambahan pembayaran cash:
- Boundary Context QRIS Payment -> Payment
- Pembayaran Aggregate:
  - menambahkan pilihan `QRIS` & `TUNAI` di `<<enum>> MetodePembayaran`, lalu nambah attribute `-metodePembayaran : MetodePembayaran` di class `Pembayaran`.
  - ubah angka jumlah garis di `Pembayaran` ke `KodeQRIS` dari 1 -> 0..1 (boleh kosong, `KodeQRIS` hanya dibuat jika dipilih)
  - tambahan method `+konfirmasiTunai(idVerifikator : TenantID, waktuBayar : DateTime) : void` di `Pembayaran` utk mencatat saat pembayaran tunai dikonfirmasi manual.
- Context Map:
  - Context `QRIS Payment` -> `Payment`
  - Sambungan dari `QRIS Payment Gateway (Eksternal)` pake `<<Anticorruption Layer>>` tetap ada. (Dipakai khusus transaksi `QRIS`)
  - Tambahan 1 garis `Access & Identity (U)` -> `Payment (D)` (`<<OHS>>`) jika ingin cek `TenantID` siapa yg konfirmasi tunai.

## Note tambahan:

**Q:** Jika menggunaka tunai/cash siapakah yang menerima uangnya?

**A:** Uang tunai langsung diterima oleh pemilik Tenant yang mengantarkan makananya ke meja pelanggan.


# 2. Pada Justifikasi Context Map terdapat "menerjemah format data dari vendor luar (adapter) supaya istilah asing tidak mengotori model interal WG58" maksudnya?
#### Adapter itu penerjemah data dari vendor QRIS luar ke bahasa sistem kita, jadi istilah vendor tidak nyampur ke kode internal WG58 dan gampang kalau suatu saat ganti vendor.
Contohnya:

Vendor/Pihak Eksternalnya mengirimkan `transac_status: "settlement"` dan `qr_string: "00201.."`. Sedangkan di WG58, Ubiquitous Lang nya menggunakan istilah `StatusPembayaran: LUNAS` dan `KodeQRIS`.

Jadi **Anticorruption Layer (Adapternya)** adalah penerjemah di pintu masuk bagian `Payment`:
- Pas data dari vendor QRIS masuk, si adapter menerjemahkan `"settlement"` → `LUNAS`, lalu memanggil `konfirmasiLunasQRIS(...)`.
- Hasilnya, kode dan diagram di dalam WG58 tetap bersih memakai istilah kita sendiri. Bahkan kalau besok WG58 ganti vendor QRIS (misal dari Midtrans pindah ke bank lain), kita cukup ganti penerjemahnya saja — isi kelas `Pembayaran` tidak perlu diubah-ubah


# 3. Mengapa Internal Class Diagramnya kompleks? (maksudnya memiliki lebih dari 1 boundary)
#### Alasannya karena memiliki lebih dari 1 benda per konteks.
Untuk contoh `Access & Identity` kita (dari Glosarium & Boundary Mapping kamu sendiri), ada 3 benda utama yang hidupnya masing-masing:
- `Meja` → meja fisik permanen (status: tersedia/terisi).
- `SesiPelanggan` → sesi sementara setiap ada orang baru scan QR (bisa dibuat & berakhir berkali-kali di meja yang sama).
- `AkunTenant` → akun login pemilik stan (tidak ada urusannya dengan meja pelanggan).

Ini juga sesuai dengan aturan yang ada di materi `W13 - Tactical DDD II Aggregates`:
1. Aturan Kepemilikan Penuh / Wajik Hitam (hal. 7 & 12): 
  > 1x kotak Aggregate artinya "kalau bosnya dihapus, semua isinya ikut musnah". Masa kalau SesiPelanggan selesai/dihapus, Meja fisiknya ikut musnah? Kan tidak masuk akal.
2. Aturan Emas 2 — 1 Transaksi = 1 Aggregate (hal. 6):
  > Saat 1 pelanggan mulai sesi scan QR, database tidak boleh ikut mengunci data Meja maupun AkunTenant dalam satu transaksi yang sama.
3. The Hard Rule — Putus garis antar-Root jadi ID (hal. 8–9 & 13)
  > Karena Meja dan SesiPelanggan sama-sama berdiri sendiri, garis lama Pelanggan — Meja harus diputus, lalu diganti atribut -idMeja : MejaID.


# 4. Mengapa tidak ada Internal Diagram untuk context QRIS Payment Gateway?
### Alasannya karena memang bukan sistem buatan dari kita, QRIS Payment Gateway itu milih pihak ke-3. Dan alasannya tetap ada di ContextMap karena fungsi context map itu untuk memetakan siap aja yang saling berkomunikasi dengan sistem kita, sekaligus menunjukkan bahwa bagian `Payment` kita memasang `<<Anticorruption Layer>>` supaya format data dari pihak ke-3 tidak merusak kode internal kita.

Jawaban singkat:

"Tidak ada Internal Class Diagram-nya karena QRIS Payment Gateway adalah sistem eksternal milik pihak ketiga, bukan bagian yang kami bangun. Di Context Map tetap ditampilkan untuk menunjukkan integrasinya lewat Anticorruption Layer."

# 5. -
