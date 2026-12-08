# Dokumentasi Fitur Bumi Soft

## Dokumentasi Fitur Bumi Soft

Setiap fitur memakai format yang sama:

* **Group**, **Modul** dan **Fitur** (sama dengan Daftar Isi)
* **Informasi** (5 pertanyaan): (1) mengapa fitur dibuat dan masalah apa yang diselesaikan, (2) fungsi utama, (3) langkah penggunaan, (4) aturan dan batasan, (5) pengaruh ke transaksi atau modul lain.

Sumber: dokumentasi GitHub (`dokumentasi-fitur.md`, FAQ) dan jawaban pada dokumen "Pertanyaan Untuk Pak Theo". Bila suatu hal belum ada jawabannya, tertulis **"Belum terdokumentasi"**.

***

### Daftar Isi

<table><thead><tr><th width="116.400146484375">No</th><th width="130.199951171875">Group</th><th>Modul</th><th>Fitur</th></tr></thead><tbody><tr><td>1</td><td>All Module </td><td>Laporan Minus <br>Laporan Bank Harian <br>Laporan PR Harian <br>Laporan Biaya FA Pemakaian <br>Laporan Biaya FA PP <br>Laporan Biaya Tahunan FA PP <br>Laporan Bon Gantung <br>Laporan Stock Materai <br>Laporan LPB Harian <br>Laporan Pengajuan Totalan <br>Laporan Kartu PR <br>Laporan Kartu PR Supplier <br>Laporan Faktur <br>Laporan Rekap Penerimaan IBS <br>Laporan Bon Gantung <br>Laporan Stock Materai <br>Laporan Produksi <br>Laporan Minyak <br>Laporan Limbah <br>Laporan Angkutan <br>Laporan Batu Bara <br>Laporan Stock Minus </td><td>Kirim Link</td></tr><tr><td>2</td><td>All Module </td><td>DP Bahan Baku <br>PO Packing <br>PO Batu Bara <br>Perintah bayar bahan baku <br>Perintah bayar bahan baku direksi <br>Perintah Bayar sparepart <br>Perintah Bayar Aktiva <br>Perintah Bayar Limbah <br>Perintah Bayar Lain <br>Perintah Bayar Kas Besar <br>Perintah Bayar Kas Kecil <br>Perintah Bayar Kas Operasional <br>Perintah Bayar Lain Bank <br>Perintah Bayar Packing <br>Perintah Bayar Batubara <br>Perintah Penagihan packing <br>Perintah Bayar Minyak <br>Bon Gantung <br>Bon Gantung kas besar <br>Bon Gantung kas kecil <br>Bon Materai <br>Perintah Bayar angkutan penjualan <br>Pengeluaran Limbah <br>Perintah Bayar Limbah <br>PR Aktiva <br>DP Aktiva <br>DP Fish Oil <br>DP Penjualan </td><td>Request Approval</td></tr><tr><td>3</td><td>Archive </td><td>Approval Limit</td><td>Approval Limit</td></tr><tr><td>4</td><td>Archive </td><td>Archive Database </td><td>Archive Database</td></tr><tr><td>5</td><td>Archive </td><td>Locking Period </td><td>Locking Period</td></tr><tr><td>6</td><td>Archive </td><td>COA Flow </td><td>COA Flow</td></tr><tr><td>7</td><td>Master </td><td>Cabang </td><td>COA Cabang</td></tr><tr><td>8</td><td>COA </td><td>Chart of Account </td><td>Chart of Account</td></tr><tr><td>9</td><td>Pembelian </td><td>LPB Bahan Baku </td><td>Import Data</td></tr><tr><td>10</td><td>Master </td><td>Bahan SparePart </td><td>Konversi Satuan</td></tr><tr><td>11</td><td>Pembelian </td><td>PR</td><td>Tutup / Close PR</td></tr><tr><td>12</td><td>Pembelian </td><td>PO</td><td>Close PO (LPB Sparepart)</td></tr><tr><td>13</td><td>Pembelian </td><td>PR</td><td>Skip PO</td></tr><tr><td>14</td><td>Pembelian </td><td>LPB</td><td>Finalisasi LPB</td></tr><tr><td>15</td><td>Home </td><td>Job List </td><td>Cek Data Minus (Stock Opname)</td></tr><tr><td>16</td><td>Pembelian </td><td>DP - Bahan Baku <br>DP - Spare Part <br>DP - Packing <br>DP - Batu Bara</td><td>Dp > 1x <br>Hari JT <br>Hari UM </td></tr><tr><td>17</td><td>Pembelian </td><td>DP Angkutan Pembelian </td><td>Pindah Periode DP</td></tr><tr><td>18</td><td>Master </td><td>Bahan Baku </td><td>Master Data Khusus (Group Utuh, Avalan)</td></tr><tr><td>19</td><td>Archive </td><td>Revisi Nomor </td><td>Revisi Number</td></tr><tr><td>20</td><td>Limbah </td><td>Limbah</td><td>Kirim Link </td></tr><tr><td>21</td><td>Laporan Accounting </td><td>Penyusutan </td><td>Penyusutan </td></tr><tr><td>22</td><td>Master </td><td>User </td><td>IP Address</td></tr><tr><td>23</td><td>Produksi </td><td>Perbaikan Kartu </td><td>Perbaikan Kartu</td></tr><tr><td>24</td><td>Kas dan Bank </td><td>Bon Gantung </td><td>Request Kembali Tunai </td></tr><tr><td>25</td><td></td><td>PR</td><td>Karyawan dan Pengawas (PR)</td></tr><tr><td>26</td><td></td><td>LPB</td><td>LPB Barang WIP dan Jadi</td></tr></tbody></table>

