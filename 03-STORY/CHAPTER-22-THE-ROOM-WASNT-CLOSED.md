# Chapter 22 — The Room Wasn't Closed

Jam 01.19 gue lagi lihat halaman konfigurasi LEGACY-REVIEW.

Di samping gue, sabit lagi nonton video di HP. HP-nya disandarin ke gagang pintu kulkas.

"Kenapa lu nonton di situ?" kata gue.

"Sudutnya bagus."

"Itu kulkas."

"Dia enggak pernah protes."

Gue balik baca hasil audit. Tim keamanan sudah nyalin konfigurasi lamanya, izin yang masih tercantum juga sudah diperiksa. LEGACY-REVIEW ternyata bukan akun yang bisa login. Itu identitas layanan yang dulu dipakai waktu migrasi arsip.

Izin panel pratinjau yang tersisa cuma tercatat di konfigurasi historis. Di sistem yang sekarang jalan, akun itu enggak punya token aktif. Minta dokumen juga enggak bisa.

"Jadi akun ini sudah mati?" kata sabit. Tangan transparannya masih megang HP, videonya jalan terus.

"Secara fungsi, iya."

"Kasihan. Belum sempat punya channel YouTube."

"Lu mau bikinin channel buat akun mati?"

"Kontennya pasti misterius."

Hasil auditnya gue simpan. LEGACY-REVIEW enggak jelasin pesan anonim itu. Tapi audit ini tetap penting, soalnya kami jadi enggak asal nuduh akun lama cuma karena namanya kedengaran mencurigakan.

Rina kirim pesan. Dia mau bahas hasilnya langsung. Gue iya-in aja.

Ruang koordinasinya kecil, enggak ada jendela. Rina, Naufal, gue. Sabit gue taruh di atas meja, persis di samping gelas kopi Naufal.

"Jangan dekat-dekat," kata Naufal.

"Gue enggak minum kopi."

"Bilahmu hampir masuk gelas."

"Dia penasaran."

Rina buka hasil audit. "LEGACY-REVIEW tidak memiliki akses aktif. Izin yang tersisa hanya metadata konfigurasi lama. Kita tidak menemukan bukti bahwa akun tersebut membaca cache PAPERCLIP."

"Berarti coret dari daftar jalur aktif," kata gue.

"Untuk sementara, iya."

Naufal buka diagram sistem. "Masih ada hal lain yang perlu diperiksa. Panel pratinjau bukan satu-satunya tempat dokumen bisa muncul."

Gue nengok. "Apa lagi?"

"Transkripsi rapat."

Rina diam sebentar. "Ruang ini memakai perangkat transkripsi otomatis untuk membuat catatan rapat. Fitur itu biasanya aktif kalau rapat membutuhkan notulen cepat."

Gue lihat perangkat kecil di tengah meja. Dari tadi di situ aja, gue enggak merhatiin.

"Rapat kita yang kemarin?" kata gue.

Rina periksa jadwal. "Seharusnya tidak. Kita tidak meminta transkripsi."

Naufal besarin catatan perangkatnya. "Permintaan transkripsi memang tidak tercatat sebagai permintaan manual. Tapi perangkat ruangan memiliki mode pencatatan otomatis untuk sesi koordinasi tertentu."

Sabit angkat bilah. "Jadi ruangan ini punya telinga?"

"Perangkat transkripsi merekam audio rapat," kata Naufal.

"Gue lebih suka istilah telinga. Lebih serem."

Rina minta tim fasilitas periksa konfigurasi ruang. Ternyata perangkat transkripsi itu diaktifkan buat uji coba layanan notulensi otomatis. Sesi rapat kami kemarin masuk kategori rapat koordinasi teknis. Sistemnya bikin transkrip sementara, disimpan di antrean pemrosesan sebelum notulen final disetujui.

"Yang bisa lihat antrean itu siapa?" kata gue.

"Petugas notulensi dan administrator layanan," kata Naufal. "Tapi aksesnya harus diperiksa."

