---
name: video-studio
description: "Skill induk untuk membuat video pendek (Shorts/Reels/TikTok, 9:16) memakai tool apa pun yang tersedia: Blender (3D), model AI video lewat konektor (mis. fal.ai, Veo, Runway, Kling), animasi berbasis kode (Remotion, HTML/Canvas, MoviePy, Manim), FFmpeg, TTS, Whisper, dan generator gambar. Juga dipakai saat pengguna meminta video production, AI video, video generation, AI avatar, talking head video, programmatic video, video template, explainer video, product demo video, feature demo video, in-app demo, video pipeline, copy this edit, match this video style, reverse-engineer this video, atau edit like this reference. Skill ini memeriksa tool yang tersedia, memilih jalur terbaik (router pipeline video), merencanakan, membuat, memeriksa kualitas sendiri, dan melarang hasil bergaya low-poly atau kasar. Untuk strategi konten video dan apa yang diposting, lihat social. Untuk iklan video berbayar, lihat ad-creative."
metadata:
  version: 3.0.0
  merged_from: video v2.4.0 (digabung 6 Des 2026; laporan audit ~/workspace/custom-skills-audit-2026-12-06.md §3.1 V1)
---

# Video Studio

Satu skill untuk seluruh alur pembuatan video, apa pun tool yang dimiliki agent.
Alur: **cek tool -> pilih jalur -> rencana -> buat -> rakit -> QA -> serahkan.**

## Aturan emas
1. Jangan mengklaim sudah merender atau membuat video jika belum benar-benar menghasilkan file.
   Jika tool tidak ada, katakan jujur dan beri alternatif (lihat Langkah 0).
2. Selalu lihat hasil sendiri (frame sampel) sebelum menyerahkan.
3. Dilarang tampilan low-poly, flat shading, geometri berfaset, tepi bergerigi, warna polos
   tanpa material, atau latar abu polos, kecuali pengguna memang memintanya.
4. Minta persetujuan pengguna sebelum memakai layanan berbayar atau mengunggah data pribadi.
   Jangan menampilkan atau menyimpan API key di output.
5. Hormati hak cipta dan orang nyata: tidak memakai musik/gambar berhak cipta tanpa izin,
   tidak membuat video menyesatkan yang meniru wajah atau suara orang nyata.

## Tujuan video (Video Goal) — kumpulkan dulu sebelum memilih jalur
Diambil dari skill `video` (induk lama): jangan mulai dari tool, mulai dari tujuan.
Tanyakan hanya yang belum jelas (maksimal 3 pertanyaan); sisanya nyatakan sebagai asumsi.

**Cek konteks product marketing dulu:** bila ada `.agents/product-marketing.md`
(atau `.claude/product-marketing.md`, atau `product-marketing-context.md` di setup lama),
baca dulu sebelum bertanya. Pakai konteks itu dan tanyakan hanya info yang belum tercakup.

### 1. Video Goal
- Jenis video apa? (Product demo, explainer, testimonial, social clip, ad, tutorial)
- Target platform? (YouTube, TikTok/Reels/Shorts, website, ads, sales deck)
- Durasi yang diinginkan?

### 2. Production Approach
- Butuh presenter manusia? (AI avatar vs. voiceover vs. screen recording)
- Ada footage atau aset yang sudah ada? (Screenshot, logo, UI produk)
- Butuh footage yang digenerate? (Scene AI, B-roll)
- Sekali pakai atau template untuk dipakai berulang?

### 3. Technical Context
- Tech stack? (Node.js, Python, dsb.)
- Ada API key untuk tool video?
- Batasan budget? (Beberapa tool menagih per menit video)

**Pertanyaan penutup bila masih ada yang menggantung:**
1. Jenis video apa yang dibutuhkan? (Demo, explainer, social clip, ad, tutorial)
2. Butuh presenter manusia atau cukup voiceover/teks?
3. Sekali pakai atau template berulang?
4. Platform apa? (Menentukan aspect ratio dan durasi)
5. Ada aset yang sudah ada? (Screenshot, footage, naskah)
6. Berapa budget untuk tool video?

## Karakter hirup (stickman/kartun 2D — wajib untuk video karakter)
Aturan ini dari repo `mromidev/claude-animated-shorts` (MIT, dicek 16 Nov 2026; laporan ukur
disimpan di `~/workspace/imagine_media/references/claude-animated-shorts/`). Karakter 2D
terasa hidup bukan karena dunia 3D, tapi karena sistem gerak yang diukur angkanya:
- **Jalan on-ones**: karakter yang bergerak berubah tiap frame (tanpa pose ditahan 2-3 frame).
  Langkah 9-12 frame; badan naik-turun (bob) 3-7% dari tinggi, terendah pas kaki menapak;
  condong (lean) 1-7° ke depan seirama bob; paha ayun ±35-45°; **kaki yang menapak TIDAK
  menggeser** (planted) + bayangan kontak lembut di bawah kaki.
- **Kedip tiap 0,5-1,5 detik** (3-4 frame); kedip menutupi momen ganti ekspresi.
- **Reaksi 0-3 frame SEBELUM kata** diucapkan; ganti ekspresi instan (1 frame).
- **Antisipasi + impact**: lompat = jongkok dulu 2-3 frame; pukulan/tujahan = tahan ~6 frame
  lalu dorong 1 frame; dampak (flash/ring) tepat di kata yang bersangkutan.