***

## 1. Kirim Link

**Group:** All Module

**Modul:** Laporan Minus, Laporan Bank Harian, Laporan PR Harian, Laporan Biaya FA Pemakaian, Laporan Biaya FA PP, Laporan Biaya Tahunan FA PP, Laporan Bon Gantung, Laporan Stock Materai, Laporan LPB Harian, Laporan Pengajuan Totalan, Laporan Kartu PR, Laporan Kartu PR Supplier, Laporan Faktur, Laporan Rekap Penerimaan IBS, Laporan Produksi, Laporan Minyak, Laporan Limbah, Laporan Angkutan, Laporan Batu Bara, Laporan Stock Minus

**Fitur:** Kirim Link

**Informasi:**

**1. Mengapa fitur dibuat dan masalah apa yang diselesaikan**

* Fitur ini dibuat agar user bisa membagikan laporan ke direksi lewat email, berupa link ke laporan yang datanya live di program.
* Alasan pengiriman bergantung pada user dan direksi yang dipilih. Tidak ada satu alasan baku.
* Contoh kebutuhan khusus: daftar pada Laporan Pembayaran Approval selalu dikirim ke Pak Putra sesuai request staff.
* Cara yang dipakai user sebelum fitur ini ada: Belum terdokumentasi.

**2. Apa fungsi utama fitur**

* Mengirim link laporan ke direksi yang dipilih melalui email.
* Direksi membuka link, login, lalu melihat laporan yang dibagikan beserta filter yang dipilih pengirim.
* Data yang tampil selalu live (bukan snapshot).
* Pengiriman selalu manual, tidak ada pengiriman otomatis atau terjadwal.

**3. Langkah-langkah penggunaan**

1. User membuka laporan yang memiliki fitur Kirim Link (harus punya akses ke fitur tersebut).
2. User memilih filter (misalnya periode atau cabang).
3. User memilih direksi yang akan menerima link.
4. User mengirim link.
5. Direksi menerima email.
6. Direksi klik link pada email.
7. Direksi diarahkan ke halaman login.
8. Setelah login, direksi diarahkan ke halaman laporan yang dibagikan.

**4. Aturan dan batasan**

* **Pengirim:** user dengan akses ke fitur report. Dapat mengirim kapan saja.
* **Penerima:** user yang emailnya sudah ada di database (ditambahkan saat registrasi). Penerima **wajib login**.
* **Filter ikut tersimpan** pada link yang dikirim.
* **Data selalu live.** Bila link dibuka setelah data direvisi atau periode dikunci, yang tampil tetap data terbaru.
* **Masa berlaku:** tidak ada. Link **tidak bisa dicabut**.
* **Audit:** pengiriman dan pembukaan link **tidak tercatat**.
* **Dua user mengirim link laporan yang sama bersamaan:** direksi terkait menerima 2 email.
* **Laporan terlalu besar** (gagal atau timeout): pengirim mengirim ulang link dengan rentang waktu yang lebih ringan.
* **Print berbeda dengan tampilan layar.** Beberapa elemen disembunyikan agar hasil print lebih rapi.
* **Laporan Pembayaran Approval:** penerima tetap (Pak Putra), tidak bisa diganti.
* **Laporan Stock Minus:** penerima tidak bisa langsung membuat opname dari link.
* **Laporan yang tersedia Kirim Link:** Kas/Bank/PR/LPB Harian, Bon Gantung, Stock Materai, Pengajuan Totalan, Kartu PR (dan Supplier), Faktur, Rekap Penerimaan IBS, Produksi, Minyak, Limbah, Angkutan, Batu Bara, Stock Minus, Biaya FA (Pemakaian, PP, Tahunan), Laporan Minus.
* **Print (bukan link):** Faktur, Stock Materai, Buku Pembantu Stock.

**5. Pengaruh terhadap transaksi atau modul lain**

* Fitur hanya membagikan tampilan laporan, bukan membuat atau mengubah transaksi. Setiap perubahan transaksi langsung terlihat di link karena datanya live.
* Dampak ke modul lain: Belum terdokumentasi.

***

## 2. Request Approval

**Group:** All Module

**Modul:** DP Bahan Baku, PO Packing, PO Batu Bara, Perintah Bayar Bahan Baku, Perintah Bayar Bahan Baku Direksi, Perintah Bayar Sparepart, Perintah Bayar Aktiva, Perintah Bayar Limbah, Perintah Bayar Lain, Perintah Bayar Kas Besar, Perintah Bayar Kas Kecil, Perintah Bayar Kas Operasional, Perintah Bayar Lain Bank, Perintah Bayar Packing, Perintah Bayar Batubara, Perintah Penagihan Packing, Perintah Bayar Minyak, Bon Gantung, Bon Gantung Kas Besar, Bon Gantung Kas Kecil, Bon Materai, Perintah Bayar Angkutan Penjualan, Pengeluaran Limbah, PR Aktiva, DP Aktiva, DP Fish Oil, DP Penjualan

**Fitur:** Request Approval

**Informasi:**

**1. Mengapa fitur dibuat dan masalah apa yang diselesaikan**

