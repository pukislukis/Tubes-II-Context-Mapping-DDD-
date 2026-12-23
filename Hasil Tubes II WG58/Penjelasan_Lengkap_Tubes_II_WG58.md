# Panduan Lengkap Tugas Besar II — WG58 Food Court E-Kupon Ordering System

> **Tujuan file ini:** menjelaskan semua hasil rancangan **Class Diagram DDD** dan **Context Mapping** dengan **bahasa Indonesia santai sehari-hari** (tidak kaku/baku). Setiap kali ada istilah asing atau istilah dari materi kuliah (Minggu 9, 10, 12, 13, dan 14), langsung dijelaskan artinya pakai contoh nyata di *food court* WG58 supaya gampang kebayang.
>
> **File asli kamu tidak diubah sama sekali.** Semua hasil baru ada di folder `Hasil Tubes II WG58/`.
>
> **Update terbaru:** sistem sekarang sudah mendukung **2 metode pembayaran: `QRIS` dan `TUNAI`**, dengan konfirmasi pembayaran tunai oleh **Tenant (pemilik stan)**.

---

## Daftar File Hasil yang Dibuat

| No | File | Kegunaan |
|---|---|---|
| 1 | [`1_Class_Diagram_DDD_Gabungan_WG58.png`](./1_Class_Diagram_DDD_Gabungan_WG58.png) | **File Akhir #1** — Class Diagram DDD gabungan (6 Bounded Context, 11 Aggregate) |
| 2 | [`2_Context_Map_WG58_Component_Diagram.png`](./2_Context_Map_WG58_Component_Diagram.png) | **File Akhir #2** — Context Mapping dalam bentuk UML Component Diagram + catatan alasan |
| 3 | [`Internal_Diagrams/`](./Internal_Diagrams/) | Versi *zoom-in* Class Diagram per bagian (BC1–BC6) biar tulisan lebih besar dan enak dilihat pas presentasi |
| 4 | [`WG58_Ubiquitous_Language_Glossary_Terbaru.xlsx`](./WG58_Ubiquitous_Language_Glossary_Terbaru.xlsx) | **File Excel (`.xlsx`)** glosarium Ubiquitous Language terbaru yang sudah disamakan 100% dengan Class Diagram & Context Map (lengkap dengan daftar anggota kelompok) |
| 5 | [`WG58_Ubiquitous_Language_Glossary_Tersinkronisasi.csv`](./WG58_Ubiquitous_Language_Glossary_Tersinkronisasi.csv) | Versi `.csv` dari glosarium terbaru (isi sama persis dengan file `.xlsx`) |
| 6 | `Penjelasan_Lengkap_Tubes_II_WG58.md` | File penjelasan yang lagi kamu baca ini |

> **Info soal file `.vpp`:** karena file `.vpp` itu format khusus aplikasi Visual Paradigm, jangan dipaksa dibuat pakai script supaya filenya tidak rusak. Pakai gambar PNG di atas sebagai **contoh persis** untuk kamu gambar ulang di Visual Paradigm (langkah-langkahnya ada di **Bagian 6**).

---

## Bagian 1 — Kamus Mini Istilah DDD & Context Mapping

Baca bagian ini dulu kalau masih sering pusing sama istilah bahasa Inggris di materi. Anggap aja ini contekan santai.

