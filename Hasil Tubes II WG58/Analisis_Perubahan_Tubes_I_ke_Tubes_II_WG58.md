# Analisis Lengkap Perubahan: Tubes I → Tubes II (WG58 Food Court E-Kupon Ordering System)

> **Isi file ini:** catatan lengkap **apa saja yang dihapus, diubah, dan ditambahkan** dari versi **Tubes I (Midterm)** dan **Minggu 10 (Boundary Mapping)** menjadi versi **Tubes II Final** di folder `Hasil Tubes II WG58/`.
>
> Ditulis dengan **bahasa Indonesia santai sehari-hari** dan langsung menyebutkan **alasan berdasarkan materi kuliah** (Pertemuan 9, 10, 12, 13, dan 14) supaya gampang dipakai pas **Pra Presentasi** atau **Presentasi Jigsaw**.
>
> *File aslimu (`Tubes PMDPL Ubiquitous Language & Boundary Mapping.zip` dan isinya) tetap aman dan tidak diubah sedikit pun.*

> **Arti Warna Highlight pada Gambar Visualisasi Diff:**
> - **🔴 Merah (`DIHAPUS / DIPUTUS`):** garis antar-Root yang diputus, setter polos, typo, atau bagian yang melanggar aturan DDD.
> - **🟡 Kuning (`DIUBAH / DIPECAH`):** kelas yang diganti nama, dipecah jadi beberapa Aggregate, atau angkanya diubah.
> - **🟢 Hijau (`BARU DITAMBAHKAN`):** stereotype DDD, Value Object, Enum, Aggregate, konteks baru (`Sales Reporting`), dukungan Tunai, dan Context Map.

---

## Ringkasan Cepat: Perbandingan 3 Tahap

![Visualisasi Gambaran Besar Perubahan Tubes I ke Tubes II](./Visual_Perubahan/Diff_0_Gambaran_Besar_Arsitektur.png)

| Hal yang Dibandingkan | Tubes I (`Class Diagram1` / Midterm) | Minggu 10 (`Boundary Mapping` + Excel lama) | Tubes II Final (`Hasil Tubes II WG58/`) |
|---|---|---|---|
| **Jumlah Bounded Context** | 0 (semua nyampur jadi 1 diagram besar) | 5 di diagram, **6 di Excel** (tidak cocok!) | **6 Bounded Context** (cocok 100% di semua file) |
| **Jumlah Aggregate Boundary** | 0 | 0 | **11 kotak `<<Aggregate Boundary>>`** (11 `<<Aggregate Root>>`) |
| **Jumlah Kotak di Class Diagram** | 9 kelas biasa | 14 kelas + 1 enum (`StatusPesanan`) | **11 Root + 4 Entity + 21 kotak Value Object* + 7 enum** |
| **Garis langsung antar-Root** | 11 garis asosiasi (saling nempel semua) | 4 garis di dalam package + 5 garis antar-package | **0 garis antar-Root** (semua pakai atribut ID!) |
| **Label DDD (`<<...>>`)** | Belum ada | Belum ada | **Lengkap di semua kelas** |
| **Tipe ID** | Teks biasa (`string` / campuran objek) | Teks biasa (`string`) | **Value Object ID** (`MejaID`, `PesananID`, dll.) |
| **Metode Bayar** | Hanya `kodeQRIS` *(padahal di Sequence Diagram ada `metodeBayar`)* | Hanya `QRIS Payment` (`kodeQRIS`) | **`Payment`: `QRIS` + `TUNAI`** (konfirmasi tunai oleh Tenant) |
| **Laporan Penjualan** | Belum ada kelasnya *(walau ada Use Case & Sequence Riwayat)* | Cuma disebut di Excel, belum ada di diagram | **Ada: `Sales Reporting`** (`LaporanPenjualan` dkk.) |
| **Context Map (W14)** | Belum ada | Belum ada (`ClassDiagram_Revisi_WG58` kosong) | **Ada: Component Diagram** (6 internal + `Midtrans`, 12 relasi, **Port + Ball-and-Socket, 0 garis menyilang**) |
| **Glosarium Excel** | Belum ada | 20 baris (belum ada kolom stereotype) | **44 baris** di `.xlsx` & `.csv` terbaru |
| **Diagram kosong di `.vpp`** | Ada 2 (`ClassDiagram_Revisi_WG58`, `Activity Diagram1`) | Masih ada | Disarankan dihapus saat salin ke `.vpp` baru |

*\*Catatan hitungan kotak Value Object: 10 ID global unik (`TenantID` digambar di 2 Aggregate yaitu `AkunTenant` dan `StanTenant`, sehingga jadi 11 kotak ID) + 10 Value Object bisnis (`KodeQR`, `KredensialTenant`, `HargaKupon`, `StokMenu`, `ItemKeranjang`, `KodeQRIS`, `NominalBayar`, `SkorRating`, `PeriodeLaporan`, `RingkasanTransaksi`). Plus ada 2 ID lokal di dalam `Pesanan Aggregate` (`ItemPesananID` dan `CatatanID`).*

