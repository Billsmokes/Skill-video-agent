[🇺🇸 EN](README.en.md) · [🇨🇳 简中](README.zh-CN.md) · [🇯🇵 日本語](README.ja.md) · [🇰🇷 한국어](README.ko.md) · [🇫🇷 FR](README.fr.md) · [🇧🇷 PT-BR](README.pt-BR.md) · [🇹🇷 TR](README.tr.md) · [**🇮🇩 ID**](README.id.md)

# 🎬 Stickman Video Director

Ubah topik, artikel, atau naskah apa pun menjadi video animasi stickman untuk channel YouTube tanpa tampil di kamera: visual, narasi, subtitle, dan efek suara disusun otomatis menjadi video siap publikasi. Gratis dan open source lisensi MIT (Anda hanya membayar API pihak ketiga yang Anda pilih sendiri, mis. Gemini, Claude, ElevenLabs). Dibuat untuk channel penjelasan sains, psikologi gelap, fabel teknologi, kisah viral, dan storytelling.

**11 gaya visual** — A1–A6 untuk Director Mode, B1–B5 untuk Autopilot Mode, A7 segera hadir. Galeri lengkap dengan GIF/MP4 pratinjau ada di file detail di akhir; skill operasionalnya sendiri adalah `skills/directing-stickman-videos/SKILL.md` di repo ini.

Upstream: https://github.com/kaomei/stickman-video-director

<a id="creation-modes"></a>

## Dua mode pembuatan video

**Ingin mengontrol setiap shot? Pilih A · Director Mode. Ingin video jadi tanpa merangkai adegan sendiri? Pilih B · Autopilot Mode.** Satu proyek, dua alur kerja.

|  | A · Director | B · Autopilot |
|:---|:---|:---|
| Cara kerja | Anda mengendalikan produksi, AI menyusun arahan: storyboard dan prompt, lalu Anda membuat klip dan mengedit. | Berikan topik atau kebutuhan, terima video jadi: ilustrasi, narasi, subtitle, animasi ringan, dan penggabungan dikerjakan otomatis. |
| Durasi | Diutamakan video pendek, 30 detik–3 menit; lebih panjang dibuat per bagian. | Diutamakan video panjang bernarasi 10 menit ke atas; juga mendukung video pendek dan cerita bersambung. |
| Alat | Asisten AI pendukung Skill untuk merencanakan; klip di Google Flow, Runway, Luma, Kling, dll.; susun di CapCut atau Premiere. | Codex, Claude Code, Cursor, atau agen coding AI lain dengan akses file/terminal untuk menghubungkan pembuatan materi dengan rendering lokal. |
| Visual | Animasi per adegan: gerakan, arahan kamera, interaksi karakter. | Storyboard ilustrasi + animasi lokal: ekspresi, reaksi, gerakan objek mengikuti narasi, plus pergantian adegan, zoom, pergeseran. Gerakan kamera atau kemunculan teks saja tidak dihitung animasi adegan. |
| Hasil | Rancangan penyutradaraan, storyboard, prompt video per bagian, arahan suara. | File video lengkap dengan narasi, subtitle, animasi ringan. |

Kedua mode bisa dimulai dari topik mentah, tautan web, atau naskah lengkap. Rasio aspek (9:16, 16:9, 1:1), bahasa narasi, dan suara bebas dipilih; durasi di atas rekomendasi, bukan batas mutlak. Director Mode berjalan di jendela percakapan AI standar; Autopilot butuh agen yang bisa membaca/menulis file dan menjalankan perintah.

Agar hasil sedekat mungkin dengan contoh, penulis menyarankan **Codex** (contoh di proyek ini dibuat dan diuji di sana). Claude Code, Cursor, Antigravity, dan agen lain bisa memasang Skill ini, tetapi perbedaan model, konfigurasi alat, dan eksekusi dapat mengubah hasil.

<a id="quick-start"></a>

## Mulai di sini

Kirim pesan berikut ke asisten AI Anda:

```text
Tolong pasangkan Skill ini:
https://github.com/kaomei/stickman-video-director

Setelah berhasil dipasang, segera baca SKILL.md yang terpasang.
Jelaskan dengan bahasa sederhana hasil dari kedua mode,
alat yang diperlukan, serta alur pembuatannya.
Berikan contoh permintaan yang bisa saya sesuaikan.
Berdasarkan kebutuhan saya, jelaskan apa yang masih kurang
dan langkah berikutnya secara konkret.
```

<a id="director-start"></a>

### A · Director: prompt video per adegan