| Istilah | Arti Gampangnya | Contoh / Perumpamaan | Sumber Materi |
|---|---|---|---|
| **Domain** | Topik atau urusan bisnis yang mau kita buatkan aplikasinya. | Urusan di *food court* WG58: pesan makan, bayar (QRIS atau Tunai), masak di dapur, kasih rating, dan rekap penjualan. | Pertemuan 9 |
| **DDD (Domain-Driven Design)** | Cara merancang aplikasi yang fokusnya mengikuti **cara kerja bisnis aslinya**, bukan asal bikin tabel database dulu. | Mendesain dapur sesuai cara koki masak, bukan memaksa koki ikut bentuk lemari gudang. | Pertemuan 9, hal. 6 |
| **Monolit / Spaghetti Web / High Coupling** | Satu diagram besar yang hampir semua kotaknya saling tarik garis ke mana-mana. Jadi kalau kamu ubah 1 kotak, kotak lain ikut kena masalah. | Kabel stopkontak yang kusut — mau cabut 1 colokan, yang lain ikut ketarik. | Pertemuan 9 (hal. 4), 12 (hal. 2) |
| **God Class** | Satu kelas yang kebanyakan tugas dan terlalu gemuk. | Satu pegawai disuruh jadi kasir, koki, satpam, sekaligus tukang catat keuangan. | Pertemuan 9 (hal. 4, 14), 10 (hal. 12) |
| **Anemic Domain Model** | Kelas yang "kosong": isinya cuma data + `get...()` dan `set...()`, tidak ada logika/aturan bisnisnya sama sekali. | Kertas formulir biasa yang tidak bisa mengecek sendiri apakah isinya masuk akal atau tidak. | Pertemuan 9, hal. 5 |
| **Ubiquitous Language** | **Bahasa bersama yang dipakai terus tanpa gonta-ganti** antara orang bisnis dan programmer — dari dokumen, ngobrol, sampai nama kelas di diagram dan kode. | Kalau orang di *food court* bilangnya "Pesanan" dan "Kupon", di diagram juga tulis `Pesanan` dan `HargaKupon` — jangan diganti istilah lain yang bikin bingung. | Pertemuan 10, hal. 4 |
| **Bounded Context** | **Satu bagian / wilayah kerja** di dalam sistem. Di dalam wilayah ini, setiap istilah cuma punya **satu arti pasti**. | Di restoran ada bagian *Kasir/Pembayaran*, bagian *Dapur*, dan bagian *Rekap Uang*. Mereka punya fokus masing-masing. | Pertemuan 10, hal. 6–8 |
| **Stereotype (`<<...>>`)** | Label kecil di dalam tanda `<<...>>` di atas nama kelas buat nunjukin **peran** kelas itu. | Stiker jabatan: `<<Aggregate Root>>`, `<<Entity>>`, `<<Value Object>>`, `<<enumeration>>`. | Pertemuan 12, hal. 12 |
| **`<<Entity>>`** | Objek yang punya **ID unik** dan **isinya bisa berubah** seiring waktu (*mutable*). Yang penting itu **SIAPA** dia, bukan cuma tulisannya. | **Kamu sebagai mahasiswa**: walau pindah kos atau naik semester, kamu tetap orang yang sama karena NIM-mu sama. Contoh di WG58: `Pesanan` (statusnya berubah dari belum bayar → dimasak → selesai). | Pertemuan 12, hal. 6–7, 10 |
| **`<<Value Object>>`** | Objek yang **cuma nyimpan nilai/deskripsi**, **tidak punya ID sendiri**, dan **isinya tidak boleh diedit (*immutable*)**. Yang penting **NILAINYA**, bukan nomor serinya. | **Uang kertas Rp50.000** atau **Alamat**: kalau nilainya salah, bukan dicoret-coret (tidak ada method `set...()`), tapi diganti dengan yang baru. Contoh di WG58: `HargaKupon`, `SkorRating`, `KodeQRIS`. | Pertemuan 12, hal. 8–10 |
| **Mutable vs Immutable** | *Mutable* = isinya bisa diubah-ubah (biasanya Entity). *Immutable* = isinya **dikunci/tetap** setelah dibuat (wajib buat Value Object). | *Mutable* = papan tulis (bisa dihapus & ditulis lagi). *Immutable* = struk belanja yang sudah tercetak (kalau salah, cetak struk baru). | Pertemuan 12, hal. 9–10 |
| **Aggregate & `<<Aggregate Root>>`** | **Aggregate** = satu paket kelas yang selalu disimpan barengan dalam **1 transaksi database**. **`<<Aggregate Root>>`** = "bos" atau satu-satunya pintu masuk ke paket itu. | **Mobil** (Root) sama **Mesin & Ban** (isi di dalamnya). Kalau mobilnya dibuang, mesin & bannya ikut hilang. Orang luar urusannya lewat mobilnya, bukan langsung bongkar bannya. | Pertemuan 13, hal. 3–5 |
| **`<<Aggregate Boundary>>`** | Kotak garis putus-putus yang membungkus satu Aggregate (bos + isi di dalamnya) untuk menandai batas satu transaksi aman. | Satu map berkas: semua kertas di dalam map itu harus benar dan disimpan barengan. | Pertemuan 13, hal. 4 |
| **Internal Entity** | Kelas `<<Entity>>` yang tinggal **di dalam** sebuah Aggregate. Punya ID lokal, tapi **tidak boleh diakses langsung dari luar** (harus lewat bosnya / Root). | Baris nomor urut di dalam nota (`ItemPesanan` di dalam `Pesanan`). | Pertemuan 13, hal. 4 |
| **Composition (Wajik Hitam)** | Garis UML yang ada **wajik hitam pekat** di sisi pemilik (induk). Artinya dimiliki penuh: kalau induk dihapus, anaknya ikut hilang. | `Pesanan` ◆— `ItemPesanan`: kalau pesanan dihapus, daftar makanan di dalamnya ikut hilang. | Pertemuan 13, hal. 7, 12 |
| **Multiplicity (Angka Jumlah)** | Angka di ujung garis UML buat nunjukin berapa banyak data yang terhubung (`1` = satu, `0..1` = boleh kosong atau satu, `0..*` = boleh kosong atau banyak, `1..*` = minimal satu sampai banyak). | `Pembayaran` `1` ◆— `0..1` `KodeQRIS` artinya 1 pembayaran boleh punya 0 (kalau bayar Tunai) atau 1 `KodeQRIS` (kalau bayar QRIS). | Umum (UML) |
| **Direct Reference vs ID Reference** | *Direct Reference* = menarik garis langsung antar dua Aggregate Root (dilarang di Pertemuan 13!). *ID Reference* = garisnya diputus, cukup simpan **ID-nya aja** (mis. `-idPesanan : PesananID`). | Nyatat **nomor KTP** teman di buku (*ID Reference*), daripada **mengikat tali ke badan temanmu** ke mana-mana (*Direct Reference*). | Pertemuan 13, hal. 8–10, 13 |
| **Snapshot (Salinan Tetap)** | Salinan data pas transaksi terjadi, supaya catatan lama tidak ikut berubah walau data aslinya nanti diganti. | Kalau harga Nasi Goreng besok naik dari 15 ke 20 kupon, nota kemarin tetap tertulis 15 kupon (`hargaKuponSnapshot`). | Praktik umum DDD |
| **Context Mapping** | Peta besar yang nunjukin semua Bounded Context dan **cara mereka saling ngobrol / tukar data**. | Peta antar-bagian di sebuah perusahaan lengkap dengan siapa minta data ke siapa. | Materi W14 (`Strategic_Context_Mapping_compressed.pdf`) |
| **Upstream (U) & Downstream (D)** | **Upstream (U) = pihak penyedia / pemberi data** (kalau dia ubah aturan, yang lain ikut terdampak). **Downstream (D) = pihak pemakai / penerima data** yang mengambil atau butuh data dari si penyedia. | Bayangkan **toko & pembeli**, atau **dapur & pelayan**: yang nyiapin barang/data itu **Upstream (U)**, yang make barang/data itu **Downstream (D)**. | Materi W14, hal. 7–8 |
| **Open Host Service (OHS)** | Pihak penyedia (U) buka **satu pintu layanan/API standar** buat dipakai banyak bagian sekaligus, jadi tidak usah bikin pintu khusus satu-satu. | Satu loket layanan pusat yang punya cara antre dan aturan baku buat semua orang. | Materi W14, hal. 10 |
| **Published Language (PL)** | Format pesan resmi yang ditulis jelas (misalnya format JSON) supaya semua pemakai OHS ngerti isi datanya tanpa nebak-nebak. | Panduan resmi cara ngisi formulir di loket layanan pusat tadi. | Materi W14, hal. 10 |
| **Customer-Supplier** | Hubungan pemberi data (Supplier / U) dan pemakai data (Customer / D) yang **sama-sama saling diskusi dan kerja sama**. Si pemberi mau dengerin kebutuhan si pemakai. | Panitia acara (Customer) dan katering (Supplier) yang rutin ngobrol soal menu dan jumlah porsi. | Materi W14, hal. 7 |
| **Conformist** | Pihak pemakai (D) **ikut aja** pakai format atau ID dari pihak penyedia (U) tanpa ribet bikin terjemahan ulang, karena formatnya sudah cocok. | Cabang toko langsung pakai format laporan yang sudah dibikin kantor pusat. | Materi W14, hal. 8 |
| **Anticorruption Layer (ACL)** | **Lapisan penerjemah (*adapter*)** yang dipasang pihak pemakai (D) supaya format data dari sistem luar yang beda/ribet tidak mengotori model bersih punya kita. | Penerjemah bahasa yang nerjemahin dokumen dari perusahaan luar biar tim kita tinggal baca versi yang rapi. | Materi W14, hal. 9 |
| **Separate Ways** | **Jalan masing-masing** — dua bagian sengaja **tidak** disambungin garis karena memang tidak perlu ngobrol langsung. | Bagian kebersihan dan bagian promosi tidak perlu saling terhubung di sistem. | Materi W14, hal. 11 |
| **Circular Dependency** | Saling ketergantungan yang muter: A butuh B, B butuh C, C butuh A lagi. Bikin sistem gampang macet dan susah diubah. | Tiga orang saling tunggu giliran duluan sampai tidak ada yang mulai kerja. | Umum (Arsitektur PL) |
| **Enumeration (`<<enumeration>>`)** | Daftar pilihan tetap yang sudah pasti, supaya tidak ada salah ketik. | `MetodePembayaran` cuma boleh `QRIS` atau `TUNAI`. | Umum (UML) |
| **Generalization (Kelas Turunan)** | Panah segitiga putih/kosong yang artinya **"adalah jenis khusus dari..."**. | `UlasanMenu` dan `UlasanTenant` itu dua jenis khusus dari `Ulasan`. | Umum (UML) |
| **UUID** | Kode unik acak yang panjang biar ID satu data tidak mungkin kembar sama data lain. | Contoh: `550e8400-e29b-41d4-a716-446655440000`. | Umum (Pemrograman) |
| **REST API** | Cara standar dua bagian aplikasi saling kirim pesan lewat internet (HTTP/JSON). | Surat resmi berformat rapi yang dikirim antar-bagian lewat jaringan. | Umum (Teknis) |

