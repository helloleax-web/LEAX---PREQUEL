# Chapter 21 — The Account Nobody Owns

**Status: DRAFT / PROPOSAL.** Bab lanjutan Act II. Audit izin, akun arsip, dan temuan teknis dalam bab ini merupakan rancangan cerita. Tidak ada identitas pengirim anonim atau hubungan pasti antara sistem arsip dan fenomena CAM-02 yang ditetapkan sebagai canon.

---

## 1. Daftar yang terlalu panjang

Pukul 00.52.

LEAX menatap daftar izin ARCHIVE-SYNC di layar.

“Ini daftar akses atau daftar peserta konser?”

Sabit yang bersandar di meja ikut melihat.

“Banyak banget.”

“Gue pernah lihat roster game lebih pendek dari ini.”

Rina muncul di panggilan video. Di sampingnya, Naufal sedang membuka hasil audit awal dari tim keamanan informasi.

“Daftar ini bukan berarti semua akun bisa membaca semua dokumen,” kata Rina. “Izin dibagi berdasarkan fungsi. Ada yang bisa mengelola sistem, ada yang hanya bisa mencari arsip, dan ada yang hanya menerima hasil sinkronisasi.”

“Berapa akun yang bisa mencari indeks dokumen induk?” tanya LEAX.

Naufal menjawab, “Tujuh akun manusia dan dua akun layanan. Tapi itu masih daftar izin saat ini. Kami sedang mencocokkannya dengan konfigurasi pada tanggal dokumen PAPERCLIP dibuat.”

Sabit mengangkat bilah.

“Gue punya pertanyaan.”

“Silakan,” kata Rina.

“Kalau gue masuk daftar izin, apakah gue dapat akses premium?”

“Tidak.”

“Paket keluarga?”

“Tidak.”

“Diskon?”

“Tidak.”

LEAX menggeser daftar ke bawah.

“Lanjut.”

---

## 2. Akses bukan berarti membaca

Naufal menjelaskan hasil pencocokan awal. Dari tujuh akun manusia, tiga akun baru memperoleh izin setelah dokumen PAPERCLIP dibuat. Empat akun lainnya sudah memiliki akses sebelumnya.

Dua akun layanan memiliki fungsi berbeda: satu untuk sinkronisasi arsip, satu lagi untuk memelihara indeks pencarian.

“Apakah ada catatan pencarian dengan kata PAPERCLIP?” tanya LEAX.

“Tidak ada pada log pencarian yang berhasil kami pulihkan.”

“Pencarian dengan nama dokumennya?”

“Ada beberapa pencarian berdasarkan nomor berkas. Tapi belum ada yang bisa dikaitkan dengan pesan anonim.”

Rina menambahkan, “Log pencarian tidak mencatat setiap tampilan dokumen. Ada aktivitas yang tercatat sebagai permintaan indeks, bukan pencarian kata kunci.”

“Jadi seseorang bisa melihat hasil tanpa mengetik PAPERCLIP?”

“Dalam kondisi tertentu, iya. Misalnya lewat daftar dokumen terbaru atau panel pratinjau.”

Sabit langsung mengangkat bilah.

“Panel pratinjau. Itu seperti spoiler anime.”

“Bukan,” kata LEAX.

“Lu belum lihat episodenya, tapi thumbnail sudah kasih tahu siapa yang mati.”

Rina menghela napas.

“Analogi itu tidak membantu.”

“Buat gue membantu.”

LEAX meminta Naufal memeriksa panel pratinjau dan layanan yang menghasilkan ringkasan otomatis. Jika isi dokumen dapat muncul tanpa pencarian manual, daftar akun pencari saja belum cukup.

---

## 3. Pratinjau yang tertinggal

Naufal membuka dokumentasi sistem.

ARCHIVE-SYNC memproses dokumen dan menyimpan indeks teks. Layanan lain membuat pratinjau singkat agar staf dapat melihat ringkasan tanpa membuka dokumen penuh.

Pratinjau itu disimpan sementara di cache internal.

“Berapa lama?” tanya LEAX.

“Secara normal, beberapa hari. Tergantung jenis dokumen dan status sinkronisasi.”

“Siapa yang bisa melihatnya?”

“Pengguna yang memiliki izin ke folder induk atau panel arsip terkait.”

“Apakah pratinjau PAPERCLIP dibuat sebelum salinan Kelompok B?”

Naufal memeriksa waktu.

“Ya. Beberapa detik setelah proses indeks selesai.”

Sabit mendekat ke layar.

“Berarti siapa pun yang punya akses panel bisa lihat?”

“Tidak semua orang. Hanya akun dengan izin yang sesuai.”

“Kalau gue punya akses, gue bisa lihat?”

“Tidak.”

“Kenapa?”

“Karena Anda tidak punya akun.”

