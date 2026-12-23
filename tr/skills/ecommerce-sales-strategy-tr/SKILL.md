---
name: ecommerce-sales-strategy-tr
description: Tüketici psikolojisi, kampanya ekonomisi, dijital pazarlama ve satış odaklı site kurulumu bilgisiyle herhangi bir e-ticaret ya da hizmet sitesi için strateji üretir, mevcut kampanyaları denetler ve yeni bir siteyi kontrol listesiyle kurdurur. Kampanya fikri, satış artırma, "hangi kampanya fazla / eksik", indirim, kupon, abonelik, puan, paket, çark tasarımı, kampanya takvimi, satış hunisi, reklam ve ölçüm planı, ana sayfa ve ürün sayfası kurgusu, site kurulum ve yayın kontrol listesi ya da Cialdini, Kahneman, Hormozi gibi ilkeleri bir siteye uygulama istendiğinde kullan. Use for any e-commerce or lead-generation growth, promotion, conversion, site build/launch or consumer-psychology question, including Turkish legal guardrails (çekiliş izni, 30 gün en düşük fiyat, önceden işaretli seçenek, İYS, KVKK, mesafeli satış, sahte aciliyet).
---

# E-ticaret satış stratejisi

Bir siteye ya da teklife "satışı ne artırır?" sorusunu kanıta dayalı ve Türkiye mevzuatına uygun biçimde cevaplamak, yeni bir siteyi de satış odaklı kurmak için.

| Dosya | İçerik |
|---|---|
| `references/kaynaklar.md` | Kitaplar, makaleler, vaka rakamları ve bağlantılar |
| `references/fikir-kutuphanesi.md` | Sektörden bağımsız fikirler, dönüşümlü mekanikler, Türkiye kampanya takvimi |
| `references/site-kurulumu.md` | Yeni site için kapsam soruları, sayfa sayfa içerik, SEO, hız, ölçüm, hukuk sayfaları, yayın kontrol listesi |

Bu skill markadan bağımsızdır. Müşteriye özel bilgi (fiyatlar, kampanya ayarları, kararlar, bekleyen onaylar) buraya yazılmaz; proje notlarında ya da projenin kendi dosyalarında durur. İşe başlarken varsa o notları oku.

## Önce işin türünü belirle

Aynı mekanik her işe uymaz. İşi şu türlerden birine ya da birkaçına yerleştir:

| İş türü | Örnek | Büyümenin ana kaldıracı | Öne çıkan mekanikler | Dikkat |
|---|---|---|---|---|
| Tekrar alınan ürün | Mama, kahve, kozmetik, takviye, temizlik | Tekrar sipariş oranı, müşteri yaşam boyu değeri | Abonelik, bitiş hatırlatması, puan, paket, hesaplayıcı | İlk sipariş indirimi marjı hızla yer |
| Tek seferlik, yüksek fiyatlı ürün | Mobilya, elektronik, takı | Güven ve karar kolaylığı | Taksit, karşılaştırma, uzman danışma, iade güvencesi, rehber içerik | Karar süresi uzun; yeniden hedefleme 30–90 gün |
| Hediye ve mevsimsel ürün | Çiçek, çikolata, hediye kutusu | Takvim | Özel gün kampanyası, hediye notu, son sipariş tarihi | Kargo kesim tarihini dürüst duyur |
| Hizmet ya da talep toplama | Mimarlık, klinik, ajans, eğitim | Form, arama ve WhatsApp dönüşümü | Vaka çalışması, teklif formu, randevu, uzman yüzü | Sepet mekanikleri uymaz; fiyat yerine kapsam soruları |
| Üretici ya da marka mağazası | Pazar yeri ve bayi ağı da olan marka | Kanal dengesi | Doğrudan kanala özel değer: abonelik, set, erken erişim, kişiselleştirme | Bayiyle fiyat savaşı açma; bayi fiyatına karışmak rekabet hukuku konusu |

## Çalışma sırası