---

## Bagian 2 — Perubahan dari Tubes I ke Tubes II (+ Ringkasan Minggu 9)

Karena tugas Minggu 9 (*Impact Analysis Report*), Minggu 12, dan Minggu 13 belum sempat dibuat sebelumnya, ringkasan ini bisa langsung kamu pakai pas **Pra Presentasi** kalau asisten dosen nanya: *"Apa sih masalah model lama kalian, dan apa bedanya di Tubes II ini?"*

### Masalah di Model Lama (Midterm & Boundary Mapping)

1. **Class Diagram Midterm (`Class Diagram1`) terlalu nempel satu sama lain (*high coupling*)**: 9 kelas (`Pelanggan`, `Meja`, `Tenant`, `Menu`, `Pesanan`, `ItemPesanan`, `Pembayaran`, `Notifikasi`, `Rating`) ditarik 11 garis langsung tanpa pembagian wilayah. Kalau ada fitur baru (kupon QRIS, bayar tunai, banyak stan, laporan penjualan), perubahan di 1 tempat bisa bikin tempat lain ikut error.
2. **Satu nama dipakai buat banyak tugas (*God Class* / bikin bingung)**: contohnya kelas `Tenant` dipakai buat login akun, info stan, penerima pesanan dapur, verifikator bayar tunai, sekaligus pemilik laporan penjualan.
3. **Boundary Mapping (Minggu 10) belum cocok sama Glosarium Excel**: bagian **`Sales Reporting`** sudah ada di file Excel dan Use Case (`Melihat Laporan Penjualan`), tapi belum digambar di diagram. Sementara itu, data login `-username` milik `Tenant` malah masih nyangkut di bagian `Menu Catalog & Stock`.
4. **Pembayaran di Boundary Mapping terlalu sempit**: dulu di `Sequence Diagram Pembayaran Pesanan - EBC` (Tubes I) sebenarnya sudah ada `metodeBayar`, tapi pas masuk Boundary Mapping berubah cuma jadi `QRIS Payment` tanpa opsi `TUNAI`.
5. **Belum pakai aturan DDD (Minggu 12–13)**: belum ada label `<<Aggregate Root>>`, `<<Entity>>`, `<<Value Object>>`; ID masih berupa teks biasa (`string`); masih ada *setter* pada data yang seharusnya tidak boleh diedit; dan masih ada garis langsung antar-Aggregate di dalam satu bagian (contoh: `Pelanggan — Meja`, `Tenant — Menu`, `Pesanan — Notifikasi`).
6. **Satu kesalahan tersembunyi di `RatingMenu`**: di diagram lama, `RatingMenu` di bagian `Customer Feedback` nyimpan `idItemPesanan` (milik `ItemPesanan`, yang tinggal **di dalam** `Pesanan`). Padahal menurut **Aturan Emas 1 (Pertemuan 13, hal. 5)**, bagian luar **tidak boleh** langsung nunjuk ke isi dalam Aggregate lain!

### Tabel Perbandingan: Sebelum vs Sesudah