- **Idle = diam itu benar**: karakter yang menunggu cukup beku (jangan goyang-goyang tanpa
  alasan); hanya idle yang termotivasi (mis. kepala terkulai pelan 10-15°).
- **Kamera tidak pernah diam**: tiap hold merayap (push-in pelan 0,15-0,35%/frame); gerak
  glide smootherstep 18-40 frame; potongan hanya untuk lompatan besar; roll 4-5°; prop
  foreground di ~1/3 shot; DOF fokus ke mata di close-up.
- **TANAH (aturan user 18 Nov 2026, berlaku untuk Shorts + Reels)**: di scene ngobrol/berdiri,
  garis tanah/horizon harus TETAP DATAR dan DIAM — kamera creep hanya push-in (scale) atau
  glide lateral yang menjaga horizon level; DILARANG roll atau bob vertikal yang membuat
  tanah terlihat miring seperti tanjakan/turunan. Permukaan tanah BERVARIASI tiap scene
  sesuai tempatnya — batu bata, aspal, rumput, tanah — jangan tanah (dirt) melulu.
- **LANGIT (aturan user 18 Nov 2026, berlaku untuk Shorts + Reels)**: langit harus SESUAI
  waktu di scenenya — siang/sore/malam (warna, matahari/bulan, cahaya) — termasuk ada
  tidaknya burung di langit; jangan langit siang generik di scene malam, atau sebaliknya.
- **PROPERTI/DETAIL (aturan user 18 Nov 2026, berlaku untuk Shorts + Reels)**: tiap scene
  kudu aya komponen detail nu SESUAI UKURAN jeung karakterna — lampu jalan, korsi, meja,
  pager, tangkal, jsb. — supaya karasa dunya kartun beneran, lain latar kosong; skala
  properti kudu konsisten jeung tinggi karakter di scene nu sarua. Mun hiji properti teu
  bisa dijieun, paké nu PALING MIRIP (closest similar) — ulah ngosongkeun scenena.
- **FRAMING/SHOT (aturan user 18 Nov 2026, berlaku untuk Shorts + Reels)**: shot ulah
  deukeut teuing — jaga jarak framing nu pas supaya karakter jeung scenena kabaca jelas
  (medium/wide saluyu jeung kebutuhan scene, lain close-up nu motong konteks).
- **CLOSE-UP (aturan user 18 Nov 2026, berlaku untuk Shorts + Reels)**: close-up HANYA di
  momen berdampak — reaksi lucu, momen "sadar", ketegangan, detail penting, keputusan/ide,
  emosi cerita, hook pembuka — 1-2 detik tiap close-up, MAKS 1-3 close-up per video 30-45
  detik. Pola: wide → close-up → wide. Kepala 45-60% lebar frame, mata di sepertiga atas,
  latar polos/blur, SATU elemen pendukung (? / keringat / air mata / garis kejut). JANGAN
  close-up saat penonton perlu tahu lokasi/langkah (tutorial), saat banyak karakter
  berinteraksi, atau berturut-turut lebih dari 2x.
- **ULAH NGARUBAH NU GES ALUS (aturan user 18 Nov 2026, berlaku untuk semua kerja)**:
  saat memperbaiki/meningkatkan, ubah HANYA bagian yang cacat — yang sudah bagus jangan
  diutak-atik; jangan merusak yang sudah jalan demi perbaikan di tempat lain. KECUALI
  perubahannya jelas upgrade yang bikin makin alus — itu boleh.
- **Muka**: sistem ekspresi (kami punya 9 varian di TukangBase — kembangkan ke arah 14);
  konstruksi kepala "bean": taper + asimetris + miring, bukan bulet simetris; outline
  tebal-tipis (lebih tebal di sisi bayangan/bawah); muka harus terang (luma ≥0,85).
- **Yang DITOLAK dari repo itu**: dunia 3D three.js (render berat, ~4 fps di 2K), aturan
  "no captions" dan "English only" (kami: karaoke penuh + Bahasa Indonesia + CTA subscribe).
  Frame referensi repo hanya untuk studi gaya — jangan contoh karakter/cerita/shot-nya.

## Langkah 0: Cek kemampuan (lakukan sekali di awal)
Uji, jangan menebak. Catat hasilnya sebagai "inventaris tool".

| Kemampuan | Cara cek | Dipakai untuk |
|---|---|---|
| Terminal/sandbox | jalankan `echo ok` | semua jalur kode |
| Blender | `blender --version` (atau `python -c "import bpy"`) | video 3D |
| FFmpeg | `ffmpeg -version` dan `ffprobe -version` | merakit, konversi, QA |
| Python / Node | `python3 --version`, `node --version` | animasi kode |
| Konektor AI video/gambar/suara | lihat daftar tool/konektor yang aktif | klip AI, aset, voice-over |
| Vision (membaca gambar) | coba lihat satu frame | QA visual |
| Internet | coba akses satu URL | unduh library/aset |

Jika sebagian tidak ada, jangan berhenti. Pakai tabel fallback:

| Kondisi | Yang tetap bisa dilakukan |
|---|---|
| Tanpa terminal dan tanpa konektor video | Serahkan paket produksi: naskah, storyboard, prompt per shot (siap tempel ke Veo/Runway/Kling), file subtitle .srt, dan daftar aset |
| Konektor AI video saja | Jalur B (AI video), rakit manual lewat instruksi untuk pengguna |
| Terminal tanpa Blender | Jalur C (animasi kode) atau B; coba `pip install bpy` bila ada internet dan versi Python cocok |
| Tanpa vision | Verifikasi lewat metadata (ffprobe), histogram/kecerahan frame, dan minta pengguna memeriksa frame |

## Langkah 1: Pilih jalur

| Jenis video | Jalur utama | Alasan |
|---|---|---|
| Produk 3D, objek berputar, scene sinematik, abstrak 3D, penjelasan visual 3D | **A. Blender** | kontrol penuh, konsisten |
| Adegan realistis (orang, hewan, alam), b-roll sinematik | **B. AI video** | Blender sulit mencapai realisme foto |
| Teks kinetik, infografis, data, penjelasan edukasi 2D, kutipan, listicle | **C. Animasi kode** | tajam, cepat, presisi teks |
| Gabungan klip, potong, dubbing, subtitle, ubah format | **D. FFmpeg** | cepat dan deterministik |
| Video dengan narasi | tambah **E. Audio dan subtitle** | hampir semua Shorts butuh |

Satu video boleh menggabungkan jalur (mis. klip AI + teks kinetik kode + voice-over TTS + rakit FFmpeg).
Pilih jalur paling sederhana yang memenuhi kebutuhan. Jika pengguna menyebut tool, ikuti.

### Memilih pendekatan (dari skill `video`)
Bila permintaan masih umum, petakan dulu ke pendekatan berikut sebelum memilih jalur:

| Pendekatan | Terbaik untuk | Tool | Kapan dipakai |
|----------|----------|-------|-------------|
| **Programmatic** | Templated, data-driven, batch video | Remotion, Hyperframes | Product update, video personal, konten berulang |
| **AI Generation** | Footage orisinal dari prompt teks/gambar | Veo 3.1, Runway, Kling, Seedance | B-roll, hero shot, visual kreatif yang tidak bisa difilmkan |
| **AI Avatars** | Talking-head presenter tanpa syuting | HeyGen, Synthesia | Explainer, tutorial, konten multibahasa |
| **Editing/Repurposing** | Potong long-form jadi klip pendek | Descript, Opus Clip, CapCut | Podcast/webinar → social clip |

## Langkah 2: Rencana (wajib sebelum membuat)
Klarifikasi maksimal 3 pertanyaan hanya untuk hal yang belum jelas; sisanya nyatakan sebagai asumsi.
Buat:
- **Spesifikasi**: 1080x1920, 30 fps, durasi (default 15-45 dtk), bahasa, ada/tidak narasi, musik, teks.
- **Style bible** (satu paragraf): gaya visual, palet 2-3 warna + 1 aksen, font, mood cahaya, gaya kamera.
  Pakai ini di SEMUA scene agar konsisten. Jika ada video referensi, deskripsikan gayanya di sini.
- **Struktur**: Hook (0-2 dtk) -> 3-5 beat isi (3-8 dtk, satu ide per beat) -> penutup/CTA.
  Ganti visual atau sudut tiap 3-5 detik.
- **Shot list** (tabel): nomor, durasi, visual, teks di layar, narasi, jalur/tool.

Untuk video panjang atau mahal (banyak klip AI), tampilkan rencana ke pengguna dulu.

## Jalur A: Blender
Jalankan headless: `blender -b -P script.py`. Cek versi dulu karena API berbeda antar versi.

**Setup**
```python
import bpy
bpy.ops.wm.read_factory_settings(use_empty=True)
s = bpy.context.scene
s.render.resolution_x, s.render.resolution_y = 1080, 1920
s.render.fps = 30
s.frame_start, s.frame_end = 1, 30 * DURASI_DETIK
```

**Anti low-poly (wajib)**
- Subdivision Surface (viewport 2, render 3), shade smooth / smooth by angle, Bevel (3-4 segmen) di tepi keras
- Bola/silinder segmen >= 64
- Material Principled BSDF dengan roughness disengaja; variasikan dengan Noise/ColorRamp + bump kecil
  (logam: metallic 1, roughness 0.2-0.4; kaca: transmission 1, IOR 1.45; plastik: roughness 0.3-0.5 + coat)
- Lingkungan berdetail: gradien/sky World, lantai reflektif, kabut tipis, objek pendukung; bukan latar polos
- Tanpa aset eksternal: buat prosedural (modifier, Geometry Nodes, shader nodes), bungkus dalam fungsi

**Cahaya dan kamera**
- Tiga titik: key (area light besar), fill lemah, rim/back light. View Transform AgX (atau Filmic di versi lama)
- Kamera 35-85 mm, DoF aktif (f/1.8-4) dengan focus object, gerak lambat bermotif (push-in, orbit, dolly);
  parent kamera ke Empty dan animasikan Empty
- Subjek di tengah, sisakan safe zone atas/bawah ~12% untuk UI dan teks

**Animasi**
- Interpolasi BEZIER dengan easing; tambah anticipation, overshoot kecil, follow-through. Hindari LINEAR
- Aktifkan motion blur

**Render**
- Cycles (64-128 samples + denoiser OpenImageDenoise) untuk kualitas, EEVEE untuk cepat
  (nama engine: `BLENDER_EEVEE_NEXT` di 4.2+, `BLENDER_EEVEE` di versi lama)