---

## Bagian A — Semua yang DIHAPUS & Alasannya

### 1. Garis Hubungan yang Dihapus

| Yang Dihapus | Asalnya dari Mana? | Kenapa Dihapus? |
|---|---|---|
| **11 garis asosiasi langsung** antar 9 kelas | `Class Diagram1` (Midterm) | Di Midterm semua kelas nempel jadi satu (*Spaghetti Web / High Coupling*). Kalau 1 kelas diubah, yang lain ikut kena efeknya. Sesuai **Pertemuan 9 (hal. 4)** dan **Pertemuan 13 (hal. 8–10)**, garis antar benda utama harus diputus. |
| **Garis `Pelanggan — Meja`** | `Boundary Mapping` (dalam `Access & Identity`) | Keduanya sekarang sama-sama **`<<Aggregate Root>>`** yang hidupnya beda (kalau sesi pelanggan selesai, mejanya kan tidak ikut hilang). Wajib diputus lalu diganti atribut `-idMeja : MejaID` (**Pertemuan 13, hal. 6 & 9**). |
| **Garis `Tenant — Menu`** | `Boundary Mapping` (dalam `Menu Catalog & Stock`) | `StanTenant` dan `Menu` dipisah jadi 2 Aggregate sendiri supaya pas banyak orang pesan menu di jam sibuk, data stan tidak ikut terkunci. Diganti atribut `-idTenant : TenantID`. |
| **Garis `Keranjang ..> <<create>> Pesanan`** | `Boundary Mapping` (dalam `Ordering & Kitchen Fulfillment`) | Menurut **Pertemuan 13**, dua `<<Aggregate Root>>` tidak boleh saling tarik garis atau langsung bikin Root lain di dalam satu kotak yang sama. Proses ubah keranjang jadi pesanan dilakukan oleh lapisan aplikasi/service di luar Aggregate. |
| **Garis `Pesanan — Notifikasi`** | `Boundary Mapping` (dalam `Ordering & Kitchen Fulfillment`) | `Notifikasi` dipisah jadi Aggregate sendiri. Aksi "tandai notifikasi sudah dibaca" tidak boleh ikut mengunci data pesanan dapur. Diganti atribut `-idPesanan : PesananID`. |
| **5 garis dependency berlabel ID antar-package** | `Boundary Mapping` (`idPesanan`, `idPelanggan nomorMeja`, `idTenant idMenu`, `idMenu idTenant`, `idPesanan idItemPesanan`) | Di Class Diagram DDD, tidak boleh ada garis penghubung keluar dari satu `<<Aggregate Boundary>>`. Semua komunikasi antar bagian sekarang dipindahkan dan dijelaskan lebih rapi di **Context Map** (`2_Context_Map_WG58_Component_Diagram.png`). |

### 2. Atribut yang Dihapus / Dipindah

| Atribut yang Dihapus | Asalnya | Diganti Jadi / Dipindah ke Mana? | Alasan |
|---|---|---|---|
| `Pelanggan.meja`, `Pelanggan.keranjang`, `Pelanggan.daftarPesanan` | `Class Diagram1` | Dihapus. Diganti ID (`-idMeja : MejaID` di `SesiPelanggan`; `-idPelanggan : PelangganID` di `Keranjang` & `Pesanan`) | Dulu menyimpan seluruh objek langsung (*Direct Reference*). Kalau `Pelanggan` dibuka, database bisa otomatis menarik semua pesanan dan meja sekaligus (bikin memori bengkak — **Pertemuan 13, hal. 8**). |
| `Tenant.daftarMenu`, `Tenant.daftarPesanan`, `Tenant.riwayatNotifikasi` | `Class Diagram1` & `Boundary Mapping` (`daftarMenu`) | Dihapus. Diganti `-idTenant : TenantID` di `Menu`, `Pesanan`, `LaporanPenjualan` (dan `-idVerifikator : TenantID` di `Pembayaran`) | Sama seperti di atas: mencegah 1 objek `Tenant` menarik seluruh menu, pesanan, dan notifikasi sekaligus ke memori. |
| `Pesanan.pembayaran`, `Pesanan.rating` | `Class Diagram1` | Dihapus. Diganti `-idPesanan : PesananID` di `Pembayaran` dan `Ulasan` | Supaya transaksi di dapur (`Pesanan`) tidak terkunci saat pelanggan bayar atau kasih ulasan. |
| `ItemPesanan.menu`, `Notifikasi.pesanan` | `Class Diagram1` | Dihapus. Diganti `-idMenu : MenuID` (+ salinan nama & harga) dan `-idPesanan : PesananID` | Referensi objek langsung lintas Aggregate dilarang (**Pertemuan 13, hal. 9**). |
| **`RatingMenu.idItemPesanan`** | `Boundary Mapping` | **Dihapus!** Sekarang `UlasanMenu` cukup pakai **`-idMenu : MenuID`** | **Temuan penting!** `ItemPesanan` adalah **Internal Entity** di dalam `Pesanan Aggregate`. Menurut **Aturan Emas 1 (Pertemuan 13, hal. 5)**, bagian luar (`Customer Feedback`) **tidak boleh** langsung menunjuk isi dalam Aggregate lain. |
| **`Tenant.username`** *(di `Menu Catalog & Stock`)* | `Class Diagram1` & `Boundary Mapping` | Dipindah ke **`KredensialTenant`** di `Access & Identity` | Urusan login/password itu tanggung jawab bagian `Access & Identity`, bukan bagian daftar menu. |
| **`Pembayaran.isLunas`** (boolean) | `Class Diagram1` & `Boundary Mapping` | Diganti **`-statusPembayaran : StatusPembayaran`** (`MENUNGGU`, `LUNAS`, `GAGAL`, `KEDALUWARSA`) | Boolean cuma tahu `true/false`. Padahal di dunia nyata pembayaran bisa masih menunggu, gagal, atau kedaluwarsa. |
| **`Menu.isTersedia`** (sebagai atribut sendiri) | `Class Diagram1` & `Boundary Mapping` | Disatukan ke Value Object **`StokMenu`** (`jumlahStok` + `StatusStok`) + method `+isTersedia()` | Menghindari data bentrok (misalnya `jumlahStok = 0` tapi `isTersedia = true` gara-gara lupa diubah barengan). |
| **`Pesanan.id`** *(atribut tanpa tipe)* | `Boundary Mapping` | Diganti komposisi **`PesananID`** (`-value : UUID`) | Merapikan atribut yang tadinya belum punya tipe data jelas. |