* Direksi sering berada di luar kantor, sehingga approval perlu bisa dikirim lewat email.
* Direksi sering punya jadwal khusus untuk approval, sehingga semua form yang butuh approval perlu bisa langsung di-approve sekaligus.
* Alasan lain dan cara approval sebelum fitur ini: Belum terdokumentasi.

**2. Apa fungsi utama fitur**

* Mengirim dokumen berstatus **Pending** ke direksi untuk disetujui.
* Dokumen yang bisa diapprove adalah yang diaktifkan pada menu **Role**. Menurut daftar fitur, contohnya: DP (bahan baku, aktiva, Fish Oil, penjualan), PO (packing, batu bara), semua Perintah Bayar, Perintah Penagihan Packing, Bon Gantung, Bon Materai, Pengeluaran Limbah, PR Aktiva.

**3. Langkah-langkah penggunaan**

1. User yang punya hak membuat form tersebut membuka dokumen berstatus Pending.
2. User memilih direksi sebagai approver. Yang muncul adalah user dengan role approve untuk form tersebut.
3. User mengirim request approval. Bisa lebih dari 1 dokumen sekaligus.
4. Direksi menerima email berisi link.
5. Bila jumlah form lebih dari 10, direksi klik link, login ke Bumi Soft, lalu approve dokumen di aplikasi (lihat _Approval Limit_).

**4. Aturan dan batasan**

* **Yang bisa mengajukan:** semua user yang memiliki hak membuat form tersebut.
* **Yang bisa menerima:** user yang memiliki role approve untuk form tersebut (user direksi).
* **Status yang dipakai:** Pending, Sent, Approved, Rejected. Hanya dokumen **Pending** yang bisa dikirim.
* **Status terkunci** setelah request dikirim sampai direksi menyetujui atau menolak. Karena itu dua approver tidak bisa memutuskan dokumen yang sama bersamaan.
* **Tidak ada antrean.** Namun sistem mengirim email approval otomatis setiap hari dengan tambahan subjek "(Pending)" sebagai pengingat untuk difollow up.
* **Dokumen diedit atau nominal direvisi:** request approval harus dikirim ulang.
* **Dokumen di periode yang sudah dikunci** tidak bisa diajukan.
* **Dokumen yang disetujui lalu dibatalkan atau dihapus** tidak tercatat di Laporan History Delete.

**5. Pengaruh terhadap transaksi atau modul lain**

* Dokumen terkunci selama menunggu keputusan direksi, dan harus diajukan ulang bila diedit.
* Terkait **Locking Period**: dokumen di periode terkunci tidak bisa diajukan.
* Terkait **Approval Limit**: membatasi jumlah form per email.
* Dampak ke proses lanjutan setelah Approved: Belum terdokumentasi.

***

## 3. Approval Limit

**Group:** Archive

**Modul:** Approval Limit

**Fitur:** Approval Limit

**Informasi:**

**1. Mengapa fitur dibuat dan masalah apa yang diselesaikan**

* Membatasi total form yang akan diapprove oleh direksi, maksimal 10 form per email.
* Alasan bisnis rinci: Belum terdokumentasi.

**2. Apa fungsi utama fitur**

* Membatasi total form yang akan diapprove oleh direksi. **Maksimal 10 form per email.**

**3. Langkah-langkah penggunaan**

* Mengubah angka limit: lewat fitur **Approval Limit**.
* Bila form lebih dari 10, ikuti alur berikut:
  1. User menerima email.
  2. User klik link.
  3. User diarahkan login ke Bumi Soft.
  4. User approve dokumen di aplikasi.

**4. Aturan dan batasan**

* Jumlah limit dapat diubah oleh user melalui fitur Approval Limit.
* Bila limit terlampaui: tidak ada notifikasi dan tidak naik ke atasan. Approver cukup memakai alur login di aplikasi.
* Tidak ada batas tanggal (approval date limit) berupa maksimal hari setelah dokumen dibuat.

**5. Pengaruh terhadap transaksi atau modul lain**

* Memengaruhi cara direksi melakukan approval pada **Request Approval**. Tidak ada informasi pengaruh ke transaksi lain.

***

## 4. Archive Database

**Group:** Archive

**Modul:** Archive Database

**Fitur:** Archive Database

**Informasi:**

**1. Mengapa fitur dibuat dan masalah apa yang diselesaikan**

* Untuk mengunci transaksi pada periode tertentu, dengan hasil data yang dapat diekspor dan disimpan pada laptop lain.
* Alasan rinci (audit, pajak, performa): Belum terdokumentasi.

**2. Apa fungsi utama fitur**

* Mengunci transaksi pada periode tertentu. Hasilnya data dapat diekspor dan disimpan pada laptop lain (database archive).
* Saldo akhir periode yang diarchive menjadi saldo awal periode berikutnya.

**3. Langkah-langkah penggunaan**

1. Pihak perusahaan menghubungi Pak Theo untuk melakukan archive database.
2. Pak Theo melakukan archive database.
3. Pak Theo mengirimkan database hasil archive ke perusahaan.
4. Saldo akhir periode yang diarchive menjadi saldo awal periode selanjutnya.

* **Cara membaca data archive:** akses dari laptop yang memiliki database hasil archive.

**4. Aturan dan batasan**