| Yang Dicek | Sebelum (`Class Diagram1` / Boundary Mapping) | Sesudah (Hasil Tubes II WG58) |
|---|---|---|
| Jumlah Bounded Context | 5 di diagram, 6 di glosarium (belum cocok) | **6 Bounded Context** (sudah cocok 100% di Excel, Class Diagram DDD, dan Context Map) |
| Data login `Tenant` | `-username` nyangkut di `Menu Catalog & Stock` | Dipisah rapi: `AkunTenant` di `Access & Identity`, `StanTenant` di `Menu Catalog & Stock` |
| Metode Pembayaran | `QRIS Payment` (cuma bisa QRIS) | **`Payment`** (bisa **`QRIS` dan `TUNAI`**; `KodeQRIS` opsional `0..1`, konfirmasi tunai dicatat oleh `idVerifikator : TenantID`) |
| Pelanggan & Meja | `Pelanggan — Meja` ditarik garis langsung | Dipisah jadi 2 Aggregate (`Meja` dan `SesiPelanggan`); `SesiPelanggan` cuma simpan `idMeja : MejaID` |
| Notifikasi | Ditarik garis langsung dari `Pesanan` | Dipisah jadi Aggregate sendiri (`Notifikasi`), cukup simpan `PesananID` |
| Label DDD (Stereotype) | Belum ada | **Ada di semua kelas**: `<<Aggregate Root>>`, `<<Entity>>`, `<<Value Object>>`, `<<enumeration>>` |
| Tipe ID & Value Object | Semua ID cuma `string` biasa | Dibungkus jadi **`<<Value Object>>` ID** (`MejaID`, `PelangganID`, `TenantID`, `MenuID`, `PesananID`, dll.) dan objek nilai bisnis (`HargaKupon`, `StokMenu`, `KodeQRIS`, `NominalBayar`, `SkorRating`, `PeriodeLaporan`, `RingkasanTransaksi`) |
| `ItemPesanan` & `Menu` | Cuma simpan `idMenu` dan data biasa | `ItemPesanan` jadi `<<Entity>>` internal yang nyimpan **snapshot** (salinan tetap) nama & harga kupon; `CatatanTambahan` jadi `<<Entity>>` internal di bawahnya |
| `RatingMenu` (`UlasanMenu`) | Nunjuk `idItemPesanan` (salah karena masuk ke dalam `Pesanan`!) | Diperbaiki: `UlasanMenu` sekarang nunjuk **`idMenu : MenuID`** (langsung ke bos Aggregate `Menu`) |
| Context Mapping | Belum ada (`ClassDiagram_Revisi_WG58` kosong) | **Component Diagram lengkap**: 6 bagian internal + 1 `QRIS Payment Gateway (Eksternal)`, label `(U)/(D)`, pola relasi DDD, dan alasan pemilihannya |

---

## Bagian 3 — Penjelasan Glosarium Baru (File `.xlsx` & `.csv`)

Sekarang sudah tersedia file Excel resmi: [`WG58_Ubiquitous_Language_Glossary_Terbaru.xlsx`](./WG58_Ubiquitous_Language_Glossary_Terbaru.xlsx) (dan versi `.csv`-nya yang isinya persis sama). Di dalamnya sudah lengkap daftar anggota kelompok WG58, 6 bagian (termasuk `Payment` dan `Sales Reporting`), dan 2 kolom tambahan:
- **Nama Kelas / Objek DDD Baru** (sama persis sama kotak-kotak di gambar PNG),
- **Stereotype DDD** (`<<Aggregate Root>>`, `<<Entity>>`, `<<Value Object>>`, atau `<<enumeration>>`).

Lihat contoh kata **`Tenant`** yang tadinya cuma 1 kelas gemuk, sekarang perannya jelas di 5 bagian berbeda:
- Di `Access & Identity` → **`AkunTenant`** (`<<Aggregate Root>>`) + **`KredensialTenant`** (`<<Value Object>>`) → ngurus *login & password*.
- Di `Menu Catalog & Stock` → **`StanTenant`** (`<<Aggregate Root>>`) → ngurus *nama stan & buka/tutup stan*.
- Di `Ordering & Kitchen Fulfillment` → cukup ditulis **`TenantID`** (`<<Value Object>>`) → buat nandain *pesanan ini buat dapur stan yang mana*.
- Di `Payment` → cukup ditulis **`TenantID`** sebagai **`idVerifikator`** → buat nyatat *pemilik stan mana yang sudah nerima uang tunai*.
- Di `Sales Reporting` → cukup ditulis **`TenantID`** (`<<Value Object>>`) → buat nandain *laporan penjualan ini milik stan siapa*.

Itulah maksud asli dari **Ubiquitous Language + Bounded Context** (Pertemuan 10): satu kata yang sama tidak lagi dipaksa masuk ke satu kelas besar!

---

## Bagian 4 — Bedah Lengkap Class Diagram DDD (File Akhir #1)

Lihat gambar: [`1_Class_Diagram_DDD_Gabungan_WG58.png`](./1_Class_Diagram_DDD_Gabungan_WG58.png) (kalau tulisannya terasa kecil, buka versi *zoom-in* di folder [`Internal_Diagrams/`](./Internal_Diagrams/)).

Totalnya ada **6 Bounded Context** dan **11 Aggregate yang berdiri sendiri**. **Aturan wajibnya:** tidak ada satu pun garis penghubung antar kotak `<<Aggregate Boundary>>`. Kalau satu Aggregate butuh nyebut Aggregate lain, cukup tulis **atribut ID-nya saja** (Value Object ID).

> **Kenapa tidak ada `<<Service>>` di dalam kotak `<<Aggregate Boundary>>`?**
> Di contoh *Lost & Found* punya kelompok lain, kelas `<<Service>>` (seperti `ClaimTransaction`) ikut dimasukkan ke dalam kotak Aggregate. Di model kita **sengaja tidak dimasukkan**, karena menurut materi **Pertemuan 13 (hal. 4)** isi kotak Aggregate itu cuma **Aggregate Root + Internal Entity + Value Object** (sedangkan urusan ambil/simpan data ke database itu tugas *Repository* atau *Service* di luar kotak Aggregate).

### 1. Bagian 1: `Access & Identity` (Urusan Masuk & Akses)
Gambar besar: [`BC1_Access_and_Identity_Internal.png`](./Internal_Diagrams/BC1_Access_and_Identity_Internal.png)

Bagian ini ngurus **pintu masuk aplikasi**: pemilik stan yang login, meja mana yang di-scan QR-nya, dan sesi pelanggan yang lagi duduk pesan.