### 3. Method, Setter, & Typo yang Dihapus

| Method yang Dihapus | Asalnya | Alasan Dihapus |
|---|---|---|
| `ItemKeranjang.setJumlah()`, `ItemKeranjang.setCatatan()` | `Boundary Mapping` | `ItemKeranjang` sekarang adalah **`<<Value Object>>`**. Menurut **Pertemuan 12 (hal. 9 & 12)**, Value Object tidak boleh diedit isinya (tanpa setter). Kalau jumlah berubah, diatur lewat `Keranjang.ubahJumlahItem(...)`. |
| `Meja.setNomorMeja()`, `Meja.setStatusMeja()` | `Class Diagram1` & `Boundary Mapping` | `set...()` polos bikin kelas jadi "kosong" (*Anemic Domain Model*, **Pertemuan 9, hal. 5**). Nomor meja tidak boleh asal diubah; status diganti lewat method bermakna: `+tandaiTerisi()` & `+tandaiKosong()`. |
| `Menu.setNamaMenu()`, `Menu.setJumlahStok()` | `Class Diagram1` & `Boundary Mapping` | Diganti method sesuai aturan bisnis: `+ubahDetailMenu(...)`, `+perbaruiStok(...)`, dan `+kurangiStok(...)`. |
| `Notifikasi.setIsDibaca()` *(di Midterm ada typo `setIsDiBaca`)* | `Class Diagram1` & `Boundary Mapping` | Diganti `+tandaiDibaca()` supaya lebih jelas maksud bisnisnya dan sekalian benerin typo. |
| `Pembayaran.setIsLunas()` | `Class Diagram1` & `Boundary Mapping` | Diganti `+konfirmasiLunasQRIS(...)`, `+konfirmasiTunai(...)`, `+tandaiGagal()`, dan `+tandaiKedaluwarsa()` agar beda alur antara QRIS dan Tunai. |
| `Rating.setNilai()`, `Rating.setUlasan()` | `Class Diagram1` & `Boundary Mapping` | Diganti `+ubahSkor(skorBaru : SkorRating)` dan `+ubahKomentar(komentarBaru : string)`. |
| `Pesanan.setStatusPesanan()` | `Class Diagram1` | Diganti method perpindahan status yang jelas urutannya: `+tandaiSudahDibayar()`, `+mulaiSiapkan()`, `+tandaiSiapDiantar()`, dan `+selesaikanPesanan()`. |
| **`Pesanan.getIdItemPesanan()`** | `Boundary Mapping` | **Typo!** Method ini tertulis di kelas `Pesanan`, padahal maksudnya mengambil ID pesanan. Sekarang diganti komposisi `PesananID`. |
| `Keranjang.checkout()` & `Pelanggan.createPesanan()` | `Boundary Mapping` / `Class Diagram1` | Karena `Keranjang`, `SesiPelanggan`, dan `Pesanan` sekarang 3 Aggregate Root terpisah, satu Root tidak langsung menciptakan Root lain di dalam method-nya. Alur pembuatan pesanan ditangani di luar Aggregate (lapisan aplikasi/service). |

