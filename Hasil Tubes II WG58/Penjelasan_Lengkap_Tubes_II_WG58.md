# Panduan Lengkap Tugas Besar II — WG58 Food Court E-Kupon Ordering System

> **Tujuan file ini:** menjelaskan semua hasil rancangan **Class Diagram DDD** dan **Context Mapping** dengan **bahasa Indonesia santai sehari-hari** (tidak kaku/baku). Setiap kali ada istilah asing atau istilah dari materi kuliah (Minggu 9, 10, 12, 13, dan 14), langsung dijelaskan artinya pakai contoh nyata di *food court* WG58 supaya gampang kebayang.
>
> **File asli kamu tidak diubah sama sekali.** Semua hasil terbaru ada di folder `Hasil Tubes II WG58/`.
>
> **Update terbaru:**
> 1. Sistem sudah mendukung **2 metode pembayaran: `QRIS` (via Midtrans) dan `TUNAI`**, dengan konfirmasi bayar tunai oleh **Tenant (pemilik stan)**.
> 2. Nama **6 Bounded Context** disederhanakan menjadi **1 kata / 1 fokus** (`Identity`, `Menu`, `Ordering`, `Payment`, `Feedback`, `Reporting`).
> 3. **Context Map** diperbarui ke gaya Visual Paradigm (**Port + Ball-and-Socket Interface**), **0 garis menyilang (planar)**, dan menyebutkan penyedia gateway **`Midtrans`**.
> 4. Ditambahkan **2 gambar pembanding sebelum DDD** (`0a` versi asli Tubes I & `0b` versi OOP lengkap).

---

## Daftar File Hasil di `Hasil Tubes II WG58/`

