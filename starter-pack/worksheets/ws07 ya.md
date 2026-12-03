# **WORKBOOK: LEMBAR KERJA MAHASISWA (WS07)** 

#### **Simple Solution Design — IPO, Flowchart & Pseudocode** 

##### **INFORMASI UTAMA** 

- **Mata Kuliah** : Konsep Sistem Informasi (KSI) 

- **Kerangka Kerja** : Project-Based Learning (PBL) Level 1 

- **Learning Moment** : _Fase 4: Design (Minggu 5–6)_ 

- **Sub-CPMK / SFIA** : S-03.1 (Intermediate) | SFIA ARCH L2, DESN L2 

- **Keterkaitan Deliverable** : Sumber utama pembuatan **Deliverable D2 (System & Solution Design - TPL-02)** 

- **Phase Lead** : **Mahasiswa D** ( _Phase Lead 4 — Design_ ) 

##### **RUANG KERJA TIM (WORKSPACE)** 

###### **1. IDENTIFIKASI KELOMPOK & SOLUSI** 

- **Nama Tim** : Young Achievers 

- **Nama UMKM Mitra** : Bu Yati 

- **Judul Solusi SI** : Pencatatan Yang Tersetruktur 

- **Phase Lead 4 (Design)** : Habib Reifan Alfarisi 

###### **2. PEMETAAN ARSITEKTUR 4 LAPISAN SI (M05)** 

Petakan solusi Anda ke dalam 4 lapisan arsitektur terintegrasi: 

|**Lapisan Arsitektur**|**Komponen Solusi Tim**|**Keterangan & Batasan**|
|---|---|---|
|**1. Process Layer**_(Alur_<br>_Kerja To-Be)_|Alur pelayanan kasir dan<br>pembukuan toko,mulai dari<br>pemilihan barang, pemilihan<br>metode pembayaran tunai atau<br>non tunai, pencatatan uang<br>pemasukan dan pengeluaran<br>hingga merekaplaporan|Pelanggan belanja, kasir<br>input barang di pencatatan<br>pembayaran tunai / qris,<br>sistem mencatat<br>pemasukan dan<br>pengeluaran. Di input|



||keuanganmenjadi simpel dan<br>praktis|langsung oleh pemilik di<br>hari yang sma.|
|---|---|---|
|**Lapisan Arsitektur**|**Komponen Solusi Tim**|**Keterangan & Batasan**|
|**2. Data Layer**_(Struktur Data_<br>_Logis)_|Menyimpan data barang,riwayat<br>penjualan, pencatatan pemasukan<br>dan pengeluaran barang, serta<br>metode pembayaran agar tidak<br>tercecer seperti catatan buku<br>manual.|<br>Data barang (nama<br>barang, harga jual, sisa<br>stok), data penjualan<br>(tunai dan non tunai),<br>dan data keuangan<br>pemasukan dan<br>pengeluaran.|
|**3. Application Layer**_(Modul_<br>_Program)_|Pencatatan sederhana di hp yang<br>tampilannya gampang di pakai<br>oleh pemilik atau penjaga toko<br>kelontong|Kasir menghitung total<br>belanja dan kembalian,<br>mencatat uang masuk dan<br>keluar, cek stok barang, dan<br>laporan untung ataurugi<br>harian.|
|**4. Infrastructure Layer**<br>_(Perangkat Fisik)_|Hp/tablet pemilik toko untuk<br>menjalan kan aplikasi pembayaran<br>digital, kertas code Qris untuk<br>pembayaran non tunai dan<br>jaringaninternet.|<br>Hp android milik toko dan<br>kertas code QRIS|



###### **3. SPESIFIKASI IPO (INPUT - PROCESSING - OUTPUT - STORAGE - CONTROL)** 

**Fitur Fungsional Utama 1: [Tuliskan Nama Fitur, misal: Pencatatan Transaksi Penjualan]** 