- Render ke PNG sequence, lalu rakit dengan FFmpeg (lebih aman jika render terputus)
- Uji dulu: 1 still + preview resolusi 50% sebelum render penuh
- Compositor untuk finishing: Glare tipis, color balance, vignette, grain 3-6%

## Jalur B: AI video (lewat konektor)
Berlaku untuk Veo, Runway, Kling, Luma, Pika, Wan, dan layanan sejenis (mis. via fal.ai).
Cek model apa yang benar-benar tersedia di konektor; jangan mengarang nama model atau parameter.

**Formula prompt**: subjek + aksi + lingkungan + kamera + cahaya + gaya + kualitas.
> "Seekor rubah oranye berlari di hutan berkabut saat matahari terbit, tracking shot perlahan,
> cahaya emas lembut menembus pohon, detail bulu realistis, depth of field sempit, sinematik, 4K."

**Aturan**
- Negative prompt bila didukung: `low poly, blocky, pixelated, flat shading, cartoonish, low resolution, jittery, deformed, text artifacts`
- Klip AI biasanya pendek (sekitar 4-10 dtk). Rencanakan video sebagai beberapa klip lalu rakit dengan FFmpeg
- Konsistensi karakter/gaya: buat satu gambar acuan per tokoh/lokasi (generator gambar), lalu gunakan
  image-to-video; ulangi deskripsi style bible yang sama di setiap prompt
- Satu aksi dan satu gerak kamera per klip; prompt panjang dengan banyak aksi sering gagal
- Teks di dalam video AI sering rusak: tambahkan teks belakangan lewat Jalur C atau FFmpeg
- Generate 1 klip uji dulu (biaya rendah), cek, baru sisanya. Laporkan estimasi biaya/jumlah panggilan
  ke pengguna sebelum generate massal
- Orang nyata: jangan meniru wajah/suara tokoh nyata atau membuat konten menyesatkan

### Perbandingan model AI (dari skill `video`, diperbarui 6 Des 2026)
Harga dan ketersediaan berubah cepat — angka di bawah adalah gambaran saat penulisan;
cek konektor dan halaman harga resmi sebelum berjanji soal biaya.

| Model | Resolusi | Durasi maks | Terbaik untuk | Biaya |
|-------|-----------|-------------|----------|------|
| **Veo 3.1** (Google) | 720p–1080p (4K via Cloud Standard) | 4–8 dtk/klip | Kualitas tertinggi + audio tersinkron | API/Flow credits — di Flow sejak 5 Des 2026 hanya Lite (720p) yang tersisa; Fast/Quality pensiun dari Flow, tetap ada di Google Cloud |
| **Runway Gen-4** | s.d. 4K | ~10 dtk/klip | Kontrol gerak, konsistensi temporal, workflow gaya edit | $12–76/bln (cek harga resmi) |
| **Kling 3.0** (Kuaishou) | s.d. 1080p (4K di Omni) | s.d. 15 dtk | Multi-shot/storyboard, konsistensi elemen, audio native | ~$0,084/dtk (cek harga resmi) |
| **Seedance** (ByteDance) | s.d. 1080p | Klip pendek | Cepat, motion fidelity kuat di biaya rendah, batch-friendly | Per kredit |
| **Hailuo / MiniMax** | s.d. 1080p | Klip pendek | Konsistensi karakter antar shot | Per kredit |
| **Pika** | 1080p | Klip pendek | Efek cepat, image-to-video, bar masuk rendah | Per kredit |
| **Hunyuan Video / Wan / LTX-2.5** | 720p–1080p | Variabel | Open-source/self-hosted; kontrol penuh, tanpa biaya API | Gratis (GPU) |

**Pilihan cepat:**
- **Kualitas tertinggi + audio**: Veo 3.1
- **Batch / volume / biaya**: Kling, Seedance
- **Konsistensi karakter antar shot**: Hailuo, Kling 3.0 Omni
- **Self-hosted, kontrol brand**: Hunyuan Video, Wan, atau LTX-2.5 (open weights)
- **Storyboard → video**: Runway, LTX Studio
- **Image-to-video dari still yang sudah ada**: Kling, Pika, Runway

**Model yang SUDAH TIDAK TERSEDIA (dibuang saat gabung 6 Des 2026): Sora (OpenAI)** —
aplikasi/web ditutup 26 Apr 2026, Videos API beserta `sora-2`/`sora-2-pro` dimatikan
24 Sep 2026, dan versi Azure terakhir pensiun 15 Okt 2026, tanpa model pengganti.
Jangan merekomendasikan atau memanggil Sora dalam workflow apa pun.
(Klaim lama "Kling s.d. 2 menit" juga dibuang — Kling 3.0 maks 15 dtk per generate.)

### Prompting untuk model video
Prompt video yang bagus menyebut: **subjek + aksi + kamera + gaya + mood**.

```
A close-up shot of hands typing on a laptop keyboard,
shallow depth of field, warm office lighting,
camera slowly pulls back to reveal a modern workspace,
cinematic color grading, 4K
```

**Kesalahan umum:**
- Terlalu samar ("a person working") — tambah detail spesifik
- Mengabaikan gerak kamera — sebutkan dolly, pan, static
- Lupa gaya — "cinematic," "documentary," "commercial"
- Minta teks di dalam video — model AI kesulitan merender teks yang terbaca