* **Tidak bisa di-restore pada aplikasi yang berjalan.** Data tetap bisa diakses di database archive.
* **Archive tidak bisa dibuka kembali** (locking periode hasil archive tidak bisa dibuka karena datanya sudah dipindahkan).
* **Tidak bisa dijalankan bila masih ada dokumen gantungan.**
* **Estimasi waktu proses 2-3 jam**, tergantung data di bulan tersebut.
* **Bila gagal di tengah proses:** dilakukan rollback.
* **Dua proses bersamaan:** program memeriksa berdasarkan tanggal.
* Semua transaksi pada periode itu terblokir, tanpa pengecualian.
* **Yang menjalankan:** perusahaan menghubungi Pak Theo, dengan langkah-langkah seperti di atas.

**5. Pengaruh terhadap transaksi atau modul lain**

* Transaksi pada periode archive tidak bisa diedit, dihapus, diimport, atau diajukan approval.
* Saldo akhir menjadi saldo awal periode berikutnya.
* Hubungan dengan DP yang belum lunas, bon gantung terbuka, atau stok minus saat archive: Belum terdokumentasi (namun archive ditolak bila ada dokumen gantungan).

***

## 5. Locking Period

**Group:** Archive

**Modul:** Locking Period

**Fitur:** Locking Period

**Informasi:**

**1. Mengapa fitur dibuat dan masalah apa yang diselesaikan**

* Untuk mengunci setiap transaksi agar tidak bisa diedit.
* Dipakai untuk melakukan hitung ulang yang dilakukan Pak Theo setiap malam.

**2. Apa fungsi utama fitur**

* Mengunci transaksi per periode. Tersedia beberapa jenis locking: Periode, IBS, Sparepart, Bahan Baku WIP Jadi, Packing Batubara Minyak, dan Locking View Period (di Create Role).
* Setiap locking **independen** (tidak ada induk dan turunan).
* **Locking** (di Create Role) berfungsi untuk menambahkan. **Locking View** hanya untuk melihat.
* Fungsi tombol "tambah data" pada tiap locking: menambah rentang tanggal baru.

**3. Langkah-langkah penggunaan**

1. Pihak perusahaan menghubungi Pak Theo untuk melakukan locking period.
2. Pak Theo melakukan locking period.

**4. Aturan dan batasan**

* Yang terblokir: **semuanya tanpa terkecuali** (tambah, edit, hapus, dan lainnya).
* **Tidak bisa mengunci bila masih ada dokumen gantungan.**
* Tidak bisa mengubah tanggal transaksi ke periode terkunci. Jurnal otomatis (penyusutan, cut off) juga tidak bisa jatuh di periode terkunci.
* Bila beberapa locking bertabrakan, yang berlaku adalah **Locking Periode**.
* **Yang menjalankan:** perusahaan menghubungi Pak Theo, dengan langkah-langkah seperti di atas.

**5. Pengaruh terhadap transaksi atau modul lain**

* **Request Approval:** dokumen di periode terkunci tidak bisa diajukan.
* **Import Data:** tidak bisa import ke periode terkunci.
* **Aktiva:** penyusutan dan cut off tidak bisa dilakukan di periode terkunci.
* **Stok:** periode yang sudah dilock tidak ikut dihitung ulang.

***

## 6. COA Flow

**Group:** Archive

**Modul:** COA Flow

**Fitur:** COA Flow

**Informasi:**

**1. Mengapa fitur dibuat dan masalah apa yang diselesaikan**

* Dibuat atas kebutuhan tim akuntansi untuk mengatur jurnal otomatis pada setiap fitur.

**2. Apa fungsi utama fitur**

* Setting jurnal otomatis pada setiap fitur (alur jurnal otomatis).
* Di aplikasi Bumi Soft, tampilannya hanya sebagai informasi.

**3. Langkah-langkah penggunaan**

* User tidak mengubah COA Flow di aplikasi. Perubahan harus menghubungi Pak Theo karena harus dimapping ulang secara COA.

**4. Aturan dan batasan**

* Jurnal pada COA Flow **tidak bisa diubah user** (fix).
* Perubahan oleh Pak Theo berlaku untuk **transaksi baru saja**.
* Bila dua perubahan bersamaan: yang terakhir yang diterapkan.

**5. Pengaruh terhadap transaksi atau modul lain**

* Menentukan akun jurnal otomatis pada semua fitur transaksi. Transaksi yang sudah ada tidak berubah.
* Dampak ke Buku Besar saat flow diubah: Belum terdokumentasi.

***

## 7. COA Cabang

**Group:** Master

**Modul:** Cabang

**Fitur:** COA Cabang

**Informasi:**

**1. Mengapa fitur dibuat dan masalah apa yang diselesaikan**

* Belum terdokumentasi.

**2. Apa fungsi utama fitur**

* Hanya sebagai informasi. Datanya tidak digunakan.

**3. Langkah-langkah penggunaan**

* Tidak ada, karena fitur tidak digunakan.

**4. Aturan dan batasan**

* Belum terdokumentasi.

**5. Pengaruh terhadap transaksi atau modul lain**

* Tidak ada, karena fitur tidak digunakan.

***

## 8. Chart of Account

**Group:** COA

**Modul:** Chart of Account

**Fitur:** Chart of Account

**Informasi:**

**1. Mengapa fitur dibuat dan masalah apa yang diselesaikan**

* Untuk mencatat master chart of account.

**2. Apa fungsi utama fitur**

* Mencatat setiap master COA. Laporan terkait: Buku Besar dan Buku Besar Faktur.
* Beda keduanya: kolom keterangan pada **Buku Besar Faktur** lebih detail, sampai ke list produk yang dibeli.