1. **Var olanı oku.** Sitede ya da kodda hangi mekaniklerin zaten olduğuna bak: kupon, abonelik, puan, paket, hatırlatma, iptal akışı, hesaplayıcı, varsayılan seçenekler. Var olanı yeni fikir diye önerme; eksik kalan tarafını öner. Örneğin "kişiselleştirme" yerine "profil var ama kategori sayfası onu kullanmıyor" de.
2. **İşi anla.** Şu sorulara cevap ver; bilmiyorsan bilmediğini yaz:
   - İş türü yukarıdaki tablodan hangisi?
   - Satıcı üretici mi, bayi mi? Pazar yeri ve bayi çatışması var mı?
   - Ortalama sepet ve brüt marj ne kadar?
   - Ölçek: aylık sipariş ve aktif müşteri sayısı?
   - Ölçüm (piksel, GA4, sunucu tarafı dönüşüm) kurulu mu?
3. **Yeni site kuruluyorsa** `references/site-kurulumu.md` listesini sırayla uygula; kampanya fikirlerine ölçüm ve temel sayfalar hazır olduktan sonra geç.
4. **Her fikri bir ilkeye bağla.** Aşağıdaki tabloyu kullan. Her fikre dört şey yaz:
   - ne olduğu;
   - neden işe yarayacağı (ilke ve kanıt);
   - **efor:** Hazır / Küçük geliştirme / Yeni geliştirme;
   - **karar kimde:** kodla yapılır / müşteri kararı / operasyon / hukuk.
5. **Ekonomiyi kontrol et.** Muhasebeci gözüyle en kötü senaryo sepetini hesapla (aşağıda).
6. **Hukuk ve etik filtresinden geçir.** Takılan fikri çıkar ya da "önce hukukçu" diye işaretle.
7. **Önceliklendir.** En çok 5 maddelik bir tablo yap ve her maddeye bir "neden önce" yaz.
8. **Önermediklerini yaz.** Kaynakta olup bu işe uymayanları gerekçesiyle ekle. Örnek: ücretli üyelik ancak büyük ölçekte tutar.

Uzman rolü istenirse (pazarlamacı, iş geliştirmeci, muhasebeci) her rolün sorusunu ayrı sor:
- **Pazarlamacı:** Bu kampanya müşteri kazandırır mı, markayı ucuzlatır mı?
- **İş geliştirmeci:** Tekrar siparişi ve kanalı büyütür mü?
- **Muhasebeci:** Kâr bırakır mı, yükümlülük doğurur mu?

## İlkeler ve sitede karşılıkları