| No | File | Kegunaan |
|---|---|---|
| 1 | [`0a_Class_Diagram_Tubes_I_Asli_WG58.png`](./0a_Class_Diagram_Tubes_I_Asli_WG58.png) | **Pembanding #1** — Salinan rapi Class Diagram asli Tubes I / Midterm (9 kelas polos, 11 asosiasi langsung) |
| 2 | [`0b_Class_Diagram_OOP_Lengkap_Sebelum_DDD_WG58.png`](./0b_Class_Diagram_OOP_Lengkap_Sebelum_DDD_WG58.png) | **Pembanding #2** — Class Diagram OOP lengkap WG58 sebelum dipecah DDD (15 kelas + 7 enumerasi) |
| 3 | [`1_Class_Diagram_DDD_Gabungan_WG58.png`](./1_Class_Diagram_DDD_Gabungan_WG58.png) | **File Akhir #1** — Class Diagram DDD gabungan (6 Bounded Context, 11 Aggregate, 0 garis antar-Root) |
| 4 | [`2_Context_Map_WG58_Component_Diagram.png`](./2_Context_Map_WG58_Component_Diagram.png) | **File Akhir #2** — Context Mapping UML Component Diagram (Port + Ball-and-Socket, planar 0 persilangan, Midtrans) |
| 5 | [`2_Context_Map_WG58_Component_Diagram_Port.png`](./2_Context_Map_WG58_Component_Diagram_Port.png) | Salinan cadangan versi Port & Interface (isi identik dengan File Akhir #2) |
| 6 | [`Internal_Diagrams/`](./Internal_Diagrams/) | 6 gambar *zoom-in* Class Diagram per modul (`BC1_Identity_Internal.png` s.d. `BC6_Reporting_Internal.png`) |
| 7 | [`WG58_Ubiquitous_Language_Glossary_Terbaru.xlsx`](./WG58_Ubiquitous_Language_Glossary_Terbaru.xlsx) | **File Excel (`.xlsx`)** glosarium Ubiquitous Language terbaru (44 baris, 100% sinkron dengan nama modul 1 kata & Midtrans) |
| 8 | [`WG58_Ubiquitous_Language_Glossary_Tersinkronisasi.csv`](./WG58_Ubiquitous_Language_Glossary_Tersinkronisasi.csv) | Versi `.csv` dari glosarium terbaru (isi sama persis dengan `.xlsx`) |
| 9 | [`Analisis_Perubahan_Tubes_I_ke_Tubes_II_WG58.pdf`](./Analisis_Perubahan_Tubes_I_ke_Tubes_II_WG58.pdf) | Laporan perubahan lengkap Tubes I → Tubes II beserta 7 visualisasi diff berwarna |
| 10 | [`Panduan_Pra_Presentasi_Per_Anggota_WG58.pdf`](./Panduan_Pra_Presentasi_Per_Anggota_WG58.pdf) | Panduan Pra Presentasi yang dibagi rata untuk 5 anggota kelompok WG58 |
| 11 | `Penjelasan_Lengkap_Tubes_II_WG58.md` | File penjelasan yang lagi kamu baca ini |

> **Info soal file `.vpp`:** karena `.vpp` adalah format khusus aplikasi Visual Paradigm, jangan dipaksa dibuat pakai script supaya filenya tidak rusak. Pakai gambar PNG di atas sebagai **contoh persis** untuk digambar ulang di Visual Paradigm (langkah-langkahnya ada di **Bagian 6**).

---

## Bagian 1 — Kamus Mini Istilah DDD & Context Mapping

Baca bagian ini dulu kalau masih sering pusing sama istilah bahasa Inggris di materi. Anggap aja ini contekan santai.

| Istilah | Arti Gampangnya | Contoh / Perumpamaan | Sumber Materi |
|---|---|---|---|
| **Domain** | Topik atau urusan bisnis yang mau kita buatkan aplikasinya. | Urusan di *food court* WG58: pesan makan, bayar (QRIS Midtrans atau Tunai), masak di dapur, kasih rating, dan rekap penjualan. | Pertemuan 9 |
| **DDD (Domain-Driven Design)** | Cara merancang aplikasi yang fokusnya mengikuti **cara kerja bisnis aslinya**, bukan asal bikin tabel database dulu. | Mendesain dapur sesuai cara koki masak, bukan memaksa koki ikut bentuk lemari gudang. | Pertemuan 9, hal. 6 |
| **Monolit / Spaghetti Web / High Coupling** | Satu diagram besar yang hampir semua kotaknya saling tarik garis ke mana-mana. Jadi kalau kamu ubah 1 kotak, kotak lain ikut kena masalah. | Kabel stopkontak yang kusut — mau cabut 1 colokan, yang lain ikut ketarik. | Pertemuan 9 (hal. 4), 12 (hal. 2) |
| **God Class** | Satu kelas yang kebanyakan tugas dan terlalu gemuk. | Satu pegawai disuruh jadi kasir, koki, satpam, sekaligus tukang catat keuangan. | Pertemuan 9 (hal. 4, 14), 10 (hal. 12) |
| **Anemic Domain Model** | Kelas yang "kosong": isinya cuma data + `get...()` dan `set...()`, tidak ada logika/aturan bisnisnya sama sekali. | Kertas formulir biasa yang tidak bisa mengecek sendiri apakah isinya masuk akal atau tidak. | Pertemuan 9, hal. 5 |
| **Ubiquitous Language** | **Bahasa bersama yang dipakai terus tanpa gonta-ganti** antara orang bisnis dan programmer — dari dokumen, ngobrol, sampai nama kelas di diagram dan kode. | Kalau orang di *food court* bilangnya "Pesanan" dan "Kupon", di diagram juga tulis `Pesanan` dan `HargaKupon` — jangan diganti istilah lain yang bikin bingung. | Pertemuan 10, hal. 4 |
| **Bounded Context** | **Satu bagian / wilayah kerja** di dalam sistem. Di dalam wilayah ini, setiap istilah cuma punya **satu arti pasti**. | Di *food court* WG58 ada 6 wilayah fokus: `Identity`, `Menu`, `Ordering`, `Payment`, `Feedback`, dan `Reporting`. | Pertemuan 10, hal. 6–8 |
| **Stereotype (`<<...>>`)** | Label kecil di dalam tanda `<<...>>` di atas nama kelas buat nunjukin **peran** kelas itu. | Stiker jabatan: `<<Aggregate Root>>`, `<<Entity>>`, `<<Value Object>>`, `<<enumeration>>`. | Pertemuan 12, hal. 12 |
| **`<<Entity>>`** | Objek yang punya **ID unik** dan **isinya bisa berubah** seiring waktu (*mutable*). Yang penting itu **SIAPA** dia, bukan cuma tulisannya. | **Kamu sebagai mahasiswa**: walau pindah kos atau naik semester, kamu tetap orang yang sama karena NIM-mu sama. Contoh di WG58: `Pesanan` (statusnya berubah dari menunggu bayar → dimasak → selesai). | Pertemuan 12, hal. 6–7, 10 |
| **`<<Value Object>>`** | Objek yang **cuma nyimpan nilai/deskripsi**, **tidak punya ID sendiri**, dan **isinya tidak boleh diedit (*immutable*)**. Yang penting **NILAINYA**, bukan nomor serinya. | **Uang kertas Rp50.000** atau **Alamat**: kalau nilainya salah, bukan dicoret-coret (tidak ada method `set...()`), tapi diganti dengan yang baru. Contoh di WG58: `HargaKupon`, `SkorRating`, `KodeQRIS`. | Pertemuan 12, hal. 8–10 |
| **Mutable vs Immutable** | *Mutable* = isinya bisa diubah-ubah (biasanya Entity). *Immutable* = isinya **dikunci/tetap** setelah dibuat (wajib buat Value Object). | *Mutable* = papan tulis (bisa dihapus & ditulis lagi). *Immutable* = struk belanja yang sudah tercetak (kalau salah, cetak struk baru). | Pertemuan 12, hal. 9–10 |
| **Aggregate & `<<Aggregate Root>>`** | **Aggregate** = satu paket kelas yang selalu disimpan barengan dalam **1 transaksi database**. **`<<Aggregate Root>>`** = "bos" atau satu-satunya pintu masuk ke paket itu. | **Mobil** (Root) sama **Mesin & Ban** (isi di dalamnya). Kalau mobilnya dibuang, mesin & bannya ikut hilang. Orang luar urusannya lewat mobilnya, bukan langsung bongkar bannya. | Pertemuan 13, hal. 3–5 |
| **`<<Aggregate Boundary>>`** | Kotak garis putus-putus yang membungkus satu Aggregate (bos + isi di dalamnya) untuk menandai batas satu transaksi aman. | Satu map berkas: semua kertas di dalam map itu harus benar dan disimpan barengan. | Pertemuan 13, hal. 4 |
| **Internal Entity** | Kelas `<<Entity>>` yang tinggal **di dalam** sebuah Aggregate. Punya ID lokal, tapi **tidak boleh diakses langsung dari luar** (harus lewat bosnya / Root). | Baris nomor urut di dalam nota (`ItemPesanan` di dalam `Pesanan`). | Pertemuan 13, hal. 4 |
| **Composition (Wajik Hitam)** | Garis UML yang ada **wajik hitam pekat** di sisi pemilik (induk). Artinya dimiliki penuh: kalau induk dihapus, anaknya ikut hilang. | `Pesanan` ◆— `ItemPesanan`: kalau pesanan dihapus, daftar makanan di dalamnya ikut hilang. | Pertemuan 13, hal. 7, 12 |
| **Port & Ball-and-Socket** | Notasi standar UML Component Diagram: **kotak kecil di tepi** (*Port*), **bola** (*Provided Interface* di sisi pemberi layanan `(U)`), dan **mangkuk** (*Required Interface* di sisi pemakai `(D)`). | Colokan listrik (bola) yang masuk pas ke stopkontak (mangkuk) lewat lubang panel (Port). | UML Component Diagram |
| **Direct Reference vs ID Reference** | *Direct Reference* = menarik garis langsung antar dua Aggregate Root (dilarang di Pertemuan 13!). *ID Reference* = garisnya diputus, cukup simpan **ID-nya aja** (mis. `-idPesanan : PesananID`). | Nyatat **nomor KTP** teman di buku (*ID Reference*), daripada **mengikat tali ke badan temanmu** ke mana-mana (*Direct Reference*). | Pertemuan 13, hal. 8–10, 13 |
| **Snapshot (Salinan Tetap)** | Salinan data pas transaksi terjadi, supaya catatan lama tidak ikut berubah walau data aslinya nanti diganti. | Kalau harga Nasi Goreng besok naik dari 15 ke 20 kupon, nota kemarin tetap tertulis 15 kupon (`hargaKuponSnapshot`). | Praktik umum DDD |
| **Context Mapping** | Peta besar yang nunjukin semua Bounded Context dan **cara mereka saling ngobrol / tukar data**. | Peta antar-bagian di sebuah perusahaan lengkap dengan siapa minta data ke siapa. | Materi W14 (`Strategic_Context_Mapping_compressed.pdf`) |
| **Upstream (U) & Downstream (D)** | **Upstream (U) = pihak penyedia / pemberi data** (kalau dia ubah aturan, yang lain ikut terdampak). **Downstream (D) = pihak pemakai / penerima data**. | Yang menyiapkan data = **Upstream (U)**, yang memakai data = **Downstream (D)**. | Materi W14, hal. 7–8 |
| **Open Host Service (OHS) & Published Language (PL)** | Pihak penyedia (U) buka **1 pintu API standar** dengan format pesan resmi yang terdokumentasi untuk dipakai banyak bagian sekaligus. | Loket layanan pusat (`Identity`) beserta panduan formulir resmi yang dipakai 5 modul lain. | Materi W14, hal. 10 |
| **Customer-Supplier** | Hubungan pemberi (Supplier / U) dan pemakai (Customer / D) yang **saling koordinasi**. Pemberi mau menampung kebutuhan pemakai. | `Menu` ↔ `Ordering` (stok) dan `Ordering` ↔ `Payment` (tagihan & kabar lunas). | Materi W14, hal. 7 |
| **Anticorruption Layer (ACL)** | **Lapisan penerjemah (*adapter*)** supaya format/istilah asing dari pihak lain tidak mengotori model kita — **model internal kita tetap boleh beda & bersih**. | **`Midtrans → Payment`**: istilah `settlement`/`expire` dari Midtrans diterjemahkan menjadi `StatusPembayaran` (`LUNAS`/`KEDALUWARSA`). | Materi W14, hal. 9 |
| **Conformist** | Pihak pemakai (D) **ikut saja format Upstream (U) apa adanya** tanpa penerjemah, karena lebih simpel dan murah. | `Menu/Ordering/Payment → Feedback & Reporting` (tinggal pakai ID & ringkasan data apa adanya). | Materi W14, hal. 8 |
| **Separate Ways** | **Jalan masing-masing** — dua modul sengaja **tidak** dihubungkan garis karena tidak butuh tukar data langsung. | `Payment ↔ Feedback`, `Payment ↔ Menu`, `Menu ↔ Reporting`, `Feedback ↔ Reporting`. | Materi W14, hal. 11 |

---

## Bagian 2 — Perubahan dari Tubes I ke Tubes II & Kenapa Nama Modul Disederhanakan

### Kenapa 6 Bounded Context Disederhanakan Jadi 1 Kata (dan Kenapa `Access & Identity` Menjadi `Identity`)?

Sesuai masukan saat ulasan model, **1 modul (Bounded Context) sebaiknya punya 1 fokus utama saja** — nama yang memakai `&` sering menandakan dua urusan berbeda tercampur di satu tempat.

| Nama Lama | Nama Baru (1 Kata Fokus) | Keterangan |
|---|---|---|
| `Access & Identity` | **`Identity`** | Fokus utama: penerbitan & validasi identitas (`MejaID`, `PelangganID`, `TenantID`) |
| `Menu Catalog & Stock` | **`Menu`** | Fokus utama: katalog item dagangan, harga kupon, dan stok stan |
| `Ordering & Kitchen Fulfillment` | **`Ordering`** | Fokus utama: alur pemesanan dari keranjang sampai selesai diantar |
| `Payment` | **`Payment`** *(tetap)* | Fokus utama: tagihan & verifikasi bayar (QRIS Midtrans + Tunai) |
| `Customer Feedback` | **`Feedback`** | Fokus utama: ulasan & rating bintang dari pelanggan |
| `Sales Reporting` | **`Reporting`** | Fokus utama: rekap penjualan kupon per rentang tanggal |

#### Alasan Khusus: Kenapa **`Access & Identity`** Diganti **`Identity`** (Bukan Dipecah Jadi 2 Modul)?

1. **Menjaga 1 fokus tanpa kata `&`:** Nama `Identity` langsung menggambarkan inti dari isi BC1, bukan dua hal yang terkesan terpisah.
2. **Ketiga Aggregate di dalamnya memang berpusat pada identitas:** `Meja` menerbitkan `MejaID` + token `KodeQR`, `SesiPelanggan` menerbitkan `PelangganID`, dan `AkunTenant` menerbitkan `TenantID` + menyimpan `KredensialTenant`.
3. **Di skala *food court* WG58 belum ada sistem hak akses berlapis (*RBAC/ABAC*):** Pelanggan **tidak daftar akun permanen** (cuma scan QR di meja), dan pemilik stan hanya punya 1 peran operasional sederhana (`TENANT`). Memecahnya menjadi modul `Access` dan modul `Identity` terpisah justru bikin desain terlalu rumit (*over-engineering*) dan memaksa 5 modul lain memanggil **2 API berbeda** untuk data yang selalu dicek bersamaan.
4. **Siap berkembang kalau nanti butuh:** Kalau suatu saat WG58 punya banyak peran kompleks (misalnya kasir pusat, kurir, supervisor, auditor dengan izin berbeda-beda), barulah bagian `Access` layak dipisah jadi modul sendiri.

> **Jawaban singkat siap pakai saat Pra Presentasi:**
> *"Sebelumnya kami namai `Access & Identity`, lalu kami sederhanakan jadi `Identity` supaya 1 modul punya 1 fokus jelas. Kami tidak memecahnya jadi dua karena di sistem food court kami tidak ada pengaturan hak akses berlapis — pelanggan hanya scan QR meja tanpa login, dan tenant cuma 1 peran sederhana. Semua 3 Aggregate di sana intinya menerbitkan dan memvalidasi identitas (`MejaID`, `PelangganID`, `TenantID`)."*

---

## Bagian 3 — Glosarium Ubiquitous Language Terbaru (`.xlsx` & `.csv`)

File Excel resmi: [`WG58_Ubiquitous_Language_Glossary_Terbaru.xlsx`](./WG58_Ubiquitous_Language_Glossary_Terbaru.xlsx) (dan versi `.csv`-nya yang isinya identik).
- Semua **44 baris** sudah disamakan dengan 6 nama modul 1 kata (**`Identity`**, **`Menu`**, **`Ordering`**, **`Payment`**, **`Feedback`**, **`Reporting`**).
- Entri `Pembayaran`, `KodeQRIS`, dan `StatusPembayaran` sudah menyebut **`Midtrans`** dan alur terjemahan **ACL** (`settlement`/`expire` → `StatusPembayaran`).
- Contoh perubahan **`Tenant`** di 5 konteks:
  - Di **`Identity`** → `AkunTenant` + `KredensialTenant` + `TenantID` (urusan login).
  - Di **`Menu`** → `StanTenant` + `TenantID` (profil kios: nama stan & buka/tutup).
  - Di **`Ordering`** → cukup `TenantID` (pesanan ditujukan ke dapur stan mana).
  - Di **`Payment`** → cukup `idVerifikator : TenantID` (mencatat siapa penerima uang tunai).
  - Di **`Reporting`** → cukup `TenantID` (laporan penjualan milik stan mana).

---

## Bagian 4 — Bedah Lengkap 6 Bounded Context & 11 Aggregate (File Akhir #1)

Lihat [`1_Class_Diagram_DDD_Gabungan_WG58.png`](./1_Class_Diagram_DDD_Gabungan_WG58.png) (versi *zoom-in* ada di [`Internal_Diagrams/`](./Internal_Diagrams/)).
**Aturan utama:** 0 garis penghubung antar kotak `<<Aggregate Boundary>>`. Komunikasi lintas Aggregate selalu memakai **Value Object ID**.

### 1. BC1: **`Identity`**
Gambar: [`BC1_Identity_Internal.png`](./Internal_Diagrams/BC1_Identity_Internal.png)
- **`Meja Aggregate`**: `Meja` (`Aggregate Root`), `MejaID` (`VO`), `KodeQR` (`VO`), `StatusMeja` (`enum`: `TERSEDIA`, `TERISI`, `NONAKTIF`).
- **`SesiPelanggan Aggregate`**: `SesiPelanggan` (`Aggregate Root`, menyimpan `-idMeja : MejaID`), `PelangganID` (`VO`).
- **`AkunTenant Aggregate`**: `AkunTenant` (`Aggregate Root`), `TenantID` (`VO`), `KredensialTenant` (`VO`: `username`, `passwordHash`), `RolePengguna` (`enum`).

### 2. BC2: **`Menu`**
Gambar: [`BC2_Menu_Internal.png`](./Internal_Diagrams/BC2_Menu_Internal.png)
- **`StanTenant Aggregate`**: `StanTenant` (`Aggregate Root`: `namaStan`, `isBuka`), `TenantID` (`VO`).
- **`Menu Aggregate`**: `Menu` (`Aggregate Root`, menyimpan `-idTenant : TenantID`), `MenuID` (`VO`), `HargaKupon` (`VO`), `StokMenu` (`VO`: `jumlahStok` + `StatusStok`), `KategoriMenu` (`enum`), `StatusStok` (`enum`).

### 3. BC3: **`Ordering`**
Gambar: [`BC3_Ordering_Internal.png`](./Internal_Diagrams/BC3_Ordering_Internal.png)
- **`Keranjang Aggregate`**: `Keranjang` (`Aggregate Root`, `-idPelanggan : PelangganID`), `KeranjangID` (`VO`), `ItemKeranjang` (`VO`).
- **`Pesanan Aggregate`**: `Pesanan` (`Aggregate Root`, `-idPelanggan`, `-idTenant`, `-idMeja`), `PesananID` (`VO`), `StatusPesanan` (`enum`), **Internal Entity** `ItemPesanan` (dengan snapshot nama & harga kupon), **Internal Entity** `CatatanTambahan` (`1` ◆— `0..*` di bawah `ItemPesanan`).
- **`Notifikasi Aggregate`**: `Notifikasi` (`Aggregate Root`, `-idPesanan : PesananID`), `NotifikasiID` (`VO`).

### 4. BC4: **`Payment`** (QRIS via Midtrans & Tunai)
Gambar: [`BC4_Payment_Internal.png`](./Internal_Diagrams/BC4_Payment_Internal.png)
- **`Pembayaran Aggregate`**: `Pembayaran` (`Aggregate Root`, `-idPesanan : PesananID`, `-metodePembayaran`, `-statusPembayaran`, `-idVerifikator : TenantID`), `PembayaranID` (`VO`), `KodeQRIS` (`VO`, **`0..1` opsional** — hanya ada jika `QRIS` via Midtrans, kosong jika `TUNAI`), `NominalBayar` (`VO`), `MetodePembayaran` (`enum`: `QRIS`, `TUNAI`), `StatusPembayaran` (`enum`: `MENUNGGU`, `LUNAS`, `GAGAL`, `KEDALUWARSA`).

### 5. BC5: **`Feedback`**
Gambar: [`BC5_Feedback_Internal.png`](./Internal_Diagrams/BC5_Feedback_Internal.png)
- **`Ulasan Aggregate`**: `Ulasan` (`Aggregate Root` *abstract*, `-idPesanan`, `-idPelanggan`), `UlasanID` (`VO`), `SkorRating` (`VO`), serta 2 jenis khusus: `UlasanMenu` (`Entity`, `-idMenu : MenuID` — sudah memperbaiki `idItemPesanan` lama!) dan `UlasanTenant` (`Entity`, `-idTenant : TenantID`).

### 6. BC6: **`Reporting`**
Gambar: [`BC6_Reporting_Internal.png`](./Internal_Diagrams/BC6_Reporting_Internal.png)
- **`LaporanPenjualan Aggregate`**: `LaporanPenjualan` (`Aggregate Root`, `-idTenant : TenantID`), `LaporanID` (`VO`), `PeriodeLaporan` (`VO`), `RingkasanTransaksi` (`VO` *snapshot* transaksi lunas QRIS maupun Tunai).

---

## Bagian 5 — Bedah Lengkap Context Mapping (File Akhir #2)

Lihat [`2_Context_Map_WG58_Component_Diagram.png`](./2_Context_Map_WG58_Component_Diagram.png).

Diagram ini memakai **UML Component Diagram gaya Visual Paradigm**:
- Kotak biru muda `<<component>>` untuk 6 modul internal (`Identity`, `Menu`, `Ordering`, `Payment`, `Feedback`, `Reporting`).
- Kotak abu-abu garis putus-putus `<<external system>>` untuk **`Midtrans (QRIS Payment Gateway)`**.
- **Port** (kotak kecil di tepi komponen) + **Ball-and-Socket** (`bola` = *Provided Interface* di sisi `(U)`, `mangkuk` = *Required Interface* di sisi `(D)`).
- Tata letak **planar simetris: 0 garis menyilang**.

### Daftar 12 Hubungan & Interface

| No | Dari `(U)` | Ke `(D)` | Nama Interface | Pola DDD | Alasan Singkat |
|---|---|---|---|---|---|
| 1 | `Identity` | `Menu` | `ValidasiTenant` | `<<OHS>>` + `<<Published Language>>` | Cek identitas & status tenant lewat 1 API standar |
| 2 | `Identity` | `Ordering` | `SesiMeja` | `<<OHS>>` + `<<Published Language>>` | Cek sesi pelanggan & meja aktif lewat 1 API standar |
| 3 | `Identity` | `Payment` | `VerifikasiTenant` | `<<OHS>>` + `<<Published Language>>` | Validasi `TenantID` pemilik stan saat konfirmasi bayar tunai |
| 4 | `Identity` | `Feedback` | `IdentitasPelanggan` | `<<OHS>>` + `<<Published Language>>` | Cek identitas pengirim ulasan |
| 5 | `Identity` | `Reporting` | `ProfilAkunTenant` | `<<OHS>>` + `<<Published Language>>` | Validasi `TenantID` pemilik laporan penjualan |
| 6 | `Midtrans` *(eksternal)* | `Payment` | `NotifikasiMidtrans` | **`<<ACL>>`** | Menerjemahkan istilah vendor (`settlement`/`expire`) ke `StatusPembayaran` WG58 |
| 7 | `Menu` | `Ordering` | `InfoMenuStok` | `<<Customer-Supplier>>` | Cek harga/stok & koordinasi pengurangan stok |
| 8 | `Ordering` | `Payment` | `TagihanPesanan` | `<<Customer-Supplier>>` | Kirim tagihan & terima kabar lunas (QRIS maupun Tunai) |
| 9 | `Menu` | `Feedback` | `ReferensiMenu` | `<<Conformist>>` | Pakai `MenuID` apa adanya tanpa penerjemah |
| 10 | `Ordering` | `Feedback` | `DataPesananSelesai` | `<<Conformist>>` | Pakai `PesananID` & data selesai apa adanya |
| 11 | `Ordering` | `Reporting` | `RingkasanOrder` | `<<Conformist>>` | Baca ringkasan pesanan selesai apa adanya |
| 12 | `Payment` | `Reporting` | `DataTransaksiLunas` | `<<Conformist>>` | Baca transaksi lunas (QRIS & Tunai) apa adanya |

### Kenapa Ada Nama *Provided Interface* di Tengah Port & Kenapa Tidak Masuk ke Class Diagram DDD?

- **Bukan kelas domain/database baru:** Nama-nama di tengah Port (`ValidasiTenant`, `SesiMeja`, `VerifikasiTenant`, `IdentitasPelanggan`, `ProfilAkunTenant`, `NotifikasiMidtrans`, `InfoMenuStok`, `TagihanPesanan`, `ReferensiMenu`, `DataPesananSelesai`, `RingkasanOrder`, `DataTransaksiLunas`) adalah **nama *Interface* (kontrak layanan / API)** yang disediakan pihak `(U)` untuk dipakai pihak `(D)`.
- **Kenapa harus dinamai?** Karena mengikuti aturan notasi **Ball-and-Socket pada UML Component Diagram**, setiap pasangan bola (*Provided Interface*) dan mangkuk (*Required Interface*) diberi nama kontrak supaya pembaca langsung tahu data apa yang dikirim antar-modul (persis seperti `InfoLapangan`, `BookingTerkonfirmasi`, `NotifikasiMidtrans`, dan `PesanWhatsApp` pada contoh Visual Paradigm).
- **Apakah perlu masuk ke Class Diagram DDD?** **Tidak perlu** — dan memang sebaiknya dipisahkan:
  1. **Beda level diagram:** Context Map (Minggu 14) memetakan kontrak komunikasi API antar-modul, sedangkan Class Diagram DDD (Minggu 12–13) memodelkan isi domain internal.
  2. **Aturan Pertemuan 13 (hal. 4):** Kotak `<<Aggregate Boundary>>` hanya berisi `<<Aggregate Root>>`, `<<Entity>>` internal, dan `<<Value Object>>` — bukan kontrak REST API atau adapter komunikasi luar.
  3. **Konsisten dengan contoh kelas:** Nama-nama interface tersebut juga hanya muncul di Component Diagram, tidak masuk ke Class Diagram Aggregate.

### Ringkasan 5 Note Alasan Pola (Gaya Asdos — Siap Salin ke Visual Paradigm)

1. **`<<OHS>> + <<Published Language>>`:** Identity menyediakan kontrak REST API terdokumentasi (`ValidasiTenant`, `SesiMeja`, `VerifikasiTenant`, `IdentitasPelanggan`, `ProfilAkunTenant`) untuk cek `MejaID`, `PelangganID`, dan `TenantID`. Kelima modul lain cukup memanggil kontrak itu, dan modul baru bisa ikut memakai tanpa mengubah Identity.
2. **`<<Customer-Supplier>>`:** Ordering butuh harga, stok, dan pengurangan stok dari Menu (`InfoMenuStok`), sementara Payment butuh tagihan dari Ordering dan mengirim kabar balik saat lunas QRIS/Tunai (`TagihanPesanan`). Karena satu tim WG58, kebutuhan bisa dinegosiasikan bersama, misalnya menambah cek status buka stan ke `InfoMenuStok`.
3. **`<<ACL>>` — Midtrans:** Midtrans memakai istilah vendor seperti `settlement` dan `expire`, dan format API-nya bisa berubah sewaktu-waktu. `PenerjemahMidtrans` menerjemahkannya ke `StatusPembayaran` sehingga model Pembayaran tetap memakai bahasa domain WG58. Ganti vendor QRIS cukup dengan mengganti penerjemah.
4. **`<<Conformist>>`:** Feedback dan Reporting sifatnya hanya membaca referensi ID serta ringkasan transaksi yang sudah selesai (`ReferensiMenu`, `DataPesananSelesai`, `RingkasanOrder`, `DataTransaksiLunas`). Mengikuti format data upstream apa adanya tanpa penerjemah adalah pilihan paling simpel dan murah.
5. **`Separate Ways` (Tanpa Garis):** Pasangan Payment ↔ Feedback, Payment ↔ Menu, Menu ↔ Reporting, dan Feedback ↔ Reporting tidak butuh data langsung satu sama lain. Menghubungkannya hanya menambah ketergantungan tanpa nilai bisnis.

### 4 Pasangan **`Separate Ways`** (Sengaja Tanpa Garis)
- `Payment ↔ Feedback`
- `Payment ↔ Menu`
- `Menu ↔ Reporting`
- `Feedback ↔ Reporting`

### Ingat Bedanya **ACL** vs **Conformist** (Jangan Ketukar!)
- **`<<ACL>>` (`Midtrans → Payment`)**: justru di sini model/atribut kita **boleh berbeda dan tetap bersih** memakai bahasa WG58, karena ada **lapisan penerjemah (adapter)** di tengahnya.
- **`<<Conformist>>` (`Menu/Ordering/Payment → Feedback & Reporting`)**: justru di sini penerima **ikut format Upstream apa adanya** tanpa penerjemah, karena lebih simpel dan murah.
- Keduanya paling sering dipakai ke pihak ketiga, **tapi boleh juga antar modul internal** saat penerima tidak perlu meminta pengirim mengubah modelnya.

---

## Bagian 6 — Cara Menyalin ke Visual Paradigm (`.vpp` & `.png`)

1. **Gandakan file `.vpp` lama** (simpan sebagai `WG58_Tubes_II_DDD_Final.vpp`).
2. **Hapus diagram kosong** (`ClassDiagram_Revisi_WG58` dan `Activity Diagram1`).
3. **Buat 1 Component Diagram** bernama `Context Map - WG58 Food Court` meniru [`2_Context_Map_WG58_Component_Diagram.png`](./2_Context_Map_WG58_Component_Diagram.png):
   - Gunakan **Component** untuk 6 modul (`Identity`, `Menu`, `Ordering`, `Payment`, `Feedback`, `Reporting`) + 1 `Midtrans (QRIS Payment Gateway)` (garis tepi putus-putus).
   - Tambahkan **Port** di setiap titik sambung, lalu hubungkan memakai **Provided Interface (bola)** dari `(U)` dan **Required Interface (mangkuk)** dari `(D)` (tanpa garis menyilang).
   - Tambahkan label `(U)`, `(D)`, nama interface, stereotype pola DDD + `<<REST API>>`, dan 5 **Note** biru lipat.
4. **Buat 6 Class Diagram Internal** bernama `Identity - Internal`, `Menu - Internal`, `Ordering - Internal`, `Payment - Internal`, `Feedback - Internal`, dan `Reporting - Internal` sesuai folder [`Internal_Diagrams/`](./Internal_Diagrams/).
5. **Buat 1 Class Diagram Gabungan** bernama `Class Diagram DDD - WG58 Food Court` sesuai [`1_Class_Diagram_DDD_Gabungan_WG58.png`](./1_Class_Diagram_DDD_Gabungan_WG58.png).
6. **Ekspor PNG** resolusi tinggi via `Project → Export → Active Diagram as Image...`.

---

## Bagian 7 — 7 Jawaban Andalan Pra Presentasi & Jigsaw

1. *"Kenapa `Access & Identity` diubah jadi `Identity`, bukan dipecah jadi 2?"* → Biar 1 modul fokus pada 1 tanggung jawab utama (tanpa `&`). Di WG58 belum ada hak akses berlapis (pelanggan tanpa login, tenant cuma 1 peran sederhana), jadi inti ketiganya memang penerbitan & validasi identitas (`MejaID`, `PelangganID`, `TenantID`).
2. *"Kenapa semua nama modul jadi 1 kata?"* → Supaya batas tiap konteks langsung jelas dari namanya (`Identity`, `Menu`, `Ordering`, `Payment`, `Feedback`, `Reporting`) dan tidak mencampur 2 fungsi berbeda.
3. *"Gimana kalau bayar Tunai (Cash), bukan QRIS?"* → Sudah didukung di **`Payment`**: enum `MetodePembayaran` (`QRIS` / `TUNAI`), `KodeQRIS` opsional (`0..1`), dan method `konfirmasiTunai(idVerifikator : TenantID, waktuBayar)`.
4. *"Bedanya `ACL` sama `Conformist`?"* → **ACL** (`Midtrans → Payment`) pakai **penerjemah** supaya model kita tetap bersih memakai bahasa sendiri (`settlement` → `LUNAS`). **Conformist** (`Menu/Ordering/Payment → Feedback & Reporting`) **ikut format pengirim apa adanya** tanpa penerjemah.
5. *"Kenapa `Separate Ways` nggak digarisin?"* → Memang begitu aturannya: pasangan yang tidak butuh tukar data langsung (`Payment ↔ Feedback`, dll.) sengaja tidak diberi garis.
6. *"Kenapa `ItemKeranjang` itu `Value Object` tapi `ItemPesanan` itu `Entity`?"* → Sebelum bayar datanya sementara; sesudah bayar bisa ditambah `CatatanTambahan` ke item tertentu sehingga butuh ID lokal.
7. *"Kenapa tidak ada garis antar-Aggregate?"* → Mencegah *high coupling* & kunci transaksi melebar; gantinya cukup simpan Value Object ID (*ID Reference*).
8. *"Kenapa nama interface di Context Map (`InfoMenuStok`, `NotifikasiMidtrans`, dll.) tidak ada di Class Diagram DDD?"* → Karena itu **kontrak API (*Provided Interface*)** di level arsitektur antar-modul (Minggu 14), bukan class domain/database baru. Di Class Diagram DDD (Pertemuan 13), isi kotak `<<Aggregate Boundary>>` hanya boleh Root, Internal Entity, dan Value Object.