**3. Langkah-langkah penggunaan**

* Belum terdokumentasi.

**4. Aturan dan batasan**

* Saat ini semua data COA bisa diedit user, termasuk yang sudah punya transaksi. Belum pernah ada kejadian COA diedit setelah ada transaksi.
* Laporan Buku Besar **timeout** bila mutasi terlalu besar.

**5. Pengaruh terhadap transaksi atau modul lain**

* Menjadi dasar akun pada **COA Flow** dan laporan Buku Besar. Dampak edit COA terhadap transaksi lama: Belum terdokumentasi.

***

## 9. Import Data

**Group:** Pembelian

**Modul:** LPB Bahan Baku

**Fitur:** Import Data

**Informasi:**

**1. Mengapa fitur dibuat dan masalah apa yang diselesaikan**

* Format file yang diimport ditentukan oleh pihak pembelian.
* Alasan dibuat dan cara input sebelum fitur ini: Belum terdokumentasi.

**2. Apa fungsi utama fitur**

* Import tersedia pada: **Timbangan Depan dan Belakang** (LPB Bahan Baku), **Hasil Lab** (convert all excel), dan **Import Rekening Koran** (Bukti Bank).

**3. Langkah-langkah penggunaan**

1. Pastikan dokumen yang akan diimport mengikuti format dari divisi pembelian.
2. Lakukan import.
3. Pencocokan data antara Excel dan sistem memakai data yang diinput.

**4. Aturan dan batasan**

* **Maksimal 85 baris** per import.
* Import yang tidak sesuai standar dokumen pembelian akan gagal.
* **Baris yang gagal:** kolomnya dikosongkan dan user harus mengisi manual serta memastikan ulang.
* **Dua user mengimpor bersamaan:** ditolak.
* **Tidak ada pencegahan import ganda** dan **tidak bisa di-undo**.
* **Tidak bisa import ke periode terkunci.**
* Hak import mengikuti role penambahan LPB.

**5. Pengaruh terhadap transaksi atau modul lain**

* Hasil import langsung tercatat di **list LPB**.
* Terkait **Locking Period**: import ke periode terkunci tidak bisa.

***

## 10. Konversi Satuan

**Group:** Master

**Modul:** Bahan SparePart

**Fitur:** Konversi Satuan

**Informasi:**

**1. Mengapa fitur dibuat dan masalah apa yang diselesaikan**

* Atas request pihak pembelian sparepart, untuk mengonversi satuan pembelian ke satuan kartu stock.
* Hanya tersedia di Create Sparepart (bukan bahan baku atau packing) karena request berasal dari pembelian sparepart.

**2. Apa fungsi utama fitur**

* Mengonversi satuan sparepart, misalnya dari box ke pcs.

**3. Langkah-langkah penggunaan**

1. Klik **add** pada bahan sparepart.
2. Tambahkan **converter**.

**4. Aturan dan batasan**

* Yang boleh menambah konversi: semua role yang punya hak penambahan sparepart.
* Dua user mengubah bersamaan: yang terakhir yang diterapkan.

**5. Pengaruh terhadap transaksi atau modul lain**

* **Laporan selalu memakai satuan utama.**
* Pengaruh ke PO, LPB, dan stok: Belum terdokumentasi.

***

## 11. Tutup / Close PR

**Group:** Pembelian

**Modul:** PR

**Fitur:** Tutup / Close PR

**Informasi:**

**1. Mengapa fitur dibuat dan masalah apa yang diselesaikan**

* Diminta pihak pembelian dengan role masing-masing. Fungsinya mematikan gantungan dokumen.

**2. Apa fungsi utama fitur**

* Menutup PR atau PO apabila tidak diperlukan.

**3. Langkah-langkah penggunaan**

* Dilakukan manual oleh user sesuai keputusannya pada dokumen terkait.

**4. Aturan dan batasan**

* Yang boleh menutup: semua user yang punya role untuk mengedit form bersangkutan.
* Tidak ada close massal.
* **Tidak bisa dibuka kembali.**
* Dua user menutup bersamaan: semua diterapkan.

**5. Pengaruh terhadap transaksi atau modul lain**

* Hanya mematikan gantungan agar proses selanjutnya bisa berjalan. **Tidak ada jurnal** yang dihasilkan atau menggantung.

## 12. Close PO (LPB Sparepart)

**Group:** Pembelian

**Modul:** PO

**Fitur:** Close PO (LPB Sparepart)

**Informasi:**

**1. Mengapa fitur dibuat dan masalah apa yang diselesaikan**

* Diminta pihak pembelian dengan role masing-masing. Fungsinya mematikan gantungan PO.

**2. Apa fungsi utama fitur**

* Menutup PO (pada LPB Sparepart).

**3. Langkah-langkah penggunaan**

* Manual oleh user sesuai keputusannya.

**4. Aturan dan batasan**

* Sama dengan Close PR: hak sesuai role edit form, tidak ada close massal, tidak bisa dibuka kembali.

**5. Pengaruh terhadap transaksi atau modul lain**

* Bila PO di-close, **LPB yang sudah ada tetap harus dilanjutkan.** Tidak ada jurnal yang menggantung.

## 13. Skip PO

**Group:** Pembelian

**Modul:** PR

**Fitur:** Skip PO

**Informasi:**

**1. Mengapa fitur dibuat dan masalah apa yang diselesaikan**

