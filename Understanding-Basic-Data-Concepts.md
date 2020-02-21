## Jenis set data yang umum

### Apa itu dataset?

Dataset atau kumpulan data (kadang-kadang disebut sebagai sumber data, atau database) dalam konteks Tableau, berisi data yang digunakan untuk membangun visualisasi. Setiap bar chart, scatter plot, atau line chart yang Anda lihat di Tableau memiliki database atau spreadsheet yang terhubung untuk memasok data.

Anda dapat mempelajari lebih lanjut tentang berbagai jenis sumber data di bawah ini.

* **Spreadsheets**
  * Spreadsheet, seperti Microsoft Excel atau Google sheets, mengatur data dalam struktur datar (**flat**), yang berarti catatan disimpan sebagai satu baris data.

* **Relational databases**
  * Database relasional menyimpan data dalam beberapa tabel, dengan setiap baris diberi pengenal unik. Pengguna menarik data dari tabel yang berbeda bersama-sama menggunakan Structured Query Language (SQL). Aspek "relasional" menunjukkan koneksi logis antara tabel yang berbeda.

* **Cloud data**
  * Terkadang, organisasi lebih suka menyimpan data mereka di cloud sehingga mereka tidak harus membangun server di tempat (**on-premise**). Ini termasuk data yang disimpan di tempat-tempat seperti Amazon Web Services atau Microsoft Azure.

* **Other types of connections**
  * Tableau juga terhubung ke file spasial untuk pemetaan, seperti .kml atau .shp, dan file statistik yang dibuat dalam R.