### 4. Diagram Kosong yang Disarankan Dihapus di `.vpp`
- **`ClassDiagram_Revisi_WG58`** (Component Diagram kosong) — diganti dengan `Context Map - WG58 Food Court`.
- **`Activity Diagram1`** (Activity Diagram kosong) — sebaiknya dihapus saat merapikan `.vpp` final supaya tidak dikira belum selesai.

---

## Bagian B — Semua yang DIUBAH & Alasannya

Bagian ini membedah perubahan **satu per satu dari 9 kelas lama Tubes I** (plus kelas baru dari Boundary Mapping).

### 1. `Tenant` → Dipecah menjadi `AkunTenant` + `StanTenant` + referensi `TenantID`
![Visualisasi Diff BC1 Access and Identity](./Visual_Perubahan/Diff_1_BC1_Access_and_Identity.png)
![Visualisasi Diff BC2 Menu Catalog and Stock](./Visual_Perubahan/Diff_2_BC2_Menu_Catalog_and_Stock.png)
- **Sebelumnya:** 1 kelas `Tenant` memegang semua urusan (`idTenant`, `namaTenant`, `username`, `daftarMenu`, `daftarPesanan`, `riwayatNotifikasi`).
- **Sekarang:**
  - Di `Identity` *(sebelumnya `Access & Identity`)*: **`<<Aggregate Root>> AkunTenant`** + **`<<Value Object>> TenantID`** + **`<<Value Object>> KredensialTenant`** (`username`, `passwordHash`) + `<<enumeration>> RolePengguna`.
  - Di `Menu` *(sebelumnya `Menu Catalog & Stock`)*: **`<<Aggregate Root>> StanTenant`** (`namaStan`, `isBuka`) + **`<<Value Object>> TenantID`**.
  - Di `Ordering` *(sebelumnya `Ordering & Kitchen Fulfillment`)*: cukup atribut **`-idTenant : TenantID`** di `Keranjang`, `ItemKeranjang`, dan `Pesanan`.
  - Di `Payment`: cukup atribut **`-idVerifikator : TenantID`** di `Pembayaran` (mencatat siapa yang menerima uang tunai).
  - Di `Reporting` *(sebelumnya `Sales Reporting`)*: cukup atribut **`-idTenant : TenantID`** di `LaporanPenjualan`.
- **Alasan:** menghilangkan *God Class* dan menyesuaikan arti kata `Tenant` di tiap bagian (**Pertemuan 10, hal. 5 & 12**). Kalau pemilik stan ganti password, info nama stan dan daftar menu tidak ikut terganggu.

### 2. `Pelanggan` → `SesiPelanggan` + `PelangganID`
- **Sebelumnya:** `Pelanggan` di Midterm terhubung langsung ke `Meja`, `Keranjang`, dan `daftarPesanan`. Di Boundary Mapping sudah lebih ramping (`idPelanggan`, `nomorMeja`).
- **Sekarang:** di `Access & Identity` diganti nama menjadi **`<<Aggregate Root>> SesiPelanggan`** (punya `-idMeja : MejaID`, `-waktuMulai : DateTime`, `-isAktif : boolean`, plus method `+mulaiSesi()`, `+akhiriSesi()`, `+isSesiValid()`), dengan identitas **`<<Value Object>> PelangganID`**. Di bagian `Ordering` dan `Customer Feedback` cukup dirujuk lewat `PelangganID`.
- **Alasan:** nama `SesiPelanggan` lebih cocok dengan glosarium (*sesi sementara setelah scan QR di meja*) dan menegaskan bahwa satu pelanggan hanya terikat ke satu sesi kunjungan aktif.

### 3. `Meja` → `Meja` + `MejaID` + `KodeQR` + `StatusMeja`
- **Sebelumnya:** semua atribut (`nomorMeja`, `qrCode`, `statusMeja`) berupa teks biasa dan cuma punya `get/set`.
- **Sekarang:** `<<Aggregate Root>> Meja` memiliki komposisi ke **`MejaID`** (`nomorMeja`) dan **`KodeQR`** (`nilaiToken`), serta memakai `<<enumeration>> StatusMeja` (`TERSEDIA`, `TERISI`, `NONAKTIF`). Method diganti jadi `+validasiQR()`, `+tandaiTerisi()`, dan `+tandaiKosong()`.
- **Alasan:** token QR tidak boleh asal diedit (`KodeQR` immutable), dan status meja tidak boleh sembarangan diketik (`StatusMeja` enum).

### 4. `Menu` → `Menu` + `MenuID` + `HargaKupon` + `StokMenu` + 2 Enum
- **Sebelumnya:** semua atribut (`idMenu`, `namaMenu`, `kategori`, `hargaKupon`, `jumlahStok`, `isTersedia`) masih mentah di 1 kotak.
- **Sekarang:** dipisah rapi di dalam `Menu Aggregate`:
  - `<<Aggregate Root>> Menu` (menyimpan `-idTenant : TenantID`, `-namaMenu`, `-kategori : KategoriMenu`).
  - `<<Value Object>> MenuID`, **`HargaKupon`** (`nilaiKupon`), dan **`StokMenu`** (`jumlahStok` + `statusStok` + `+cukupUntuk(qty)`).
  - `<<enumeration>> KategoriMenu` (`MAKANAN`, `MINUMAN`, `CAMILAN`) dan `<<enumeration>> StatusStok` (`TERSEDIA`, `HABIS`).