"Transkrip rapat kemarin ada?"

Naufal periksa daftar sesi.

Ada satu entri.

MEETING-ROOM-03 — TRANSCRIPTION JOB — COMPLETED

Waktu selesainya tercatat beberapa menit sesudah rapat berakhir.

Rina kerutkan kening. "Tidak ada notulen yang kami minta untuk sesi itu."

"Pekerjaan transkripsi tetap dibuat oleh konfigurasi otomatis," kata Naufal.

Sabit bisik ke gue, "Berarti kemarin kita punya podcast."

"Podcast enggak ada yang subscribe."

"Belum. Kita perlu thumbnail."

Gue abaikan. "Transkripnya bisa kita lihat enggak?"

"Bisa, lewat prosedur audit. Kita jangan ubah atau hapus apa pun dulu."

Transkrip sementaranya dibuka petugas yang berwenang. Salinan auditnya disimpan terpisah.

Isinya enggak lengkap. Beberapa bagian percakapan salah dikenali, nama orang berubah jadi kata acak. Suara sabit tercatat sebagai potongan audio yang enggak bisa diklasifikasikan.

Sabit kelihatan tersinggung. "Dia nulis gue sebagai suara tidak dikenal?"

"Secara teknis, iya," kata Naufal.

"Gue punya nama."

"Nama lu belum ditentukan," kata gue.

Dia diam. "...Poin bagus."

Gue cari bagian percakapan yang bahas cache.

Ketemu kalimatnya.

LEAX: Jangan anggap cache sebagai jawaban. Kita belum tahu siapa yang bisa melihatnya.

Gue baca itu dua kali. Transkripnya memang enggak dikirim ke pengirim anonim, sejauh yang kami tahu. Tapi dia disimpan di antrean notulensi, dan antrean itu punya daftar aksesnya sendiri.

"Berarti seseorang yang punya akses ke antrean bisa tahu isi rapat," kata Rina.

"Bisa," kata Naufal. "Tapi kita belum tahu apakah transkrip itu pernah dibuka."

Sabit angkat bilah. "Jadi pengirimnya mungkin pendengar podcast kita."

"Jangan sebut podcast," kata gue.

"Dokumenter audio?"

"Jangan."

Tim keamanan periksa izin antrean transkripsinya. Enggak semua staf koordinasi bisa buka. Ada tiga kategori akses: administrator sistem, petugas notulensi, sama penanggung jawab layanan transkripsi. Nama orangnya belum dikasih ke gue, auditnya harus jaga prosedur sama privasi staf.

Ya sudah. Gue juga enggak pengen asal dapat nama terus orangnya kena tuduh.

Rina bilang satu hal lagi yang lebih penting. Antrean transkripsi sementaranya enggak otomatis dibersihin sesudah rapat. File-nya tetap ada sampai dipindah ke arsip final atau dihapus sesuai kebijakan retensi.

"File ini disimpan berapa lama?" kata gue.

"Untuk sesi uji coba, masa simpannya belum seragam. Tim sedang memeriksa konfigurasi yang berlaku saat itu."

"Ada catatan siapa yang buka transkripnya enggak?"

"Layanan ini mencatat permintaan akses, tapi belum tentu mencatat apakah isi file dibaca sampai selesai."

Naufal buka lognya.

Ada satu permintaan akses ke antrean transkripsi sesudah rapat berakhir.

Satu.

Waktunya jam 03.11.

Rapatnya malam sebelumnya. Akses itu pakai akun petugas notulensi, bukan akun anonim.

"Pemilik akunnya siapa?" kata gue.

"Tim audit akan mencocokkan pemegang akun dan perangkat yang digunakan. Kita belum bisa menyimpulkan orangnya dari nama akun saja."

"Bagus."

Sabit buang napas. "Kenapa semua petunjuk selalu ada bagian 'belum bisa disimpulkan'-nya?"

"Karena kita lagi menyelidiki, bukan ngarang."

"Gue merasa disindir."

"Memang."

