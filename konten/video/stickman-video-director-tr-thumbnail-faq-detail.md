# Stickman Video Director — Küçük Resim Örnekleri ve SSS Ayrıntısı

README.tr.md upstream'inden: altı örnek kapak ve SSS'nin tam metni. Küçük Resim ve Yayınlama Kitini üretirken veya bir SSS cevabının özgün metni gerektiğinde açın. Kitin özeti ve tetikleyici istemi ana README'de.

## Örnek küçük resimler

Tüm konseptler YouTube'da kanıtlanmış sunum psikolojisine dayanır: güçlü görsel çelişkiler, net siluetler, mobilde okunaklı tipografi.

- "NO CAMERA?" — etkileyici yüz ifadeli el çizimi çöp adam ve üzeri çizilmiş kamera; basit bir soru ve tek, net bir simge. `assets/readme/thumbnails/no-camera.jpg` — https://cdn.jsdelivr.net/gh/kaomei/stickman-video-director@ae1685ba812f9686463f319fe6f0d4eb7d581433/assets/readme/thumbnails/no-camera.jpg
- "THE FIRST JOB" — dev bir taş engelle karşılaşan tarih öncesi karakter; dev bir engelle kurulan hikâye. `assets/readme/thumbnails/first-job.jpg` — https://cdn.jsdelivr.net/gh/kaomei/stickman-video-director@ae1685ba812f9686463f319fe6f0d4eb7d581433/assets/readme/thumbnails/first-job.jpg
- "SAMURAI VS TAXES" — cel shading samuray, Edo sokağı, ahşap baskı esintili serif yazılar; dönem kıyafeti, dekor ve başlık tipografisi. `assets/readme/thumbnails/a5-samurai-taxes.jpg` — https://cdn.jsdelivr.net/gh/kaomei/stickman-video-director@ae1685ba812f9686463f319fe6f0d4eb7d581433/assets/readme/thumbnails/a5-samurai-taxes.jpg
- "YOU vs YOU" — devasa benliğiyle yüzleşen minik siyah çöp adam, ölçülü kırmızı vurgu; aşırı ölçek farkıyla anlatılan tek çatışma. `assets/readme/thumbnails/a1-you-vs-you.jpg` — https://cdn.jsdelivr.net/gh/kaomei/stickman-video-director@ae1685ba812f9686463f319fe6f0d4eb7d581433/assets/readme/thumbnails/a1-you-vs-you.jpg
- "BUSY ≠ BETTER" — iş akışı kartları altında kalan kırmızı bereli karaktere karşı tek ve net bir görev; meşgul mü, verimli mi bir bakışta anlaşılır. `assets/readme/thumbnails/a2-busy-vs-better.jpg` — https://cdn.jsdelivr.net/gh/kaomei/stickman-video-director@ae1685ba812f9686463f319fe6f0d4eb7d581433/assets/readme/thumbnails/a2-busy-vs-better.jpg
- "3AM. AGAIN." — gece geç saatte telefon kaydırma, mavi ekran ışığı, yumuşak el yazısı; tanıdık bir sahne, resimsel ışık ve el yazısı. `assets/readme/thumbnails/a4-3am-again.jpg` — https://cdn.jsdelivr.net/gh/kaomei/stickman-video-director@ae1685ba812f9686463f319fe6f0d4eb7d581433/assets/readme/thumbnails/a4-3am-again.jpg

## SSS (upstream tam metin)

### Q1. Gerçekten %100 ücretsiz mi? Gizli ücretler var mı?

Evet. Stickman Video Director, MIT lisansıyla %100 ücretsiz ve açık kaynaklıdır. Kişisel ve ticari projelerinizde özgürce kullanabilirsiniz. Aylık 30–60 dolar isteyen kapalı SaaS platformlarının aksine bu projede abonelik ücreti yoktur. Yalnızca bağlamayı seçtiğiniz modellere göre Google Gemini, Claude veya ElevenLabs gibi üçüncü taraf API kullanımınızı ödersiniz.

### Q2. Karakter tutarlılığını nasıl korurum?

**B · Autopilot Modu**: kod tabanlı bir üretim akışı kullanır. Video üretilmeden önce karakter görselleri oluşturulur ve farklı sahnelerde yeniden kullanılır; böylece karakterin görünümü nispeten tutarlı kalır.

**A · Yönetmen Modu**: temelde metinden video üretimine dayanır. Saç modeli, kıyafet veya diğer özellikler karmaşıksa ve yalnızca metinle tutarlı biçimde yeniden üretilemiyorsa bir çöp adam karakter referans görseli ekleyin ve sonraki kliplerde de kullanın. Bu, sonuçların daha tutarlı olmasını sağlar.

