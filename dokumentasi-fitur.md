# Dokumentasi Fitur

1. **Kirim Link**
   1. **Siapa yang bisa mengirim link**
      1. User yang memiliki akses pada fitur report, bisa mengirimkan link pada direksi
   2. **Apa penanda user yang bisa menerima email**
      1. user yang pada saat registrasi ditambahkan emailnya
   3. **Apakah data yang dilihat user bisa berubah**
      1. iya, karna data yang dikirimkan dalam bentuk live
   4. **Bagaimana alur fitur kirim link**
      1. User memiliki akses pada fitur utama
      2. User memilih filter
      3. User memilih direksi yang akan menerima link
      4. User mengirimkan link
      5. Direksi menerima email
      6. Direksi klik link pada email yang diterima
      7. Direksi diarahkan ke halaman login
      8. Direksi diarahkan ke halaman report yang dishare
   5. **Apakah link Punya masa berlaku**
      1. Tidak Ada
   6. **Fitur Kirim Link ini ada dibagian mana saja**
      1. Kas/Bank/PR/LPB Harian, Bon Gantung, Stock Materai, Pengajuan Totalan, Kartu PR (dan Supplier), Faktur, Rekap Penerimaan IBS, Produksi, Minyak, Limbah, Angkutan, Batu Bara, Stock Minus, Biaya FA (Pemakaian, PP, Tahunan), Laporan Minus. Print: Faktur, Stock Materai, Buku Pembantu Stock.Kas/Bank/PR/LPB Harian, Bon Gantung, Stock Materai, Pengajuan Totalan, Kartu PR (dan Supplier), Faktur, Rekap Penerimaan IBS, Produksi, Minyak, Limbah, Angkutan, Batu Bara, Stock Minus, Biaya FA (Pemakaian, PP, Tahunan), Laporan Minus. Print: Faktur, Stock Materai, Buku Pembantu Stock.
2. **Approval (Request Approval, Approval limit)**
   1. **Request Approval**
      1. **Apa Background dibuatnya fitur request app**
         1. karna direksi sering diluar kantor, sehingga untuk mempermudah proses approval bisa dikirimkan menggunakan fitur request approval
         2. Seringkali direksi memiliki jadwal khusus untuk approval, sehingga perlu langsung approve semua form yang perlu approval.
      2. **Siapa yang bisa akses fitur approval**
         1. User yang memiliki akses pada form yang
      3. **Status Dokumen Apa Saja yang bisa dikirimkan untuk approval**
         1. Pending
      4. **Apakah penanda user yang bisa menerima approval**
         1. Semua user yang memiliki fitur approval
      5. **Siapa yang bisa menerima approval**
         1. User yang memiliki approval
   2. **Approval Limit**
      1. **Apa fungsi approval limit pada form**
         1. untuk membatasi jumlah limit form yang akan diapprove. Maksimal form yang bisa dikirimkan ke email itu 10. jika lebih dari 10 maka user harus mengikuti flow dibawah ini:
            1. User menerima email
            2. User klik link
            3. User diarahkan untuk login pada bumi soft
            4. User bisa approve dokumen pada app
      2. **Apa Jumlah Limit approval bisa diganti oleh user**
         1. Iya melalui fitur approval limit
3. **Archive**
   1. **Archive Database**
      1. **Apa fungsi dari archive database**
         1. Untuk mengunci semua transaksi pada periode tertentu.
      2. **Bagaimana cara menggunakan archive database**
         1. Pihak perusahaan menghubungi pak theo untuk melakukan archive database
         2. Pak theo melakukan archive database
         3. Mengirimkan database hasil archive pada perusahaan
         4. Saldo akhir periode yang diarchive akan menjadi saldo awal untuk periode selanjutnya
      3. **Bagaimana cara membaca data yang diarchive**
         1. Akses pada laptop yang memiliki database hasil archive&#x20;
   2. **Locking period**
      1. **Apa fungsi dari Locking Period**
         1. Untuk mengunci setiap transaksi agar tidak bisa diedit
      2. **Bagaimana cara menggunakan Locking Period**
         1. Pihak perusahaan menghubungi pak theo untuk melakukan locking period
         2. Pak theo melakukan locking period
4. **COA FLOW**
   1. **Apa fungsi dari COA FLOW**
      1. untuk setting jurnal otomatis pada setiap fitur
      2. Fungsi pada aplikasi bumi-soft sebagai informasi saja
   2. **Apakah jurnal pada COA FLOW bisa dirubah**
      1. Tidak, Jika ingin melakukan perubahan harus contact pak theo karna harus dimappingkan secara coa
5. **COA CABANG**
   1. **Apa fungsi COA Cabang**
      1. Fitur COA Cabang tidak digunakan sehingga tampilan pada app fungsinya hanya untuk informasi saja