- **`Meja Aggregate`**:
  - **`<<Aggregate Root>> Meja`**: jadi bos karena meja fisik statusnya bisa berubah (`TERSEDIA` → `TERISI` → `NONAKTIF`) lewat `+validasiQR()`, `+tandaiTerisi()`, dan `+tandaiKosong()`.
  - **`<<Value Object>> MejaID`** (`nomorMeja`): nomor meja yang dikunci (tidak ada setter, cuma `+getNomorMeja()`).
  - **`<<Value Object>> KodeQR`** (`nilaiToken`): kode QR meja yang tetap; kalau mau ganti stiker QR, bikin objek `KodeQR` baru.
- **`SesiPelanggan Aggregate`**:
  - **`<<Aggregate Root>> SesiPelanggan`**: sengaja dipisah dari `Meja` supaya pas pelanggan baru mulai scan atau selesai makan, data `Meja` tidak ikut ketahan dalam transaksi yang sama (**aturan 1 transaksi = 1 Aggregate**, Pertemuan 13 hal. 6). Cukup nyimpan `-idMeja : MejaID`.
  - **`<<Value Object>> PelangganID`**: kode unik sesi pelanggan.
- **`AkunTenant Aggregate`**:
  - **`<<Aggregate Root>> AkunTenant`**: ngurus login & status aktif akun (`+autentikasi()`, `+gantiPassword()`, `+nonaktifkanAkun()`). Dipisah dari `StanTenant` di BC2 supaya urusan password tidak nyampur sama urusan jualan makanan.
  - **`<<Value Object>> TenantID`**: kode unik pemilik stan.
  - **`<<Value Object>> KredensialTenant`** (`username`, `passwordHash`): pasangan login yang tetap (kalau ganti password, bikin objek baru, bukan diedit langsung).

### 2. Bagian 2: `Menu Catalog & Stock` (Urusan Daftar Menu & Stok)
Gambar besar: [`BC2_Menu_Catalog_and_Stock_Internal.png`](./Internal_Diagrams/BC2_Menu_Catalog_and_Stock_Internal.png)

Bagian ini ngurus **etalase jualan stan**: nama stan, buka/tutup, menu, harga kupon, dan jumlah stok.

- **`StanTenant Aggregate`**:
  - **`<<Aggregate Root>> StanTenant`**: berdiri sendiri karena pemilik stan bisa ganti nama stan atau tutup stan tanpa harus ngedit semua data menu satu-satu.
  - **`<<Value Object>> TenantID`**: identitas stan.
- **`Menu Aggregate`**:
  - **`<<Aggregate Root>> Menu`**: sengaja dipisah dari `StanTenant` karena pas jam makan siang, **banyak pelanggan bisa pesan menu bersamaan** dan stok terus berkurang. Kalau digabung ke `StanTenant`, setiap orang beli makan bakal mengunci data satu stan penuh! `Menu` cukup nyimpan `-idTenant : TenantID`.
  - **`<<Value Object>> HargaKupon`** (`nilaiKupon`): nilai harga kupon (tanpa setter).
  - **`<<Value Object>> StokMenu`** (`jumlahStok`, `statusStok`): jumlah stok dan status (`TERSEDIA`/`HABIS`) disatuin jadi paket tetap biar selalu nyambung (kalau jumlah = 0, status pasti `HABIS`). Kalau stok diubah lewat `Menu.perbaruiStok()` atau `Menu.kurangiStok()`, objek `StokMenu` lama diganti yang baru.

### 3. Bagian 3: `Ordering & Kitchen Fulfillment` (Urusan Pesan & Dapur)
Gambar besar: [`BC3_Ordering_and_Kitchen_Fulfillment_Internal.png`](./Internal_Diagrams/BC3_Ordering_and_Kitchen_Fulfillment_Internal.png)

Ini adalah **pusat aktivitas *food court***: pelanggan milih menu di keranjang, *checkout* jadi pesanan, ngirim catatan tambahan, sampai dapur masak dan ngirim notifikasi.

- **`Keranjang Aggregate`**:
  - **`<<Aggregate Root>> Keranjang`**: dipisah dari `Pesanan` karena isinya masih sementara (bebas ditambah/ubah/hapus sebelum bayar). Merujuk pelanggan lewat `-idPelanggan : PelangganID`.
  - **`<<Value Object>> ItemKeranjang`** (`idMenu`, `idTenant`, `jumlah`, `catatan`): di keranjang belum butuh ID sendiri karena masih gampang dihapus/diganti langsung — makanya dia `<<Value Object>>` (cuma ada getter).
- **`Pesanan Aggregate`** *(contoh paling lengkap!)*:
  - **`<<Aggregate Root>> Pesanan`**: satu-satunya pintu masuk kalau ada perubahan pesanan. Nyimpan ID dari bagian lain: `-idPelanggan : PelangganID`, `-idTenant : TenantID`, `-idMeja : MejaID`. Method-nya mengikuti alur nyata: `+tandaiSudahDibayar()`, `+mulaiSiapkan()`, `+tandaiSiapDiantar()`, `+selesaikanPesanan()`.
  - **`<<Entity>> ItemPesanan` (Internal Entity)**: kenapa di sini jadi `Entity` (beda sama `ItemKeranjang`)? Karena setelah *checkout*, pelanggan bisa kirim **catatan susulan** ke item makanan tertentu (`+tambahCatatan()`), jadi item ini **butuh ID lokal** (`idItemPesanan : ItemPesananID`) dan riwayatnya bisa berubah. Ada juga **`namaMenuSnapshot`** dan **`hargaKuponSnapshot`** supaya kalau besok harga menu naik, nota pesanan hari ini tidak ikut berubah!
  - **`<<Entity>> CatatanTambahan` (Internal Entity)**: dimiliki penuh oleh `ItemPesanan` (wajik hitam `1` ◆— `0..*`). Jadi `Entity` karena punya ID lokal (`idCatatan`) dan status **`isDibaca`** yang berubah pas diklik `+tandaiDibaca()`.
  - *Ingat aturan mainnya:* walau `CatatanTambahan` ada di bawah `ItemPesanan`, dari luar **tetap harus lewat** `Pesanan.tambahCatatanItem(...)` (Aturan Emas 1).
- **`Notifikasi Aggregate`**:
  - **`<<Aggregate Root>> Notifikasi`**: sengaja dipisah dari `Pesanan`! Jadi pas seseorang pencet "sudah dibaca" di notifikasi, aksi itu tidak ikut mengunci data pesanan di dapur. Cukup nyimpan `-idPesanan : PesananID`.