**Panduan prompting lengkap**: lihat [references/ai-video-prompting.md](references/ai-video-prompting.md)
(struktur prompt, kosakata gerak kamera, kata kunci gaya, tips per model, optimasi biaya).

### Kapan pakai AI generation vs. stok

| Use Case | AI Generation | Stock Footage |
|----------|:---:|:---:|
| Scene persis seperti yang dibayangkan | Ya | Jarang cocok |
| Gaya konsisten antar klip | Ya | Sulit dicocokkan |
| Lokasi nyata yang dikenali | Tidak (halusinasi) | Ya |
| Produk/brand spesifik | Tidak (pakai programmatic) | Tidak |
| B-roll cepat | Bisa dua-duanya | Lebih cepat |

## Avatar AI (talking head)
Buat video talking-head tanpa syuting. Avatar AI membacakan naskah dengan lip-sync,
ekspresi, dan gestur yang realistis.

### HeyGen (punya MCP server)
Lip-sync dan micro-expression terbaik. 230+ avatar, 140+ bahasa.

**Integrasi agent:** HeyGen punya MCP server resmi — agent bisa generate video avatar langsung.

| Plan | Video | Durasi |
|------|--------|----------|
| Free | 3/bln | maks 3 mnt |
| Creator | Unlimited | 5 mnt |
| Business | Unlimited | 20 mnt |