**Note** : Daftar lengkap koneksi data yang didukung dan file di Tableau [https://tabsoft.co/supp_conn](https://tabsoft.co/supp_conn)

### Apa yang terjadi ketika Tableau Desktop terhubung ke dataset?

Saat pengguna terhubung ke Tableau, *data fields* dalam dataset mereka secara otomatis diberi **role** dan **type**.

#### Role
* Field atau bidang dapat ditugaskan ke peran Dimensi atau peran Ukur.
* Kita akan belajar lebih banyak tentang dimensi dan ukuran dalam pelajaran selanjutnya.

#### Type
* Tipe data bidang menentukan apakah bidang tersebut, misalnya, string, integer, atau date.
* Tipe data dapat diubah oleh pengguna jika Tableau tidak menetapkan tipe dengan tepat. Setiap perubahan disimpan dalam file sumber data Tableau (.tds) sebagai **metadata** — yang merupakan kumpulan data yang menjelaskan data lainnya.

#### 1. Connect

![connect](https://raw.githubusercontent.com/tommypratama/tableau/master/images/CIUYQk_wM85zKCyr__Pj5TpGU6Mfk9zn3.png) 

Setelah koneksi, Tableau membaca data dan menetapkan tipe data untuk setiap bidang (lihat kotak oranye).

#### 2. Evaluate

![connect](https://raw.githubusercontent.com/tommypratama/tableau/master/images/evaluate.png) 

Pengguna memverifikasi bahwa Tableau telah menetapkan tipe data dengan benar, dan mereka dapat membuat perubahan pada halaman **Data Source** jika tipe data salah. Mereka juga dapat mengganti nama bidang yang tidak jelas atau salah eja.

Setiap perubahan yang dibuat di Tableau tidak ditulis ke data source asli. Perubahan sebaliknya disimpan sebagai metadata dalam file Tableau yang disebut **Data Tableau Source atau .tds**.

#### 3. Analyze and Share

![connect](https://raw.githubusercontent.com/tommypratama/tableau/master/images/analyze.png) 

Setelah tersambung ke data dan menyesuaikan metadata, pengguna dapat membuka **sheet** untuk mulai membuat charts, menganalisis data, dan membagikan hasilnya.

> **Untuk membaca chart, Anda tidak perlu menjadi ahli dalam database atau spreadsheet. Tetapi dengan sedikit pengetahuan data, Anda akan merasa lebih nyaman di dunia data.**

## A closer look at fields

### Apa itu field?

Fields atau bidang, juga dikenal sebagai kolom, adalah sepotong informasi dari record dalam dataset.
Misalnya, jika Anda mengumpulkan data tentang berapa kali dalam seminggu seorang komuter memilih moda transportasi yang berbeda, kumpulan data Anda dapat mencakup:

![connect](https://raw.githubusercontent.com/tommypratama/tableau/master/images/Screen%20Shot%202020-02-21%20at%2018.28.55.png) 

**Commuter name**, **Mode**, and **Days per week** adalah semua fields. **Commuter name**, **Mode** adalah `qualitative` fields, sedangkan **Days per week** adalah `quantitative` field.

**Commuter name** dan **Mode** terbatas pada kategori yang relevan. Anda tidak akan memasukkan `apple` sebagai opsi dalam **Mode**, karena itu tidak cocok dengan definisi field.

**Days per week** menggunakan rentang 1-7 daripada anggota categorical. Jika Anda ingin mengumpulkan data pada mode yang tidak digunakan orang, rentang Anda mungkin termasuk 0 juga.

Anda tidak akan memasukkan nilai negatif dalam rentang **Days per week**, karena Anda tidak dapat mengukur perjalanan negatif. Namun, jika Anda mengukur suhu atau laba, Anda bisa memiliki rentang yang menyertakan angka negatif.

Di Tableau, bidang kuantitatif disebut sebagai **Measures**, dan bidang kualitatif disebut sebagai **Dimensions**.

#### Qualitative fields (Dimensions)
* Menjelaskan atau mengelompokkan data
* Memberitahu Anda apa, kapan, atau siapa
* Mengiris data kuantitatif

#### Quantitative fields (Measures)
* Data numerik
* Menyediakan pengukuran untuk kategori kualitatif
* Dapat digunakan dalam perhitungan

> **Dimensions dan measures adalah building blocks dari Tableau charts.**

#### Fields di Tableau

![connect](https://raw.githubusercontent.com/tommypratama/tableau/master/images/fields.png) 

Ketika Tableau terhubung ke dataset ini, ia menetapkan fields ke **Dimensions** atau **Measures**.

* Qualitative fields yang menggambarkan kategori data berada di bagian atas panel, di bawah **Dimensions**.
* Quantitative fields yang mengukur kategori data ada di bagian bawah panel, di bawah **Measures**.

### Bagaimana fields ini membuat visualisasi?

#### Mari kita membangun grafik!

Bahkan jika Anda bukan pembuat chart, sebagai konsumen Anda dapat lebih memahami produk jadi jika Anda melihat bagaimana **dimensions (qualitative)** dan **measures (quantitative)** digunakan untuk membuat visualisasi dan mengeksplorasi data.

#### 1. Berapa banyak serangan satwa liar terjadi?

![connect](https://raw.githubusercontent.com/tommypratama/tableau/master/images/viz-1.png) 

Pertama, drag *quantitative field* atau *measure*, untuk mencari tahu "berapa banyak?" Kami akan menggunakan `Number of Strikes`. Perhatikan bahwa field ditampilkan di rak `Columns` berwarna hijau.

Tableau membuat **long bar**, dan axis menunjukkan rentang nilai.

#### 2. Berapa banyak satwa liar yang menyerang berdasarkan kategori hewan?

![connect](https://raw.githubusercontent.com/tommypratama/tableau/master/images/viz-2.png) 

Kita perlu memasukkan *qualitative fields*, atau *dimensions*, untuk lebih memahami data kita. Jika kita menambahkan dimension `Animal Category`, kita dapat melihat bahwa burung-burung membentuk sebagian besar dari serangan satwa liar.

Bar tunggal terbagi menjadi empat, satu untuk setiap kategori. Bidang dimensi ditampilkan dengan warna biru saat di drag ke sheet.

#### 3. Burung mana yang paling banyak menyerang binatang liar?

![connect](https://raw.githubusercontent.com/tommypratama/tableau/master/images/viz-3.png) 

Pertama, mari kita buat `Animal Category` sebagai filter, dan tambahkan bidang dimensi `Animal Species` untuk melihat lebih dekat pada setiap kategori.

Untuk melihat detail lebih lanjut tentang burung secara khusus, kami memfilter tampilan untuk hanya menampilkan spesies burung.

#### 4. Spesies burung mana yang dikaitkan dengan biaya tertinggi?

![connect](https://raw.githubusercontent.com/tommypratama/tableau/master/images/viz-4.png) 

Kita bisa menambahkan bidang ukuran lain, `Cost: Total $`, k3 `Color` untuk melihat spesies burung mana yang menghasilkan kecelakaan paling mahal.

Sangat menarik bahwa angsa Kanada tidak terlibat dalam jumlah tertinggi dari serangan burung, tetapi menyebabkan kerusakan paling besar.

#### Apa yang kami temukan?

* Saat kami menambahkan lebih banyak dimensi pada tampilan, Bar tunggal yang mewakili semua serangan satwa liar diiris ke dalam kategori data yang lebih kecil.
* Menggunakan filter memungkinkan kami untuk fokus pada subset data tertentu.
* Kami menemukan potongan data menarik mengenai angsa (*goose*) Kanada yang mungkin harus kami ajukan lebih banyak pertanyaan.

Di Tableau, **dimensi** dan **ukuran** bergerak masuk dan keluar tampilan mengubah grafik yang dihasilkan. Ini adalah cara yang berguna untuk melihat berbagai aspek data Anda, dan membantu mengungkap tren dan cerita yang memengaruhi organisasi Anda.

* **Pelajari lebih lanjut** : https://tabsoft.co/dimsmeas

#### Kesimpulan

* **Qualitative** adalah data field yang berisikan keanggotan, contoh: Field dengan nama `Color` memiliki anggota `red`, `yellow`, `green`, `blue`, `orange`. Namun, juga bisa perpaduan angka, `B1`, `B2` dll.
* **Quantitative** adalah field yang berkaitan dengan data numerik.
* **Dimensions** adalah Qualitative, sedangkan **Measures** adalah Quantitative

## Apa itu a row-level record?

> Memahami bagaimana menjawab pertanyaan "Apa isi dari baris data?" memberdayakan Anda untuk bertanya tentang data yang Anda temui.

**"Apa isi dari baris data?" **adalah pertanyaan sederhana namun penting, dan dapat memiliki jawaban yang kompleks. Ingat data Commuter yang kami ulas dalam bab sebelumnya?

![connect](https://raw.githubusercontent.com/tommypratama/tableau/master/images/Screen%20Shot%202020-02-21%20at%2018.28.55.png) 

Setiap baris mencatat jumlah hari per minggu seorang komuter menggunakan moda transportasi tertentu untuk mulai bekerja, tetapi tidak termasuk banyak detail tentang perjalanan. Misalnya, kebanyakan orang melakukan dua perjalanan pulang pergi sehari jika mereka pergi bekerja, dan mereka mungkin memilih moda transportasi yang berbeda untuk masing-masing. Komuter dapat menggunakan beberapa mode dalam satu perjalanan untuk bekerja atau pulang. Kumpulan data pertama kami tidak menangkap detail itu.

Bagaimana jika Anda ingin tahu:

* Berapa banyak penumpang yang menggunakan beberapa moda transportasi dalam satu hari?
* Bagaimana perjalanan pergi kerja dibandingkan dengan pulang dari kerja?
* Berapa lama perjalanan yang berbeda berlangsung?
* Berapa lama setiap perjalanan?

Jika Anda ingin menjawab pertanyaan-pertanyaan itu, Anda perlu mengumpulkan data yang lebih rinci, seperti ini:

![connect](https://raw.githubusercontent.com/tommypratama/tableau/master/images/Screen%20Shot%202020-02-21%20at%2021.57.17.png)

Di dataset kedua, satu baris data lebih rinci atau **granular**, daripada di dataset pertama.

### Mengapa mengetahui granularity data penting?

**Data granularity** mengacu pada tingkat detail untuk sepotong data, di mana pun Anda mencari. Karena data menjadi kurang terperinci, kita dapat menggambarkannya sebagai suatu agregasi atau sebagai data yang dikumpulkan. Agregasi mengacu pada bagaimana data digabungkan. Tingkat granularitas atau agregasi dalam satu baris atau chart memengaruhi pertanyaan yang dapat kita ajukan dari data, dan penemuan yang dapat kita buat.

#### Contoh Granularity

**Dalam Spreadsheet**

![connect](https://raw.githubusercontent.com/tommypratama/tableau/master/images/spreadsheet-data.png)

Data tingkat baris dalam kumpulan data ini merekam tabrakan dari serangan satwa liar dan dirinci hingga tanggal dan waktu kejadian. **Kami akan menggambarkan data di sini sebagai lebih terperinci.**

**Dalam Chart**

![connect](https://raw.githubusercontent.com/tommypratama/tableau/master/images/chart-data.png)

Dalam pandangan ini, serangan satwa liar digabungkan menjadi bar, mewakili semua baris data yang terkait dengan bandara tertentu (ditunjukkan oleh kode Bandara). **Kami akan menggambarkan data ini sebagai kurang terperinci.**

**Bagaimana jika tidak ada dalam data?**

Kemampuan Anda untuk mengeksplorasi data yang Anda miliki, dan mengajukan pertanyaan tentangnya, dapat dibatasi oleh tingkat rincian yang terkandung dalam tampilan atau sumber data itu sendiri.

Jika pertanyaan Anda mencapai batas data Anda:

* Naikkan masalah kualitas data dengan Data Steward Anda.
* Mintalah juara dan sponsor untuk mempertimbangkan memperluas akses ke sumber data organisasi Anda yang lain.
* Jelaskan pertanyaan data yang ingin Anda jelajahi dan jawab.
* Berikan umpan balik terperinci sehingga orang lain dapat mengembangkan rencana untuk mengumpulkan data yang lebih banyak dan lebih baik.

#### Bagaimana saya bisa menentukan tingkat detail yang terkandung dalam baris data ketika saya hanya memiliki akses ke visualisasi?

Anda dapat memilih **mark** dalam visualisasi, lalu klik kanan untuk melihat data yang mendasarinya, jika **view's author** telah mengaktifkannya. Anda dapat melihat *row-level records* dari data di balik visualisasi, yang mana Anda dapat menentukan kedalaman detail dari kumpulan data.

* Lihat link berikut untuk instruksi lengkap tentang cara melihat data yang mendasarinya dan tips lain tentang melihat grafik: https://tabsoft.co/dowithwebview

## Granularity dan aggregation di Tableau

Saat Anda memindahkan **dimensions** dan **measures**, masuk dan keluar dari tampilan, tingkat detail tampilan berubah.

* Secara default, langkah-langkah yang ditempatkan dalam tampilan dikumpulkan oleh SUM, yang berarti bahwa data untuk field itu di semua baris digabungkan.

* **Measures** juga dapat di aggregated sebagai rata-rata, median, count, atau count distinct.

* **Dimensions** memecah total agregat menjadi total yang lebih kecil berdasarkan kategori.

Video "Aggregation, Granularity, dan Ratio Calculations" dari Tableau menjelaskan lebih detail tentang agregasi dan granularitas data. Ini menggunakan contoh melihat rasio keuntungan dan dapat membantu Anda memahami perilaku grafik Tableau.

Lihat video: https://elearning.tableau.com/getting-started-with-tableau-desktop/395503/scorm/lf7tenjqty6n

Jika Anda memiliki akses ke Tableau Desktop, download file zip solusi untuk mengikuti sendiri. Link: https://github.com/tommypratama/tableau/blob/master/files/aggregation-granularity-and-ratio-calculations.zip

## Bagaimana data direpresentasikan dalam Tableau

Dalam bab pertama, tipe kumpulan data umum, kami belajar tentang peran data dan tipe data. Bab ini menunjukkan bagaimana mereka diwakili dalam antarmuka pengguna Tableau.

Setiap field di panel Data Tableau memiliki ikon di sebelah kiri yang menunjukkan tipe data field itu. Fields diberi tipe data dan peran secara otomatis saat Anda tersambung ke data di Tableau. Anda bisa secara manual mengubah jenis di data grid atau panel data.

![connect](https://raw.githubusercontent.com/tommypratama/tableau/master/images/data-pane.png)

* Country, State dan City fields telah disusun dalam hierarki. Ini berguna untuk membuat drill-down dalam chart.
* `Customer name` adalah categorical atau qualitative field. Ikon biru menandakan bahwa field adalah **discrete**. Yang berarti itu adalah data yang berisi bagian yang terpisah. Sebagian besar dimensions adalah discrete fields.
* `Market selector` terdapat tanda seru merah, yang berarti pada field calculated ini menunjukkan masalah. Tanda seru merah dapat berarti field hilang, dalam hal ini, field calculated rusak.
* `Ship date` memiliki ikon date field. Dates dapat berisi discrete atau continuous. Date pada gambar di atas memiliki warna biru, yang berarti adalah discrete. Jika anda membuat chart dengan menggunakan date, penting untuk memahami bagaimana Tableau memroses tanggal.
* `Profil ratio` adalah field yang telah dihitung. Ikon hijau menandakan continuous field. Continuous berarti nilai data dalam set dapat berupa nilai apa pun dalam kisaran. Sebagian besar **measures** adalah continuous fields.
* `Tableau-generated-fields` yang di garis orange di generate otomatis oleh Tableau.