### 4. Bagian 4: `Payment` (Urusan Bayar — QRIS & Tunai)
Gambar besar: [`BC4_Payment_Internal.png`](./Internal_Diagrams/BC4_Payment_Internal.png)

Sebelumnya bagian ini bernama `QRIS Payment` dan cuma bisa QRIS. Sekarang namanya diubah jadi **`Payment`** supaya bisa menangani **QRIS maupun Tunai (Cash)**! Kerennya: **5 bagian lain sama sekali tidak perlu dibongkar** — bukti nyata bahwa desain DDD tahan terhadap perubahan bisnis.

- **`Pembayaran Aggregate`**:
  - **`<<Aggregate Root>> Pembayaran`**:
    - Atribut: `-idPesanan : PesananID` (tanpa garis ke `Pesanan`), `-metodePembayaran : MetodePembayaran`, `-statusPembayaran : StatusPembayaran`, `-idVerifikator : TenantID` *(opsional — diisi siapa pemilik stan yang menerima uang tunai)*, dan `-waktuBayar : DateTime`.
    - Method untuk QRIS: `+hasilkanQRIS() : KodeQRIS` dan `+konfirmasiLunasQRIS(waktuBayar)`.
    - Method untuk Tunai: **`+konfirmasiTunai(idVerifikator : TenantID, waktuBayar)`** (dipakai pas tenant pencet tombol "uang tunai sudah diterima").
    - Method umum: `+tandaiGagal()` dan `+tandaiKedaluwarsa()`.
  - **`<<enumeration>> MetodePembayaran`**: pilihan cara bayar, yaitu **`QRIS`** atau **`TUNAI`**.
  - **`<<enumeration>> StatusPembayaran`**: `MENUNGGU`, `LUNAS`, `GAGAL`, `KEDALUWARSA`.
  - **`<<Value Object>> KodeQRIS`** (`payloadQR`, `waktuKedaluwarsa`): **angka jumlahnya sekarang `0..1`** (bukan `1` lagi!), artinya **opsional**: hanya dibuat kalau pelanggan pilih `QRIS`; kalau pilih `TUNAI`, bagian ini kosong.
  - **`<<Value Object>> NominalBayar`** (`totalKupon`): jumlah tagihan dikunci biar tidak bisa diubah-ubah setelah transaksi dibuat.

### 5. Bagian 5: `Customer Feedback` (Urusan Rating & Ulasan)
Gambar besar: [`BC5_Customer_Feedback_Internal.png`](./Internal_Diagrams/BC5_Customer_Feedback_Internal.png)

Bagian ini ngurus **rating dan komentar pelanggan** setelah makan.

- **`Ulasan Aggregate`**:
  - **`<<Aggregate Root>> Ulasan`** *(huruf miring = kelas induk yang tidak dibuat langsung)*: induk buat semua jenis ulasan. Nyimpan `-idPesanan : PesananID` dan `-idPelanggan : PelangganID`.
  - **`<<Value Object>> SkorRating`** (`nilai`): angka bintang (1–5) yang tetap; kalau pelanggan ganti bintang, objek `SkorRating` lama diganti objek baru lewat `+ubahSkor(skorBaru)`.
  - **`<<Entity>> UlasanMenu` & `UlasanTenant`**: dua jenis khusus turunan dari `Ulasan` (panah segitiga putih ke atas).
  - **Perbaikan penting dari diagram lama:** dulu `RatingMenu` nunjuk `idItemPesanan` (padahal itu ada di dalam `Pesanan`). Sekarang `UlasanMenu` nunjuk **`-idMenu : MenuID`** (langsung ke bos Aggregate `Menu`), jadi sudah sesuai Aturan Emas 1 Pertemuan 13!

### 6. Bagian 6: `Sales Reporting` (Urusan Laporan Penjualan)
Gambar besar: [`BC6_Sales_Reporting_Internal.png`](./Internal_Diagrams/BC6_Sales_Reporting_Internal.png)

Bagian ini **ditambahkan biar cocok 100%** dengan file Excel glosarium dan Use Case `Melihat Laporan Penjualan`.

- **`LaporanPenjualan Aggregate`**:
  - **`<<Aggregate Root>> LaporanPenjualan`**: punya satu stan (`-idTenant : TenantID`), buat ngitung total kupon masuk dan jumlah transaksi di satu rentang tanggal (baik yang dibayar QRIS maupun Tunai).
  - **`<<Value Object>> PeriodeLaporan`** (`tanggalMulai`, `tanggalAkhir`): rentang tanggal yang dikunci dan bisa ngecek sendiri apakah tanggalnya masuk akal (`+isValid()` — misalnya tanggal mulai tidak boleh lebih besar dari tanggal akhir).
  - **`<<Value Object>> RingkasanTransaksi`** (`idPesanan`, `idPembayaran`, `tanggalTransaksi`, `totalKupon`): kenapa `Value Object`? Karena laporan itu cuma nyimpan **salinan catatan mati (snapshot)** dari transaksi yang sudah lunas — tidak boleh diubah-ubah lagi!

---

## Bagian 5 — Bedah Lengkap Context Mapping (File Akhir #2)

Lihat gambar: [`2_Context_Map_WG58_Component_Diagram.png`](./2_Context_Map_WG58_Component_Diagram.png).

Di sini kita pakai **UML Component Diagram** (sama kayak contoh di folder `DDD Example`). Tiap Bounded Context digambar sebagai satu kotak `<<component>>` **tanpa daftar atribut/method** di dalamnya (sesuai **Pertemuan 10, hal. 13**: peta ini fokus ke kotak-kotak besar dan hubungannya saja).

Kita juga menambahkan 1 kotak luar yaitu **`QRIS Payment Gateway (Sistem Eksternal)`** supaya alur bayar QRIS tetap jelas dan kita bisa nunjukin cara pakai pola **`Anticorruption Layer`** sesuai materi Minggu 14.

### Daftar Lengkap 12 Hubungan Antar-Bagian & Alasannya