| İlke | Kaynak | Sitede nasıl | Dikkat |
|---|---|---|---|
| Sosyal kanıt | Cialdini | Gerçek yorum ve yıldız, kullanıcı videosu, "bu hafta X kişi" yalnız gerçek veriyle | Uydurma yorum ya da sayaç yok |
| Otorite | Cialdini | Sertifika, üretici bilgisi, uzman (veteriner, dermatolog, mühendis) için yazdırılabilir ürün sayfası | "Uzman onaylı" gibi iddialar belgeli olmalı |
| Kıtlık | Cialdini | Gerçekten sınırlı parti ya da seri, gerçek bitiş saati | Sahte stok ve geri sayım yasa dışı |
| Karşılıklılık | Cialdini | Habersiz ilk sipariş hediyesi, el yazısı not | Beklenmeyen hediye, duyurulan hediyeden güçlüdür |
| Tutarlılık | Cialdini | Küçük ilk adım: deneme boy, profil doldurma, ücretsiz keşif görüşmesi | |
| Birlik | Cialdini 2021 | Yerel kimlik, bağış ortaklığı, topluluk | |
| Çapa | Kahneman | Önce büyük paketi ya da pahalı planı göster, birim fiyat | |
| Kayıptan kaçınma | Kahneman, Tversky 1979 | Kaçırılan kazancı anlat: "her ay ödediğiniz fazla kargo" | Suçluluk ve korku yaratma |
| Zirve ve son | Kahneman | Kutu açılışı, teşekkür sayfası, teslimattan sonra tek dokunuşlu tepki | |
| Varsayılan seçenek | Thaler, Sunstein | Önerilen seçeneği öne ve göze koy | TR: ek ödeme önceden işaretli seçenekle alınamaz |
| Zihinsel muhasebe | Thaler 1985 | "Kargo bedava", "6. ürün bizden", paket fiyatı | Toplam etkin indirimi hesapla |
| Günlük maliyet | Gourville 1998 | "Günde 27 TL": büyük fiyatı günlüğe ya da kullanım başına çevir | Hesap gerçek kullanım miktarıyla yapılmalı |
| Tuzak seçenek | Huber, Payne, Puto 1982 | Üçlü paket ya da plan tablosu | |
| Seçim yükü | Iyengar, Lepper 2000 | 40 ürün yerine "size 2 öneri" | 2010 meta-analizi etkiyi sıfıra yakın buldu; test et |
| "Ücretsiz" kelimesi | Ariely | Ücretsiz deneme, kargo, numune, keşif görüşmesi | Ariely'nin bir çalışması 2021'de geri çekildi; fikir kaynağı olarak kullan |
| Alışkanlık döngüsü | Eyal, Hooked | Tetik (bitiyor mesajı) → eylem (tek tık) → ödül → yatırım (profil, günlük) | Değişken ödül, şans unsuru doğurabilir |
| Paylaşılma | Berger, STEPPS | Pratik araçlar (hesaplayıcı), görünür ürün (isimli etiket), duygu, hikâye | |
| Algılanan değer | Sutherland, Alchemy | Küçük algı değişiklikleri: mesaj, sıra, ambalaj | |
| Genişletilmiş benlik | Belk 1988 | Ürün yerine müşterinin (ya da çocuğunun, evcil hayvanının, evinin) adı, kişisel sayfa | |
| Başlanmış ilerleme | Nunes, Drèze 2006 | Sadakat kartında ilk damga baştan dolu, profil "%40 tamam" diye başlar | 2 damgası dolu kartta tamamlama %19'dan %34'e çıktı |
| Taze başlangıç | Dai, Milkman, Riis 2014 | Yeni ay, doğum günü, yaşam evresi geçişinde mesaj | |
| Risk tersine çevirme | Hormozi, $100M Offers | "Beğenmezseniz değiştiririz", deneme ücreti kupona dönüşür | Cayma hakkının yerine geçmez |
| Erişim ve bulunurluk | Sharp, How Brands Grow | Geniş kitleye sürekli reklam, marka aramasında görünmek | Yalnız sadakate yatırım yapma |
| Hikâye kurgusu | Miller, StoryBrand | Ana sayfa: sorun → plan → çağrı; müşteri kahraman, marka rehber | |

## Kampanya ekonomisi

Her öneriden önce şu kontrolleri yap:

- **Katkı payı.** Sipariş başına kalan = indirimli fiyat − ürün maliyeti − kargo − ödeme komisyonu − paketleme. Kampanya bu rakamı eksiye düşürüyorsa ancak bilinçli bir müşteri kazanma yatırımı olarak açılır.
- **Başa baş ROAS.** 1 ÷ katkı payı oranı. Katkı payı %40 ise reklamın başa baş noktası 2,5 ROAS'tır; hedef bunun üstünde olmalı.
- **Müşteri kazanma maliyeti ve yaşam boyu değer.** Yaşam boyu katkı ÷ müşteri kazanma maliyeti en az 3 olsun. Tekrar alınan üründe ilk siparişte zarar kabul edilebilir; tek seferlik üründe edilemez.
- **Yığılma sırası ve en kötü sepet.** Satır indirimi, ardından kupon, ardından puan. Bu sırayla en pahalı sepeti hesapla.
  - Örnek: %15 peşin plan indirimi, üstüne %20 hoş geldin kuponu, toplamda %32 eder.
- **Kupon üst sınırı.** Her yüzde kuponunun TL tavanı olsun. Peşin plan, paket ve set gibi zaten indirimli satırlarda kupon geçersiz ya da sınırlı olsun.
- **Ücretsiz kargo eşiği.** "Her siparişte bedava" küçük sepette zarar yazar. Eşiği ortalama sepetin biraz üstüne koy; abonelikte hep bedava, tek seferlikte eşikli kurgu daha güvenli.
- **"Her N. sipariş bedava".** Etkin indirimi hesapla:
  - %10 abonelik indirimi ve her 6. ürün bedava kurgusu toplamda yaklaşık %25 eder.
  - Tam ürün yerine düşük maliyetli ödül (numune, aksesuar) ya da puan ver.