Cek [heygen.com/pricing](https://www.heygen.com/pricing) untuk harga saat ini.

**Terbaik untuk:** product explainer, pengumuman fitur, sales outreach personal, konten multibahasa.

**Custom avatar:** upload video diri sendiri 2-5 menit untuk membuat digital twin.
Terlihat dan terdengar seperti Anda, generate video dari naskah teks.

### Synthesia
Avatar full-body dengan bahasa tubuh ekspresif. Ada generate naskah bawaan dari URL/dokumen.

**Terbaik untuk:** corporate training, video compliance, presentasi enterprise
di mana nada profesional lebih penting daripada realisme.

### Kapan pakai avatar vs. pendekatan lain

| Skenario | Pakai avatar | Pakai yang lain |
|----------|:---:|-------------|
| Konten berulang (update mingguan) | Ya | — |
| Versi multibahasa | Ya | — |
| Outreach personal berskala | Ya | — |
| Konten founder yang autentik | Tidak | Syuting sendiri |
| Walkthrough UI produk | Tidak | Screen recording |
| Video kreatif/artistik | Tidak | AI generation |

## Jalur C: Animasi berbasis kode
Pilih sesuai tool yang tersedia:
- **Remotion (React)**: bagus untuk teks kinetik dan infografis. `npx remotion render` -> MP4
- **HTML/CSS/Canvas + headless browser**: render frame demi frame dengan Puppeteer/Playwright, rakit dengan FFmpeg
- **MoviePy (Python)**: gabung klip, teks, gambar, dan audio sederhana
- **Manim**: animasi matematika dan sains
- **Pillow/matplotlib + FFmpeg**: infografis dan grafik data sederhana

**Aturan desain**
- Font tebal, ukuran besar (judul 90-140 px pada kanvas 1080 lebar), kontras tinggi, maksimal 6-8 kata per layar
- Muncul dan hilang dengan easing (ease-out masuk, ease-in keluar), bukan tiba-tiba
- Satu palet dan satu keluarga font; tidak lebih dari 2 font
- Safe zone: jauhkan elemen penting dari 12% atas dan 18% bawah (area UI platform)
- Latar punya kedalaman (gradien halus, bentuk bergerak pelan), bukan warna datar

### Hyperframes vs. Remotion — kapan pilih yang mana (dari skill `video`)
Keduanya me-render halaman web jadi video di headless browser. Bedanya adalah apa yang ditulis:

| | Hyperframes | Remotion |
|--|-------------|----------|
| Yang ditulis | HTML, CSS, JS | Komponen React (TypeScript) |
| Timing | Dideklarasikan di markup; renderer mencari timeline animasi yang dijeda | Dihitung di kode dari nomor frame saat ini |

Pilih yang cocok dengan yang sudah dimiliki tim dan materi sumbernya: HTML/CSS atau
animasi browser yang sudah ada mengarah ke Hyperframes; codebase React yang sudah ada
mengarah ke Remotion. Untuk opsi render, lisensi, dan fitur terkini, cek dokumentasi
masing-masing proyek — berubah lebih cepat daripada skill ini.

**Hyperframes (HTML)** — framework open-source dari HeyGen. Komposisi adalah file HTML/CSS/JS
biasa. Dokumen: [hyperframes.heygen.com](https://hyperframes.heygen.com/introduction).

```bash
npx hyperframes init my-video && cd my-video
npx hyperframes preview               # live preview
npx hyperframes render -o output.mp4  # render index.html
```

**Konsep kunci:** satu komposisi adalah satu file HTML. Elemen root mengatur kanvas dan
durasi (`data-composition-id`, `data-duration`, `data-width`, `data-height`), tiap elemen
di layar adalah klip (`class="clip"` dengan `data-start`, `data-duration`, `data-track-index`),
dan timeline GSAP yang dijeda dan terdaftar di `window.__timelines` menggerakkan animasi.
Paket `hyperframes` hanya CLI; untuk render dari kode, pakai `@hyperframes/producer`
(`createRenderJob` + `executeRenderJob`). Panduan integrasi lengkap:
[Hyperframes integration guide](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hyperframes.md).

**Terbaik untuk:** pengumuman produk, changelog, laporan berbasis data, video outreach personal.

**Remotion (React)** — komposisi adalah komponen React yang membaca nomor frame saat ini
dan mengembalikan apa yang tampil di layar. Props menggerakkan konten. Dokumen:
[remotion.dev](https://www.remotion.dev/docs).

```bash
npx create-video@latest
```

```tsx
export const ProductDemo: React.FC<{ title: string; features: string[] }> = ({
  title, features
}) => {
  const frame = useCurrentFrame();
  return (
    <AbsoluteFill style={{ background: "#000", color: "#fff" }}>
      <h1>{title}</h1>
      {features.map((f, i) => (
        <Sequence from={i * 30} key={i}>
          <p>{f}</p>
        </Sequence>
      ))}
    </AbsoluteFill>
  );
};
```

**Terbaik untuk:** tim yang sudah menulis React dan ingin memakai ulang komponennya.

## Jalur D: FFmpeg (perakit dan penyelamat)
```bash
# Frame PNG -> MP4
ffmpeg -framerate 30 -i frames/%04d.png -c:v libx264 -pix_fmt yuv420p -crf 18 out.mp4

# Crop ke 9:16 dan skala 1080x1920 (dari video lebar)
ffmpeg -i in.mp4 -vf "crop=ih*9/16:ih,scale=1080:1920" -c:a copy out.mp4

# Gabung klip (format sama)
printf "file 'a.mp4'\nfile 'b.mp4'\n" > list.txt
ffmpeg -f concat -safe 0 -i list.txt -c copy joined.mp4
# Jika format berbeda: re-encode seragam
ffmpeg -i a.mp4 -vf "scale=1080:1920,fps=30,format=yuv420p" -c:v libx264 -crf 18 -an a_norm.mp4

# Fade in/out video (durasi N detik: ganti N-0.5)
ffmpeg -i in.mp4 -vf "fade=t=in:st=0:d=0.5,fade=t=out:st=N-0.5:d=0.5" out.mp4

# Campur voice-over + musik (musik dikecilkan)
ffmpeg -i v.mp4 -i voice.wav -i music.mp3 \
  -filter_complex "[2:a]volume=0.25[m];[1:a][m]amix=inputs=2:duration=first[a]" \
  -map 0:v -map "[a]" -c:v copy -c:a aac -shortest out.mp4

# Bakar subtitle (butuh libass)
ffmpeg -i in.mp4 -vf "subtitles=subs.srt:force_style='FontSize=18,Outline=2,Alignment=2'" out.mp4

# Normalisasi loudness
ffmpeg -i in.mp4 -af loudnorm -c:v copy out.mp4

# Cek spesifikasi, ekstrak frame QA
ffprobe -v error -show_entries stream=width,height,r_frame_rate,duration -of default=nw=1 out.mp4
ffmpeg -ss 00:00:01 -i out.mp4 -frames:v 1 qa_01.png
```
Selalu `-pix_fmt yuv420p` dan H.264 agar kompatibel dengan platform.

## Jalur E: Audio, narasi, subtitle
- **Naskah narasi**: ~2,5 kata per detik (bahasa Indonesia ~2-2,5). Hitung agar pas dengan durasi
- **TTS**: pakai konektor/tool yang tersedia (mis. ElevenLabs, Piper, Kokoro, edge-tts). Pilih suara
  yang jelas, tempo wajar; jangan meniru suara orang nyata tanpa izin
- **Subtitle**: jika ada Whisper, transkripsi untuk timing per kalimat/kata -> buat `.srt`.
  Jika tidak, hitung timing dari naskah dan durasi audio. Pecah per frasa pendek (maks ~2 baris)
- **Musik/efek suara**: hanya file dari pengguna atau sumber bebas royalti/CC0 yang lisensinya jelas;
  sebutkan sumber. Musik latar volume 0,2-0,35 bila ada voice-over, fade in/out 0,5-1 dtk
- Tidak ada audio sama sekali? Ekspor tanpa audio dan beri tahu pengguna

## Editing & repurposing (dari skill `video`)
Ubah konten yang sudah ada menjadi banyak format video.

| Tool | Fungsinya | Terbaik untuk |
|------|-------------|----------|
| **Descript** | Editing berbasis transkrip — edit video dengan mengedit teks | Merapikan interview, podcast, webinar |
| **Opus Clip** | Auto-klip video panjang, skor potensi viral | Long-form → short-form berskala |
| **CapCut** | Efek visual, caption, styling native platform | Poles TikTok/Reels |
| **Captions.ai** | Auto-caption, koreksi eye contact, AI dubbing | Konten talking-head solo |

### Workflow repurposing

```
Long-form content (podcast, webinar, demo)
    ↓
Descript: Clean up, remove filler, polish
    ↓
Opus Clip: Auto-extract 5-10 best moments
    ↓
CapCut: Add captions, effects, platform styling
    ↓
Distribute: TikTok, Reels, Shorts, LinkedIn
```

### Reverse-engineer edit viral
Untuk meniru *gaya* edit video yang dikagumi — ritme potongan, treatment caption,
punch-in, teks di layar, sound design — uraikan jadi **edit spec** yang bisa dipakai
ulang (beat sheet) lalu terapkan ke footage sendiri. Tarik referensi dengan
**watch-video** (mode visual/multimodal mengekstrak frame di titik potongan) atau
**social-fetch**, ekstrak anatomi edit beat demi beat, dan hasilkan tabel per-beat
plus 3–5 signature move yang membuat edit itu dikenali. Tinjau beat sheet sekali
sebelum mengeksekusinya (di Remotion/Hyperframes, CapCut, atau AI restyle tool).
Menyalin tata bahasa editing, bukan footage/naskah/musik referensi. Metode lengkap:
[references/edit-anatomy.md](references/edit-anatomy.md).

## Workflow produksi video (dari skill `video`)
### Product Demo Video
1. **Script** fitur kunci dan value prop (pakai skill copywriting)
2. **Screen record** alur produk
3. **Programmatic overlay** — pakai Hyperframes/Remotion untuk judul, callout, transisi
4. **AI B-roll** — generate establishing shot atau scene lifestyle dengan Veo/Runway
5. **Voiceover** — rekam sendiri atau pakai AI avatar untuk narasi
6. **Export** dengan spesifikasi sesuai platform

**Rekaman in-app bernaskah:** untuk demo alur web app yang bisa diulang (direkam ulang
tiap rilis, jalan melawan build lokal), gerakkan app dengan Playwright lalu tambah
subtitle, kursor yang terlihat, dan narasi TTS opsional. Lihat
[references/product-demo-recording.md](references/product-demo-recording.md) untuk
workflow, mode step, dan gotcha app lokal.

**Film produk yang di-render dari kode:** untuk pustaka walkthrough, film launch, dan
hero landing yang harus tetap akurat saat UI berubah, render tiap frame dari kode di
atas snapshot DOM asli dari app yang di-seed, dengan klaim dicek terhadap sumber dan
`AGENTS.md` berisi aturan taste yang terus berjalan. Lihat
[references/code-rendered-product-films.md](references/code-rendered-product-films.md)
untuk setup repo, capture UI, audio, render, review, dan pengukuran.

### Explainer Video
1. **Script** alur problem → solution → CTA
2. **Pilih presenter** — AI avatar (HeyGen) atau voiceover + visual
3. **Bangun visual** — slide programmatic, screen recording, scene AI-generated
4. **Tambah caption** — selalu, untuk aksesibilitas dan engagement
5. **Export** — landscape untuk YouTube/website, vertikal untuk social

### Batch Social Clips
1. **Buat master template** di Hyperframes/Remotion
2. **Feed data** — fitur produk, testimonial, statistik
3. **Render batch** — satu template, banyak variasi
4. **Tambah caption khusus platform** via CapCut atau Captions.ai
5. **Schedule** lintas platform

### Personalized Video per Account
Film produk yang disesuaikan per target account, dibuat oleh agent. Prompting sekali
jadi menghasilkan film yang lumayan setelah 15–20 menit bolak-balik; ratusan film
butuh fondasi yang dibangun dulu.

1. **Product component library** — agent menjelajahi app dan membangun ulang layar kunci
   sebagai komponen yang bisa dipakai ulang, satu sumber kebenaran yang dipakai semua film.
2. **Motion primitives** — pustaka bagian animasi yang bisa dipakai ulang (camera push,
   screen handoff, ritme klik, gerakan produk). Perbaiki satu, semua film ikut diperbaiki.
3. **Menu demo flow** — momen-momen agnostik perusahaan yang ditanyakan buyer, tiap
   momen berupa daftar beat singkat.
4. **Per-account script** — agent menyusunnya dari catatan call, data CRM win/loss, dan
   riset account, dengan perusahaan fiktif di layar. Voiceover dari suara narator yang
   dikloning, dengan izin narator.
5. **Render engine** — kode yang mengubah daftar beat menjadi film: kamera, transisi,
   caption, timing pointer, end card.
6. **Automated QA** — render contact sheet dan tandai teks terpotong, huruf terlalu kecil,
   dan pointer nyasar sebelum manusia menonton.
7. **Satu tracker** — satu baris per film (account, flow, status, link) yang di-update
   agent saat membangun, mengekspor, dan menyerahkan.

Mulai dengan storyboard untuk film pertama: ia duduk di antara brief dan produksi,
seperti PRD di antara spek dan kode. Perkirakan batas tool di volume (satu agent per
file, batas API harian), jadi jalankan film di lane paralel dan batch semalaman.
Berfungsi dengan stack programmatic apa pun (Hyperframes, Remotion) atau design tool
dengan akses agent.

*Diadaptasi dari tulisan Harvey tentang film launch dan per-account yang dibangun agent
(Shawn Farsai dan Gabe Pereyra, Oktober 2026).*

### Agent-Native Video Pipeline
Setup paling kuat menggabungkan tool yang bisa dikontrol agent secara langsung:

```
Agent writes script (from product context)
    ↓
Hyperframes: Generate templated video (HTML → MP4)
    and/or
HeyGen MCP: Generate avatar video from script
    and/or
Veo/Runway API: Generate B-roll footage
    ↓
Agent assembles final cut
    ↓
Output: Ready-to-publish video
```

**Yang membuatnya agent-native:**
- Hyperframes memakai HTML — agent coding apa pun bisa menghasilkannya
- HeyGen MCP server — agent memanggilnya langsung
- API model video — request HTTP standar
- Tanpa langkah editing manual

### Integrasi tool

| Tool | Jenis | MCP | Panduan |
|------|------|:---:|-------|
| **HeyGen** | AI avatars | Ya | [heygen.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/heygen.md) |
| **Hyperframes** | Programmatic video | - | [hyperframes.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hyperframes.md) |
| **Remotion** | Programmatic video | - | [remotion.dev](https://www.remotion.dev/docs) |
| **Runway** | AI generation | - | [runwayml.com/docs](https://docs.dev.runwayml.com) |

## Langkah 3: Rakit dan finishing
1. Samakan semua klip: 1080x1920, 30 fps, yuv420p
2. Susun urutan sesuai shot list; potong di beat narasi/musik
3. Tambahkan teks, subtitle, audio; satu gaya transisi konsisten (cut tegas atau crossfade pendek)
4. Ekspor MP4 H.264 + AAC; target < 100 MB untuk 60 detik

## Langkah 4: QA mandiri (wajib, maksimal 3 putaran perbaikan)
Ekstrak minimal 3 frame (awal, tengah, akhir) plus 1 frame di setiap pergantian scene, lihat langsung:
- [ ] Tidak ada tampilan low-poly, faset, bergerigi, wajah/tangan cacat (untuk video AI), artefak aneh
- [ ] Pencahayaan jelas, tidak gosong atau terlalu gelap; latar tidak polos
- [ ] Gaya, palet, dan font konsisten antar scene
- [ ] Teks terbaca, tidak terpotong, di dalam safe zone
- [ ] Gerakan halus; tidak ada loncatan/objek menembus
- [ ] **Karakter hirup**: tidak ada frame beku ≥12 frame berturut-turut pada karakter yang
  seharusnya bergerak (cek selisih piksel antar frame); kedip terlihat; kaki menapak tidak
  menggeser; kamera merayap di setiap hold (bukan diam total)
- [ ] Audio sinkron, tidak clipping, volume musik tidak menutupi narasi
- [ ] Spesifikasi benar (ffprobe): 1080x1920, 30 fps, durasi sesuai, audio ada bila seharusnya
Perbaiki PENYEBAB (skrip/prompt), render ulang bagian bermasalah saja, cek lagi.
Jika setelah 3 putaran masih ada masalah, serahkan dengan laporan jujur tentang sisa masalahnya.

## Diagnosis cepat
| Gejala | Penyebab umum | Perbaikan |
|---|---|---|
| Low-poly / berfaset | tanpa subdivision/smooth | Subsurf + smooth + bevel |
| Tampak plastik/datar | material satu warna | variasi roughness + bump + ColorRamp |
| Video AI wajah/tangan cacat | prompt terlalu rumit | sederhanakan, jarak kamera lebih jauh, regenerate |
| Karakter berubah antar klip | tanpa acuan | gambar acuan + image-to-video + style bible sama |
| Teks AI rusak | model lemah teks | tambah teks lewat Jalur C/FFmpeg |
| Klip tidak bisa digabung | codec/fps beda | normalisasi dulu (Jalur D) |
| Render lama | samples/resolusi tinggi | turunkan samples, EEVEE, preview 50% |
| Gelap/pucat | cahaya lemah/View Transform | tambah key, cek AgX/exposure |
| Subtitle tidak sinkron | timing asumsi | transkripsi ulang dengan Whisper atau hitung ulang |
| Video tidak bisa diputar di platform | pixel format/codec | `-pix_fmt yuv420p`, H.264 + AAC |

### Kesalahan umum (dari skill `video`)
1. **Mulai dari tool, bukan strategi** — putuskan video apa yang dibutuhkan sebelum memilih tool
2. **Teks hasil AI di dalam video** — model tidak bisa merender teks terbaca dengan andal; pakai overlay programmatic
3. **Uncanny valley avatar** — bila kualitas avatar penting, investasikan ke tier HeyGen Creator+
4. **Tanpa caption** — 85% video social ditonton tanpa suara
5. **Aspect ratio salah** — 9:16 untuk social, 16:9 untuk YouTube/website, 1:1 untuk feed
6. **Over-producing** — autentik sering mengalahkan polished, terutama di TikTok

## Langkah 5: Serah terima
Berikan: file MP4 akhir, file sumber (skrip/prompt/rencana) agar bisa diulang, subtitle `.srt` bila ada,
serta ringkasan 2-4 kalimat: apa yang dibuat, tool yang dipakai, asumsi, dan masalah tersisa (jika ada).
Sertakan juga judul, deskripsi, dan hashtag usulan bila pengguna menyebut akan mengunggah ke platform.

## Skill terkait
- **social**: strategi konten video, hook, dan apa yang diposting
- **ad-creative**: creative iklan video berbayar dan iterasinya
- **copywriting**: naskah dan pesan video
- **marketing-psychology**: hook dan persuasi dalam video
- **flow-veo-director**: pengarahan Veo/Flow yang lebih dalam (struktur prompt, seri interview)
- **hyperframe-pro**: eksekutor HyperFrames (bukan router)
- **concat / ffmpeg-skill**: editing timeline dan perkakas FFmpeg yang lebih dalam