- **Input** : <u>kasir memilih nama barang yang di beli pelanggan, memasukan jumlah barang, lalu memilih metode pembayaran (Tunai/QRIS beserta jumlah uang yang dibayar pembeli.</u> 

- **Processing** : <u>Menghitung total pembayaran secara manual, menghitung uang kembalian (jika pembayaran menggunakan tunai), serta mengurangi sisa stok barang yang dibeli.</u> 

- **Output** : <u>Rincian total belanja, status bayar (Tunai/QRIS), dan jumlah uang kembalian.</u> 

- **Storage** : <u>Data belanja masuk dan tersimpan dalam data penjualan dan menambah catatan uang masuk dan keluar di data keuangan.</u> 

- **Control (Error Handling)** : Jika uang tunai yang dibayar pembeli kurang dari total belanja maka toko mengalami kerugian. 

**Fitur Fungsional Utama 2: [Tuliskan Nama Fitur, misal: Rekapitulasi Laporan Laba Harian]** 

- **Input** : Pemilik toko mencatat uang masuk tambahan atau uang keluar (seperti belanja stok <u>barang dan biaya listrik) beserta nominal rupiah dan tanggal pencatatan.</u> 

- **Processing** : Mengelompokkan catatan tersebut sebagai pemasukan dan pengeluaran lalu <u>menambahkan atau mengurangi saldo kas toko.</u> 

- **Output** : Daftar catatan uang pemasukan dan pengeluaran yang rapi beserta total uang kas. 

- ● **Storage** : Semua catatan uang pemasukan dan pengeluaran tersimpan rapi dalam data keuangan berdasarkan tanggal pencatatan. 

- **Control (Error Handling)** : Hanya pemilik toko yang bisa menginput atau menghapus catatan pengeluaran. 

**Fitur Fungsional Utama 3: [Tuliskan Nama Fitur, misal: Cek dan kelola stok barang]** 

- **Input** : pemilik toko memasukan data barang baru (nama barang, harga jual, dan jumlah stok awal), atau menambah jumlah stok jika stok habis 

- **Processing** : sistem pencatatan memperbarui jumlah stok terbaru (menambah stok saat stok habis, dan otomatis mengurangi stok saat ada barang yang terjual di kasir. 

- **Output** : muncul daftar nama barang, harga jual, dan jumlah sisa stok yang masih tersedia. 

- **Storage** : semua daftar barang, harga jual, dan sisa stok tersimpan otomatis di dalam data barang 

- **Control (Error Handling)** : pencatatan sistem memunculkan tanda peringantan (misalnya warna merah)jika stok sisa stok barang habis, serta mencegah input harga atau jumlah stok bernilai minus. 

**Fitur Fungsional Utama 4: [Tuliskan Nama Fitur, misal:rekapitulasi laporan untung atau rugi ]** 

- **Input** : pemilik toko memilih tanggal (harian atau bulanan) yang ingin di cek pada waktu pengecekkan hasil untung atau rugi 

- **Processing** : sistem pencatatan menjumlah kan seluruh uang pemasukkan (dari kasir tunai dan QRIS)lalu menguranginya dengan total uang pengeluaran hari itu untuk menghitung selisih untung atau rugi secara otomatis. 

- **Output** : ringkasan hasil rekap keuangan simpel dan praktis di layar hp berisi total pemasukan, total pengeluaran, rincian pembayaran secara tunai dan selih pembayaran dengan QRIS, dan serta total untung atau rugi bersih 

- **Storage:** hasil rekapilutasi tersimpan otomatis di dalam data keuangan dan bisa di cek kembali pada waktu yang inginkan. 

- **Control (Error Handling)** : laporan rekapilutasi untung atau rugi menggunakan data pencatatan keuntungan dan pemilik toko biasa tidak bisa melihat total keuntungan 

###### **4. DIAGRAM ALIR (FLOWCHART) LOGIKA PROGRAM** 

_Petunjuk: Gambarkan diagram alir terstruktur menggunakan simbol standar (Persegi Panjang = Proses, Belah Ketupat = Keputusan IF-ELSE, Jajar Genjang = Input/Output, Oval = Start/End)._ 



<!-- Start of picture text -->
MULAI<br>INPUT NAMA BARANG<br>DAN JUMLAH<br>Tidak V<br>Stok Cukup ?<br>Tampilkan Stok Tidak Hitung Total Belanja<br>Cukup<br>Selesai Pilih Pembayaran ( Tunai/Qris )<br>TIDAK<br>V<br>Tunai ?<br>Input Uang Pembeli Proses Pembayaran Qris<br>TIDAK YA<br>Uang Cukup ? TIDAK YA<br>Qris berhasil<br>Uang Kurang Hitung Kembalian Pembayaran Gagal<br>Selesai<br>Selesai<br>Kurangi stok dan Simpan Transaksi<br>Catat Pemasukan<br>Tampilkan total pembayaran<br><!-- End of picture text -->

###### **5. PSEUDOCODE TERSTRUKTUR (INDEPENDEN TEKNOLOGI)** 

Tuliskan kode semu terstruktur ( _pseudocode_ ) untuk modul logika utama solusi Anda: 

MULAI MASUKKAN nama_barang, jumlah 

JIKA stok >= jumlah MAKA total_belanja <- jumlah * harga MASUKKAN metode_pembayaran // Tunai atau Qris 

JIKA metode_pembayaran = "Tunai" MAKA MASUKKANuang_pembeli JIKA uang_pembeli >= total_belanja MAKA kembalian <- uang_pembeli - total_belanja PANGGIL selesaikan_transaksi JIKA TIDAK TAMPILKAN"UangKurang" SELESAI JIKA 

JIKA TIDAK PROSES pembayaran_qris JIKA qris_berhasil MAKA PANGGILselesaikan_transaksi JIKA TIDAK TAMPILKAN "PembayaranGagal" SELESAI JIKA SELESAI JIKA 

## JIKA TIDAK TAMPILKAN"StokBarang Tidak Cukup" SELESAIJIKA 

#### SELESAI 

### PROSEDURselesaikan_transaksi 

stok <- stok - jumlah SIMPAN transaksi 

CATAT pemasukan TAMPILKAN total_belanja SELESAI PROSEDUR 

##### **CHECKLIST REFLEKSI & PENGESAHAN WS07** 





Arsitektur 4 lapisan SI telah terdefinisi konsisten. 

Tabel IPO mencakup kriteria _Storage_ dan _Control_ (penanganan eror). 







- Flowchart menggambarkan logika percabangan ( _IF-ELSE_ ) dan perulangan ( _Loops_ ) tanpa _infinite loop_ . 

- Pseudocode terstruktur dengan rapi dan independen terhadap bahasa pemrograman. Form **TPL-07 (AI Usage Disclosure & Verification Note)** telah dilampirkan. 

**Tanggal Pengesahan** : **Tanda Tangan Phase Lead 4 (Design)** : **Tanda Tangan Dosen Pembimbing / Coach** : 