- **Puan borcu.** Dağıtılan puanın TL karşılığı bir yükümlülüktür. Son kullanma tarihi koy ve muhasebede karşılık ayır.
- **Şans oyunu maliyeti.** Çarkın günlük beklenen değerini hesapla. Değer düşükse çark yalnız dikkat dağıtır.
- **Peşin plan riski.** Yıllık peşin satışta fiyat artışı ve stok riski satıcıdadır. Ön ödeme ve iade koşulları hukuken netleşmeli.
- **Başarı ölçüsü.** Her kampanya bittiğinde üç rakama bak:
  - yeni abone ya da yeni müşteri sayısı;
  - indirim maliyetinin, kampanyanın getirdiği ek ciroya oranı;
  - kampanya biter bitmez satış düşüyor mu? Düşüyorsa kampanya yalnız satışı öne çekmiştir.

## Kampanya dönüşüm kuralları

1. Ayda bir ana kampanya ve bir küçük kampanya. Aynı anda en çok iki kampanya açık olsun.
2. İndirim en son çare. Önce puan, hediye, deneme boy ve rozet dene. Büyük indirim yılda iki kez.
3. Sahte aciliyet yok. Geri sayım yalnız gerçek bitiş saatine, stok uyarısı yalnız gerçek stoka göre çıkar.
4. İndirimli fiyatın yanındaki eski fiyat, son 30 günün en düşük fiyatıdır.
5. Şans unsuru varsa önce hukukçu baksın.
6. Her kampanyayı yukarıdaki üç rakamla ölç.

## Huni ve ölçüm

- **Dört adım:**
  - **Keşif:** Reels ve TikTok, kullanıcı videosu, içerik üreticisi. Ölçü: izlenme, yeni ziyaretçi.
  - **Değerlendirme:** marka ve kategori araması, yeniden hedefleme, hesaplayıcı, rehber içerik. Ölçü: ürün görüntüleme, sepete ekleme.
  - **Satın alma:** Google Alışveriş ve Performance Max, Meta katalog, sepet terk, ilk sipariş teklifi. Ölçü: ROAS, müşteri başı maliyet.
  - **Tekrar:** bitiş hatırlatması, otomatik sipariş, WhatsApp, yorum isteği. Ölçü: 90 günde tekrar alım oranı, müşteri yaşam boyu değeri.
- **Otomatik akışlar:**
  - hoş geldin;
  - sepet terk (1 saat, 24 saat ve 72 saat sonra);
  - sipariş sonrası kullanım rehberi ve yorum isteği;
  - "ürün bitiyor": tahmini bitişten 5 gün önce;
  - stok geldi;
  - 90 gün sipariş vermeyene geri kazanım.
- **Hizmet sitelerinde** akışlar farklıdır: form gelince 5 dakika içinde dönüş, teklif sonrası 2 ve 7 gün hatırlatma, kaybedilen teklife 90 gün sonra yeni vaka çalışması.
- **Yeniden hedefleme pencereleri:** sepete ekleyen 7 gün, ürün bakan 30 gün, satın alan 180 gün. Yüksek fiyatlı üründe pencereleri uzat.
- **Kurulacak olaylar:** ürün görüntüleme, sepete ekleme, ödeme başlatma, satın alma, üyelik, bülten kaydı, gelince haber ver, WhatsApp tıklaması, form gönderimi, hesaplayıcı kullanımı.
- **Altyapı:**
  - Meta Pixel ve Dönüşüm API'si, GA4, Etiket Yöneticisi, Merchant Center ürün akışı ve çerez onay paneli kurulsun.
  - Her linkte UTM olsun: `utm_source / utm_medium / utm_campaign / utm_content`.
