[🇺🇸 EN](README.en.md) · [🇨🇳 简中](README.zh-CN.md) · [🇯🇵 日本語](README.ja.md) · [🇰🇷 한국어](README.ko.md) · [🇫🇷 FR](README.fr.md) · [🇧🇷 PT-BR](README.pt-BR.md) · [**🇹🇷 TR**](README.tr.md) · [🇮🇩 ID](README.id.md)

# 🎬 Stickman Video Director

Her konuyu, makaleyi veya senaryoyu, yüzünüzü göstermeden içerik ürettiğiniz YouTube kanalları için çöp adam animasyon videosuna dönüştürün: görseller, seslendirme, altyazılar ve ses efektleri otomatik düzenlenerek yayına hazır video oluşturulur. MIT lisansıyla ücretsiz ve açık kaynak (yalnızca kendiniz bağlamayı seçtiğiniz üçüncü taraf API'leri ödersiniz, örn. Gemini, Claude, ElevenLabs). Bilim anlatıları, karanlık psikoloji, teknoloji meselleri, viral hikâyeler ve hikâye anlatımı kanalları için.

**11 görsel stil** — Director Mode için A1–A6, Autopilot Mode için B1–B5, A7 yakında. Ön izleme GIF/MP4'leriyle tam galeriler sondaki ayrıntı dosyalarında; operasyonel skill'in kendisi bu repoda `skills/directing-stickman-videos/SKILL.md`.

Upstream: https://github.com/kaomei/stickman-video-director

<a id="creation-modes"></a>

## Video üretmek için iki ayrı mod

**Her planı kontrol etmek mi istiyorsunuz? A · Director Mode'u seçin. Sahneleri kendiniz birleştirmeden bitmiş bir video mu istiyorsunuz? B · Autopilot Mode'u seçin.** Tek proje, iki iş akışı.

|  | A · Director Mode | B · Autopilot Mode |
|:---|:---|:---|
| Temel yaklaşım | Kontrol sizde, yönetmenlik planı yapay zekâda: sahne planı ve istemler hazırlanır; klip üretimini ve kurguyu siz yönetirsiniz. | Bir konu veya ihtiyaç verin, bitmiş videoyu alın: çizimler, seslendirme, altyazı, mikro animasyonlar ve video birleştirme otomatik tamamlanır. |
| Süre | Kısa videolar için ideal, örn. 30 saniye–3 dakika; daha uzun içerikler bölüm bölüm hazırlanabilir. | Uzun videolar öncelikli, özellikle 10 dakika ve üzeri seslendirmeli içeriklere uygun; kısa videolar ve bölümlü hikâyeler de yapılabilir. |
| Araçlar | Skill uyumlu bir yapay zekâ asistanıyla planlayın, klipleri tercih ettiğiniz video üreticisinde (Google Flow, Runway, Luma, Kling vb.) oluşturun, CapCut veya Premiere'de birleştirin. | Codex, Claude Code, Cursor gibi dosya okuyup yazabilen, araç kullanabilen ve komut çalıştırabilen bir yapay zekâ kodlama ajanı; medya üretimini yerel video birleştirmeyle buluşturur. |
| Görsel anlatım | Bölüm bölüm üretilen animasyonlar: karakter hareketleri, kamera düzeni ve karakterler arası etkileşim ön plandadır. | Çizimli sahne planı + yerel animasyon: yüz ifadeleri, karakter tepkileri ve nesne hareketleri anlatıma eşlik eder; kesmeler, yakınlaşmalar ve kaydırmalarla desteklenir. Yalnızca kamera hareketi veya yazı girişi, sahne animasyonu sayılmaz. |
| Çıktı | Yönetmen önerisi, sahne planı, bölüm bazında video istemleri ve ses tasarımı. | Seslendirme, altyazı ve mikro animasyon içeren eksiksiz video dosyası. |

Her iki iş akışı da ham bir konu, web bağlantısı veya tam bir senaryoyla başlayabilir. En-boy oranını (9:16, 16:9, 1:1), anlatım dilini ve seslendirmeyi özgürce seçin; yukarıdaki süreler öneridir, kesin sınırlar değildir. Director Mode standart sohbet tabanlı yapay zekâ pencerelerinde çalışır; Autopilot Mode dosya ve terminal erişimi olan bir ajan ister.

Örneklere mümkün olduğunca yakın sonuçlar için yazar **Codex**'i önerir (kendi örneklerini Codex kullanarak hazırlayıp test etmiş). Skill Claude Code, Cursor, Antigravity veya dosya/terminal erişimi olan başka agent ortamlarına da kurulabilir; ancak model yetenekleri, araç yapılandırması ve yürütme biçimi farklı olduğundan sonuçlar değişebilir.

<a id="quick-start"></a>

## Başlayın

Aşağıdaki mesajı yapay zekâ asistanınıza gönderin:

```text
Bu Skill'i benim için kur:
https://github.com/kaomei/stickman-video-director

Kurulum başarılı olunca kurulan SKILL.md dosyasını hemen oku.
İki modun çıktılarını, gerekli araçları ve üretim adımlarını anlaşılır biçimde açıkla.
Doğrudan kullanabileceğim örnek istekler ver.
İhtiyacıma göre nelerin eksik olduğunu ve sıradaki somut adımı söyle.
```

<a id="director-start"></a>

### A · Director Mode: her bölüm için ayrıntılı video istemleri

```text
Director / A modunu kullanarak aşağıdaki konuyu, metni veya ihtiyacı
bir çöp adam videosuna dönüştür:
[Konuyu yaz, metni yapıştır veya ihtiyacını doğrudan anlat]

İsteklerim: yatay 16:9, A3 "Tarih Öncesi Mağara" stili; önce 30 saniye hazırlayalım.
Önce yönetmen önerisini göster; onayladıktan sonra bölüm bölüm video istemlerini ver.
```

Akış: konu ve ihtiyaçlar → hikâye senaryosu → gerekirse karakterin üç görünüşünü onaylama → ayrıntılı sahne istemleri → klipleri elle üretip kurgulayarak birleştirme. Öneri; hikâye yapısını, bölüm bölüm seslendirmeyi, karakter hareketlerini, kamerayı ve ses tasarımını içerir. İstemleri sırayla [Google Flow](https://flow.google.com/) veya başka bir video üretim aracına kopyalayın; ardından CapCut gibi bir araçta altyazı ve kurguyu tamamlayın. İlk video için görsel yapım rehberi: https://x.com/CrazyKaomei/status/2102311241046008268

<a id="autopilot-start"></a>

### B · Autopilot Mode: tek bir istekten uzun videoya

```text
Autopilot / B modunu kullanarak aşağıdaki konuyu, makaleyi, gönderiyi,
haberi veya somut ihtiyacı YouTube'da ilgi çekecek bir videoya dönüştür:
[İçeriği veya bağlantıyı yapıştır; tanıtım ihtiyacını doğrudan da anlatabilirsin]

İsteklerim: 5–10 dakika, yatay 16:9, B1 "Minimal Çizgi Sanatı" stili;
seslendirme, altyazı ve ses efektleri de olsun.

Önce görsel üretim, seslendirme ve video birleştirme ayarlarını kontrol et.
Ardından senaryoyu ve 20 saniyelik sesli ön izlemeyi göster.
Onayımdan sonra görselleri seslendirmenin ritmine göre düzenleyerek videonun tamamını
otomatik hazırla. Klipleri tek tek birleştirmemi istemeden bitmiş video dosyasını teslim et.
```

Akış: konu, içerik veya ihtiyaç → senaryoyu onaylama → 20 saniyelik sesli ön izlemeyi onaylama → videonun tamamını otomatik üretme → eksiksiz video dosyasını alma. İlk kullanımda gerekli ayarlar kontrol edilir; neyin eksik olduğu ve nasıl tamamlanacağı adım adım açıklanır. Bir görseli veya sesi beğenmezseniz yalnızca ilgili bölümü değiştirip onayladığınız kısımları koruyabilirsiniz.

**Her iki mod için isteğe bağlı son adım:** tamamlanan videoyu onayladıktan sonra, aynı görsel tarzda bir kapak ve yükleme metinleri için aşağıdaki Küçük Resim ve Yayınlama Kitine geçebilir veya burada bitirebilirsiniz. Mod değiştirmeniz ya da yeniden kurulum yapmanız gerekmez.

<a id="style-gallery"></a>

## Stiller bir bakışta

### A · Director Mode (üretilen animasyon klipleri)

- **A1 Klasik Siyah Beyaz** — beyaz üstüne siyah veya siyah üstüne beyaz, az sayıda canlı renk; görsel benzetmeler (kaygı bir kafes, dikkat biten bir pil). Bilim, psikoloji, kişisel gelişim, iş dünyası için. Varyantlar: A1.1 beyaz zeminde siyah, A1.2 siyah zeminde beyaz.
- **A2 Modern ve Renkli** — kırmızı bere/sarı tişörtle ilk bakışta tanınan karakter. A2.1 Minimal Tech: beyaz boşluk, silik ızgara, cam arayüzler, camgöbeği ışık. A2.2 Colorful Story: derinlikli mekânlar, duyguyu izleyen ışık. Yapay zekâ araçları, teknoloji, rehberler, gelişim, gündelik deneyimler, maceralar için.
- **A3 Tarih Öncesi Mağara** — ham çizgiler, toprak tonları, büyük tepkiler; modern dertler mağarada/ateş başında/hayvan postları arasında (@Zenn0009'dan ilham). İş hayatı hicvi, insan doğası, tarih öncesi varsayımlar, kara mizah, fabllar, çocuklar için İngilizce hikâyeler için.
- **A4 İç Isıtan Hikâyeler** — renkli gündelik mekânlar (istasyon, yatak odası, kafe), yumuşak ışık, ölçülü jestler, duygu yakın planları. İlişkiler, duygular, alışkanlıklar, gelişim; kaygı ve yorgunluğu kabul eden sıcak hikâyeler için.
- **A5 Tarihi Çizgi Film** — beyaz yuvarlak başlar, belirgin konturlar, renkli dönem mekânları; kostüm ve mimari zamanı kurar (Edo samurayı, Antik Mısır). Dünya tarihi, uygarlıklar, geçmişte gündelik yaşam, tarihî kişiler, eğlenceli tarih öyküleri için. Stil/istem katkısı: Lawal Ridwan / @leksautomate.
- **A6 Amber Noir** — turuncu kapüşonlu figür, kehribar ışıklar, koyu mor gölgeler, katmanlı şehirler, ölçülü kamera (@IfverseTales'ten ilham). Varsayımlar, modern fabllar, psikoloji, şaşırtıcı keşifler, ters köşeler için.
- **A7 Yakında…** — yeni Director stilleri eğitimde; upstream plan 5.000 GitHub yıldızında açılmaları.

### B · Autopilot Mode (çizimli sahneler + yerel mikro animasyon)

- **B1 Minimal Çizgi Sanatı** — beyaza yakın kâğıt, canlı siyah çizgiler, birkaç renkli nesne, amaçlı başlıklar. YouTube açıklamaları, eğitim, psikoloji, gelişim, iş hikâyeleri, ürün tanıtımları için.
- **B2 Renkli El Çizimi** — ince çizgiler, yumuşak renkler, sıcak kâğıt, fildişi kâğıt altyazılar, çizimli benzetmeler (@PsychToonsHQ'dan ilham). Gündelik psikoloji, uyku, alışkanlıklar, dikkat, gelişim, hayatı açıklayan hikâyeler için.
- **B3 Retro TV Stili** — karanlık ekranda beyaz-gri yuvarlak karakterler, hafif parıltı, tarama çizgileri, temiz beyaz yazı (@BradikininVideos'tan ilham). Gündelik bilim, psikoloji, hayvan davranışı, ilginç bilgiler, kısa gizemler için.
- **B4 Hayatta Kalma Gerilimi** — yuvarlak beyaz başlar, beyaz eldivenler, yarı gölgeli açılışlar, huzursuz yakın planlar, karanlıktan beliren tehditler; sessiz ortam sesi + anlatımın altında öyküye bağlı efektler (@BeanieSurvives'tan ilham). Hayatta kalma kuralları, şehir efsaneleri, felaketten kaçış, ters köşeli gerilim için.
- **B5 Karakterli Anlatım** — ekranın köşesinde kendine özgü bir sunucu anlatırken çöp adamlar fikri sahneler; sıcak kâğıt, siyah-kırmızı vurgulu yazılar, abartılı ağırlık/geri sıçrama/dönüşen nesneler; dudak hareketleri, ifadeler ve altyazılar sesi takip eder, efektler vurucu ana oturur, hafif müzik konuşmanın önüne geçmez. Bilgilendirici anlatımlar, gündelik psikoloji, yaşamdan gözlemler, popüler kültür, esprili yorumlar için. Tanınmış karakterleri sunucu yapmak izin gerektirir.

<a id="thumbnail-publishing-kit"></a>

## Yüksek Tıklanma Oranlı Küçük Resim ve Yayınlama Kiti (isteğe bağlı son paket)

Her iki mod için de geçerli. Son videoyu onayladığınızda asistan bu paketi teklif eder; kabul edebilir veya video teslimini geciktirmeden atlayabilirsiniz. Prompt kopyalamak gerekmez, aşağıdaki tetikleyiciyle doğrudan da isteyebilirsiniz. İçeriği:

- **Küçük resim görseli**: onaylanan karaktere, stile, renk paletine ve temel çatışmaya uygun 1 yatay 16:9 kapak — uygun bir görsel aracı varsa ve gerekli ücretler onaylandıysa doğrudan üretilir; araç yoksa eksiklik açıklanır ve metin paketi yine sunulur.
- **Yüksek tıklanma potansiyelli 5 başlık**: arama niyeti, merak boşlukları ve geniş izleyici kitlesi düşünülerek.
- **YouTube Studio açıklaması ve SEO**: konu özeti, ilgili etiketler ve yalnızca son kurguya veya doğrulanmış zaman çizelgesine dayanan zaman damgaları.
- **Sabitlenmiş yorum kancası**: gerçek bir sohbeti teşvik eden, videoyla ilgili 1 soru.
- **Yayın öncesi kontrol listesi**: mobil güvenli alan, kontrast, içerik doğruluğu, materyal haklarının inceleme durumu. Content-ID onayı veya para kazanma uygunluğu garanti edilmez.

Tasarım ilkesi: güçlü görsel çelişkiler, net siluetler, mobilde okunaklı tipografi. Onaylı senaryoya dayanan erken talepler taslak üretir; son kurgu kontrolleri beklemede kalır. Hiçbir içerik otomatik yüklenmez veya yayımlanmaz; kapağı indirip metni YouTube Studio veya TikTok'a kendiniz kopyalarsınız.

```text
Bu video için Küçük Resim ve Yayınlama Kitini oluştur:
- Onaylanan görsel stile uygun 1 adet yatay 16:9 küçük resim görseli
- 5 YouTube başlığı seçeneği
- Açıklama, ilgili etiketler ve varsa doğrulanmış zaman damgaları
- 1 etkileşim sorusu (sabitlenmiş yorum için)
- Bekleyen kontrolleri açıkça belirten yayın öncesi kontrol listesi
```

<a id="faq"></a>

## Sık sorulan sorular

**Gerçekten ücretsiz mi?** Evet — MIT, kişisel ve ticari kullanımda ücretsiz, abonelik yok. Yalnızca bağladığınız modeller için kendi üçüncü taraf API kullanımınızı (örn. Google Gemini, Claude, ElevenLabs) ödersiniz.

**Karakter tutarlılığı?** Autopilot (B) üretimden önce karakter görselleri oluşturup sahnelerde yeniden kullanır, görünüm nispeten tutarlı kalır. Director (A) metinden video üretimine dayanır; saç modeli/kıyafet karmaşıksa bir çöp adam karakter referans görseli ekleyip sonraki kliplerde de kullanın.

**Hangi araçlar/modeller?** Codex önerilir (yukarıda). Yazar örneklerinde ek görsel API'si yapılandırmadan GPT'nin yerleşik görsel modelini kullanır; diğer ajanlarda o ortamdaki görsel araçları kullanın. Gerçek kişiye veya karmaşık karaktere dayanan B5 sunucuları üretilmiş ya da onaylanmış görsel ister, kodla çizilmiş genel yüzle değiştirilemez. Örneklerdeki ses adları (Tim, Bodi, Fola, Brian, The Pharaoh 3, Claire) kaynağı belirtir, belirli bir sağlayıcıyı zorunlu kılmaz — seçtiğiniz hizmeti yapılandırıp tam videodan önce kısa bir örneği kontrol edin. Stil ön ayarları başlangıç noktasıdır, kısıtlama değildir: yazı tipleri, metin efektleri, video dili ve yerleşim isteğe göre değiştirilebilir.

**Hazır senaryo olmadan?** Evet. Ham bir fikir, haber bağlantısı veya tam bir blog yazısı yapıştırın; yönetmen ana çatışmayı çıkarır, 3 saniyelik bir açılış yazar, hikâyeyi ve çekimleri konuya, hedef süreye ve stile göre düzenler, komedi zamanlaması ve seslendirme ipuçları ekler.

**İzleyiciyi tutma?** Üç araç: 3 saniyelik açılış (ilk cümle anında görülen bir görsel çelişki/merak boşluğu), soyut kavramlar için görsel metaforlar (kaygı küçülen bir hamster çarkı, tükenmişlik %1 pil göstergesi), yapılandırılmış duraklamalar, tepki planları ve ses efekti ipuçlarıyla tempo.

**Para kazanma?** Özgün hikâye örgüsü, anlatım temposu ve görsel sahneleme "Reused Content"/düşük emekli içerik kaygılarına karşı yardımcı olur, ancak uygunluk asla garanti edilmez (yukarıdaki kontrol listesine bakın).

**Programlama bilgisi veya GPU?** İkisi de gerekmez. Director Mode sohbetle çalışır; Autopilot Mode bir kodlama ajanında basit taleplerle çalışır, ağır üretim yerel donanımda değil bulut API'leri veya prosedürel render ile yürütülür.

<a id="community"></a>
<a id="road-to-10000-stars--creator-ecosystem"></a>

## Topluluk, yol haritası, sponsorlar

- Telegram topluluğu: https://telegram.me/stickmanskill — stil isteyin (görsel referans bağlantısı + niş) veya bu araçla yaptığınız videoyu README'de ve resmî YouTube kanalında sergilenmesi için gönderin.
- Yazar X'te: [@CrazyKaomei](https://x.com/CrazyKaomei) (günlük video iş akışları, otomasyon araçları, kanal büyütme prosedürleri); projeyi desteklemek için https://telegram.me/CrazyKaomei
- Yol haritası (upstream, yıldıza bağlı): 1.000 yıldızda Director Mode + 5 temel stil yayımlandı; 3.000'de Autopilot yayımlandı; 5.000'de 5–10 yeni stil + Shorts/TikTok için tek tıkla toplu düzenleyici planlanıyor; 7.500'de 1.000'den fazla senaryo istemi arşivi + 200'den fazla telifsiz ses efekti/geçiş; 10.000'de hepsi bir arada Web Studio. Planlanan stil yönleri ve API sponsorları (SJolt, APIMart, Renoise) aşağıdaki ayrıntı dosyasında — sponsor metni upstream pazarlamasıdır, öneri değildir; harcamadan önce fiyatları doğrulayın.

## Lisans

MIT — ücretsiz kullanabilir, değiştirebilir, dağıtabilir ve ticari amaçlarla yararlanabilirsiniz; projeyi veya önemli bir bölümünü dağıtırken mevcut telif hakkı ve lisans bildirimini koruyun. Proje herhangi bir garanti olmaksızın "olduğu gibi" sunulur. Tam koşullar: https://github.com/kaomei/stickman-video-director/blob/main/LICENSE

## Detail Files

- `~/workspace/custom-skills/video/stickman-video-director-tr-styles-a-detail.md` — A1–A7 galerisinin tamamı: görünüm, uygun konular, örnek başlıkları, ilham katkıları, GIF/MP4 ön izleme URL'leri. Director Mode stili seçerken veya üretirken `muse.read` ile açın.
- `~/workspace/custom-skills/video/stickman-video-director-tr-styles-b-detail.md` — B1–B5 galerisinin tamamı: görünüm/ses, uygun konular, örnek başlıkları, anlatıcı ve ilham katkıları, GIF/MP4 ön izleme URL'leri. Autopilot stili seçerken veya üretirken `muse.read` ile açın.
- `~/workspace/custom-skills/video/stickman-video-director-tr-thumbnail-faq-detail.md` — açıklamalarıyla altı örnek küçük resim kapağı ve SSS'nin upstream tam metni. Küçük Resim ve Yayınlama Kitini üretirken veya bir SSS cevabının özgün metni gerektiğinde `muse.read` ile açın.
- `~/workspace/custom-skills/video/stickman-video-director-tr-sponsors-roadmap-detail.md` — API sponsor metinleri (SJolt, APIMart, Renoise), yıldız yol haritası ve planlanan stiller listesi. Yalnızca sponsorlar, kilometre taşları veya planlanan stiller sorulduğunda `muse.read` ile açın.
