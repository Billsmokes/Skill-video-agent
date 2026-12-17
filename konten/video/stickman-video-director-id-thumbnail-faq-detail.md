# Stickman Video Director — Detail Thumbnail & FAQ

Enam contoh sampul Kit Thumbnail dan redaksi FAQ lengkap dari README.id.md upstream. Isi kit dan ringkasan FAQ ada di README utama; buka file ini saat membangun kit atau saat jawaban FAQ butuh teks aslinya.

## Contoh thumbnail (prinsip: kontradiksi visual kuat, siluet bersih, tipografi terbaca di ponsel)

- **NO CAMERA?** — stickman sketsa tangan ekspresif dan kamera dicoret; satu pertanyaan sederhana, satu simbol jelas. `assets/readme/thumbnails/no-camera.jpg` — https://cdn.jsdelivr.net/gh/kaomei/stickman-video-director@ae1685ba812f9686463f319fe6f0d4eb7d581433/assets/readme/thumbnails/no-camera.jpg
- **THE FIRST JOB** — karakter prasejarah menghadapi rintangan batu raksasa; awal cerita dengan rintangan sangat besar. `assets/readme/thumbnails/first-job.jpg` — https://cdn.jsdelivr.net/gh/kaomei/stickman-video-director@ae1685ba812f9686463f319fe6f0d4eb7d581433/assets/readme/thumbnails/first-job.jpg
- **SAMURAI VS TAXES** — samurai cel shading, jalanan Edo, huruf serif terinspirasi cetak cukil kayu; kostum zaman, latar, tipografi selaras. `assets/readme/thumbnails/a5-samurai-taxes.jpg` — https://cdn.jsdelivr.net/gh/kaomei/stickman-video-director@ae1685ba812f9686463f319fe6f0d4eb7d581433/assets/readme/thumbnails/a5-samurai-taxes.jpg
- **YOU vs YOU** — stickman hitam kecil berhadapan versi raksasa dirinya, aksen merah; satu konflik lewat perbedaan skala ekstrem. `assets/readme/thumbnails/a1-you-vs-you.jpg` — https://cdn.jsdelivr.net/gh/kaomei/stickman-video-director@ae1685ba812f9686463f319fe6f0d4eb7d581433/assets/readme/thumbnails/a1-you-vs-you.jpg
- **BUSY ≠ BETTER** — karakter bertopi merah tertimbun kartu pekerjaan vs satu tugas jelas; sibuk atau efektif langsung terlihat. `assets/readme/thumbnails/a2-busy-vs-better.jpg` — https://cdn.jsdelivr.net/gh/kaomei/stickman-video-director@ae1685ba812f9686463f319fe6f0d4eb7d581433/assets/readme/thumbnails/a2-busy-vs-better.jpg
- **3AM. AGAIN.** — menggulir ponsel larut malam, cahaya layar biru, tulisan tangan lembut; adegan akrab, cahaya lukis. `assets/readme/thumbnails/a4-3am-again.jpg` — https://cdn.jsdelivr.net/gh/kaomei/stickman-video-director@ae1685ba812f9686463f319fe6f0d4eb7d581433/assets/readme/thumbnails/a4-3am-again.jpg

## FAQ lengkap (redaksi upstream)

### Q1. Apakah ini benar-benar 100% gratis? Ada biaya tersembunyi?
Ya, gratis dan open source lisensi MIT, bebas untuk proyek pribadi maupun komersial, tanpa biaya langganan (berbeda dari SaaS tertutup US$30–60/bulan). Anda hanya membayar penggunaan API pihak ketiga sendiri (mis. Google Gemini, Claude, ElevenLabs) sesuai model yang dihubungkan.

### Q2. Bagaimana menjaga konsistensi karakter?
Mode B Autopilot memakai produksi berbasis kode: aset gambar karakter dibuat sebelum produksi dan dipakai ulang di berbagai adegan, sehingga penampilan relatif konsisten. Mode A Director terutama mengandalkan teks-ke-video; bila gaya rambut, pakaian, atau ciri lain rumit, tambahkan satu gambar referensi karakter stickman dan terus gunakan pada klip berikutnya.

### Q3. Alat/model apa yang sebaiknya dipakai?
Codex direkomendasikan: contoh Mode B penulis dibuat dan diuji di Codex, tanpa perlu menulis kode sendiri; agent lain bisa berbeda hasil karena model, konfigurasi alat, dan eksekusi. Contoh penulis memakai model gambar bawaan GPT tanpa API tambahan; agent lain memakai alat gambar di lingkungannya. Pembawa acara B5 berupa orang nyata/karakter kompleks harus memakai gambar yang dihasilkan atau disetujui, bukan wajah pengganti gambar kode. Kredit suara menunjukkan sumber contoh, bukan layanan wajib; atur layanan pilihan lalu periksa sampel pendek sebelum video lengkap. Preset gaya adalah titik awal: font, efek teks, bahasa, dan tata letak bisa diubah atas permintaan.

### Q4. Bisakah membuat video tanpa naskah jadi?
Ya: tempel ide kasar, pemikiran spontan, tautan berita, atau artikel blog lengkap. Sutradara AI mengambil konflik utama, menulis hook 3 detik, menyusun cerita dan shot sesuai topik, durasi target, dan gaya pilihan, dengan timing komedi dan arahan narasi.

### Q5. Bagaimana retensi penonton dijaga?
Hook 3 detik (kalimat pembuka jadi kontradiksi visual/celah rasa ingin tahu), metafora visual (kecemasan sebagai roda hamster menyusut, burnout sebagai baterai 1%), serta ritme dan jeda komedi: jeda terstruktur, shot reaksi, petunjuk SFX meniru timing kreator seperti Casually Explained. Bukan ilustrasi harfiah teks-ke-gambar.

### Q6. Bisakah dimonetisasi di YouTube dan TikTok?
Upstream mengklaim ya: alur cerita khusus, ritme narasi unik, dan penataan visual orisinal membantu menghindari kebijakan "Reused Content"/konten AI minim usaha, dan ratusan channel disebut berhasil monetisasi lewat YPP. Klaim ini tidak menjamin kelayakan — checklist kit secara eksplisit menyatakan kelulusan Content-ID dan monetisasi tidak dijamin.

### Q7. Perlu bisa coding atau GPU mahal?
Tidak. Director Mode lewat percakapan di asisten AI pendukung Skill. Autopilot Mode berjalan di agen coding AI (Claude Code, Codex, Cursor) dengan permintaan sederhana (upstream menyebut bahasa Inggris); pembuatan visual berat ditangani API cloud ringan atau rendering prosedural, bukan perangkat keras lokal.