- **Alasan:** di **Pertemuan 12 (hal. 9)** harga dan stok adalah nilai deskriptif yang lebih aman dibungkus sebagai Value Object tanpa setter. Setiap kali stok berkurang lewat `Menu.kurangiStok()`, objek `StokMenu` lama diganti objek baru sehingga jumlah dan statusnya selalu kompak.

### 5. `Keranjang` & `ItemKeranjang` (baru muncul di Boundary Mapping)
![Visualisasi Diff BC3 Ordering and Kitchen Fulfillment](./Visual_Perubahan/Diff_3_BC3_Ordering_and_Kitchen.png)
- **Sebelumnya:** di Midterm belum ada `Keranjang`. Di Boundary Mapping sudah muncul `Keranjang` dan `ItemKeranjang`, tapi belum ada stereotype dan `ItemKeranjang` masih punya setter.
- **Sekarang:**
  - `Keranjang` menjadi **`<<Aggregate Root>>`** sendiri (punya `KeranjangID`, menyimpan `-idPelanggan : PelangganID`, method `+tambahItem()`, `+ubahJumlahItem()`, `+hapusItem()`, `+kosongkanKeranjang()`).
  - `ItemKeranjang` ditegaskan sebagai **`<<Value Object>>`** (ditambah `-idTenant : TenantID` biar tahu item itu punya stan mana, dan semua setter-nya dihapus).
- **Alasan:** isi keranjang bersifat sementara sebelum bayar, jadi tidak butuh ID lokal. Multiplicity komposisi `1` → `0..*` (keranjang boleh kosong).

### 6. `Pesanan`, `ItemPesanan`, & `CatatanTambahan`
- **Sebelumnya:** di Midterm, `ItemPesanan` menempel ke objek `Menu`, dan belum ada `CatatanTambahan` maupun `StatusPesanan`. Di Boundary Mapping sudah lumayan bagus (ada `StatusPesanan` dan `CatatanTambahan`), tapi belum ada stereotype & snapshot yang ditulis jelas.
- **Sekarang:** menjadi **`Pesanan Aggregate`** (contoh paling lengkap!):
  - `<<Aggregate Root>> Pesanan`: punya `PesananID`, menyimpan `-idPelanggan : PelangganID`, `-idTenant : TenantID`, `-idMeja : MejaID`, memakai enum `StatusPesanan`.
  - **`<<Entity>> ItemPesanan`** *(Internal Entity)*: atributnya diperjelas menjadi **`namaMenuSnapshot`** dan **`hargaKuponSnapshot`** (salinan tetap saat checkout), plus method `+tambahCatatan()` dan `+hitungSubTotalKupon()`. Multiplicity dari `Pesanan`: `1` → `1..*` (1 pesanan wajib minimal 1 item).
  - **`<<Entity>> CatatanTambahan`** *(Internal Entity)*: dimiliki oleh `ItemPesanan` dengan multiplicity `1` → `0..*`, punya `idCatatan : CatatanID` dan `+tandaiDibaca()`.
- **Alasan:** `ItemPesanan` dijadikan `Entity` (bukan Value Object seperti `ItemKeranjang`) karena sesudah bayar bisa menerima catatan susulan ke item tertentu sehingga butuh ID lokal. Snapshot menjaga supaya kalau besok harga menu naik, nota lama tidak ikut berubah.

### 7. `Notifikasi` → Aggregate Mandiri
- **Sebelumnya:** terhubung langsung ke `Pesanan` / `Tenant`.
- **Sekarang:** **`<<Aggregate Root>> Notifikasi`** sendiri (dengan `NotifikasiID`), merujuk `-idPesanan : PesananID`, `-idPenerima : string`, `-waktuKirim : DateTime`, `-isDibaca : boolean`, dan method `+tandaiDibaca()`.
- **Alasan:** aturan **1 transaksi = 1 Aggregate** (**Pertemuan 13, hal. 6**). Aksi membaca notifikasi tidak boleh mengunci data pesanan dapur.