Gue bandingin waktu akses transkrip itu sama waktu pesan anonim yang ngingetin kami jangan nganggep cache sebagai sumber.

Pesan anonimnya masuk enggak lama sesudah permintaan akses transkrip tercatat. Jaraknya dekat. Cukup dekat buat diperhatikan.

Tapi itu bukan bukti orang yang buka transkrip yang kirim pesan. Bisa aja aksesnya buat kerjaan rutin. Bisa juga pengirimnya tahu isi rapat dari jalur lain.

Rina minta kami enggak sebar informasi soal permintaan akses itu di luar tim audit. "Kalau kita menyebut ada satu akses, orang bisa langsung menuduh pemilik akun."

"Gue enggak akan sebut nama," kata gue.

Sabit angkat bilah. "Kalau gue sebut dia 'si pembuka transkrip'?"

"Jangan."

"'Sang pendengar'?"

"Jangan juga."

"'Admin podcast'?"

Gue tunjuk dia. "Lu diam lima menit."

Sabit diam.

Dua detik.

"Bisa empat?"

Sebelum rapat selesai, tim audit kirim pembaruan awal. Permintaan akses jam 03.11 itu dari akun petugas notulensi yang memang tugasnya periksa antrean transkripsi. Perangkatnya tercatat terminal kantor yang dipakai bergantian sama beberapa petugas.

Enggak ada bukti akun itu disalahgunakan. Enggak ada bukti pengguna terminal itu pengirim anonim.

Tapi permintaan itu buktiin satu hal. Transkrip rapatnya enggak cuma dibuat. Setidaknya sekali, file itu diminta lewat jalur akses yang sah.

"Jadi seseorang bisa mengetahui pembahasan kita dari transkrip," kata Naufal.

"Bisa," kata gue. "Tapi belum tentu orang yang sama sama pengirimnya."

Rina angguk. "Kita perlu tahu siapa yang menggunakan terminal pada waktu itu, dan apakah transkrip sempat diekspor atau diteruskan."

"Periksa juga ada salinan otomatisnya enggak," kata gue.

Sabit angkat bilah. "Kalau ternyata yang kirim pesan itu orang yang cuma mau ngoreksi istilah?"

"Bisa aja."

"Kalau dia penggemar kita?"

"Bisa aja."

"Kalau dia mau kolaborasi?"

Gue berdiri. "Lu cepat banget cari sponsor."

Kami keluar dari ruang koordinasi. Di koridor gue berhenti, nengok lagi ke perangkat transkripsi yang masih di atas meja.

"Mode otomatisnya matikan buat sesi berikutnya," kata gue ke Rina. "Sampai audit selesai."

"Sudah saya minta tim fasilitas menonaktifkannya."

Sabit angkat bilah. "Kalau gitu mulai sekarang kita rapat di luar aja."

"Kenapa?"

"Biar enggak ada yang dengar."

Gue lihat dia. "Rapat di luar orang tetap bisa dengar."

"Berarti rapat di dimensi lu."

"Lu mau rapat dikelilingi stok makanan?"

"Gue bisa fokus."

"Lu bakal habisin semuanya."

"Gue bisa multitasking."

Gue ketawa, jalan ke lift. Di HP gue pesan anonim yang lama masih kebuka.

Petunjuk barunya begini: rapat yang kami kira tertutup ternyata bikin transkrip otomatis, dan transkrip itu sempat diminta pakai akun resmi. Itu jelasin satu kemungkinan gimana pembahasan kami bisa diketahui orang lain.

Siapa yang baca, belum tahu. Informasinya diteruskan enggak, belum tahu. Pembacanya pengirim anonim atau bukan, juga belum tahu. Pengirimnya sengaja pakai jalur itu atau dia cuma tahu sistem yang dipakai, sama-sama belum tahu.

Yang jelas sekarang satu. Rapat tertutup enggak selalu berarti percakapannya cuma diketahui orang yang hadir.

Kami baru belajar itu. Caranya agak memalukan sih.

Bersambung.
