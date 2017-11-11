## 3. HASIL DAN PEMBAHASAN

### 3.1 Kebutuhan Software dan Hardware

Adapun alat bantu software dan hardware dalam melakukan analisis dan perancangan aadalah sebagai berikut:

#### 3.1.1 Software

* Ubuntu 17.04
* Typora (Markdown)
* Gliffy Diagram

#### 3.1.2 Hardware
Laptop dengan spesifikasi sebagai berikut:

* Intel Celeron N2830 Speed 2.16 Ghz Turbo Boost 2.14 Ghz
* Memori DDR3 2GB
* Hard disk 500GB

### 3.2 Analisis Permasalahan
Permasalahan yang terjadi dalam masyarakat saat ini adalah sebagai berikut:

 1. Kurang efektif dalam hal waktu pada saat ingin melakukan konsultasi pasien harus bertemu dengan dokter dirumah sakit tanpa mengetahui apakah dokter tersebut hadir atau tidak
 2. Kurangnya informasi yang diterima oeh masyarakat tentang jumlah ruang rawat inap sehingga susah melarikan orang yang sedang sakit
 3. Kurangnya informasi tentang obat yang dikonsumsi oleh pasien

### 3.3 Solusi
Solusi yang kami tawarkan adalah pembuatan sebuah sistem informasi manajemen yang mencakup;

 1. Konten Konsultasi antara pasien dan dokter
 2. Konten jumlah ruang rawat inap yang tersedia di rumah sakit
 3. Konten obat yag memberikan info tentang obat yang terdapat di rumah sakit beserta harganya

### 3.4 Perancangan Aplikasi
"Aplikasi dan Perancangan Sistem Informasi Manajemen Rumah Sakit Provinsi Banten Berbasis Web" adalah sebuah aplikasi yang memberikan informasi tentang segala kegiatan pelayanan klinis maupun administratif rumah sakit yang terdapat di Banten. masyarakat dapat mengakses aplikasi ini dengan cara membuka aplikasi dari web. Semua informasi dapat di input oleh pihak rumah sakit, admin dan apoteker yang nanti akan tersimpan semua data kedalam pusat database.

### 3.5 Perancangan Database
pada database yang digunakan oleh single user atau hanya beberapa user saja, perancangan database tidak sulit. tetapi jika ukuran database yang sedang atau besar ( 25 - ratusan user yang berisikan jutaan bytes informasi dan melibatkan ratusan query dan program program aplikasi) perancangan database menjadi sangat komplek. Oleh karena itu para pemakai mengharapkan penggunaan database yang sedemikian rupa sehingga sistem harus dapat memenuhi kebutuhan-kebutuhan seluruh user tersebut.

#### 3.5.1 Tujuan perancangan database:
* Untuk memenuhi informasi yang diberisikan kebutuhan-kebutuhan user secara khusus dan aplikasi-aplikasinya.
* Memudahkan pengertian struktur informasi
* Mendukung kebutuhan-kebutuhan pemrosesan dan beberapa obyek penampilan (*response time, processing time dan storage space*)

#### 3.5.2 Proses Perancangan Database
proses perancangan database terdiri dari 6 tahap:
* Tahap 1, Pengumpulan data dan analisis
* Tahap 2, Perancangan database secara konseptual
* tahap 3, Pemilihan DBMS
* Tahap 4, Perancangan Database secara logika (*data model mapping*)
* Tahap 5, Perancangan database secara fisik
* Tahap 6, Implementasi sistem database

