# Satış odaklı site kurulumu

Yeni bir e-ticaret ya da hizmet sitesini sıfırdan kurarken ya da var olanı yenilerken sırayla izlenecek liste. Her bölüm bir önceki bitmeden kapatılmaz; ölçüm ve hukuk sayfaları kampanyalardan önce gelir.

## 1. Kapsam soruları

İşe başlamadan bunları öğren. Cevabı olmayanı "açık soru" diye yaz, tahminle doldurma.

- **İş:** iş türü (SKILL.md'deki tablo), hedef müşteri, en çok satan 5 ürün ya da hizmet, ortalama sepet, brüt marj.
- **Katalog:** ürün sayısı, varyantlar (boy, renk, aroma), görsellerin durumu, ürün açıklamalarının kaynağı.
- **Operasyon:** stok nereden yönetiliyor (ERP, muhasebe programı, pazar yeri paneli), kargo firması, depo, iade süreci.
- **Ödeme ve fatura:** sanal POS ya da ödeme kuruluşu, taksit, e-Arşiv ve e-Fatura entegratörü.
- **Kanallar:** pazar yerleri, bayiler, fiziksel mağaza; fiyatlar kanallar arasında nasıl.
- **Var olan site:** mevcut trafik, sıralanan sayfalar, eski URL listesi (yönlendirme için), alan adı ve e-posta nerede.
- **Pazarlama:** reklam hesapları, piksel ve GA4 kurulu mu, e-posta listesi, İYS kaydı, sosyal medya.
- **Yasal kimlik:** unvan, adres, vergi bilgisi, MERSİS, ETBİS kaydı, KEP adresi.
- **İddialar:** "resmi", "üretici", sertifika, ödül gibi söylemek istenen her şeyin belgesi.

## 2. Altyapı seçimi

| Seçenek | Ne zaman | Dikkat |
|---|---|---|
| Hazır e-ticaret altyapısı (SaaS) | Standart katalog ve ödeme, hızlı yayın, küçük ekip | Abonelik, puan, özel kampanya mantığı eklentiye ya da platform sınırına takılır; aylık ücret ve komisyon |
| Özel geliştirme | Abonelik, puan, paket kurgusu ya da özel akış işin merkezindeyse; hız ve tasarım farkı isteniyorsa | Bakım, güvenlik ve sunucu sorumluluğu ajansta ya da müşteride; teslimden önce kimin bakacağı yazılı olmalı |
| Hibrit | Mağaza hazır altyapıda, kampanya ve içerik sayfaları özel | İki sistem arasında ölçüm ve oturum bütünlüğü |

Karar verirken üç soru: Kampanya kurgusu altyapıya sığıyor mu? Müşteri içeriği kendi güncelleyebilecek mi? Bakımı kim yapacak?

## 3. Sayfalar ve her sayfada olması gerekenler

### Ana sayfa
- İlk ekranda ne satıldığı, kime ve neden bu siteden: tek cümle ve tek ana buton. Dayanak: StoryBrand, Pre-Suasion.
- Hemen altında güven şeridi: kargo, iade, güvenli ödeme, teslim süresi. Yalnız gerçek koşullar.
- Kategori girişleri, çok satanlar, bir teklif bölümü (paket, abonelik ya da hoş geldin teklifi).
- Gerçek sosyal kanıt: yorum, kullanıcı fotoğrafı, basın. Yoksa bölümü boş bırakma, kaldır.
- Marka hikâyesi kısa; SSS; bülten kaydı (İYS onayıyla).
- Aynı işi yapan iki bölüm olmasın. Bölüm sayısı arttıkça her biri zayıflar.

### Kategori sayfası
- İş türüne göre filtreler (tür, boy, fiyat, özellik), sıralama, birim fiyat, stok durumu.
- "Hangisi size uygun?" kısayolu: kısa test ya da 2 öneri.
- Sayfanın üstünde ya da altında özgün kategori metni (SEO).
- Boş sonuç durumu: neden boş, ne yapılabilir.

### Ürün sayfası
- Başlık, fiyat, birim fiyat; indirim varsa eski fiyat son 30 günün en düşüğü.
- Varyant seçimi, stok durumu, tahmini teslim tarihi.
- Mobilde ekranın altında sabit "Sepete ekle".
- Abonelik ya da paket seçeneği yan yana; hiçbiri önceden işaretli değil.
- Güven ögeleri: iade, kargo, ödeme, üretici ya da garanti bilgisi.
- İçerik, teknik bilgi, kullanım; varsa hesaplayıcı ve günlük maliyet.
- Gerçek yorumlar ve sorular; kısa dikey video.
- İlgili ürün ya da paket önerisi en çok bir sıra.
- Yapısal veri: Product, Offer, varsa gerçek AggregateRating.

### Sepet
- Ücretsiz kargo eşiğine kalan tutar.
- Kupon alanı göze batmayan bir bağlantı olarak (açık kupon kutusu "kupon aramaya" gönderir).
- Çapraz satış en çok 1–2 ürün.
- Ara toplam, indirimler, kargo ve genel toplam açıkça; KDV dahil.

### Ödeme
- Üye olmadan ödeme seçeneği; üyelik siparişten sonra tek tıkla önerilir.
- Az adım, adres otomatik tamamlama, fatura bireysel ya da kurumsal.
- 3D Secure, taksit tablosu; kart bilgisi ödeme kuruluşunun sayfasında ya da çerçevesinde girilir, sitede tutulmaz.
- Ön bilgilendirme formu ve mesafeli satış sözleşmesi onayı; kutu işaretsiz gelir.
- Hata durumunda ne olduğunu ve ne yapılacağını söyleyen mesaj; sepet kaybolmaz.

### Teşekkür sayfası ve sipariş e-postaları
- Sipariş özeti, kargo bilgisi, ne zaman geleceği.
- Üyelik önerisi, arkadaş daveti, kullanım rehberi. Dayanak: zirve ve son.
- E-postalar: sipariş alındı, kargoya verildi, teslim edildi, yorum isteği, iade alındı. Hepsi markanın tonunda ve mobilde okunaklı.

### Hesabım
- Siparişler ve kargo takibi, iade talebi, adresler, faturalar.
- Abonelik yönetimi: atla, ertele, hemen gönder, sıklık, duraklat ve görünür bir iptal.
- Puan, seviye, davet bağlantısı; profil bilgileri (hesaplayıcı ve kişiselleştirme için).
- İletişim izinlerini yönetme (e-posta, SMS).

### Hizmet sitelerinde
- Hizmet sayfası başına bir sorun, bir çözüm, bir çağrı.
- Vaka çalışmaları: önce, sonra, süre, müşterinin sözü (izinli ve gerçek).
- Kısa teklif formu (en çok 5 alan), WhatsApp ve telefon; randevu takvimi.
- Fiyat yerine "fiyatı belirleyen etkenler" ve kapsam soruları.

### Kurumsal ve hukuk sayfaları
- Hakkımızda, iletişim (unvan, adres, telefon, e-posta, MERSİS).
- KVKK aydınlatma metni, gerekiyorsa açık rıza metni, çerez politikası ve çerez onay paneli.
- Gizlilik politikası, üyelik sözleşmesi.
- Mesafeli satış sözleşmesi, ön bilgilendirme formu, iade ve cayma koşulları, kargo ve teslimat.
- Kampanya koşulları sayfası: her kampanyanın süresi, sınırları, yığılma kuralı.
- Metinleri bir hukukçu kontrol eder; şablon metin olduğu gibi yayınlanmaz.

## 4. Teknik SEO

- Var olan site yenileniyorsa **eski URL → yeni URL 301 yönlendirme haritası**. Yenilemede trafik kaybının en sık nedeni budur.
- Temiz ve kalıcı URL'ler, canonical etiketi, XML site haritası, robots.txt.
- Her sayfada tek H1, özgün başlık ve açıklama; görsellerde alt metin.
- Yapısal veri: Product ve Offer, BreadcrumbList, Organization. Yalnız sayfada görünen ve gerçek bilgiyle.
- Merchant Center ürün akışı (fiyat, stok, GTIN, görsel) ve Search Console doğrulaması.
- Kategori metinleri, rehber ve blog planı: müşterinin sorduğu sorulardan çıkar.
- Önizleme ortamı arama motoruna kapalı (noindex ya da parola); yayında bu kapatma kaldırılır.

## 5. Hız

Core Web Vitals "iyi" eşikleri, mobilde gerçek kullanıcıların %75'i için:

| Ölçü | Hedef |
|---|---|
| LCP (en büyük içeriğin görünmesi) | 2,5 saniye ya da daha az |
| INP (etkileşime tepki) | 200 milisaniye ya da daha az |
| CLS (sayfa kayması) | 0,1 ya da daha az |

- Görseller AVIF ya da WebP, `srcset` ile boyuta göre, her görselde `width` ve `height`.
- İlk ekran görseline `fetchpriority="high"`, diğerlerine `loading="lazy"`.
- Yazı tipleri sitede barındırılır, en çok 2 dosya önceden yüklenir, `font-display: swap`.
- Sohbet, piksel ve benzeri üçüncü taraf kodlar Etiket Yöneticisi üzerinden ve geç yüklenir.
- Sıkıştırma (Brotli ya da gzip), önbellek başlıkları, gerekiyorsa CDN.
- PageSpeed'deki laboratuvar puanı ile gerçek kullanıcı verisi ayrı şeylerdir; müşteriye ikisini ayrı göster.

## 6. Mobil ve erişilebilirlik

- Önce 375 piksel genişlikte tasarla; yatay kaydırma olmasın.
- Dokunma hedefleri en az 44 piksel; ana buton başparmak bölgesinde.
- Klavyeyle gezilebilir, odak görünür; formlarda görünür etiket, doğru giriş türü (e-posta, telefon).
- Metin kontrastı en az 4,5:1; hareket azaltma tercihine uyulur.

## 7. Ölçüm kurulumu

- GA4 e-ticaret olayları: `view_item`, `add_to_cart`, `begin_checkout`, `add_payment_info`, `purchase`. Değer, para birimi ve ürün listesiyle.
- Meta Pixel ve Dönüşüm API'si; aynı olay iki yoldan gidiyorsa `event_id` ile tekilleştirme.
- Google Ads dönüşümü ve gelişmiş dönüşümler.
- Çerez onay paneli ve Consent Mode; onay verilmeden pazarlama çerezi yüklenmez.
- Hizmet sitelerinde form gönderimi, WhatsApp ve telefon tıklaması dönüşüm olarak.
- Kurulumu test siparişiyle doğrula: olaylar GA4 DebugView'da ve Meta olay test aracında görünmeli.

## 8. Operasyon ve entegrasyon

- Ödeme kuruluşu ya da sanal POS, iade ve kısmi iade akışı.
- Kargo entegrasyonu: etiket, takip numarası, teslim bildirimi.
- e-Arşiv ve e-Fatura entegrasyonu.
- Pazar yeri varsa stok senkronu; aynı ürün iki yerde satılıp stok eksiye düşmesin.
- E-posta ve SMS sağlayıcısı, İYS entegrasyonu, WhatsApp Business.
- Yönetim paneli rolleri: sipariş, içerik ve ayar yetkileri ayrı.

## 9. Güvenlik

- HTTPS ve HSTS; güvenlik başlıkları.
- Yönetim girişinde iki adımlı doğrulama ve deneme sınırı.
- Parolalar güçlü algoritmayla saklanır; formlarda CSRF koruması.
- Kart verisi sitede tutulmaz.
- Bağımlılıklar güncel; düzenli yedek ve en az bir kez denenmiş geri yükleme.

## 10. Yayın öncesi kontrol

- Gerçek kartla test siparişi, ardından iade.
- Bütün e-postalar ve SMS'ler tetiklenip kontrol edildi.
- Mobil ve masaüstünde ana akış: ana sayfa → kategori → ürün → sepet → ödeme → teşekkür.
- 404 sayfası, yönlendirme haritası, site haritası, robots; önizlemedeki noindex kaldırıldı.
- Ölçüm olayları doğrulandı; çerez paneli çalışıyor.
- Hukuk metinleri yerinde ve güncel; fiyatlar KDV dahil; iletişim bilgileri doğru.
- Kampanya koşulları, kupon sınırları ve yığılma kuralı test edildi (en kötü sepet denendi).
- Örnek içerik, "Örnek" etiketli yorum ve deneme görselleri temizlendi.

## 11. Yayından sonraki ilk 30 gün

- İlk hafta her gün: ödeme hataları, sunucu hataları, 404'ler, eksik yönlendirmeler.
- Search Console kapsam ve dizin raporları; site haritası gönderildi.
- Huni kırılımı: hangi adımda kaç kişi bırakıyor.
- Çerez onayıyla ısı haritası ya da oturum kaydı; ilk müşteri geri bildirimleri.
- 30. günde rapor: trafik kaynakları, dönüşüm oranı, ortalama sepet, en çok satanlar, ilk kampanya önerisi. Sayısal hedef ancak bu veriden sonra konur.

## 12. Önizleme ve demo kuralları

- Müşteriye gösterilen önizlemede örnek yorum, rakam ve görseller "Örnek" diye etiketlenir.
- Önizlemede gerçek ödeme ve kart alanı olmaz; her sayfada bunun bir demo olduğu yazar.
- Müşterinin doğrulamadığı iddia önizlemede bile kullanılmaz.
- Önizleme arama motoruna kapalıdır.

## 13. Kapsam ve teklif

Teklifi aşamalara böl; her aşamanın çıktısı ve onay noktası olsun:

1. Keşif ve ön analiz (rakip, mevcut site, ölçüm durumu).
2. Bilgi mimarisi ve tasarım.
3. Geliştirme ve entegrasyonlar.
4. İçerik: ürün metinleri, görseller, hukuk metinlerinin hukukçuya iletilmesi.
5. Test ve yayın.
6. Bakım ve büyüme: aylık güncelleme, güvenlik, kampanya ve raporlama.

Fiyatı belirleyen başlıca etkenler: ürün sayısı ve veri temizliği, özel kampanya mantığı (abonelik, puan, paket), entegrasyon sayısı (ödeme, kargo, fatura, pazar yeri, ERP), içerik üretimi ve dil sayısı. Bakımın kimde olduğu ve kaç saat içerdiği teklifte yazılı olmalı.