```text
Gunakan mode Director / mode A untuk mengubah topik,
teks, atau kebutuhan berikut menjadi video stickman:
[Tulis topik, tempel teks, atau jelaskan kebutuhan Anda]

Kebutuhan: horizontal 16:9, gaya A3 "Gua Prasejarah".
Buat 30 detik dulu.
Berikan rancangan penyutradaraan terlebih dahulu.
Setelah saya setujui, berikan prompt video untuk setiap bagian.
```

Alur: topik/kebutuhan → naskah cerita → konfirmasi tiga tampak karakter bila diperlukan → prompt adegan terperinci → Anda hasilkan klip dan edit manual. Rancangan mencakup struktur cerita, narasi per bagian, gerakan, kamera, arahan suara. Salin prompt satu per satu ke [Google Flow](https://flow.google.com/) atau generator video lain, lalu tambahkan subtitle dan selesaikan di CapCut/editor lain. Panduan video pertama: https://x.com/CrazyKaomei/status/2102311241046008268

<a id="autopilot-start"></a>

### B · Autopilot: dari satu permintaan menjadi video lengkap

```text
Gunakan mode Autopilot / mode B untuk mengubah topik, artikel,
postingan, berita, atau kebutuhan berikut menjadi video
yang menarik untuk YouTube:
[Tempel konten atau tautan, atau jelaskan kebutuhan video promosi]

Kebutuhan: 5–10 menit, horizontal 16:9, gaya B1
"Seni Garis Minimalis", dengan narasi, subtitle, dan efek suara.

Periksa dahulu konfigurasi gambar, suara, dan penggabungan video.
Lalu berikan naskah dan contoh video 20 detik dengan audio.
Setelah saya setujui, selesaikan seluruh video secara otomatis,
dengan visual mengikuti ritme narasi. Kirim file video lengkap,
tanpa perlu saya rangkai per bagian secara manual.
```

Alur: topik/konten/kebutuhan → setujui naskah → setujui contoh 20 detik dengan audio → produksi otomatis → terima video lengkap. Saat pertama digunakan, asisten memeriksa konfigurasi dan menjelaskan yang belum tersedia serta cara melengkapinya. Bagian gambar/suara yang kurang cocok bisa disesuaikan tanpa mengulang bagian yang sudah disetujui.

**Tahap akhir opsional kedua mode:** setelah video final disetujui, lanjutkan ke Kit Thumbnail & Publikasi di bawah untuk sampul segaya dan teks unggahan, atau selesai di sini. Tidak perlu berganti mode atau menginstal ulang.

<a id="style-gallery"></a>

## Pilihan gaya sekilas

### A · Director (klip animasi hasil generate)

- **A1 Hitam Putih Klasik** — garis hitam di putih atau putih di hitam, sedikit warna cerah; metafora visual (kecemasan sebagai sangkar, perhatian sebagai baterai habis). Untuk sains, psikologi, pengembangan diri, bisnis. Varian A1.1 hitam-di-putih, A1.2 putih-di-hitam.
- **A2 Pop Modern** — tokoh kupluk merah/kaus kuning yang langsung dikenali. A2.1 Teknologi Minimalis: ruang putih, kisi samar, antarmuka kaca, cahaya sian. A2.2 Cerita Berwarna: latar kaya, kedalaman, cahaya suasana. Untuk alat AI, teknologi, tutorial, pertumbuhan pribadi, keseharian, petualangan.
- **A3 Gua Prasejarah** — garis kasar, warna bumi, reaksi besar; masalah modern di gua/api unggun/kulit binatang (terinspirasi @Zenn0009). Untuk satire kerja, sifat manusia, pengandaian prasejarah, komedi gelap, fabel, belajar bahasa Inggris anak.
- **A4 Cerita Hangat** — latar keseharian berwarna (stasiun, kamar, kafe), cahaya lembut, gestur sederhana, close-up emosional. Untuk hubungan, emosi, kebiasaan, pertumbuhan diri, cerita hangat yang mengakui cemas dan lelah.
- **A5 Kartun Sejarah** — kepala putih bulat, garis tegas, latar zaman berwarna; busana/bangunan menetapkan masa (samurai Edo, Mesir Kuno). Untuk sejarah dunia, peradaban, keseharian masa lalu, tokoh sejarah, sejarah jenaka. Kontribusi: Lawal Ridwan / @leksautomate.
- **A6 Amber Noir** — sosok berhoodie oranye, sorotan ambar, bayangan ungu tua, kota berlapis, kamera terkendali (terinspirasi @IfverseTales). Untuk pengandaian, fabel modern, psikologi, penemuan mengejutkan, cerita berbalik arah.
- **A7 Segera hadir** — gaya Director baru sedang dilatih; rencana upstream membukanya di 5.000 GitHub Stars.

### B · Autopilot (storyboard ilustrasi + animasi lokal ringan)

- **B1 Seni Garis Minimalis** — kertas nyaris putih, goresan hitam hidup, sedikit properti berwarna, teks inti berguna. Untuk penjelasan YouTube, pendidikan, psikologi, pengembangan diri, cerita kerja, pengenalan produk.
- **B2 Gambar Tangan Berwarna** — garis tipis, warna lembut, kertas hangat, takarir kertas gading, metafora ilustrasi (terinspirasi @PsychToonsHQ). Untuk psikologi sehari-hari, tidur, kebiasaan, perhatian, pertumbuhan diri.
- **B3 Gaya TV Retro** — tokoh putih-abu membulat di layar gelap, cahaya tipis, garis pindai, teks putih bersih (terinspirasi @BradikininVideos). Untuk sains keseharian, psikologi, perilaku hewan, fakta unik, misteri pendek.
- **B4 Thriller Bertahan Hidup** — kepala putih bulat, sarung tangan putih, pembuka setengah berbayang, close-up mengusik, ancaman dari gelap; ambiens pelan + SFX selaras cerita di bawah narasi (terinspirasi @BeanieSurvives). Untuk aturan bertahan hidup, legenda urban, pelarian bencana, ketegangan berkejutan.
- **B5 Penjelasan dengan Karakter** — pembawa acara khas di sudut layar, manusia lidi memperagakan ide; kertas hangat, teks hitam-merah tegas, bobot/gerak memantul/properti berubah bentuk; narasi memimpin dengan gerak bibir, ekspresi, takarir, SFX tepat aksi, musik ringan. Untuk penjelasan, psikologi sehari-hari, pengamatan kehidupan, budaya pop, komentar jenaka. Karakter terkenal sebagai pembawa acara memerlukan izin.

<a id="thumbnail-publishing-kit"></a>

## Kit Thumbnail CTR Tinggi & Publikasi (paket penutup opsional)

Untuk kedua mode. Setelah video final disetujui, asisten menawarkan paket ini — setujui atau lewati tanpa menunda penyerahan; tidak perlu menyalin prompt, tapi bisa juga diminta langsung dengan pemicu di bawah. Isinya:

- **Gambar thumbnail**: satu sampul lanskap 16:9 sesuai karakter, gaya, palet, dan konflik yang disetujui — dibuat langsung bila alat gambar tersedia dan biaya yang diperlukan disetujui; bila tidak, kendala dijelaskan dan paket teks tetap diserahkan.
- **5 variasi judul** berpotensi CTR tinggi: maksud pencarian, celah rasa penasaran, daya tarik luas.
- **Deskripsi & SEO**: ringkasan topik, tag relevan, penanda waktu hanya dari hasil edit akhir/lini masa terverifikasi.
- **Pemantik komentar tersemat**: satu pertanyaan yang mengundang diskusi tulus.
- **Checklist sebelum publikasi**: area aman ponsel, kontras, akurasi konten, status pemeriksaan hak materi. Kelulusan Content-ID dan kelayakan monetisasi **tidak dijamin**.

Prinsip desain: kontradiksi visual kuat, siluet bersih, tipografi terbaca di ponsel. Permintaan lebih awal dari naskah yang disetujui menghasilkan draf dengan pemeriksaan hasil edit akhir tertunda. Tidak ada unggahan/publikasi otomatis; unduh sampul dan salin teks ke YouTube Studio atau TikTok sendiri.

```text
Buat Kit Thumbnail & Publikasi untuk video ini:
- 1 gambar thumbnail lanskap 16:9 yang sesuai dengan gaya yang disetujui
- 5 opsi judul YouTube
- Deskripsi, tag relevan, dan penanda waktu terverifikasi jika tersedia
- 1 pertanyaan interaksi untuk komentar tersemat
- Checklist sebelum publikasi dengan pemeriksaan tertunda yang ditandai jelas
```

<a id="faq"></a>

## Tanya jawab

**Benar-benar gratis?** Ya — MIT, bebas pribadi/komersial, tanpa langganan. Anda hanya membayar API pihak ketiga sendiri (mis. Google Gemini, Claude, ElevenLabs) sesuai model yang dihubungkan.

**Konsistensi karakter?** Autopilot (B) membuat aset gambar karakter sebelum produksi dan memakainya ulang antaradegan, jadi relatif konsisten. Director (A) mengandalkan teks-ke-video; untuk gaya rambut/pakaian rumit, tambahkan gambar referensi karakter stickman dan terus gunakan di klip berikutnya.

**Alat/model apa?** Codex disarankan (lihat di atas). Contoh penulis memakai model gambar bawaan GPT tanpa API gambar tambahan; agen lain memakai alat gambar yang tersedia. Pembawa acara B5 orang nyata/kompleks butuh gambar hasil generate atau yang disetujui, bukan pengganti gambar kode. Kredit suara contoh (Tim, Bodi, Fola, Brian, Pharaoh 3, Claire) menunjukkan sumber contoh, bukan layanan wajib — atur layanan pilihan dan periksa sampel pendek sebelum video lengkap. Preset gaya titik awal, bukan batasan: font, efek teks, bahasa, tata letak bisa diubah atas permintaan.

**Tanpa naskah jadi?** Bisa. Tempel ide kasar, tautan berita, atau artikel utuh; sutradara mengambil konflik utama, menulis hook 3 detik, menyusun cerita dan shot sesuai topik, durasi, gaya, dengan timing komedi dan arahan narasi.

**Retensi penonton?** Tiga alat: hook 3 detik (pembuka sebagai kontradiksi visual/celah rasa ingin tahu), metafora visual untuk konsep abstrak (kecemasan roda hamster menyusut, burnout baterai 1%), ritme dengan jeda terstruktur, shot reaksi, petunjuk SFX.

**Monetisasi?** Naskah, ritme, dan penataan visual orisinal membantu menghadapi kebijakan "Reused Content"/konten AI minim usaha, tetapi kelayakan tidak pernah dijamin (lihat checklist kit di atas).

**Perlu coding/GPU?** Tidak. Director Mode percakapan biasa; Autopilot berjalan percakapan di agen coding, pembuatan berat lewat API cloud atau rendering prosedural, bukan perangkat keras lokal.

## Komunitas, peta jalan, sponsor

- Komunitas Telegram: https://telegram.me/stickmanskill — minta gaya (tautan referensi visual + niche) atau kirim video jadi untuk ditampilkan di README dan channel YouTube resmi.
- Penulis di X: [@CrazyKaomei](https://x.com/CrazyKaomei) (alur produksi harian, alat otomatisasi, SOP pertumbuhan channel); dukung proyek lewat https://telegram.me/CrazyKaomei
- Peta jalan upstream berbasis bintang: 1.000 Director Mode + 5 gaya inti rilis; 3.000 Autopilot rilis; 5.000 rencana 5–10 gaya baru + editor massal Shorts/TikTok satu klik; 7.500 rencana 1.000+ prompt naskah + 200+ SFX/transisi bebas royalti; 10.000 rencana Web Studio serba lengkap. Gaya terencana dan sponsor API (SJolt, APIMart, Renoise) ada di file detail — copy sponsor adalah pemasaran upstream, bukan rekomendasi; verifikasi harga sebelum mengeluarkan uang.

## Lisensi

MIT — bebas menggunakan, mengubah, mendistribusikan, dan memakai secara komersial; sertakan pemberitahuan hak cipta dan lisensi saat mendistribusikan proyek atau bagian pentingnya. Disediakan "apa adanya", tanpa jaminan. Ketentuan lengkap: https://github.com/kaomei/stickman-video-director/blob/main/LICENSE

## Detail Files

- `~/workspace/custom-skills/video/stickman-video-director-id-styles-a-detail.md` — galeri lengkap A1–A7: tampilan, kegunaan, judul contoh, kredit inspirasi, URL GIF/MP4 pratinjau. Buka dengan `muse.read` saat memilih atau membangun gaya Director Mode.
- `~/workspace/custom-skills/video/stickman-video-director-id-styles-b-detail.md` — galeri lengkap B1–B5: tampilan/suara, kegunaan, judul contoh, kredit narator/inspirasi, URL GIF/MP4 pratinjau. Buka dengan `muse.read` saat memilih atau membangun gaya Autopilot.
- `~/workspace/custom-skills/video/stickman-video-director-id-thumbnail-faq-detail.md` — enam contoh sampul thumbnail dengan keterangan, plus redaksi FAQ upstream lengkap. Buka dengan `muse.read` saat membangun Kit Thumbnail & Publikasi atau saat jawaban FAQ butuh teks aslinya.
- `~/workspace/custom-skills/video/stickman-video-director-id-sponsors-roadmap-detail.md` — copy sponsor API (SJolt, APIMart, Renoise), peta jalan bintang, daftar gaya terencana. Buka dengan `muse.read` hanya saat ditanya sponsor, milestone, atau gaya terencana.