### 8. `Pembayaran` & Nama Konteks: `QRIS Payment` → `Payment`
![Visualisasi Diff BC4 Payment QRIS dan Tunai](./Visual_Perubahan/Diff_4_BC4_Payment_QRIS_dan_Tunai.png)
- **Sebelumnya:** di Midterm cuma punya `idPembayaran`, `kodeQRIS`, `totalBayar`, `isLunas`, `waktuBayar`. Di Boundary Mapping masuk konteks `QRIS Payment` (khusus QRIS saja).
- **Sekarang:** konteks diperluas jadi **`Payment`** supaya mendukung **`QRIS` dan `TUNAI`** (selaras kembali dengan `metodeBayar` di `Sequence Diagram Pembayaran Pesanan - EBC` Tubes I!):
  - `<<Aggregate Root>> Pembayaran`: ditambah `-metodePembayaran : MetodePembayaran` dan `-idVerifikator : TenantID`.
  - `KodeQRIS` (`payloadQR`, `waktuKedaluwarsa`, `+isKedaluwarsa()`) diubah menjadi **`0..1`** (opsional: hanya dibuat kalau `QRIS`, kosong kalau `TUNAI`).
  - `NominalBayar` (`totalKupon`) dibungkus jadi Value Object agar tagihan terkunci.
  - Status pakai enum `StatusPembayaran`.
- **Alasan:** menjawab pertanyaan umum pas presentasi (*"gimana kalau bayar tunai?"*), sekaligus membuktikan bahwa dengan DDD kita cukup mengubah **1 bagian (`Payment`) saja** tanpa membongkar 5 bagian lain!

### 9. `Rating`, `RatingMenu`, `RatingTenant` → `Ulasan`, `UlasanMenu`, `UlasanTenant`
![Visualisasi Diff BC5 Customer Feedback dan BC6 Sales Reporting](./Visual_Perubahan/Diff_5_BC5_Feedback_dan_BC6_Sales_Reporting.png)
- **Sebelumnya:** bernama `Rating`, `RatingMenu`, `RatingTenant` (di glosarium sudah disebut *Ulasan*), dengan `RatingMenu` masih menyimpan `idItemPesanan`.
- **Sekarang:**
  - Disamakan dengan bahasa glosarium menjadi **`Ulasan`** (`<<Aggregate Root>>`, dibuat **abstract/miring**), **`UlasanMenu`** (`<<Entity>>`), dan **`UlasanTenant`** (`<<Entity>>`).
  - Ditambah `<<Value Object>> UlasanID` dan `<<Value Object>> SkorRating` (nilai bintang 1–5 tanpa setter).
  - Ditambah `-idPelanggan : PelangganID` di `Ulasan` agar jelas siapa pemberi ulasannya.
  - **`RatingMenu.idItemPesanan` dihapus** dan diganti bersih dengan **`UlasanMenu.idMenu : MenuID`**.
- **Alasan:** konsisten dengan Ubiquitous Language (**Pertemuan 10**), Value Object immutable (**Pertemuan 12**), dan tidak melanggar batas dalam `Pesanan Aggregate` (**Pertemuan 13, hal. 5**).

---

## Bagian C — Semua yang DITAMBAHKAN (Hal Baru di Tubes II) & Alasannya

1. **Bounded Context baru: `Sales Reporting`**
   - Sebelumnya sudah ada di Glosarium Excel lama, Use Case **`Melihat Laporan Penjualan`**, **`Melihat Riwayat Transaksi`**, dan **`Sequence Riwayat Transaksi - EBC`**, tapi **belum ada** di diagram kelas!
   - Isinya (`LaporanPenjualan Aggregate`):
     - `<<Aggregate Root>> LaporanPenjualan` (menyimpan `-idTenant : TenantID`, `-totalPendapatanKupon`, `-jumlahTransaksi`, method `+tambahTransaksi()`, `+hitungTotalPendapatan()`, `+hitungJumlahTransaksi()`).
     - `<<Value Object>> LaporanID`.
     - `<<Value Object>> PeriodeLaporan` (`tanggalMulai`, `tanggalAkhir`, `+isValid()`).
     - `<<Value Object>> RingkasanTransaksi` (`idPesanan`, `idPembayaran`, `tanggalTransaksi`, `totalKupon` — salinan tetap transaksi lunas QRIS maupun Tunai).
   - **Alasan:** menyamakan 100% antara Use Case, Glosarium, Class Diagram DDD, dan Context Map.

2. **Dukungan Pembayaran Tunai (`TUNAI`) di bagian `Payment`**
   - Tambahan `<<enumeration>> MetodePembayaran` (`QRIS`, `TUNAI`).
   - Tambahan atribut `-idVerifikator : TenantID` dan method `+konfirmasiTunai(idVerifikator : TenantID, waktuBayar)`.
   - Tambahan 1 garis di Context Map: **`Access & Identity (U)` → `Payment (D)`** (`<<Open Host Service>>` + `<<Published Language>>`) untuk mengecek `TenantID` pemilik stan yang memverifikasi uang tunai.

3. **11 Kotak `<<Aggregate Boundary>>` dan Stereotype Lengkap**
   - Setiap kelas di seluruh 6 bagian sekarang jelas perannya: `<<Aggregate Root>>` (11), `<<Entity>>` (4), `<<Value Object>>` (21 kotak), atau `<<enumeration>>` (7).
   - Multiplicity (`1`, `0..1`, `0..*`, `1..*`) dan nama role (`-idMeja`, `-kodeQR`, `-daftarItem`, `-daftarCatatan`, dll.) ditulis lengkap di semua garis komposisi.