### Q3. Hangi araçları kullanmalıyım? Belirli bir görsel üretim modeli seçmem gerekiyor mu?

**Örneklere mümkün olduğunca yakın sonuçlar için Codex'i öneririm.** B Modu örnek videolarını Codex'te hazırlayıp test ettim; kendiniz kod yazmanız gerekmez. Skill başka agent ortamlarına da kurulabilir, ancak model, araç yapılandırması ve yürütme biçimindeki farklar sonucu etkileyebilir.

Örneklerimde GPT'nin yerleşik görsel modelini kullanıyorum; ek bir görsel üretim API'si yapılandırmadım. Diğer ajanlarda, o ortamda bulunan görsel araçlarını kullanın. Gerçek kişilere veya karmaşık karakterlere dayanan B5 sunucuları için üretilmiş ya da onaylanmış görseller gerekir; kodla çizilmiş genel bir yüzle değiştirilemez. Ses bilgileri örneklerin kaynağını belirtir, belirli bir sağlayıcıyı zorunlu kılmaz. Gerekirse ajanınızdan seçtiğiniz hizmeti yapılandırmasını isteyin ve tam videodan önce kısa bir örneği kontrol edin. Stil ön ayarları birer başlangıç noktasıdır, kısıtlama değildir: ajanınızdan yazı tiplerini, metin efektlerini veya video dilini değiştirip yerleşimi isteğinize göre uyarlamasını isteyebilirsiniz.

### Q4. Hazır bir senaryo olmadan video yapabilir miyim?

Evet. Ham bir fikri, aklınıza gelen bir düşünceyi, haber bağlantısını veya tam bir blog yazısını yapıştırabilirsiniz. Yapay zekâ yönetmen ana çatışmayı çıkarır, etkileyici bir 3 saniyelik açılış yazar ve hikâyeyi ve çekimleri konuya, hedef süreye ve seçilen stile göre düzenler; komedi zamanlaması ve seslendirme ipuçları da ekler.

### Q5. Yapay zekâ videonun sıkıcı olmamasını ve izleyiciyi tutmasını nasıl sağlıyor?

Geleneksel yapay zekâ araçları metni yalnızca birebir resimlere dönüştürür. Stickman Video Director gerçek **görsel hikâye anlatımı psikolojisi** uygular:

- **3 Saniyelik Açılış**: ilk cümleyi anında görülen bir görsel çelişkiye veya merak boşluğuna dönüştürerek izleyicinin kaydırıp gitmesini engeller.
- **Görsel Metaforlar**: soyut ve sıkıcı kavramları komik görsel şakalara çevirir; örneğin kaygıyı küçülen bir hamster çarkı, tükenmişliği %1 pil göstergesi olarak betimler.
- **Tempo ve Komik Duraklamalar**: Casually Explained gibi üreticilerin komedi zamanlamasını yansıtmak için yapılandırılmış duraklamalar, tepki planları ve ses efekti ipuçları (SFX) ekler.

### Q6. Bu videolardan YouTube ve TikTok'ta para kazanabilir miyim?

Upstream cevabı: evet; yüzünü göstermeyen içerik üreticilerinin önemli bir kaygısı, YouTube'un "Reused Content" veya düşük emekli yapay zekâ içeriklerine yönelik para kazanmayı kapatma politikasıdır. Stickman Video Director özel hikâye örgüleri, benzersiz anlatım temposu ve özgün görsel sahneleme yazdığı için çıktınız tamamen özgündür; yüzlerce kanalın YouTube Partner Program (YPP) kapsamında çöp adam anlatı videolarından başarıyla gelir elde ettiği belirtilir. Bu bir garanti değildir: Content-ID onayı ve para kazanma uygunluğu her zaman platforma bağlıdır (bkz. ana README'deki yayın öncesi kontrol listesi).

### Q7. Programlama bilgisine veya pahalı bir GPU'ya ihtiyacım var mı?

Hayır. Üst düzey bir RTX ekran kartına veya kodlama bilgisine ihtiyacınız yok.

- **Director Mode**, Skill uyumlu herhangi bir yapay zekâ asistanında sohbet yoluyla çalışır.
- **Autopilot Mode**, Claude Code, Codex veya Cursor gibi yapay zekâ kodlama ajanlarında basit İngilizce taleplerle çalışır. Ağır görsel üretim işlemleri yerel donanımınızda değil, hafif bulut API'leri veya prosedürel render ile yürütülür.
