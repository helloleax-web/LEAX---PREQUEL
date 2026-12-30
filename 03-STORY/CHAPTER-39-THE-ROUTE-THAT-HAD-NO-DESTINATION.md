# Chapter 39 — The Route That Had No Destination

Rina membuka daftar permintaan arsip.

"Pengelola menemukan tiga dokumen yang menyebut EXT-00," katanya. "Satu inventaris, satu daftar perubahan jaringan, dan satu formulir penonaktifan."

LEAX membuka dokumen pertama.

EXT-00 muncul sebagai label jalur tanpa tujuan aktif. Pada daftar perubahan jaringan, label tersebut ditandai sebagai jalur yang pernah digunakan untuk pengujian komunikasi internal.

"Pernah digunakan buat apa?" tanya LEAX.

"Belum ada keterangan rinci. Hanya disebut sebagai jalur uji dan rute cadangan."

Sabit itu melayang di atas meja. "Jadi dia bukan perangkat, bukan ruangan, bukan orang. Cuma jalur."

"Betul," kata Rina.

"Nama yang sangat nggak membantu."

"Nama teknis memang bukan dibuat untuk membantu lu."

Sabit itu berputar. "Gue tersinggung sebagai pengguna teknologi."

Dokumen perubahan jaringan menunjukkan EXT-00 sudah ada sebelum interkom U-1 dipasang.

Itu mengubah urutan yang mereka pahami.

Sebelumnya, mereka mengira EXT-00 mungkin dibuat sebagai bagian dari konfigurasi U-1. Ternyata arsip menunjukkan jalur itu lebih tua.

Rina membacakan urutan dokumennya. EXT-00 tercatat sebagai rute uji komunikasi pada konfigurasi lama. U-1 ditambahkan kemudian sebagai interkom pemeliharaan di landing atas. U-1 kemudian dihubungkan ke S-2. Lalu pengujian U-1 mencatat EXT-00 sebagai sumber panggilan balik.

LEAX menyandarkan punggung. "Berarti EXT-00 nggak dibuat buat U-1."

"Benar. U-1 menggunakan jalur yang sudah ada."

Sabit itu mengangguk. "Jadi jalur lama itu lebih tua dari perangkat yang lagi kita cari."

"Ya."

"Gue mulai merasa kita lagi nggali sejarah keluarga kabel."

"Kalau kabelnya punya silsilah, lu yang wawancara."

Formulir penonaktifan EXT-00 punya tanggal yang lebih jelas daripada dokumen sebelumnya.

Jalur itu dinonaktifkan dalam proses perubahan jaringan internal. Alasannya tertulis:

**ROUTE CONSOLIDATION — REDUNDANT TEST PATH.**

Tidak ada keterangan jalur tersebut berbahaya, rusak, atau mengalami gangguan anomali. Tidak ada apa-apa. Hanya birokrasi yang merapikan jaringan, seperti biasa.

"Redundant test path," kata Rina. "Jalur uji yang dianggap tidak lagi diperlukan setelah rute komunikasi disederhanakan."

"Ada catatan apa yang gantiin jalur itu?" tanya LEAX.

"Ada nomor perubahan konfigurasi, tapi diagram penggantinya belum ditemukan."

Sabit itu memiringkan gagangnya. "Kalau udah dinonaktifkan, kenapa masih muncul sebagai sumber panggilan balik pada pengujian U-1?"

"Itu pertanyaan yang tepat," kata Rina.

Namun tanggal penonaktifan terjadi setelah pengujian U-1. Jadi pada saat pengujian berlangsung, EXT-00 masih tercatat sebagai jalur yang tersedia. Itu tidak membuktikan jalur tersebut benar-benar digunakan. Hanya berarti status penonaktifannya belum berlaku.

LEAX menambahkan catatan itu apa adanya: di arsip, EXT-00 merupakan jalur uji komunikasi yang lebih tua daripada U-1 dan dinonaktifkan kemudian karena konsolidasi jaringan. Perangkat atau titik fisik yang terhubung ke EXT-00 pada tanggal pengujian U-1 — belum diketahui.

Nomor perubahan konfigurasi mengarah pada satu nama: **M. Aditya**.

Daftar personel lama menunjukkan nama lengkapnya, **Maya Aditya**, seorang teknisi sistem komunikasi yang terlibat dalam konsolidasi jaringan.

Rina menghubungi pengelola untuk meminta bantuan mengatur wawancara. Maya sudah tidak bekerja di fasilitas tersebut, tapi bersedia memberikan keterangan lewat jalur resmi.

Dalam wawancara, Maya mengonfirmasi ia pernah menangani perubahan jaringan lama.

"EXT-00 itu jalur pengujian," katanya. "Dulu dipakai untuk memeriksa apakah sistem bisa menerima dan mengembalikan komunikasi dari rute yang tidak terikat ke satu perangkat tetap."