6. **Chart Of Account**
   1. **Apa fungsi dari fitur chart of account**
      1. Untuk mencatat setiap master chart of account
   2. **Apa saja yang bisa diedit ketika master account sudah memiliki transaksi**
      1. Untuk saat ini bisa diedit semua data chart of account dari user
      2. Dan belum ada kejadian coa diedit setelah terjadinya transaksi
7. **Import Data**
   1. **Fitur Import terdapat pada menu apa saja**
      1. Timbangan Depan dan Belakang (LPB Bahan Baku), Hasil Lab (convert all excel), Import Rekening Koran (Bukti Bank).
   2. **Bagaimana cara melakukan proses import**
      1. Pastikan setiap dokumen yang akan diimport mengikuti format dari divisi pembelian
      2. kemudian lakukan import
      3. untuk mencocokan data antara excel dan sistem menggunakan data yang diinput
   3. **Berapa banyak baris yang bisa diimport**
      1. 85 Baris
   4. **Bila sebagian baris gagal dalam proses import, maka apakah hasilnya akan**
      1. Kolomnya akan kosong dan user perlu isi manual
8. **Konversi Satuan**
   1. **Apa fungsi dari konversi satuan**
      1. Untuk mengkonversi satuan sparepart dari box ke pcs
   2. **Bagaimana cara menambahkan konversi satuan**
      1. klik add pada bahan sparepart
      2. tambahkan converter
9. **Penutupan**
   1. **Tutup / close PR**
      1. Digunakan untuk menutup pr / po apabila tidak diperlukan
   2. **Close PO (LPB Sparepart)**
      1. Digunakan untuk menutup PO
   3. **Skip PO**
      1. Digunakan untuk skip po apabila ada proses pembelian tidak memerlukan po
10. **Cek Data Minus (Stock Opname)**
    1. **Bagaimana cara mengetahui stock minus**
       1. Stock minus akan tampil pada dashboard bumisoft
    2. **Bagaimana cara membenarkan stock minus**
       1. Info kepada pak theo untuk melakukan hitung ulang stock
    3. **Siapa yang bisa melakukan stock opname**
       1. orang yang memiliki role untuk melakukan opname
    4. **Apa fungsi untuk Segment pada laporan stock**
       1. Segment 1-5 hanyalah pembagian data karena besarnya mutasinya. Jika diproses dalam 1 segment, akan menyebabkan bottleneck untuk user lain
11. **Uang Muka**
    1. **Apa fungsi filter DP >1, Hari JT, dan Hari UM**
       1. Hanya berfungsi sebagai filter
12. **Master Data Khusus**
    1. **Apa fungsi group utuh, Avalan, Avalan Tuna, Avalan Udang**
       1. Hanya berfungsi sebagai master data
13. **Revisi Number**
    1. **Apa fungsi dari revisi number**
       1. Fiturnya tidak dipakai
       2. Fiturnya hanya digunakan untuk memberikan penanda - Revisi
14. **Limbah**
    1. **Apa fungsi dari modul limbah**
       1. Hanya berfungsi sebagai pencatatan saja
15. **Aktiva**
    1. **Siapa yang bisa membuat laporan penyusutan aktiva**
       1. Orang yang memiliki role untuk melakukan penysutan
16. **IP Address**
    1. **Dimana letak fitur untuk memberikan aksess approval ip address**
       1. Terdapat pada master user dan approval user
    2. **Bagaimana cara memberikan akses approval ip**
       1. Akses pada detail master user
       2. Klik tombol "Give Access to approve IP Address"
       3. Maka user akan menerima email tiap kali ada permintaan IP address baru
17. **Perbaikan Kartu**&#x20;
    1. **Apa Fungsi dari Perbaikan Kartu**&#x20;
       1. Untuk memperbaiki ketika ada ketidakcocokan pemasukan dan pengeluaran bahan
       2. Fitur ini tidak dipakai oleh user karna ada kendala ada nomer kartu yg mutasinya sudah ribuan. itu buat timeout dan g bisa diproses. jadinya diputuskan untuk tidak memakai fitur tersebut dan lebih baik diproses dari pihak develope
18. **Pindah Periode Dp**&#x20;
    1. **Apa fungsi dari fitur pindah periode DP**&#x20;
       1. Untuk memindahkan sisa dp agar bisa dipakai pada periode selanjutnya dan bisa ditarik pada pp lainnya&#x20;
19. **Finalisasi LPB**&#x20;
    1. **Apa fungsi dari finalisasi LPB**&#x20;
       1. Untuk memastikan bahwa LPB bisa ditarik ke proses selanjutnya&#x20;