Sabit terdiam.

“Diskriminasi terhadap senjata.”

LEAX tertawa pendek.

Namun, pratinjau memberi mereka jalur baru yang masuk akal: seseorang tidak harus membuka dokumen induk atau mencari kata PAPERCLIP. Cukup melihat panel arsip yang menampilkan pratinjau otomatis.

Mereka tetap belum tahu siapa yang melihatnya.

---

## 4. Satu akun yang tertinggal

Tim keamanan menemukan bahwa salah satu akun layanan lama masih tercantum dalam konfigurasi panel pratinjau.

Namanya **LEGACY-REVIEW**.

Akun itu bukan akun staf aktif. Tidak ada nama pemilik personal pada kolom penanggung jawab. Catatan inventaris menyebutnya sebagai akun migrasi dari sistem arsip sebelumnya.

“Masih aktif?” tanya LEAX.

“Tidak sepenuhnya,” jawab Naufal. “Akun itu tidak bisa login interaktif. Tapi beberapa izin lama masih tercantum pada layanan pratinjau.”

“Berarti dia bisa melihat dokumen?”

“Belum tentu. Akun layanan tidak selalu berperilaku seperti pengguna. Kami perlu memeriksa apa yang benar-benar dapat diakses oleh proses yang memakai izin tersebut.”

Rina membuka catatan lama.

“LEGACY-REVIEW seharusnya sudah dinonaktifkan ketika sistem arsip diperbarui.”

“Seharusnya,” kata LEAX.

Sabit mengangkat bilah.

“Nama akun ini cocok jadi karakter misterius.”

“Jangan kasih dia desain dulu,” kata LEAX.

“Jubah hitam. Mata merah. Latar belakang tragis.”

“Lu baru saja mendesain setengah karakter anime.”

“Dan semuanya laku.”

LEAX meminta tim keamanan tidak menghapus atau mengubah akun itu sebelum bukti konfigurasi dan log yang tersedia disalin secara resmi. Jika ada izin yang tertinggal, mereka perlu tahu apa yang pernah diizinkan dan apakah izin itu benar-benar digunakan.

---

## 5. Jejak yang tidak mencatat nama

Audit lanjutan menemukan satu hal yang lebih spesifik.

Pada malam dokumen PAPERCLIP dibuat, layanan pratinjau menghasilkan cache dari dokumen induk. Proses tersebut berjalan otomatis. Log mencatat keberhasilan pembuatan cache, tetapi tidak mencatat pengguna yang melihatnya.

“Tidak ada permintaan tampilan?” tanya LEAX.

“Tidak ada log yang bisa memastikan itu,” jawab Naufal. “Sistem lama hanya mencatat pembuatan dan penghapusan cache. Akses baca ke cache tidak dicatat per pengguna.”

“Berarti ada jendela yang tidak bisa kita periksa.”

“Benar.”

Rina terlihat tidak senang.

“Kita tidak boleh menganggap celah pencatatan sebagai bukti bahwa seseorang memanfaatkannya.”

“Gue setuju,” kata LEAX. “Tapi kita juga nggak boleh pura-pura jalur itu nggak ada.”

Sabit memandang daftar akun.

“Jadi ada tempat yang bisa menampilkan informasi, tapi nggak ada catatan siapa yang melihat?”

“Secara historis, iya.”

“Kayak papan pengumuman yang nggak punya CCTV.”

“Kurang lebih.”

“Gue mau pasang foto buronan di sana.”

“Jangan.”

“Foto gue sendiri?”

“Apalagi.”

---

## 6. Bukan orang yang kita cari

LEAX meminta Rina memastikan satu hal: apakah LEGACY-REVIEW pernah terhubung dengan personel tertentu pada masa sistem lama.

Tim arsip menemukan dokumen migrasi, tetapi kolom pemilik akun hanya berisi nama unit kerja yang sudah dibubarkan. Tidak ada nama individu yang dapat diverifikasi.

Akun tersebut tidak membuktikan adanya operator tersembunyi. Bisa jadi ia hanya sisa konfigurasi yang tidak dibersihkan dengan benar.

Namun, fakta bahwa izin pratinjau pernah melekat pada akun layanan itu berarti audit perlu diperluas ke riwayat konfigurasi, bukan hanya daftar pengguna saat ini.

“Jadi kita belum punya orang,” kata LEAX.

“Belum,” jawab Rina.

“Belum punya bukti akses.”

“Benar.”

“Dan belum tahu apakah ini berhubungan dengan pesan anonim.”

“Benar.”

Sabit menghela napas dramatis.

“Kasus ini kekurangan tersangka.”

“Kasus ini kekurangan bukti,” kata LEAX.

“Kalimat itu kurang menjual.”

“Makanya lu bukan analis.”

“Gue bisa jadi influencer investigasi.”