Ingat lagi istilahnya biar tidak ketukar:
- **(U) Upstream** = **pihak penyedia / pemberi data**.
- **(D) Downstream** = **pihak pemakai / penerima data**.

| No | Dari (U / Penyedia) | Ke (D / Pemakai) | Pola DDD | Alasan Simpel (Enak Buat Dijelasin Pas Presentasi!) |
|---|---|---|---|---|
| 1–5 | `Access & Identity` | **Semua 5 bagian lain** (`Menu Catalog & Stock`, `Ordering & Kitchen Fulfillment`, **`Payment`**, `Customer Feedback`, `Sales Reporting`) | **`<<Open Host Service>>` + `<<Published Language>>`** | Karena **semua bagian lain** butuh ngecek identitas (`PelangganID`, `MejaID`, `TenantID`) dan peran pengguna — termasuk **`Payment`** yang baru ditambah sambungannya buat ngecek `TenantID` pemilik stan pas konfirmasi bayar tunai! Lebih praktis buka **1 API standar dengan format baku** daripada bikin sambungan khusus satu-satu. |
| 6 | `Menu Catalog & Stock` | `Ordering & Kitchen Fulfillment` | **`<<Customer-Supplier>>`** | Dua bagian ini **perlu saling koordinasi**: `Ordering` ambil info menu/harga/stok terbaru, lalu minta stok dikurangi saat ada yang pesan. |
| 7 | `Ordering & Kitchen Fulfillment` | `Payment` | **`<<Customer-Supplier>>`** | `Ordering` ngasih data tagihan (`PesananID` + total kupon), lalu `Payment` ngasih kabar balik pas sudah **`LUNAS`** (baik QRIS maupun Tunai) biar dapur bisa langsung masak (`tandaiSudahDibayar()`). |
| 8 | `QRIS Payment Gateway (Eksternal)` | `Payment` | **`<<Anticorruption Layer>>`** | **Khusus untuk metode bayar `QRIS`:** layanan QRIS itu milik **pihak luar** (misalnya bank/payment gateway). Kita pasang penerjemah (*adapter*) biar format dan istilah aneh dari luar tidak mengotori desain internal WG58. |
| 9 | `Ordering & Kitchen Fulfillment` | `Customer Feedback` | **`<<Conformist>>`** | `Customer Feedback` cuma numpang pinjam `PesananID` buat ngecek pesanan sudah selesai. Tidak perlu penerjemah ribet — tinggal ikut format ID dari `Ordering`. |
| 10 | `Menu Catalog & Stock` | `Customer Feedback` | **`<<Conformist>>`** | `UlasanMenu` cuma pinjam `MenuID` buat nandain menu mana yang diulas. |
| 11 | `Ordering & Kitchen Fulfillment` | `Sales Reporting` | **`<<Conformist>>`** | `Sales Reporting` sifatnya pasif (cuma baca data buat direkap) — langsung terima `PesananID` dan total kupon dari `Ordering`. |
| 12 | `Payment` | `Sales Reporting` | **`<<Conformist>>`** | `Sales Reporting` cuma terima `PembayaranID` yang sudah lunas (QRIS maupun Tunai) dan waktu bayarnya buat dimasukin ke `RingkasanTransaksi`. |

### Pasangan **`Separate Ways`** (Sengaja Tidak Dihubungkan!)
- `Payment` ↔ `Customer Feedback`: ngasih rating makanan tidak perlu nyambung ke proses bayar.
- `Payment` ↔ `Menu Catalog & Stock`: pembayaran cuma urus total tagihan pesanan, tidak perlu tahu stok atau detail menu.
- `Menu Catalog & Stock` ↔ `Sales Reporting`: laporan di model kita cuma merekap transaksi lunas dari `Ordering` dan `Payment`.
- `Customer Feedback` ↔ `Sales Reporting`: nilai bintang/ulasan pelanggan terpisah dari catatan uang kupon masuk.

> **Kalau ada yang tanya soal arah panah Context Map:**
> Di gambar kita, panah putus-putus jalan dari **Penyedia `(U)` → Pemakai `(D)`** biar gampang dibaca sebagai "arah aliran data/layanan" dan sama dengan contoh *Lost & Found* dari kelas.
> Di sebagian buku UML yang sangat ketat, garis putus-putus berarti "yang di pangkal butuh yang di ujung" sehingga arahnya kadang dibalik jadi `D → U`. Karena itu, kita sudah tulis label **`(U)` dan `(D)` dengan jelas di kedua ujung panah** plus catatan kecil di pojok kanan bawah supaya tidak bikin salah paham.

### Cek Kecocokan Antar-Diagram
- Semua ID lintas bagian yang muncul di Class Diagram (`MejaID`, `PelangganID`, `TenantID`, `MenuID`, `PesananID`, `PembayaranID`) **semuanya punya panah yang pas** di Context Map (termasuk `TenantID` di `Payment` yang cocok dengan garis baru `Access & Identity → Payment`).
- Tidak ada garis ngasal di Context Map yang tidak kepakai (kecuali sambungan ke sistem luar `QRIS Payment Gateway` yang dibungkus pakai ACL untuk metode QRIS).

---

## Bagian 6 — Cara Menyalin ke Visual Paradigm (`.vpp` & `.png`)

Supaya kamu punya file `.vpp` yang rapi buat dikumpulin bareng file PNG:

1. **Gandakan file `.vpp` lama dulu** (misalnya simpan jadi `WG58_Tubes_II_DDD_Final.vpp`) biar file Tubes I asli tetap aman.
2. **Hapus diagram kosong yang tersisa:** hapus `ClassDiagram_Revisi_WG58` dan `Activity Diagram1` yang kosong supaya tidak dikira belum selesai.
3. **Bikin 1 Component Diagram baru** dengan nama `Context Map - WG58 Food Court`:
   - Pakai tool **Component** untuk bikin 6 kotak Bounded Context (`Access & Identity`, `Menu Catalog & Stock`, `Ordering & Kitchen Fulfillment`, `Payment`, `Customer Feedback`, `Sales Reporting`) + 1 kotak `QRIS Payment Gateway (Eksternal)`.
   - Tarik **12 garis Dependency** (putus-putus) sesuai [`2_Context_Map_WG58_Component_Diagram.png`](./2_Context_Map_WG58_Component_Diagram.png).
   - Klik kanan garis → **Stereotypes**, lalu tambahkan `<<Open Host Service>>`, `<<Published Language>>`, `<<Customer-Supplier>>`, `<<Conformist>>`, `<<Anticorruption Layer>>`, dan `<<REST API>>`.
   - Tambahkan **Note** di bagian bawah untuk menyalin isi catatan *Justifikasi Teknis Context Mapping*.