"Jalur itu terhubung ke perangkat tertentu?" tanya LEAX.

"Tidak selalu. Itu tergantung konfigurasi pengujian."

"Jalur itu bisa nerima panggilan tanpa perangkat yang terdaftar?"

Maya berpikir. "Kalau maksudnya panggilan muncul tanpa perangkat asal yang tercatat, itu mungkin terjadi jika pencatatan sumber tidak lengkap. Tapi jalurnya tetap harus punya titik sambungan atau konfigurasi yang mengirim sinyal."

Sabit itu mengangkat gagangnya. "Jadi bukan jalur ajaib."

Maya tersenyum. "Sejauh yang saya tahu, bukan."

LEAX menunjukkan formulir pengujian U-1 kepada Maya.

Ia membaca catatan "VOICE RETURNED BEFORE OPERATOR RESPONSE", lalu memperhatikan kolom EXT-00.

"Ini aneh," katanya.

"Apa yang aneh?" tanya Rina.

"Dalam konfigurasi lama, EXT-00 memang bisa dipakai sebagai jalur uji tanpa tujuan perangkat tetap. Tapi kalau hasil receive mencatat suara kembali, seharusnya ada catatan sumber atau setidaknya identitas titik sambungan yang diuji."

"Formulir ini nggak lengkap?"

"Bisa jadi. Atau lampiran lain yang menjelaskan konfigurasi pengujian tidak ikut disimpan."

"Ibu ingat siapa yang nentuin konfigurasi U-1 pada hari pengujian?"

Maya menggeleng. "Saya tidak ingat. Saya menangani penonaktifan EXT-00, bukan pengujian U-1."

Rina mencatat perbedaan tanggung jawab itu. Maya bukan orang yang melakukan pengujian. Ia hanya mengonfirmasi fungsi dan sejarah jalur.

Namun ia memberikan satu arahan yang bisa diperiksa: setiap pengujian yang menggunakan EXT-00 seharusnya punya **lembar konfigurasi sementara**. Lembar itulah yang menentukan titik sambungan yang dipakai saat pengujian.

Pengelola memeriksa daftar dokumen yang seharusnya menyertai pengujian U-1.

Formulir utama dan lampiran hasil uji tersedia. Lembar konfigurasi sementara tidak tercantum sebagai dokumen yang diterima.

Tidak ada nomor halaman yang hilang dari lampiran. Tidak ada bukti seseorang mengambil atau menghapusnya. Dokumen itu mungkin tidak pernah diserahkan ke arsip utama.

Sabit itu memandang daftar itu. "Jadi kita nyari sesuatu yang mungkin nggak pernah masuk."

"Betul," kata LEAX.

"Mirip laporan yang nggak pernah jadi laporan."

Rina terdiam sebentar. "Catatan shift yang dulu kita temukan juga begitu."

LEAX mengangguk. "Bedanya, kali ini kita tahu jenis dokumen yang seharusnya ada."

Pesan anonim masuk.

**"Jangan cari lembar itu di folder pengujian."**

Sabit itu mendekat. "Wah. Lagi-lagi tahu apa yang kita cari."

Pesan kedua muncul.

**"Konfigurasi sementara disimpan bersama pekerjaan instalasi, bukan hasil uji."**

LEAX membaca pesan itu tanpa bereaksi berlebihan. "Ini petunjuk lokasi arsip."

"Atau upaya mengarahkan kita," kata Rina.

"Dua-duanya mungkin."

Rina mengajukan permintaan baru kepada pengelola fasilitas: pemeriksaan arsip pekerjaan instalasi yang terkait dengan pemasangan U-1 dan perubahan jalur S-2. Mereka tidak meminta seluruh arsip teknis, hanya dokumen yang merujuk pada nomor pekerjaan dan periode yang relevan.

Sabit itu menghela napas. "Gue berharap lembar itu ditemukan."

"Kenapa?"

"Supaya kita bisa berhenti nyari folder."

"Setelah itu kita nyari isi lembar."

Sabit itu terdiam. "Benar juga."

LEAX menutup laptop.

Mereka kini tahu EXT-00 bukan perangkat misterius, bukan ruangan tersembunyi, dan bukan bukti seseorang berbicara dari tempat yang mustahil. Ia adalah jalur uji lama yang pernah digunakan untuk menerima dan mengembalikan komunikasi.

Tetapi pada hari pengujian U-1, jalur itu mencatat suara yang kembali tanpa sumber yang teridentifikasi dalam formulir utama.

Dan konfigurasi sementara yang seharusnya menjelaskan titik sambungannya tidak ditemukan di folder pengujian.

Mungkin sejak awal, mereka mencari dokumen itu di tempat yang salah.

**Bersambung.**