* Request dari staff pembelian, untuk proses pembelian yang tidak memerlukan PO.

**2. Apa fungsi utama fitur**

* Melewati proses PO apabila pembelian tidak memerlukan PO.

**3. Langkah-langkah penggunaan**

* Belum terdokumentasi.

**4. Aturan dan batasan**

* Yang boleh memakai: user dengan role pembuatan PO dan PR.
* **Tidak ada approval** pada Skip PO.
* Dua user membuat LPB dari PR/PO yang sama bersamaan: semua akan terbuat.

**5. Pengaruh terhadap transaksi atau modul lain**

* PR bisa langsung ke LPB tanpa PO. Dampak lain: Belum terdokumentasi.

***

## 14. Finalisasi LPB

**Group:** Pembelian

**Modul:** LPB

**Fitur:** Finalisasi LPB

**Informasi:**

**1. Mengapa fitur dibuat dan masalah apa yang diselesaikan**

* Diminta pihak pembelian dengan role masing-masing. Alasan rinci: Belum terdokumentasi.

**2. Apa fungsi utama fitur**

* Memastikan LPB bisa ditarik ke proses selanjutnya. Berlaku antara lain untuk LPB Batu Bara.

**3. Langkah-langkah penggunaan**

* Dilakukan manual oleh user sesuai keputusannya.

**4. Aturan dan batasan**

* Yang boleh memfinalisasi: semua user yang punya role untuk mengedit form bersangkutan.
* Dua user memfinalisasi bersamaan: semua diterapkan.
* **Tidak bisa dibuka kembali.**

**5. Pengaruh terhadap transaksi atau modul lain**

* **Finalisasi adalah syarat LPB untuk maju ke faktur beli.**
* Tidak ada jurnal yang menggantung.

***

## 15. Cek Data Minus (Stock Opname)

**Group:** Home

**Modul:** Job List

**Fitur:** Cek Data Minus (Stock Opname)

**Informasi:**

**1. Mengapa fitur dibuat dan masalah apa yang diselesaikan**

* Cek stock minus dibuat untuk pihak pembelian. Buku Pembantu Stock dan Segment 1-5 dibuat untuk pihak akuntansi.

**2. Apa fungsi utama fitur**

* Menampilkan **notifikasi** stock minus untuk **semua bahan**. Cek minus hanya notifikasi, tidak ada tombol menuju halaman opname.
* Segment 1-5 pada Laporan Buku Pembantu Stock hanyalah pembagian data karena mutasinya besar. Bila diproses 1 segment, akan menyebabkan bottleneck untuk user lain.
* **Reset Data** hanya me-reset laporannya.

**3. Langkah-langkah penggunaan**

* **Mengetahui stock minus:** lihat pada dashboard Bumi Soft.
* **Membenarkan stock minus:** informasikan ke Pak Theo untuk menghitung ulang stock.
* **Stock opname:** dilakukan oleh user yang memiliki role stock opname untuk bahan bersangkutan.

**4. Aturan dan batasan**

* Opname dan hitung ulang tercatat di audit log.
* Hitung ulang berjalan **setiap tengah malam**.
* **Periode yang sudah dilock tidak dihitung ulang.**
* Dua user membuat opname untuk item yang sama bersamaan: keduanya diproses.
* Pada Laporan Buku Pembantu Stock, transaksi tanpa subledger tampil global saja. Permintaan akun dengan subledger harus melalui Pak Theo.
* Transaksi yang tidak melalui faktur masuk ke buku pembantu lain.

**5. Pengaruh terhadap transaksi atau modul lain**

* **Locking Period:** periode terkunci tidak ikut dihitung ulang.
* **Kirim Link:** Laporan Stock Minus bisa dikirim ke direksi, tetapi penerima tidak bisa langsung membuat opname.
* Pengaruh opname ke jurnal otomatis: Belum terdokumentasi.

***

## 16. Filter DP > 1, Hari JT, Hari UM

**Group:** Pembelian

**Modul:** DP - Bahan Baku, DP - Spare Part, DP - Packing, DP - Batu Bara

**Fitur:** Filter DP > 1, Hari JT, Hari UM

**Informasi:**

**1. Mengapa fitur dibuat dan masalah apa yang diselesaikan**

* Detail masing-masing DP (termasuk field Hari JT dan Hari UM) tergantung request dari staff pembelian bersangkutan.

**2. Apa fungsi utama fitur**

* Filter **DP > 1**, **Hari JT**, dan **Hari UM** hanya berfungsi sebagai **filter**.

**3. Langkah-langkah penggunaan**

* Belum terdokumentasi.

**4. Aturan dan batasan**

* Yang menyetujui DP: user direksi yang memiliki role approve DP.
* Dua user membuat DP untuk PO yang sama bersamaan: keduanya terbuat.
* Pilihan "DP dari tanggal s/d tanggal akhir" adalah inputan atas request staff pembelian.
* Pada Laporan Kartu PR, checklist DP/FULL: yang tampil hanya PR dengan DP.

**5. Pengaruh terhadap transaksi atau modul lain**

* DP dikaitkan ke **Perintah Bayar**.
* Terhubung dengan **Request Approval** (DP bahan baku, aktiva, Fish Oil, penjualan) dan **Pindah Periode DP**.

## 17. Pindah Periode DP

**Group:** Pembelian

**Modul:** DP Angkutan Pembelian

**Fitur:** Pindah Periode DP

**Informasi:**