4. **Bikin 6 Class Diagram Internal** (biar enak ditampilkan pas presentasi, sama kayak contoh `DDD Example`):
   - Beri nama `Access & Identity - Internal`, `Menu Catalog & Stock - Internal`, `Ordering & Kitchen Fulfillment - Internal`, `Payment - Internal`, `Customer Feedback - Internal`, dan `Sales Reporting - Internal`.
   - Pakai kotak garis putus-putus untuk bikin `<<Aggregate Boundary>>`.
   - Pakai **Class** + klik kanan → **Stereotypes** buat nambahin `<<Aggregate Root>>`, `<<Entity>>`, `<<Value Object>>`. Pakai **Enumeration** untuk `StatusMeja`, `RolePengguna`, `KategoriMenu`, `StatusStok`, `StatusPesanan`, **`MetodePembayaran`**, dan `StatusPembayaran`.
   - Pakai **Composition** (pastikan wajik hitam nempel di sisi induk/Root!), **Generalization** (segitiga putih ke `Ulasan`), dan **Dependency** ke enumeration.
   - Isi angka jumlah (`1`, `0..1`, `0..*`, `1..*`) lewat klik kanan ujung garis → **Multiplicity**. Jangan lupa **`KodeQRIS`** pakai **`0..1`**!
   - Untuk kelas `Ulasan`, centang pilihan **Abstract** di menu *Specification* supaya namanya jadi miring (*italic*).
5. **Bikin 1 Class Diagram Gabungan** bernama `Class Diagram DDD - WG58 Food Court` yang isinya 6 Bounded Context lengkap seperti [`1_Class_Diagram_DDD_Gabungan_WG58.png`](./1_Class_Diagram_DDD_Gabungan_WG58.png).
6. **Ekspor jadi PNG:** klik `Project → Export → Active Diagram as Image...`, pilih **PNG** dengan kualitas tinggi supaya tulisannya tajam dan tidak kepotong.

---

## Bagian 7 — Bahan Siap Pakai Pra Presentasi (24 Des 2026) & Presentasi Jigsaw

### Tabel Catatan Kelemahan & Rencana Perbaikan (Bawa Pas Pra Presentasi!)

| No | Bagian / Minggu | Kondisi Sekarang | Kelemahan / Masukan Asisten | Rencana Perbaikan | Penanggung Jawab | Target | Status |
|---|---|---|---|---|---|---|---|
| 1 | Analisis Dampak (W9) | Belum dibuat file terpisah | *(isi pas review)* | Pakai ringkasan Bagian 2 file ini kalau diminta 1 halaman | ... | ... | Belum |
| 2 | Glosarium (W10) | Sudah ada `.xlsx` & `.csv` terbaru | *(isi pas review)* | ... | ... | ... | ... |
| 3 | Entity & Value Object (W12) | Sudah masuk di Class Diagram DDD | *(isi pas review)* | ... | ... | ... | ... |
| 4 | Aggregates (W13) | Sudah ada PNG (termasuk QRIS + Tunai); tinggal salin ke `.vpp` | *(isi pas review)* | ... | ... | ... | ... |
| 5 | Context Mapping (W14) | Sudah ada PNG (12 relasi); tinggal salin ke `.vpp` | *(isi pas review)* | ... | ... | ... | ... |

### 6 Jawaban Andalan Pas Presentasi Jigsaw
1. *"Kenapa dipecah jadi 6 Bounded Context?"* → Karena **arti kata di glosarium beda-beda** di tiap bagian (contohnya `Tenant` punya 5 peran berbeda termasuk verifikasi bayar tunai). Jadi dipisah biar masing-masing fokus dan gampang dirawat.
2. *"Gimana kalau pelanggan bayar Tunai (Cash), bukan QRIS?"* → Sudah didukung di bagian **`Payment`**: ada enum `MetodePembayaran` (`QRIS` / `TUNAI`), `KodeQRIS` opsional (`0..1`, hanya dipakai saat QRIS), dan method `konfirmasiTunai(idVerifikator : TenantID, waktuBayar)` saat pemilik stan menerima uang tunai.
3. *"Kenapa `ItemKeranjang` itu `Value Object` tapi `ItemPesanan` itu `Entity`?"* → Sebelum bayar (`ItemKeranjang`), data masih sementara dan gampang diganti langsung. Sesudah bayar (`ItemPesanan`), pelanggan bisa nambah `CatatanTambahan` ke item tertentu, jadi dia butuh ID lokal.
4. *"Kenapa `Notifikasi` tidak ditaruh di dalam `Pesanan Aggregate`?"* → Biar pas orang pencet "sudah dibaca" di notifikasi, proses masak di dapur (`Pesanan`) tidak ikut ke-lock. Prinsipnya: **1 transaksi = 1 Aggregate**.
5. *"Kenapa tidak ada garis penghubung antar-Aggregate?"* → Biar tidak bikin memori bengkak dan database saling ngunci. Gantinya cukup nyimpan ID-nya aja (*ID Reference*, Pertemuan 13).
6. *"Kenapa `QRIS Payment Gateway` pakai ACL, tapi `Access & Identity` pakai OHS + PL?"* → Vendor QRIS itu sistem luar yang tidak bisa kita atur (jadi butuh penerjemah), sedangkan `Access & Identity` punya kita sendiri dan dipakai oleh 5 bagian lain (jadi cukup buka 1 API standar).

---

*Kalau sudah selesai dibaca dan sudah lebih kebayang, tinggal bilang **"mulai simulasi QnA"** biar kita langsung latihan tanya-jawab untuk Pra Presentasi & ngecek pemahamanmu!*