4. **6 `<<enumeration>>` Baru** *(sebelumnya cuma ada `StatusPesanan`)*
   - `StatusMeja` (`TERSEDIA`, `TERISI`, `NONAKTIF`)
   - `RolePengguna` (`TENANT`, `PELANGGAN`)
   - `KategoriMenu` (`MAKANAN`, `MINUMAN`, `CAMILAN`)
   - `StatusStok` (`TERSEDIA`, `HABIS`)
   - `MetodePembayaran` (`QRIS`, `TUNAI`)
   - `StatusPembayaran` (`MENUNGGU`, `LUNAS`, `GAGAL`, `KEDALUWARSA`)
   - **Alasan:** mencegah salah ketik nilai status/pilihan dan bikin diagram jauh lebih jelas.

5. **10 Value Object ID Unik + 10 Value Object Bisnis** *(dan 2 ID lokal)*
   - **ID Global:** `MejaID`, `PelangganID`, `TenantID`, `MenuID`, `KeranjangID`, `PesananID`, `NotifikasiID`, `PembayaranID`, `UlasanID`, `LaporanID`.
   - **ID Lokal (di dalam `Pesanan Aggregate`):** `ItemPesananID`, `CatatanID`.
   - **VO Bisnis:** `KodeQR`, `KredensialTenant`, `HargaKupon`, `StokMenu`, `ItemKeranjang`, `KodeQRIS`, `NominalBayar`, `SkorRating`, `PeriodeLaporan`, `RingkasanTransaksi`.
   - **Alasan:** menerapkan **Pertemuan 12** (memisahkan objek nilai yang tetap / immutable) dan **Pertemuan 13** (referensi antar-Root memakai Value Object ID).