**1. Mengapa fitur dibuat dan masalah apa yang diselesaikan**

* Belum terdokumentasi.

**2. Apa fungsi utama fitur**

* Memindahkan sisa DP ke periode selanjutnya agar bisa dipakai dan ditarik pada PP lainnya.

**3. Langkah-langkah penggunaan**

* Belum terdokumentasi.

**4. Aturan dan batasan**

* Belum terdokumentasi.

**5. Pengaruh terhadap transaksi atau modul lain**

* Sisa DP bisa dipakai di periode berikutnya dan ditarik pada PP lainnya.

***

## 18. Master Data Khusus (Group Utuh, Avalan, Avalan Tuna, Avalan Udang)

**Group:** Master

**Modul:** Bahan Baku

**Fitur:** Master Data Khusus (Group Utuh, Avalan, Avalan Tuna, Avalan Udang)

**Informasi:**

**1. Mengapa fitur dibuat dan masalah apa yang diselesaikan**

* Request dari staff produksi.

**2. Apa fungsi utama fitur**

* Hanya berfungsi sebagai **master data** (pada Create Bahan Baku).

**3. Langkah-langkah penggunaan**

* Belum terdokumentasi.

**4. Aturan dan batasan**

* Yang boleh menambah atau mengubah: user di staff produksi.
* Bahan baku dengan kode yang sama **ditolak**.

**5. Pengaruh terhadap transaksi atau modul lain**

* Tidak memengaruhi proses lain (hanya master data).

***

## 19. Revisi Number

**Group:** Archive

**Modul:** Revisi Nomor

**Fitur:** Revisi Number

**Informasi:**

**1. Mengapa fitur dibuat dan masalah apa yang diselesaikan**

* Belum terdokumentasi.

**2. Apa fungsi utama fitur**

* Hanya memberi **penanda "Revisi"**. Fitur ini tidak dipakai.

**3. Langkah-langkah penggunaan**

* Tidak ada, karena tidak dipakai.

**4. Aturan dan batasan**

* Belum terdokumentasi.

**5. Pengaruh terhadap transaksi atau modul lain**

* Tidak ada.

***

## 20. Pengeluaran Limbah

**Group:** Limbah

**Modul:** Limbah

**Fitur:** Pengeluaran Limbah

**Informasi:**

**1. Mengapa fitur dibuat dan masalah apa yang diselesaikan**

* Request dari staff produksi.

**2. Apa fungsi utama fitur**

* Hanya berfungsi sebagai **pencatatan** limbah.

**3. Langkah-langkah penggunaan**

* Belum terdokumentasi.

**4. Aturan dan batasan**

* Yang boleh mengeluarkan limbah: user dengan role bersangkutan. Tercatat di audit log.
* Dua user mengeluarkan limbah dari stok yang sama bersamaan: keduanya terbuat.

**5. Pengaruh terhadap transaksi atau modul lain**

* Hanya pencatatan, tanpa kaitan dengan Laporan Limbah.
* **Perintah Bayar Limbah** berkaitan dengan user kasir yang membuat kasbon.
* Pengeluaran Limbah dapat diajukan melalui Request Approval.

***

## 21. Laporan Penyusutan dan Cut Off Aktiva

**Group:** Laporan Accounting

**Modul:** Penyusutan

**Fitur:** Laporan Penyusutan dan Cut Off Aktiva

**Informasi:**

**1. Mengapa fitur dibuat dan masalah apa yang diselesaikan**

* Request dari staff akuntansi (laporan Biaya FA, penyusutan, dan alokasi).

**2. Apa fungsi utama fitur**

* Membuat laporan penyusutan aktiva.
* **Cut Off Aktiva** (juga di Laporan Aktiva): memotong penyusutan dan nilai buku.

**3. Langkah-langkah penggunaan**

* Laporan penyusutan dibuat oleh user yang memiliki role pembuatan penyusutan.

**4. Aturan dan batasan**

* Hanya boleh **1 penyusutan dalam 1 bulan**. Pembuatan bersamaan untuk periode yang sama tidak bisa.
* Pembuatan penyusutan tercatat di audit log.
* Cut off tidak bisa diulang atau dibatalkan, dan tidak bisa di periode terkunci.
* Laporan Tahunan Biaya FA loading sangat lama (kendala yang diketahui).

**5. Pengaruh terhadap transaksi atau modul lain**

* Dipengaruhi **Locking Period** (penyusutan dan cut off tidak bisa di periode terkunci).
* Laporan Biaya FA (Pemakaian, PP, Tahunan) bisa dikirim lewat **Kirim Link**.

***

## 22. IP Address

**Group:** Master

**Modul:** User

**Fitur:** IP Address

**Informasi:**

**1. Mengapa fitur dibuat dan masalah apa yang diselesaikan**

* User perlu meminta approval untuk bisa mengakses Bumi Soft bila memakai IP yang tidak terdaftar. Alasan rinci: Belum terdokumentasi.

**2. Apa fungsi utama fitur**

* Memberi akses approval IP address kepada user tertentu.

**3. Langkah-langkah penggunaan**

1. Buka detail **master user** (fitur ada di master user dan approval user).
2. Klik tombol **"Give Access to approve IP Address"**.
3. User tersebut akan menerima email setiap ada permintaan IP address baru.

**4. Aturan dan batasan**

* Approval IP per lokasi: Pak Edwin untuk Bumi Soft Tegal. Pak Gunawan untuk Bumi Soft Moker dan Pati.