“Jangan.”

---

## 7. Pesan yang datang terlalu cepat

Pukul 03.26.

Sebelum rapat ditutup, LEAX menerima notifikasi dari alamat anonim.

Pesannya pendek.

**Kalian menemukan pratinjaunya. Jangan salah mengira cache sebagai sumber.**

LEAX tidak langsung bereaksi.

Sabit membaca dari samping.

“Dia tahu kita sedang membahas cache.”

Rina terdiam.

Naufal menatap log panggilan.

“Pembahasan ini hanya berlangsung di ruang koordinasi tertutup.”

LEAX melihat daftar peserta rapat. Tidak ada pihak luar yang tercantum. Namun, mereka juga tidak bisa memastikan bahwa semua jalur komunikasi dan perangkat yang terlibat telah diaudit.

“Jangan ada yang mengirim balasan,” kata LEAX. “Simpan pesan, waktu, dan metadata. Batasi distribusi catatan rapat.”

Sabit menatap layar.

“Kalimatnya aneh.”

“Bagian mana?”

“Dia bilang jangan salah mengira cache sebagai sumber.”

LEAX mengulang kalimat itu dalam hati.

Pesan tersebut tidak menyatakan bahwa cache tidak pernah diakses. Tidak juga menyatakan bahwa pengirim menggunakan cache. Ia hanya mengoreksi arah penyelidikan—seolah-olah tahu mereka mulai menganggap pratinjau sebagai jawaban.

“Dia tahu kita menemukan jalur itu,” kata Rina.

“Ya,” jawab LEAX. “Tapi kita belum tahu bagaimana.”

Sabit mengangkat bilah.

“Berarti dia mengawasi rapat?”

“Belum tentu.”

“Bisa membaca pikiran?”

“Belum tentu.”

“Bisa jadi salah satu dari kita?”

LEAX menatap daftar peserta.

“Juga belum tentu.”

Ia menyimpan pesan itu dan menambahkan satu catatan baru pada berkas investigasi:

**LEGACY-REVIEW — akun layanan lama dengan izin pratinjau yang belum sepenuhnya dijelaskan. Cache dokumen dibuat sebelum distribusi. Tidak ada log historis yang memastikan siapa yang melihat cache. Pengirim anonim mengetahui penyelidikan terhadap pratinjau, tetapi sumber pengetahuannya belum diketahui.**

---

## 8. Satu keputusan

Rina menutup rapat dengan tiga tindak lanjut: audit konfigurasi lama, pemetaan jalur akses panel pratinjau, dan pemeriksaan perangkat serta kanal komunikasi yang digunakan dalam koordinasi.

LEAX menyetujui semuanya.

Ia tidak meminta siapa pun membuka pintu CAM-02. Ia juga tidak meminta sabit kembali ke posisi itu.

“Untuk sekarang, kita berhenti di sini,” katanya.

Sabit menatap layar yang sudah gelap.

“Gue punya satu pertanyaan.”

“Apa?”

“Kalau cache bukan sumber, berarti apa?”

“Belum tahu.”

“Kalau pengirimnya bukan orang?”

“Belum tahu.”

“Kalau dia tinggal di dalam server?”

LEAX berdiri.

“Lu kebanyakan nonton teori konspirasi.”

“Gue belajar dari internet.”

“Itu masalahnya.”

Mereka meninggalkan ruang koordinasi dengan satu temuan yang lebih jelas, tetapi bukan jawaban: sebuah akun layanan lama memiliki izin pratinjau yang belum sepenuhnya dipahami, sementara sistem lama tidak mencatat siapa yang membaca cache.

Dan pengirim anonim tahu mereka sedang memeriksanya.

Untuk pertama kalinya, LEAX mempertimbangkan bahwa penyelidikan ini mungkin bukan sekadar tentang siapa yang membocorkan informasi.

Mungkin ada seseorang—atau sesuatu—yang sengaja mengarahkan mereka agar tidak berhenti pada jawaban yang terlalu mudah.

Ia belum tahu apakah itu peringatan, bantuan, atau permainan.

Malam itu, ia tidak membalas pesan tersebut.

---

**Akhir Chapter 21**

*Audit ARCHIVE-SYNC menemukan akun layanan lama bernama LEGACY-REVIEW yang masih tercantum dalam izin panel pratinjau. Cache dokumen PAPERCLIP dibuat sebelum distribusi, tetapi sistem lama tidak mencatat siapa yang membacanya. Temuan ini membuka jalur pemeriksaan baru, bukan identitas pengirim. Tak lama setelah tim membahas pratinjau dalam rapat tertutup, pengirim anonim mengirim pesan yang menyatakan agar cache tidak dianggap sebagai sumber. Bagaimana pengirim mengetahui pembahasan tersebut tetap menjadi pertanyaan utama.*