6. **Context Map (UML Component Diagram — File Akhir #2)**
   ![Visualisasi Diff Context Map](./Visual_Perubahan/Diff_6_Context_Map_Perubahan.png)
   - File: [`2_Context_Map_WG58_Component_Diagram.png`](./2_Context_Map_WG58_Component_Diagram.png) (gaya Visual Paradigm: **Port + Ball-and-Socket**, tata letak **planar 0 garis menyilang**).
   - Berisi 6 komponen Bounded Context internal (`Identity`, `Menu`, `Ordering`, `Payment`, `Feedback`, `Reporting`) + **1 sistem luar (`Midtrans (QRIS Payment Gateway)`)**.
   - **12 hubungan + interface** lengkap dengan label `(U)` penyedia & `(D)` pemakai:
     - 5 hubungan `<<Open Host Service>>` + `<<Published Language>>` dari `Identity` ke semua 5 modul lain (`ValidasiTenant`, `SesiMeja`, `VerifikasiTenant`, `IdentitasPelanggan`, `ProfilAkunTenant`).
     - 2 hubungan `<<Customer-Supplier>>`: `Menu → Ordering` (`InfoMenuStok`), dan `Ordering → Payment` (`TagihanPesanan`).
     - 1 hubungan `<<Anticorruption Layer>>`: `Midtrans (Eksternal) → Payment` (`NotifikasiMidtrans`, menerjemahkan istilah vendor `settlement`/`expire` ke `StatusPembayaran` WG58).
     - 4 hubungan `<<Conformist>>`: `Menu → Feedback` (`ReferensiMenu`), `Ordering → Feedback` (`DataPesananSelesai`), `Ordering → Reporting` (`RingkasanOrder`), `Payment → Reporting` (`DataTransaksiLunas`).
   - **4 pasangan `Separate Ways`** yang sengaja tidak disambungkan: `Payment ↔ Feedback`, `Payment ↔ Menu`, `Menu ↔ Reporting`, `Feedback ↔ Reporting`.
   - 4 kotak catatan biru lipat (**Note**) langsung di dalam diagram.

7. **Penyederhanaan Nama 6 Bounded Context Jadi 1 Kata (Tanpa `&`)**
   - `Access & Identity` → **`Identity`**
   - `Menu Catalog & Stock` → **`Menu`**
   - `Ordering & Kitchen Fulfillment` → **`Ordering`**
   - `Payment` → **`Payment`** *(tetap)*
   - `Customer Feedback` → **`Feedback`**
   - `Sales Reporting` → **`Reporting`**
   - **Kenapa `Access & Identity` menjadi `Identity` (bukan dipecah jadi 2 modul)?**
     - Supaya 1 modul fokus pada **1 tanggung jawab utama** (tanpa kata `&`).
     - Inti ketiga Aggregate di dalamnya (`Meja`, `SesiPelanggan`, `AkunTenant`) memang berpusat pada **penerbitan & validasi identitas** (`MejaID`, `PelangganID`, `TenantID`).
     - Di skala *food court* WG58 belum ada sistem hak akses berlapis (*RBAC/ABAC*): pelanggan hanya scan QR meja tanpa login permanen, dan pemilik stan hanya punya 1 peran sederhana (`TENANT`). Memecahnya jadi `Access` dan `Identity` justru *over-engineering* dan memaksa 5 modul lain memanggil 2 API berbeda untuk data yang selalu dicek bersamaan.

8. **File Pembanding & Pendukung Presentasi**
   - **2 Diagram Pembanding Sebelum DDD:** [`0a_Class_Diagram_Tubes_I_Asli_WG58.png`](./0a_Class_Diagram_Tubes_I_Asli_WG58.png) (asli Tubes I, 9 kelas) & [`0b_Class_Diagram_OOP_Lengkap_Sebelum_DDD_WG58.png`](./0b_Class_Diagram_OOP_Lengkap_Sebelum_DDD_WG58.png) (OOP lengkap, 15 kelas + 7 enum).
   - **6 Internal Class Diagram PNG** di folder [`Internal_Diagrams/`](./Internal_Diagrams/) (`BC1_Identity_Internal.png` s.d. `BC6_Reporting_Internal.png`).
   - **Glosarium Excel Terbaru** [`WG58_Ubiquitous_Language_Glossary_Terbaru.xlsx`](./WG58_Ubiquitous_Language_Glossary_Terbaru.xlsx) (44 baris + daftar anggota kelompok, sinkron dengan nama modul 1 kata & Midtrans) & versi `.csv`-nya.
   - **Panduan Bahasa Santai** [`Penjelasan_Lengkap_Tubes_II_WG58.md`](./Penjelasan_Lengkap_Tubes_II_WG58.md) & [`Panduan_Pra_Presentasi_Per_Anggota_WG58.pdf`](./Panduan_Pra_Presentasi_Per_Anggota_WG58.pdf).

---

## Bagian D — Contekan Cepat: "Kelas Lama Pindah ke Mana?"

Gampang banget dipakai buat jawab pertanyaan asisten dosen atau kelompok lain pas Jigsaw:

| Kelas / Bagian Lama (Tubes I / M10) | Sekarang Jadi Apa di Tubes II? | Berada di Bounded Context | Status Perubahan |
|---|---|---|---|
| `Tenant` | `AkunTenant` + `KredensialTenant` + `TenantID` | `Identity` | Dipecah |
| `Tenant` | `StanTenant` + `TenantID` | `Menu` | Dipecah |
| `Tenant` *(peran baru)* | Referensi `idVerifikator : TenantID` | `Payment` | Ditambah |
| `Pelanggan` | `SesiPelanggan` + `PelangganID` | `Identity` | Diganti nama & dirapikan |
| `Meja` | `Meja` + `MejaID` + `KodeQR` + `StatusMeja` | `Identity` | Diperkaya VO & Enum |
| `Menu` | `Menu` + `MenuID` + `HargaKupon` + `StokMenu` + `KategoriMenu` + `StatusStok` | `Menu` | Diperkaya VO & Enum |
| `Keranjang` & `ItemKeranjang` | `Keranjang` (`Aggregate Root`) + `KeranjangID` + `ItemKeranjang` (`VO`) | `Ordering` | Ditegaskan stereotype, setter dihapus |
| `Pesanan` | `Pesanan` + `PesananID` + `StatusPesanan` | `Ordering` | Diputus garisnya, method diperbaiki |
| `ItemPesanan` | `ItemPesanan` (Internal `Entity`) + snapshot nama & harga | `Ordering` | Ditegaskan Internal Entity |
| `CatatanTambahan` | `CatatanTambahan` (Internal `Entity`) | `Ordering` | Ditegaskan Internal Entity |
| `Notifikasi` | `Notifikasi` (`Aggregate Root`) + `NotifikasiID` | `Ordering` | Dipisah jadi Aggregate sendiri |
| `Pembayaran` (`QRIS Payment`) | `Pembayaran` + `PembayaranID` + `KodeQRIS (0..1)` + `NominalBayar` + `MetodePembayaran` + `StatusPembayaran` | `Payment` | Diperluas jadi **QRIS (Midtrans) + Tunai** |
| `Rating`, `RatingMenu`, `RatingTenant` | `Ulasan` (abstract) + `UlasanID` + `SkorRating` + `UlasanMenu` (`idMenu`) + `UlasanTenant` (`idTenant`) | `Feedback` | Diganti nama, hapus `idItemPesanan` |
| *(Belum ada di diagram)* | `LaporanPenjualan` + `LaporanID` + `PeriodeLaporan` + `RingkasanTransaksi` | `Reporting` | **Baru ditambahkan** |
| *(Belum ada)* | `Midtrans (QRIS Payment Gateway)` + 12 relasi Port & Ball-and-Socket + 4 `Separate Ways` | Context Map (Component Diagram) | **Baru ditambahkan** |