**5. Pengaruh terhadap transaksi atau modul lain**

* Menentukan apakah user dapat mengakses Bumi Soft dari IP baru.

***

## 23. Perbaikan Kartu

**Group:** Produksi

**Modul:** Perbaikan Kartu

**Fitur:** Perbaikan Kartu

**Informasi:**

**1. Mengapa fitur dibuat dan masalah apa yang diselesaikan**

* Untuk memperbaiki ketidakcocokan pemasukan dan pengeluaran bahan.

**2. Apa fungsi utama fitur**

* Memperbaiki kartu stok yang tidak cocok.

**3. Langkah-langkah penggunaan**

* Tidak dipakai user.

**4. Aturan dan batasan**

* **Fitur tidak dipakai.** Kartu dengan mutasi ribuan membuat proses timeout dan tidak bisa diproses, sehingga diputuskan perbaikan dilakukan oleh pihak developer.

**5. Pengaruh terhadap transaksi atau modul lain**

* Tidak ada, karena fitur tidak dipakai.

***

## 24. Bon Gantung dan Tanggal Kasbon

**Group:** Kas dan Bank

**Modul:** Bon Gantung

**Fitur:** Bon Gantung dan Tanggal Kasbon

**Informasi:**

**1. Mengapa fitur dibuat dan masalah apa yang diselesaikan**

* Request dari staff kasir. Terdapat tiga jenis bon gantung: reguler, kas besar, dan kas kecil.
* **Aturan tanggal kasbon** dibuat untuk mencegah mutasi aneh akibat salah input tanggal. Pernah terjadi faktur beli tanggal 18 November dengan perintah bayar tanggal 17 November, dan tanggal kasbon biasanya mirip perintah bayar (17), sehingga mutasinya aneh.

**2. Apa fungsi utama fitur**

* Mencatat bon gantung dan kembali tunai. Laporan terkait: Laporan Bon Gantung dan Laporan Stock Materai (Bon Materai).

**3. Langkah-langkah penggunaan**

* Belum terdokumentasi.

**4. Aturan dan batasan**

* Yang boleh membuat: user dengan role bon gantung. Tercatat di audit log.
* Dua user menyelesaikan bon yang sama bersamaan: yang terakhir yang diterapkan.
* **Tanggal kasbon tidak boleh lebih awal dari tanggal perintah bayar.**

**5. Pengaruh terhadap transaksi atau modul lain**

* Terkait **Perintah Bayar** (tanggal kasbon). Bon Gantung dan Bon Materai dapat diajukan melalui **Request Approval**. Laporan Bon Gantung dan Stock Materai bisa dikirim lewat **Kirim Link**.

***

## 25. Karyawan dan Pengawas (PR)

**Group:** -

**Modul:** PR

**Fitur:** Karyawan dan Pengawas (PR)

**Informasi:**

**1. Mengapa fitur dibuat dan masalah apa yang diselesaikan**

* Request dari staff pembelian untuk inputan.

**2. Apa fungsi utama fitur**

* Hanya sebagai **informasi** pada PR.

**3. Langkah-langkah penggunaan**

* Belum terdokumentasi.

**4. Aturan dan batasan**

* Dipakai oleh user dengan role pembuatan PR.

**5. Pengaruh terhadap transaksi atau modul lain**

* Tidak memengaruhi approval atau laporan.

## 26. LPB Barang WIP dan Jadi

**Group:** -

**Modul:** LPB

**Fitur:** LPB Barang WIP dan Jadi

**Informasi:**

**1. Mengapa fitur dibuat dan masalah apa yang diselesaikan**

* Request dari staff pembelian untuk inputan.

**2. Apa fungsi utama fitur**

* Menambahkan kartu stock WIP dan Jadi dengan HPP sesuai harga beli.

**3. Langkah-langkah penggunaan**

* Belum terdokumentasi.

**4. Aturan dan batasan**

* Dua user membuat LPB dari PR/PO yang sama bersamaan: semua akan terbuat.

**5. Pengaruh terhadap transaksi atau modul lain**

* Menambah kartu stock WIP dan Jadi.

***

## Catatan Review

### A. Hal yang sudah dikonfirmasi

Semua perbedaan antar sumber sebelumnya sudah dikonfirmasi dan isinya diperbarui di dokumen ini: pelaksana Archive dan Locking (perusahaan menghubungi Pak Theo), fungsi Archive, pengirim Kirim Link, fungsi Approval Limit, COA Cabang, dan fungsi Locking Period.

### B. Informasi yang belum ada jawabannya

Belum ada jawaban pada dokumen pertanyaan untuk: cara user bekerja sebelum fitur dibuat (hampir semua fitur), langkah penggunaan Skip PO, DP, Pindah Periode DP, Master Data Khusus, Bon Gantung; Rate (PO); Konversi LPB; Export Faktur; Laporan History Delete; Laporan FA (arti FA, PP, KPP, alokasi); dan daftar bug (Locking Periode, Cek Data Minus saat buat opname, Ongkos Angkut Penjualan Tentatif, Laporan Tahunan Biaya FA).

### C. Perubahan dari versi GitHub sebelumnya

* Daftar fitur Kirim Link yang tertulis dua kali sudah digabung menjadi satu.
* Setiap fitur kini memakai format Modul, Fitur, dan 5 informasi yang sama.
* Isi FAQ (IP Address, tanggal kasbon, import, buku pembantu) digabung ke fitur terkait.