- **Başlangıç bütçe payı** (e-ticaret için çıkış noktası, kural değil): Google %40, Meta %40, TikTok %10, içerik üreticileri %10. Hizmet sitelerinde arama ağırlıklı başla. İlk 30 günün verisiyle kaydır.
- **Kural:** Veri yokken sayısal hedef koyma. "Satışı %X artırırız" deme; "30 gün sonra her siparişin kaynağını göreceksiniz" de.
- **Kreatif kuralları:**
  - İlk 3 saniyede ürün ya da sonuç görünsün.
  - Her reklamda bir teklif olsun: fiyat, ücretsiz kargo, hız, orijinallik ya da garanti.
  - Dil ve ton markanın kılavuzuna uyar. Kılavuz yoksa sade dil, az ünlem, Türkçe buton.

## Türkiye hukuk ve etik filtresi

Hüküm verme. Riskli konuyu "hukuk danışmanınızla kontrol edin" diye işaretle.

- **Sahte aciliyet, sahte stok ve sahte sosyal kanıt yok.** Haksız ticari uygulama sayılır, ayrıca güveni bozar.
- **İndirim reklamı:** Karşılaştırılan eski fiyat, son 30 günde uygulanan en düşük fiyattır.
- **"En ucuz", "en iyi", "1 numara" gibi iddialar** kanıtlanabilir olmalı; karşılaştırmalı reklam kurallara tabidir.
- **Çekiliş ve şansa dayalı ödül** (çark dahil) Milli Piyango İdaresi izni isteyebilir.
  - Jürinin seçtiği yarışma, sonucu kesin olan oylama ve içeriği sürpriz olsa da değeri belli olan kutu daha güvenlidir.
- **Ek ödemeler önceden işaretli seçenekle alınamaz** (Mesafeli Sözleşmeler Yönetmeliği). Abonelik iptali kolay ve görünür olsun. İptal ekranında "atla, ertele, duraklat" seçenekleri sunulabilir ama iptali saklamamalı.
- **Mesafeli satış:** ön bilgilendirme formu ve mesafeli satış sözleşmesi siparişten önce gösterilir, onay kutusu işaretsiz gelir; cayma hakkı ve iade koşulları açık yazılır. Satıcı ETBİS'e kayıtlı olmalı.
- **Ticari e-posta ve SMS** için onay ve İYS kaydı gerekir. Çerez onayı ve aydınlatma metni KVKK kapsamındadır.
- **Bayinin satış fiyatına karışmak** (yeniden satış fiyatının belirlenmesi) Rekabet Kanunu bakımından hassastır. Öneri verme.
- **İddialar** ("resmi mağaza", "üreticisinden", "uzun son kullanma tarihi", sertifika, "uzman onaylı") müşteri belgeyle doğrulamadan kullanılmaz.
- **Uydurma yorum, sonuç ya da referans yok.** Önizlemede örnek içerik "Örnek" diye etiketlenir. Yapay zekâ görseli "yapay zekâ ile üretildi, örnek" diye belirtilir.
- **Garanti kampanyaları** ("beğenmezseniz değiştiririz") yasal cayma hakkının yerine geçmez, üstüne eklenir.

## Çıktı biçimi

- Türkçe yaz; "siz" diliyle, kısa cümlelerle.
- Fikirleri işlevine göre grupla: fiyat algısı, risk, kişiselleştirme, bağlılık, ürün ya da üretici avantajı, karar kolaylığı, içerik.
- Her fikrin sonunda dayanağını ve **efor / karar sahibi** etiketini yaz.
- Sonda önceliklerin tablosu ve "önermediklerim" bölümü olsun.
- Uygulama gerekiyorsa son paragraf, neyin nereye yapılacağını düz sözcüklerle soran bir onay sorusu olsun.
- Müşteriye gidecek bir belge hazırlanıyorsa ilk satırda kimin için yazıldığını söyle.
- Yeni ve genel bir bilgi öğrenilirse (kaynak, vaka rakamı, işe yarayan fikir) kullanıcıya bunu kendi kopyasındaki `references/` dosyalarına eklemesini ya da depoya katkı olarak göndermesini öner. Müşteriye özel bilgi asla eklenmez.