semakin banyak permintaan kepada aplikasi dapat mempengaruhi data yg terdapat di database. Contoh relasi permintaan aplikasi dengan status dan log
[![Rancangan Database](http://img.bangunbanten.com/rumah-sakit/rancangan-database.jpg)](http://img.bangunbanten.com/rumah-sakit/rancangan-database.jpg)

### 3.6 Perancangan Sistem
Permodelan rancangan sistem yang dgunakan adalah UML (Unified Modeling Language). Menurut Whitten dan Bentley (2007, p.381), Unified Modeling Language adalah kumpulan rancangan diagram untuk membangun sebuah sistem atau aplikasi yang dimana setiap diagram menyediakan sistem informasi kepada tim pengembang dengan berbagai sudut pandang yang berbeda-beda. UML yang kami gunakan terdiri dari use case diagram, activity diagram, sequence diagram, state chart diagram, class diagram, technology diagram dan deployment diagram.

#### 3.6.1 Super Admin

* **Use Case Diagram Super Admin**

[![Use Case Diagram Admin](http://img.bangunbanten.com/new/use-case/20171102_use-case-super-admin.png)](http://img.bangunbanten.com/new/use-case/20171102_use-case-super-admin.png)

* **Activity Diagram Super Admin**
* Super Admin Login

[![Admin Login](http://img.bangunbanten.com/new/activity-diagram/super-admin/20171102_activity-diagram-login-super-admin.png)](http://img.bangunbanten.com/new/activity-diagram/super-admin/20171102_activity-diagram-login-super-admin.png)

* Super Admin Input Admin RS

[![Admin Login](http://img.bangunbanten.com/new/activity-diagram/super-admin/20171102_activity-diagram-super-admin-input-admin.png)](http://img.bangunbanten.com/new/activity-diagram/super-admin/20171102_activity-diagram-super-admin-input-admin.png)

* **Sequence Diagram Super Admin**

[![Admin Login](http://img.bangunbanten.com/new/sequence-diagram/20171107_sequence-diagram-super-admin.png)](http://img.bangunbanten.com/new/sequence-diagram/20171107_sequence-diagram-super-admin.png)

* **State Chart Diagram Super Admin**
* Super Admin Login

[![Admin Login](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-super-admin-login.png)](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-super-admin-login.png)

* Super Admin Input Admin RS

[![Super Admin Input Admin RS](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-super-admin-input-admin.png)](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-super-admin-input-admin.png)

#### 3.6.2 Admin
* **Use Case Diagram Admin**

[![Use Case Diagram Admin](http://img.bangunbanten.com/new/use-case/20171102_use-case-super-admin-rumah-sakit.png)](http://img.bangunbanten.com/new/use-case/20171102_use-case-super-admin-rumah-sakit.png)

* **Activity Diagram Super Admin**
* Admin Registrasi

[![Admin Login](http://img.bangunbanten.com/new/activity-diagram/admin/20171102_activity-diagram-admin-registrasi.png)](http://img.bangunbanten.com/new/activity-diagram/admin/20171102_activity-diagram-admin-registrasi.png)

* Admin Login

[![Admin Login](http://img.bangunbanten.com/new/activity-diagram/admin/20171102_activity-diagram-login-admin.png)](http://img.bangunbanten.com/new/activity-diagram/admin/20171102_activity-diagram-login-admin.png)

* Admin Input Dokter

[![Admin Input Dokter](http://img.bangunbanten.com/new/activity-diagram/admin/20171102_activity-diagram-admin-input-dokter.png)](http://img.bangunbanten.com/new/activity-diagram/admin/20171102_activity-diagram-admin-input-dokter.png)

* Admin Input Dokter Jaga

[![Admin Input Dokter Jaga](http://img.bangunbanten.com/new/activity-diagram/admin/20171102_activity-diagram-admin-input-dokter-jaga.png)](http://img.bangunbanten.com/new/activity-diagram/admin/20171102_activity-diagram-admin-input-dokter-jaga.png)

* Admin Input Obat

[![Admin Input Obat](http://img.bangunbanten.com/new/activity-diagram/admin/20171102_activity-diagram-admin-input-obat.png)](http://img.bangunbanten.com/new/activity-diagram/admin/20171102_activity-diagram-admin-input-obat.png)

* Admin Input Kamar Inap

[![Admin Input Obat](http://img.bangunbanten.com/new/activity-diagram/admin/20171102_activity-diagram-admin-input-kamar-inap.png)](http://img.bangunbanten.com/new/activity-diagram/admin/20171102_activity-diagram-admin-input-kamar-inap.png)

* Admin Input Layanan

[![Admin Input Layanan](http://img.bangunbanten.com/new/activity-diagram/admin/20171102_activity-diagram-admin-input-layanan.png)](http://img.bangunbanten.com/new/activity-diagram/admin/20171102_activity-diagram-admin-input-layanan.png)

* **Sequence Diagram Admin**

[![Admin Login](http://img.bangunbanten.com/new/sequence-diagram/20171019_sequence-diagram-admin.png)](http://img.bangunbanten.com/new/sequence-diagram/20171019_sequence-diagram-admin.png)

* **State Chart Diagram Admin**
* Admin Registrasi

[![Admin Registrasi](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-actor-registrasi.png)](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-actor-registrasi.png)

* Admin Login

[![Admin Login](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-admin-login.png)](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-admin-login.png)

* Admin Input Dokter

[![Admin Input Dokter](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-admin-input-dokter.png)](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-admin-input-dokter.png)

* Admin Input Dokter Jaga

[![Admin Input Dokter Jaga](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-admin-input-dokter-jaga.png)](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-admin-input-dokter-jaga.png)

* Admin Input Obat

[![Admin Input Dokter Jaga](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-admin-input-obat.png)](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-admin-input-obat.png)

* Admin Input Kamar Inap

[![Admin Input Dokter Jaga](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-admin-input-ruang-rawat.png)](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-admin-input-ruang-rawat.png)

* Admin Input Layanan

[![Admin Input Dokter Jaga](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-admin-input-layanan.png)](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-admin-input-layanan.png)

#### 3.6.3 Pasien
* **Use Case Diagram Pasien**

[![Use Case Diagram Paien](http://img.bangunbanten.com/new/use-case/20171102_use-case-pasien.png)](20171102_use-case-pasien.png)

* **Activity Diagram Pasien**

* Pasien Registrasi

[![Pasien Registrasi](http://img.bangunbanten.com/new/activity-diagram/dokter-dan-pasien/20171102_activity-diagram-pasien-registrasi.png)](http://img.bangunbanten.com/new/activity-diagram/dokter-dan-pasien/20171102_activity-diagram-pasien-registrasi.png)

* Pasien Login

[![Pasien Login](http://img.bangunbanten.com/new/activity-diagram/dokter-dan-pasien/20171102_activity-diagram-pasien-login.png)](http://img.bangunbanten.com/new/activity-diagram/dokter-dan-pasien/20171102_activity-diagram-pasien-login.png)

* Pasien Lihat Rumah Sakit

[![Pasien View Dokter](http://img.bangunbanten.com/new/activity-diagram/dokter-dan-pasien/20171102_activity-diagram-pasien-view-rumah-sakit.png)](http://img.bangunbanten.com/new/activity-diagram/dokter-dan-pasien/20171102_activity-diagram-pasien-view-rumah-sakit.png)

* Pasien Lihat Dokter

[![Pasien View Dokter](http://img.bangunbanten.com/new/activity-diagram/dokter-dan-pasien/20171102_activity-diagram-pasien-view-profile-dokter.png)](http://img.bangunbanten.com/new/activity-diagram/dokter-dan-pasien/20171102_activity-diagram-pasien-view-profile-dokter.png)

* Pasien Lihat Dokter Jaga

[![Pasien View Dokter Jaga](http://img.bangunbanten.com/new/activity-diagram/dokter-dan-pasien/20171102_activity-diagram-pasien-view-jadwal-praktek.png)](http://img.bangunbanten.com/new/activity-diagram/dokter-dan-pasien/20171102_activity-diagram-pasien-view-jadwal-praktek.png)

* Pasien Lihat Obat

[![Pasien View Obat](http://img.bangunbanten.com/new/activity-diagram/dokter-dan-pasien/20171102_activity-diagram-pasien-view-obat.png)](http://img.bangunbanten.com/new/activity-diagram/dokter-dan-pasien/20171102_activity-diagram-pasien-view-obat.png)

* Pasien Lihat Kamar Inap

[![Pasien View Kamar Inap](http://img.bangunbanten.com/new/activity-diagram/dokter-dan-pasien/20171102_activity-diagram-pasien-view-ruang-rawat.png)](http://img.bangunbanten.com/new/activity-diagram/dokter-dan-pasien/20171102_activity-diagram-pasien-view-ruang-rawat.png)

* Pasien Lihat Layanan

[![Pasien View Layanan](http://img.bangunbanten.com/new/activity-diagram/dokter-dan-pasien/20171102_activity-diagram-pasien-view-layanan.png)](http://img.bangunbanten.com/new/activity-diagram/dokter-dan-pasien/20171102_activity-diagram-pasien-view-layanan.png)

* Pasien Konsultasi

[![Pasien View Layanan](http://img.bangunbanten.com/new/activity-diagram/dokter-dan-pasien/20171102_activity-diagram-pasien-konsultasi.png)](http://img.bangunbanten.com/new/activity-diagram/dokter-dan-pasien/20171102_activity-diagram-pasien-konsultasi.png)

* **Sequence Diagram Pasien**

* Pasien Lihat Info

[![Pasien Lihat Info](http://img.bangunbanten.com/new/sequence-diagram/20171019_sequence-diagram-pasien-lihat-info.png)](http://img.bangunbanten.com/new/sequence-diagram/20171019_sequence-diagram-pasien-lihat-info.png)

* Pasien Konsultasi

[![Pasien Lihat Info](http://img.bangunbanten.com/new/sequence-diagram/20171019_sequence-diagram-pasien-konsultasi.png)](http://img.bangunbanten.com/new/sequence-diagram/20171019_sequence-diagram-pasien-konsultasi.png)

* **State Chart Diagram Pasien**

* Pasien Registrasi

[![Pasien Registrasi](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-actor-registrasi.png)](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-actor-registrasi.png)

* Pasien Login

[![Pasien Login](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-pasien-login.png)](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-pasien-login.png)

* Pasien Lihat Rumah Sakit

[![Pasien Lihat Rumah Sakit](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-pasien-view-rumah-sakit.png)](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-pasien-view-rumah-sakit.png)

* Pasien Lihat Dokter

[![Pasien Lihat Dokter](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-pasien-view-dokter.png)](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-pasien-view-dokter.png)

* Pasien Lihat Dokter Jaga

[![Pasien Lihat Dokter Jaga](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-pasien-view-dokter-jaga.png)](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-pasien-view-dokter-jaga.png)

* Pasien Lihat Obat

[![Pasien Lihat Obat](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-pasien-view-obat.png)](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-pasien-view-obat.png)

* Pasien Lihat Kamar Inap

[![Pasien Lihat Kamar Inap](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-pasien-view-ruang-rawat.png)](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-pasien-view-ruang-rawat.png)

* Pasien Lihat Layanan

[![Pasien Lihat Layanan](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-pasien-view-layanan.png)](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-pasien-view-layanan.png)

* Pasien Konsultasi

[![Pasien Konsultasi](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-pasien-konsultasi.png)](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-pasien-konsultasi.png)

#### 3.6.4 Dokter

* **Use Case Diagram Dokter**

[![Use Case Diagram Dokter](http://img.bangunbanten.com/new/use-case/20171102_use-case-dokter.png)](http://img.bangunbanten.com/new/use-case/20171102_use-case-dokter.png)

* **Activity Diagram Dokter**

* Dokter Registrasi

[![Dokter Registrasi](http://img.bangunbanten.com/new/activity-diagram/dokter-dan-pasien/20171102_activity-diagram-dokter-registrasi.png)](http://img.bangunbanten.com/new/activity-diagram/dokter-dan-pasien/20171102_activity-diagram-dokter-registrasi.png)

* Dokter Login

[![Dokter Login](http://img.bangunbanten.com/new/activity-diagram/dokter-dan-pasien/20171102_activity-diagram-dokter-login.png)](http://img.bangunbanten.com/new/activity-diagram/dokter-dan-pasien/20171102_activity-diagram-dokter-login.png)

* Dokter Lihat Dokter Jaga

[![Dokter Lihat Dokter Jaga](http://img.bangunbanten.com/new/activity-diagram/dokter-dan-pasien/20171102_activity-diagram-dokter-lihat-jadwal-jaga.png)](http://img.bangunbanten.com/new/activity-diagram/20171102_activity-diagram-dokter-lihat-jadwal-jaga.png)

* Dokter Konsultasi

[![Dokter Konsultasi](http://img.bangunbanten.com/new/activity-diagram/dokter-dan-pasien/20171102_activity-diagram-dokter-konsultasi.png)](http://img.bangunbanten.com/new/activity-diagram/20171102_activity-diagram-dokter-konsultasi.png)

* **Sequence Diagram Dokter**

[![Pasien Lihat Info](http://img.bangunbanten.com/new/sequence-diagram/20171019_sequence-diagram-dokter-lihat-info.png)](20171019_sequence-diagram-dokter-lihat-info.png)

* **State Chart Diagram Dokter**

* Dokter Registrasi

[![Dokter Registrasi](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-actor-registrasi.png)](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-actor-registrasi.png)

* Dokter Login

[![Dokter Login](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-dokter-login.png)](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-dokter-login.png)

* Dokter Lihat Dokter Jaga

[![Dokter Lihat Dokter Jaga](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-dokter-view-jadwal-jaga.png)](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-dokter-view-jadwal-jaga.png)

* Dokter Konsultasi

[![Dokter Konsultasi](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-dokter-konsultasi.png)](http://img.bangunbanten.com/new/state-chart-diagram/20171107_state-chart-diagram-dokter-konsultasi.png)

#### 3.6.5 Class Diagram

[![Class Diagram](http://img.bangunbanten.com/rumah-sakit/dokumentasi/20171005_class-diagram-rumah-sakit.jpg)](http://img.bangunbanten.com/rumah-sakit/dokumentasi/20171005_class-diagram-rumah-sakit.jpg)

#### 3.6.5 Technology Stack Diagram

[![Technology Stack Diagram](http://img.bangunbanten.com/rumah-sakit/design-tampilan/20171013_technology-stack-diagram.png)](http://img.bangunbanten.com/rumah-sakit/design-tampilan/20171013_technology-stack-diagram.png)

#### 3.6.5 Deployment Diagram

[![Technology Stack Diagram](http://img.bangunbanten.com/rumah-sakit/design-tampilan/20171013_deployment-diagram.png)](http://img.bangunbanten.com/rumah-sakit/design-tampilan/20171013_deployment-diagram.png)

### 3.7 Tahapan Pekerjaan
Langkah atau tahapan yang dilakukan dalam mengembangkan aplikasi Sistem Informasi Manajemen Aset dan Persediaan Barang adalah sebagai berikut :
1. Survey
Tim pengguna aplikasi akan melakukan survey pendahuluan untuk melihat sejauh mana kebutuhan pengguna akan sistem yang akan dibangun, fasilitas yang akan dibangun, data-data yang akan dibutuhkan, Dll.
2. Analisis dan perancangan sistem
3. Analisis dan perancangan sistem dilakukan setelah melakukan proses survey. Analisis dan perancangan sistem meliputi kegiatan : penetapan alur data/dokumen, penetapan produser, perancangan database, perancangan form dan perancangan *interface*/dialog layar.
3. Pembangunan sistem
Setelah melakukan survey dan perancangan sistem selesai dilakukan, tahapan selanjutnya adalah pembangunan sistem, yang meliputi : pembuatan struktur database, pembuatan kode program/coding, pembuatan laporan laporan.
4. Testing Sistem
Sistem yang telah selesai dibuat akan diuji coba menggunakan data test sebelum sistem dijalankan. Dalam uji coba sistem ini akan diterapkan metode *prototyping* yaitu jika terjadi kesalahan/kekurangan baik proses ataupun output sistem, maka kesalahan tersebut akan diperbaiki/ditambahkan.
5. Pelatihan *(training)*
Pelatihan ini diberikan kepada operator pada satuan kerja dan operator serta administrator pada bagian kelengkapan/badan pengelola keuangan daerah. Pelatihan yang diberikan kepada operator meliputi penggunaan aplikasi dan *trobleshooting* secara umum, sedangkan pelatihan yang diberikan administrator meliputi penggunaan program secara keseluruhan, struktur database,sinkronisasi data dan *trobleshooting* secara mendetail.
6. Implementasi Sistem
Sistem akan dijalankan *(running)* jika sudah tidak ada permasalahan yang akan ditemukan dalam testing sistem. Akan tetapi tidak menutup kemungkinan jika masih terdapat kekurangan karena terjadinya perubahan peraturan maupun kebijakan yang mengharuskan perancangan ulang.

### 3.8 Hasil
Berikut ini adalah hasil eksekusi sistem informasi manajemen layanan Kesehatan

#### 3.8.1 Tampilan Super Admin
* Login Super Admin

[![Login Super Admin](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-superadmin-login.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-superadmin-login.png)

* Dashboard Super Admin

[![Dashboard Super Admin](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-superadmin-dashboard.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-superadmin-dashboard.png)

* Super Admin Lihat Admin RS

[![Super Admin Lihat Admin RS](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-superadmin-view-admin-rs.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-superadmin-view-admin-rs.png)

* Super Admin Tambah Admin RS

[![Super Admin Tambah Admin RS](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-superadmin-tambah-admin-rs.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-superadmin-tambah-admin-rs.png)

* Super Admin Lihat Dokter

[![Super Admin Lihat Dokter](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-superadmin-tambah-dokter.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-superadmin-tambah-dokter.png)

#### 3.8.2 Tampilan Admin RS
* Login Admin RS

[![Login Admin RS](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-superadmin-login.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-superadmin-login.png)

* Dashboard Admin RS

[![Dashboard Admin RS](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-admin-rs-dashboard.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-admin-rs-dashboard.png)

* Admin RS Lihat Dokter

[![Admin RS Lihat Dokter](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-admin-rs-lihat-dokter.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-admin-rs-lihat-dokter.png)

* Admin RS Tambah Dokter

[![Admin RS Tambah Dokter](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-admin-rs-tambah-dokter.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-admin-rs-tambah-dokter.png)

* Admin RS Lihat Dokter Jaga

[![Admin RS Lihat Dokter Jaga](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-admin-rs-lihat-dokter-jaga.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-admin-rs-lihat-dokter-jaga.png)

* Admin RS Tambah Dokter Jaga

[![Admin RS Tambah Dokter Jaga](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-admin-rs-tambah-dokter-jaga.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-admin-rs-tambah-dokter-jaga.png)

* Admin RS Lihat Layanan

[![Admin RS Lihat Layanan](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-admin-rs-lihat-layanan.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-admin-rs-lihat-layanan.png)

* Admin RS Tambah Layanan

[![Admin RS Tambah Layanan](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-admin-rs-tambah-layanan.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-admin-rs-tambah-layanan.png)

* Admin RS Lihat Rumah Sakit

[![Admin RS Lihat Rumah Sakit](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-admin-rs-lihat-rumah-sakit.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-admin-rs-lihat-rumah-sakit.png)

* Admin RS Tambah Rumah Sakit

[![Admin RS Tambah Rumah Sakit](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-admin-rs-tambah-rumah-sakit.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-admin-rs-tambah-rumah-sakit.png)

* Admin RS Lihat Obat

[![Admin RS Lihat Obat](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-admin-rs-lihat-obat.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-admin-rs-lihat-obat.png)

* Admin RS Tambah Obat

[![Admin RS Tambah Obat](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-admin-rs-tambah-obat.png)](20171108_layout-tampilan-admin-rs-tambah-obat.png)

#### 3.8.3 Tampilan Pasien
* Tampilan Depan Aplikasi

[![Tampilan Depan Aplikasi](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-depan-aplikasi.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-depan-aplikasi.png)

* Tampilan Registrasi Pasien

[![Tampilan Registrasi Pasien](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-pasien-registrasi.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-pasien-registrasi.png)

* Tampilan Login Pasien

[![Tampilan Login Pasien](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-pasien-login.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-pasien-login.png)

* Tampilan Halaman Utama Pasien

[![Tampilan Halaman Utama Pasien](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-pasien-halaman-depan-pasien.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-pasien-halaman-depan-pasien.png)

* Tampilan Pasien Lihat Rumah Sakit

[![Tampilan Pasien Lihat Rumah Sakit](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-page-rs.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-page-rs.png)

* Tampilan Pasien Lihat Detail Rumah Sakit

[![Tampilan Pasien Lihat Detail Rumah Sakit](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-profile-rumah-sakit.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-profile-rumah-sakit.png)

* Tampilan Pasien Lihat Dokter Jaga

[![Tampilan Pasien Lihat Dokter Jaga ](http://img.bangunbanten.com/new/layout/20171110_layout-tampilan-view-dokter-jaga.png)](http://img.bangunbanten.com/new/layout/20171110_layout-tampilan-view-dokter-jaga.png)

* Tampilan Pasien Lihat Layanan

[![Tampilan Pasien Lihat Layanan](http://img.bangunbanten.com/new/layout/20171110_layout-tampilan-view-layanan.png)](http://img.bangunbanten.com/new/layout/20171110_layout-tampilan-view-layanan.png)

* Tampilan Pasien Lihat Kamar Inap

[![Tampilan Pasien Lihat Kamar Inap](http://img.bangunbanten.com/new/layout/20171110_layout-tampilan-view-kamar-inap.png)](http://img.bangunbanten.com/new/layout/20171110_layout-tampilan-view-kamar-inap.png)

* Tampilan Pasien Lihat List Obat

[![Tampilan Pasien Lihat List Obat](http://img.bangunbanten.com/new/layout/20171110_layout-tampilan-view-list-obat.png)](http://img.bangunbanten.com/new/layout/20171110_layout-tampilan-view-list-obat.png)

* Tampilan Pasien Lihat Obat

[![Tampilan Pasien Lihat Obat](http://img.bangunbanten.com/new/layout/20171110_layout-tampilan-view-obat.png)](http://img.bangunbanten.com/new/layout/20171110_layout-tampilan-view-obat.png)

* Tampilan Pasien Lihat Dokter

[![Tampilan Pasien Lihat Dokter](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-page-dokter.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-page-dokter.png)

* Tampilan Pasien Lihat Profile Dokter

[![Tampilan Pasien Lihat Profile Dokter](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-profile-dokter.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-profile-dokter.png)

* Tampilan Pasien Konsultasi

[![Tampilan Pasien Konsultasi](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-pasien-konsultasi.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-pasien-konsultasi.png)

#### 3.8.4 Tampilan Dokter
* Tampilan Depan Aplikasi

[![Tampilan Depan Aplikasi](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-depan-aplikasi.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-depan-aplikasi.png)

* Tampilan Registrasi Dokter

[![Tampilan Registrasi Dokter](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-pasien-registrasi.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-pasien-registrasi.png)

* Tampilan Login Dokter

[![Tampilan Login Dokter](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-pasien-login.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-pasien-login.png)

* Tampilan Halaman Utama Dokter

[![Tampilan Halaman Utama Dokter](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-pasien-halaman-depan-dokter.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-pasien-halaman-depan-dokter.png)

* Tampilan Dokter Lihat Jadwal Jaga

[![Tampilan Dokter Lihat Jadwal Jaga](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-profile-dokter.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-profile-dokter.png)

* Tampilan Dokter Lihat Notifikasi

[![Tampilan Dokter Lihat Notifikasi](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-dokter-view-notif.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-dokter-view-notif.png)

* Tampilan Dokter Lihat Balas Konsultasi

[![Tampilan Dokter Lihat Balas Konsultasi](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-dokter-bales-konsultasi.png)](http://img.bangunbanten.com/new/layout/20171108_layout-tampilan-dokter-bales-konsultasi.png)
